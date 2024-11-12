## Prerequisites

For publishing your code, ensure that:

1. You have **admin access** to the repository: [IBM nz-adbc](https://github.com/IBM/nz-adbc).
2. You are a **maintainer** of the module on PyPI: [adbc-driver-netezza](https://pypi.org/project/adbc-driver-netezza/).

---

## Steps to Publish

### Step 1: Create PyPI Credentials as GitHub Secrets

1. Navigate to the repository settings:
   - Go to [https://github.com/IBM/nz-adbc/settings/secrets/actions](https://github.com/IBM/nz-adbc/settings/secrets/actions).
   
2. Create two new secrets:
   - `PYPI_USERNAME`: Your PyPI username.
   - `PYPI_PASSWORD`: The token created on your PyPI account. To create a token, follow these [instructions on PyPI](https://pypi.org/help/#apitoken).

---

### Step 2: Set Up a Self-Hosted Runner on a RHEL-based Server

You need a **self-hosted runner** on a Red Hat Enterprise Linux (RHEL) server for the GitHub Actions workflow.

1. Go to [Self-Hosted Runner Settings](https://github.com/Ayush900/nz-adbc/settings/actions/runners) and click on **New self-hosted runner**.
   
2. Select the **Linux Architecture x64** option.

3. Follow the generated instructions on your RHEL-based Linux server to set up the runner. Before configuring the runner, create a new user and set the proper permissions:

   ```bash
   sudo useradd -m runner
   sudo passwd runner
   sudo chown -R runner:runner /path/to/actions-runner
   su - runner
4. When prompted, select default values during the runner configuration.

5. Once configured, run the following command to start the runner:
   ```bash
   ./run.sh

Now your self-hosted runner is connected to GitHub Actions.

### Step 3: Draft a New Release

1. Go to the Releases section of the repository: https://github.com/IBM/nz-adbc/releases.

2. Click Draft a new release.

### Step 4: Workflow Trigger and PyPI Update

Once the release is drafted, the GitHub Actions workflow will automatically be triggered. This workflow will:

Update the PyPI package at: [adbc-driver-netezza](https://pypi.org/project/adbc-driver-netezza/).

Upload a adbc_driver_netezza.tgz file to the release notes of your GitHub release.