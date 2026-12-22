# sql-to-postgrest-api

This project dockerizes a Node.js server that utilizes Supabase [sql-to-rest](https://github.com/supabase-community/sql-to-rest) library to convert SQL statements into a format compatible for [PostgRest](https://docs.postgrest.org/en/v14/), and can either directly stream the result back to you, or just return the conversion.

## How to use the API

Prod URL: <https://sql-to-postgrest-api.citygeo.phila.city>
Dev URL: <https://dev-sql-to-postgrest-api.citygeo.phila.city>

Navigating here will redirect you to the Swagger UI

## Publishing the Docker image

The image is built by the shared [docker_app](https://github.com/CityOfPhiladelphia/citygeo-shared-workflows/blob/main/.github/workflows/docker_app.yaml) workflow:

- **Pull requests** build and push a dev image on every push, tagged `pr-<PR number>-<commit>`, and comment with its full name. Dev images are deleted after 14 days.
- **Releases:** to publish a version, create a tag like `v0.1.8` on a commit in `main`, either as a [GitHub release](../../releases/new) or with `git tag v0.1.8 && git push origin v0.1.8`. That publishes `880708401960.dkr.ecr.us-east-1.amazonaws.com/citygeo-apps/sql-to-postgrest-api:0.1.8`. Published versions can't be overwritten, so a fix needs a new version.

## AI Disclosure

This project was moderately assisted by AI due to the simple nature of it (just spinning up a minimal server that utilizes the [sql-to-rest](https://github.com/supabase-community/sql-to-rest) library), as well as the forced requirement of using Node.js
