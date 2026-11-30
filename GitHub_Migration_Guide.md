# GitHub Migration Guide – QFrame Test Automation

This guide describes the steps required to migrate existing QFrame test automation repositories from Bitbucket to GitHub or create new repositories using Pipeline Center. It is intended for QA engineers and testers responsible for developing, maintaining and executing automated tests.

**Contents:** 1. Metacode Selection · 2. Metacode Access · 3. Repository Code Preparation · 4. Pipeline Center · 5. Software Factory Workflow · 6. Migration Checklist

## 1. Metacode Selection

As part of the migration to GitHub, repositories currently associated with the legacy 7W Metacode must transition to an appropriate Metacode or Meta Subsystem belonging to the current train.

### 1.1 Selection criteria

- **Primary test entry point:** Select the Metacode or Meta Subsystem where the majority of automated test scenarios originate.
- **Multiple Metacodes:** If tests cover multiple Metacodes, prefer the one where most tests start or the one most frequently used.
- **Internal resource access:** If tests depend on databases, internal APIs, services or other restricted resources, select a Metacode that provides the required access. This requirement takes priority when insufficient access would prevent test execution.

### 1.2 Selection process

1.  Identify the Metacodes and Meta Subsystems covered by the tests.
2.  Identify the primary entry point and most frequently used subsystem.
3.  Identify required internal resources and verify accessibility from the candidate Metacode.
4.  Confirm the selected Metacode or Meta Subsystem belongs to the current train and document the rationale.

## 2. Metacode Access

Once the target Metacode has been selected, determine the appropriate access model for QA engineers and testers. The decision must be made by the **Train System Architect**.

### 2.1 Fine-Grained Access

Fine-Grained Access grants access to test automation repositories without granting access to application source code repositories through this access model. It reduces the risk of unintended changes or workflow execution in application repositories. It is recommended for QA engineers whose responsibilities are limited to test automation, but is not mandatory.

### 2.2 Standard Metacode Access (Read or Write)

Standard access grants Read or Write permissions according to the permissions defined for the selected Metacode or Meta Subsystem. Depending on these permissions, access may extend to application repositories.

### 2.3 Access model selection

Consult the Train System Architect to determine the appropriate access model and permission level before proceeding. Apply the principle of least privilege while ensuring the QA team has sufficient access to perform its responsibilities.

## 3. Repository Code Preparation

### 3.1 Mandatory requirements

- Review and merge all active pull requests before migration. Ensure they are closed and the repository is in a consistent state.
- Remove all hardcoded secrets, passwords, API keys, tokens, private keys, database credentials and other sensitive authentication information from the codebase, including configuration files and scripts.
- Validate that no secrets remain in the Git history. Revoke or rotate exposed credentials as needed and use approved remediation procedures for historical secrets.

### 3.2 Recommended practices – Static code analysis

Use SonarQube for IDE in IntelliJ IDEA to scan the project and address findings before migration.

1.  Install and configure SonarQube for IDE if required.
2.  Analyze the project and review the reported issues.
3.  Resolve applicable bugs, vulnerabilities and maintainability issues.
4.  Re-run the analysis to validate improvements. Document accepted exceptions according to team standards.

## 4. Pipeline Center – Repository Creation and Migration

Pipeline Center provides a user interface for creating new GitHub repositories or migrating existing repositories. This section summarizes the steps relevant to QFrame test automation projects rather than duplicating the official documentation.

\[Insert link to official Pipeline Center documentation\]

### Step 1 – Open Pipeline Center

Open Pipeline Center and select **Create Repo** from the main menu. This option is used for both creation and migration.

\[Insert screenshot: Pipeline Center main menu\]

### Step 2 – Select Your Flavor

On the Create Repository page, locate **Select Your Flavor** and configure the following:

1.  Select the Metasystem identified in Section 1.
2.  Select **End-to-End Test Automation SOFA**.
3.  Select **Java at QFrame** as the SOFA variant.
4.  Select the appropriate execution flavor.

| Execution flavor                       | When to use               |
|----------------------------------------|---------------------------|
| QFrame Test Execution for Non-BlockUp  | \[Add internal guidance\] |
| QFrame Test Execution via Gateways     | \[Add internal guidance\] |
| QFrame Test Execution within Namespace | \[Add internal guidance\] |
| QFrame Java Test Execution             | \[Add internal guidance\] |

\[Insert screenshot: Select Your Flavor\]

### Step 3 – Repository Info

| Field                  | Configuration                                                    |
|------------------------|------------------------------------------------------------------|
| Repository Name        | Enter the repository name.                                       |
| Actual Repository Name | Enter the actual repository name to be used in GitHub.           |
| Description            | Optionally describe the purpose of the repository.               |
| Template               | For new projects, select Empty Template or QFrame Base Template. |

\[Insert screenshot: Repository Info\]

### Step 4 – Workflow Parameters

| Field            | Configuration                                                                        |
|------------------|--------------------------------------------------------------------------------------|
| Java Version     | Java 17 is selected by default and is currently the only available option.           |
| Jira Project Key | If the project is associated with an existing Jira project, provide its project key. |

\[Insert instructions for locating the Jira Project Key and screenshot of Workflow Parameters\]

### Step 5 – Migration Info

#### Scenario A – Migrate an existing repository

1.  Select **Migration from existing repository** (selected by default).
2.  Select the source provider: Bitbucket or Azure DevOps. For existing Bitbucket test automation repositories, select Bitbucket.
3.  Copy the source repository clone URL and paste it into the corresponding field.

\[Insert screenshots: Migration Info and Bitbucket clone URL\]

#### Scenario B – Create a new repository

1.  Select **Not a migration from existing repository**.
2.  Ensure the appropriate template was selected under Repository Info. No source clone URL is required.

### Step 6 – Review the configuration

Verify the Metasystem, execution flavor, repository names, workflow parameters, migration option and source clone URL or template, as applicable. This is a recommended review, not a separate Pipeline Center screen.

### Step 7 – Create the repository

Click **Create**. Pipeline Center automatically performs the required creation or migration steps. If successful, the repository should be available in GitHub within a few minutes.

\[Insert screenshot: Create button\]

### 4.3 Machine User Provisioning

As part of migration, the process also initiates provisioning of the machine users required for the repository to operate in GitHub.

**Important:** Repository migration typically completes within minutes, but machine user provisioning may take one to two days. A successfully migrated repository is not necessarily fully operational. Ensure the required machine users are available before attempting workflow execution.

## 5. Software Factory Workflow – Configuration and Execution

### 5.1 Overview

As part of repository migration, the End-to-End Test Automation SOFA automatically adds the required workflow and supporting files to the `.github` directory. QA engineers do not need to create these files manually.

| Execution method         | Description                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| Manual execution         | Trigger tests from GitHub Actions and enter the required parameters in the UI.                                    |
| Scheduled execution      | Configure recurring execution using the additional provided workflow file and equivalent execution parameters.    |
| Remote execution via API | Trigger tests programmatically through the GitHub API, for example in response to an event in another repository. |

### 5.2 Manual Workflow Execution

1.  Open the GitHub repository and select the **Actions** tab.
2.  From the workflow list on the left, select **Q-Frame Project CI/CD Manual Run**.
3.  Click the green **Run workflow** button on the right to display the configuration form.

\[Insert screenshots: Actions tab, workflow selection and Run workflow form\]

### 5.3 Manual Workflow Execution Parameters

#### 5.3.1 Branch

Select the branch containing the code to execute. Tests may be executed only from the master branch or release branches. Repositories follow the Four-Eyes Principle: changes to master must be made through pull requests approved by another person before merging. Direct changes to master are not permitted.

#### 5.3.2 Runner Size

Select Small, Medium or Large. Choose a size appropriate to the workload and test parallelism. Exact runner specifications are not included in this guide.

#### 5.3.3 TestNG Configuration File

Provide the path to the TestNG XML suite file relative to the repository root. In IntelliJ IDEA:

1.  Locate and right-click the required XML file.
2.  Select **Copy Path/Reference**.
3.  Select **Path From Repository Root**.
4.  Paste the copied path into the workflow field.

Example: `src/test/resources/suites/regression.xml`

\[Insert screenshot: Copy Path/Reference in IntelliJ IDEA\]

#### 5.3.4 TestNG Groups

Alternatively, leave the TestNG Configuration File field empty and specify the TestNG groups to execute. Separate multiple groups with commas, for example `smoke,regression,api`. When one test selection mechanism is used, the other field may be left empty.

#### 5.3.5 Target Test Environment

Select DEV or ACC according to where the application under test and required resources are available. For an application deployed in ACC, select ACC; for an application deployed in DEV, select DEV. Selecting the wrong environment may make the application or required resources inaccessible.

**Note:** The Copilot environment is displayed by GitHub and cannot be removed in this setup. It must not be selected for test execution.

#### 5.3.6 Days to Keep the Artifacts

Default: **30 days**. QFrame generates a test output folder containing reports, generated files, screenshots and other test output. The entire folder is archived and retained as an artifact. Adjust the retention period if needed, up to a maximum of 60 days.

#### 5.3.7 Maximum Test Job Execution Time

Default: **60 minutes**. Sets the maximum execution time for the test job before cancellation. This prevents stalled or unresponsive jobs from running indefinitely. Adjust the value to the expected duration of the test suite.

#### 5.3.8 Maximum Zephyr Scale Reporting Execution Time

Default: **15 minutes**. Limits the duration of the Zephyr Scale reporting step. If reporting does not complete within the configured time, the reporting process is cancelled. This prevents prolonged execution when Jira or its reporting services are unavailable or unresponsive.

#### 5.3.9 Report Results to Zephyr Scale

Enabled by default. Keep the checkbox selected to report test results to Zephyr Scale, or clear it to disable reporting. When enabled, GitHub Actions automatically activates the QFrame reporting option; there is no need to explicitly set the Jira reporting property to true in the project configuration.

#### 5.3.10 Jira Test Data Configuration File

Optional. Provide the configuration file path if the automated tests require data to be downloaded from Jira, such as test case data or files. The workflow downloads the configured data and makes it available in the repository workspace for test execution. If the field is left empty, this step is skipped.

\[Insert internal instructions: configuration file format, supported data types and destination paths\]

### 5.4 Start or Cancel the Workflow

Review all parameters and click **Run workflow** to initiate test execution. Select **Cancel** to close the configuration form and return to the main workflow view without starting a run.

\[Insert screenshot: completed form and Run workflow / Cancel buttons\]

### 5.5 Scheduled Execution

Use the additional workflow file supplied by the SOFA to configure scheduled test execution. The parameters described in Section 5.3 are configured in the file rather than entered in the UI.

\[To be completed: file path, schedule syntax, parameter mapping and example configuration\]

### 5.6 Remote Execution via GitHub API

Use the GitHub API to trigger the workflow programmatically, for example following an event in another repository.

\[To be completed: supported API endpoint, authentication and permissions, request parameters and example\]

## 6. Migration Checklist

- [ ] Target Metacode belongs to the current train and required internal resources are accessible.
- [ ] Access model and permissions confirmed by the Train System Architect.
- [ ] All active pull requests merged and closed.
- [ ] Secrets removed; Git history checked and exposed credentials remediated.
- [ ] Recommended static analysis completed and findings addressed.
- [ ] Pipeline Center configuration reviewed and repository successfully migrated or created.
- [ ] Required machine users provisioned.
- [ ] Provided SOFA workflow and supporting files available.
- [ ] Manual test execution validated with the appropriate branch, test selection and environment.
- [ ] Generated artifacts and Zephyr Scale reporting verified, where applicable.
