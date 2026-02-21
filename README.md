# NodeTestSite

Simple test web application using Node.js and Express, designed to run in Docker.

## Run with Docker

```bash
docker build -t nodetestsite .
docker run --rm -p 3000:3000 nodetestsite
```

Then open:
- http://localhost:3000
- http://localhost:3000/health

## Run locally (optional)

```bash
npm install
npm start
```
