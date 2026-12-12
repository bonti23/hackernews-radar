# Hacker News Discussion Radar

This is a small command-line app written in Java. You give it a topic (for example
"AI agents") and it shows the Hacker News discussions that are most worth opening.
It gets the newest stories about that topic, sorts them by number of comments,
removes the duplicates and shows the top 5.

## How to run

You need Java 17 or newer and Maven.

```bash
mvn package
java -jar target/hackernews-radar.jar "AI agents"
```

If you don't give a topic, the app asks you for one.

To run the tests:

```bash
mvn test                   # unit tests + end-to-end tests (no internet needed)
mvn test -Dhn.live=true    # also runs one test against the real Hacker News API
```

## What the app does

1. Reads the topic. If it's empty, it asks again.
2. Calls the Hacker News Search API:
   `https://hn.algolia.com/api/v1/search_by_date?tags=story&query=<topic>`.
   `search_by_date` gives the newest stories first and `tags=story` gives only stories.
   I don't send `page` or `hitsPerPage`, so I get the first page with the default size.
3. Sorts the stories by number of comments (most first). If two stories have the same
   number, the newer one goes first. If both are equal, they keep the order from the API.
4. If the same link was posted more than once, it keeps only the one that ranks highest.
   Stories without a link (like "Ask HN") are always kept.
5. Prints up to 5 results with the title, the number of comments and the link to the
   discussion.
6. If nothing is found, or the API doesn't answer, it shows a clear message.

## Implementation decisions

- **Java 17**, because it's the language I know best. It already has an HTTP client
  and `record`s, so I didn't need many libraries.
- **Jackson** to read the JSON, because Java doesn't have a JSON parser built in.
- **JUnit 5** for tests and **Maven** to build one jar that you can run directly.
- **A command-line app** instead of a web app, because it was enough for the task and
  it's easier to run and check.
- **Sort first, then remove duplicates.** After sorting, the first time a link appears
  it is already the best-ranked one, so I keep it and skip the next ones. I remove
  duplicates before taking the top 5, so a duplicate never takes the place of another article.
- **Links are compared exactly as they are.** I didn't try to treat `http` and `https`,
  or a link with and without a final `/`, as the same, because the task says
  "exact same URL".
- **Java's `List.sort` is stable**, which means equal elements keep their order. This
  is how I keep the API order when both the comments and the date are equal.

## Project structure

I split the code into layers (a horizontal layered architecture). Each layer has one
job and only talks to the layer under it:

```
controller  ->  service  ->  repository  ->  Hacker News API
                 (all of them use the domain classes)
```

| Layer | Classes | What it does |
|---|---|---|
| controller | `CliController` | reads the topic and prints the results or messages |
| service | `StoryRadarService`, `StoryRanker` | the rules: sorting, duplicates, top 5 |
| repository | `StoryRepository`, `HnApiStoryRepository` | gets the stories from the API |
| domain | `Story`, `validation/SearchException` | the story model and the error type |

`App` contains `main` and connects everything together.

I used layers and not vertical slices because the app has only one feature, so
splitting by feature would not help much.

### OOP and SOLID

- **Encapsulation**: fields are `private final` and `Story` is an immutable `record`.
- **Abstraction and polymorphism**: the service only knows the `StoryRepository`
  interface. In the app it gets the real API version, and in the tests it gets a fake one.
- **Single Responsibility**: every class does one thing (printing, sorting, calling the API).
- **Open/Closed**: I can add another data source or a web controller without changing
  the service.
- **Dependency Inversion**: the service depends on an interface, not on the class that
  does HTTP.

### Design patterns

- **Repository**: `StoryRepository` hides where the stories come from. The rest of
  the app doesn't care that they come from an HTTP API.
- **Dependency Injection**: objects get what they need through the constructor,
  for example `new StoryRadarService(repository)`. I wired everything by hand in `App`,
  without a framework like Spring, because the app is small.
- **Strategy**: the sorting rule is a `Comparator`. It could be replaced with another
  rule without changing the code that removes duplicates.
- **Factory**: `App.createController(...)` creates and connects all the objects in one
  place. The end-to-end tests use it too, with a different API address.
- **Builder**: I build the HTTP client and the request with Java's builders
  (`HttpClient.newBuilder()`, `HttpRequest.newBuilder()`).

## Challenges

- **Picking the right endpoint.** The API has `/search` (sorted by relevance) and
  `/search_by_date` (newest first). The task asks for the newest stories, so I used
  `/search_by_date`.
- **Keeping the API order when everything is equal.** I needed a stable sort. Java's
  `List.sort` is stable, and I wrote a test for this case.
- **Missing values.** Sometimes `num_comments` or `url` is `null`. I treat them as
  0 comments and "no link".
- **Errors.** Network problems, timeouts, a bad HTTP status or broken JSON all show the
  same message: the search could not be completed.
- **Writing an end-to-end test.** I wanted a test that runs the whole app, from reading
  the topic to printing the results. The problem was that the real Hacker News data
  keeps changing (new stories appear and comment counts grow), so I couldn't check an
  exact output. The test would also fail without internet. So the test starts a small
  local HTTP server (the `HttpServer` that comes with the JDK) that answers like the
  real API with JSON I control. This way I can check the exact request, the exact
  output and the error cases (HTTP 500, broken JSON, server not reachable). There is
  also one optional test against the real API (`mvn test -Dhn.live=true`).
- **Results that look strange.** The comment counts are small because the newest stories
  haven't had time to get comments yet. Some results look off-topic because the API
  also searches the link, the author and the story text, not only the title.

## Use of AI

Yes, I used **Claude (by Anthropic), model Claude Opus 5.5**, in the Claude app. It
helped me write the code, the tests and this README. I went through the code, ran it,
tested it and checked that it does what the task asks.