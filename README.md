# diaries-editor-pipeline

This repository contains the Jenkins pipeline used to build the production Docker image for `rsmaxwell/diaries-editor`.

## Inputs

- Source repository: `rsmaxwell/diaries-editor`
- Pipeline files:
  - `Jenkinsfile`
  - `kubernetes.pod`

## Output

- Docker image: `<registry>/<image-name>:<tag>`

## Build stages

...
