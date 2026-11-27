# CineScope

A viewer can love a soundtrack and dislike a film's pacing in the same sentence. CineScope keeps those opinions separate. Its text-analysis code works with review spans, while its Scala jobs use MovieLens ratings to describe viewing histories and build inputs for recommendations.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/readme-media/workflow.png">
  <img src="docs/readme-media/workflow.gif" width="100%" alt="A hand-labeled Hinglish review highlights praise for the soundtrack and criticism of the pacing.">
</picture>

A hand-labeled example of two opinions in one review. [View the still figure](docs/readme-media/workflow.png)

## Two ways to read a film

| Input | What the project does with it |
| --- | --- |
| A written review | Preserve the original wording, locate the aspect being discussed and associate sentiment with that span. The language work covers English, Hindi and Hinglish, including code-switching and emojis. |
| A rating with a user, film and timestamp | Join it to the MovieLens catalogue, order the user's history and compute film, genre and activity summaries in Spark. The recommendation code uses chronological splits and MLlib ALS. |

“Music zabardast tha, but the second half dragged” is the hand-labeled example in the figure. The first clause praises the music. The second criticizes the pacing. A MovieLens rating by itself supplies neither explanation. The project keeps movie-linked reviews and numerical ratings under separate source identifiers. [Architecture](ARCHITECTURE.md) · [Data and attribution](LICENSES_AND_ATTRIBUTION.md)

## What has been measured

The standalone Scala/Spark integration run passed **30 of 30 assertions** on `local[2]`. Those checks exercised transformations, film and user analytics, and RDD operations. The same milestone recorded **180 passing Python regression tests**. These counts describe software checks. The implementation record still marks full MovieLens 32M batch and streaming acceptance as open, and it does not publish a held-out accuracy for the multilingual review models. [Execution record](IMPLEMENTATION_STATUS.md)

## Try the Spark path

From the repository root, use PowerShell and the project's Python 3.11 environment. The preflight reports whether Java, Spark and the project JAR are available. A batch dry run shows the intended configuration before any ratings are processed.

~~~powershell
.\scripts\run_spark_jobs.ps1 -Job preflight -Json
.\scripts\run_spark_jobs.ps1 -Job batch -OutputPath 'data/processed/spark/reviewed-run-001' -DryRun -Json
~~~

For an actual run, the build uses JDK 21, Spark 4.3.0 and Scala 2.13.18. The runbook walks through building the thin JAR, selecting the MovieLens inputs and running a bounded smoke job. [Prerequisites](PREREQUISITES.md) · [Spark runbook](documentation/bda/RUNBOOK.md)

## Open the local application

The application runbook covers the PostgreSQL schema, catalogue imports, model artifacts and frontend dependencies. Once those are in place and PostgreSQL is running, start the API, worker and frontend together from the repository root.

~~~powershell
.\scripts\start_all.ps1 -Run
~~~

Open **http://localhost:3000** for the interface and **http://localhost:8000/docs** for the API. If the interface opens without data, check the API readiness endpoint and the catalogue import separately. [Local application runbook](documentation/phases9-11/RUNBOOK.md)

## Follow one example through the code

- For film and user aggregates, start in [scala](scala). For text spans and model evaluation, start in [ml](ml).
- For candidate ranking and discovery queries, see [recommender](recommender) and [discovery](discovery).
- The [backend](backend) and [frontend](frontend) hold the local API and user interface. Their runtime and data requirements are listed separately from the Spark run. [Implementation status](IMPLEMENTATION_STATUS.md)
