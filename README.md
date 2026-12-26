# Class 8: Creating a Jenkinsfile for CI Pipelines

Automated Continuous Integration (CI) pipeline for a Python Flask application using **Jenkins Pipeline as Code** (`Jenkinsfile`), **GitHub Webhooks**, and **AWS EC2**.

> Completed as part of **Class 8** of the IT & Japanese Language Course by **Plus W** and **Pak-Japan Centre** (supported by AOTS & OEC).

---

Linkedin Post: https://lnkd.in/p/dMySHPzU

## Project Overview

This repository demonstrates an end-to-end Declarative Jenkins CI pipeline hosted on an AWS EC2 Ubuntu instance. Whenever code is pushed or committed to GitHub, a webhook automatically notifies Jenkins to check out the latest code, set up a Python virtual environment, install dependencies, run automated `pytest` tests with JUnit XML reporting, and clean up the workspace.

### Repository Structure

```text
class8-jenkins-pipeline/
├── app.py              # Simple Python Flask application
├── test_app.py         # Automated pytest unit test
├── requirements.txt    # Python dependencies (Flask, pytest)
├── Dockerfile          # Docker image definition for the Flask app
├── Jenkinsfile         # Declarative CI pipeline definition
└── README.md           # Project documentation & screenshots
```

---

## Pipeline Stages (`Jenkinsfile`)

The pipeline is defined as code in a Declarative `Jenkinsfile` at the root of the repository:

1. **Checkout:** Pulls the latest source code from GitHub via `checkout scm`.
2. **Install:** Creates a Python virtual environment (`python3 -m venv venv`) and installs packages from `requirements.txt`.
3. **Test:** Runs `pytest -v --junitxml=results.xml` and publishes the test report in Jenkins using the `junit` post-action.
4. **Post Actions:** Logs build status (`success` / `failure`) and cleans the workspace (`cleanWs()`).

It also includes `triggers { githubPush() }` so commits on GitHub automatically start a new build.

---

## Setup Summary

1. **AWS EC2 Security Group:** Opened inbound **Custom TCP port `8080`** (`0.0.0.0/0`) for the Jenkins web UI and GitHub webhook delivery.
2. **Jenkins Installation on EC2:** Installed OpenJDK 21, Python 3 (`python3-pip`, `python3-venv`), Git, and Jenkins `2.580.3` using the updated `jenkins.io-2026.key` repository key.
3. **Jenkins Job Configuration:** Created a **Pipeline** job (`class8-jenkins-pipeline`) configured with:
   * **Build Trigger:** `GitHub hook trigger for GITScm polling`
   * **Definition:** `Pipeline script from SCM` (Git)
   * **Repository URL:** `https://github.com/SultanNoorudDin/class8-jenkins-pipeline.git`
   * **Branch:** `*/main`
   * **Script Path:** `Jenkinsfile`
4. **GitHub Webhook:** Configured a webhook pointing to `http://<EC2_PUBLIC_IP>:8080/github-webhook/` with content type `application/json` on **Just the push event**.

---

## Troubleshooting & Lessons Learned

### 1. Jenkins Signing Key Error (`NO_PUBKEY`)
The older `jenkins.io-2023.key` failed signature verification during `apt update`. Switching to the current **`jenkins.io-2026.key`** resolved the repository verification error and allowed Jenkins to install cleanly.

### 2. Build Stuck Waiting for an Executor (13–15 Minutes)
After starting Build `#1`, Jenkins obtained the `Jenkinsfile` successfully but stayed stuck at:
```text
Still waiting to schedule task
Waiting for next available executor
```
* **Root Cause:** Inspecting **Manage Jenkins → Nodes → Built-In Node** showed the node was automatically marked **offline** because the EC2 instance's `/tmp` RAM disk (`454.30 MiB` total) was below Jenkins' default `1.00 GiB` **Free Temp Space** threshold.
* **Fix:** Opened **Nodes → Configure Monitors**, lowered **Free Temp Space** from `1GiB` to `100MiB`, saved, and clicked **Bring this node back online**. Build `#1` immediately executed and passed.

---

## Screenshots

### 1. Build Stuck Waiting for Executor (~15 Minutes)
![Build Stuck Running](ran-15min.png)

### 2. Built-In Node Offline — `/tmp` Disk Space Threshold Error
![Disk Space Threshold Error](size-issue.png)

### 3. Pipeline Completed Successfully
![Pipeline Ran Successfully](ran-success.png)

### 4. GitHub Webhook Auto-Triggering Build
![Webhook Updated Automatically](github-webhook.png)

---

## Tech Stack

* **Cloud & OS:** AWS EC2, Ubuntu Linux
* **CI/CD:** Jenkins (`2.580.3`), Declarative Pipeline as Code (`Jenkinsfile`), GitHub Webhooks
* **Application & Testing:** Python 3, Flask, `pytest`, JUnit XML
* **Containerization:** Docker (`Dockerfile`)
```
