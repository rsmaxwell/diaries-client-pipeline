# diaries-client-pipeline

This repository contains the Jenkins pipeline used to build the production Docker image for `rsmaxwell/diaries-client`.

## Inputs

- Source repository: `rsmaxwell/diaries-client`
- Pipeline files:
  - `Jenkinsfile`
  - `kubernetes.pod`

## Output

- Docker image: `<registry>/<image-name>:<tag>`

## Build stages

...
