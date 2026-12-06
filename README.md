# my-cicd-course-repo
Repository for CI/CD course labs

# My CI/CD Course Repository

This repository will be used for CI/CD labs

## Week 1

This introduces GitHub, commits, branches, pull requests, and GitHub Actions.

## Branch Practice

This change was made on a seperate branch using GitHub Desktop

## Week 2

This week introduces a simple GitHub Actions workflow.

## Week 3

This week introduces a simplpe Python calculator function.

## Week 4

This week expands the CI workflow to create, upload and build an artifact.

## Week 5

This week introduces Bandit security scanning to identify risky code patterns before changes are merged.

## Week 6

This week introduces release management, version tags, changelogs, and release artifacts.

## Purpose of Repository

This CI/CD practice repository demonstrates source control, automated testing, artifact generation, security scanning, and release management

## Workflow

-hello-ci.yml: Introduces a simple GitHub Actions workflow.
-python-tests.yml: Runs a automated pytest testing and creates a build artifact.
-security-scan.yml: Runs a Python security scan using Bandit.
-release.yml: Runs when a version tag is pushed.

## CI/CD Pipeline 

Automated tests confirm that the code works. Security scanning helps identify risky code patterns. Artifact generation creates a downloadable build report. The release workflow conneects tested code, security scanning, version tags, and build artifacts.

## Pipeline Validation

-Open the Actions tab in GitHub.
-Review the automated test results. 
-Review the Bandit security scan results.
-Confirm that the workflow passes.
-Download and inspect the build artifact.
-Confirm that the release is listed on the release page and connected to a version tag.