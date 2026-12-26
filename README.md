# DevOps Task 2: Jenkins Declarative Pipeline

CI/CD exercise from the Elevate Labs DevOps internship: a Jenkins pipeline configured from
scratch with a declarative `Jenkinsfile`.

## Pipeline diagram

<p align="center"><img src="docs/diagrams/devops_task2_jenkins.png" alt="Jenkins pipeline stages" width="423"></p>

## Repository contents

| Path | Purpose |
|---|---|
| `Jenkinsfile` | Declarative pipeline definition |
| `app.js`, `package.json` | Node.js application used as the pipeline workload |
| `Dockerfile` | Container definition for the exercise |

## Pipeline stages

1. Checkout: pull the latest source code from GitHub.
2. Build: simulate the application build.
3. Test: simulate the unit test step.
4. Deploy: simulate deployment of the validated application.

## Notes

- Jenkins runs as a Docker container; the pipeline is stored in source control as code.
- Stages other than checkout are simulated for the exercise.
