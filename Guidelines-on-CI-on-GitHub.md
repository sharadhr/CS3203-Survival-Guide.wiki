* [Continuous Integration](#continuous-integration)
* 1\. [Warning](#1-warning)
* 2\. [GitHub Actions](#2-github-actions)
    * 2.1. [GitHub Actions Usage Guidelines](#21-github-actions-usage-guidelines)
    * 2.2. [Sample GitHub Actions Workflow](#22-sample-github-actions-workflow)
* 3\. [Other CI Tools](#3-other-ci-tools)

# Continuous Integration

CI is the practice of automating the integration of code changes from multiple contributors into a single software project. There are a few tools that you can use for continuous integration.

# 1. Warning

Note that your project submission is going to be tested locally.

Please ensure that your project builds correctly on local machines, even if it builds successfully on CI tools.

# 2. GitHub Actions

GitHub Actions is one of the tools that you can use for kick-starting CI directly in your repository. It makes use of workflows, which are custom automated processes that you can set up in your repository to build, test, package, release or deploy any project on GitHub. A workflow should be configured using YAML syntax, and save them as workflow files in your repository. You must store workflows in the .github/workflows directory in the root of your repository.

For more information about GitHub Actions, please refer [here](https://docs.github.com/en/actions/getting-started-with-github-actions/about-github-actions).

For more information about workflows, please refer [here](https://docs.github.com/en/actions/configuring-and-managing-workflows/configuring-a-workflow).

## 2.1. GitHub Actions Usage Guidelines

As there are limits for GitHub Actions usage for organizations, and there is currently a rise in the number of teams wanting to make use of GitHub Actions, the following are a few guidelines that you should follow when using GitHub Actions in your project repository to ensure fair usage for all the teams.

1. **Processes to be automated**: You can automate build processes and make use of a linter to check for stylistic errors. You can also automate any testing, which include unit testing, integration testing, regression testing and system testing. If you would like to use GitHub Actions for other processes, please check with the teaching team.

2. **Type of build**: You should only automate build processes on Release mode. You **should not** automate it on Debug mode.

3. **Type of platform**: You should also automate build processes on only one target platform.

4. 