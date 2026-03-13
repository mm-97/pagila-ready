# pagila-ready

A ready-to-use Docker image of the **Pagila** PostgreSQL sample database.

This image contains a PostgreSQL instance with the Pagila schema and data already loaded, making it useful for development, testing, and demo environments.

## Image

Available on GitHub Container Registry: `ghcr.io/mm-97/pagila-ready:latest`

## Usage

Run the container with Docker:

```bash
docker run -p 5432:5432 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  ghcr.io/mm-97/pagila-ready:latest
```

# Credits
Based on the Pagila dataset by [devrimgunduz](https://github.com/devrimgunduz/pagila)
