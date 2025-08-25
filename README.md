# cJSON-jenkins-pipeline

**Student project** showcasing a simple Jenkins **CI/CD** pipeline for building, testing, smoke-testing, packaging, and publishing a Docker image that contains the **cJSON** library.

---

## Features

- Declarative Jenkins pipeline
- Docker-based build, test, and deploy stages
- Smoke test by compiling `main.c` against `cJSON`
- Artifact archiving (`test-*.log`, `cjson-*.zip`)
- Docker Hub publishing with credentials

## Repository Layout

cJSON-jenkins-pipeline/
├─ app/ # optional; not used by the pipeline
├─ cJSON.c # copied/overwritten from the build image in Deploy
├─ cJSON.h
├─ Dockerfile.build # builds cJSON and its environment
├─ Dockerfile.test # runs unit/sample tests
├─ Dockerfile.deploy # produces the runtime/deploy image
├─ Jenkinsfile # CI/CD pipeline definition
└─ main.c # sample program used in SmokeTest