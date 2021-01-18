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

4. **Events that can trigger workflow**: You should configure all workflow to start after pushing commits or merging a pull request to the remote Git repository’s master branch. You should not configure your workflow to start after any pushes or merges to any other branches.

5. **Frequency of triggering workflow**: You should only run your workflow at most twice a day on average. If you are doing triggering your workflow from pushes or merging more than twice a day on average, please execute your workflow on a schedule instead.

6. **Time limit for workflow**: You should configure your workflow such that for each job (build, stylistic check), it should only run at most 3 minutes per job. You should also configure your workflow such that it runs at most 5 minutes for all workflow(s). If a workflow exceeds 5 minutes, consider increasing the time limit for the job, while decreasing the frequency of triggering the workflow.

## 2.2. Sample GitHub Actions Workflow

The following are sample workflows that you can use for Github Actions.

<!-- Need to upload the files and correct the links -->
[Workflow for building on Windows CMake solution](../tree/main/github-actions-yml-files/build-cp-windows.yml)

[Workflow for building on MacOS](../tree/main/github-actions-yml-files/build-cp-mac.yml)

[Workflow for building on Linux](../tree/main/github-actions-yml-files/build-cp-linux.yml)

**Notes:**
1. If you are using Windows Visual Studio Startup solution, please consider not using GitHub Actions, as building on local machine is trivial.
2. Please note that the sample workflow only helps to automate build processes, but it does not consist of a linter to check for stylistic errors.
3. The scheduling (commented) on Windows/Linux will trigger the workflow at 0900hrs and 2300hrs, and the scheduling on MacOS will trigger the workflow at 2300hrs. Please feel free to change the scheduling that suits your project team.
4. If you are building on Linux, please also note that the sample workflow for Linux is build for Ubuntu, but not Fedora. GitHub Actions do not support Fedora at the time of writing. Please use it with discretion.
5. If you are building on Linux for GitHub Actions, you should also add the line at line 4 of Team00/Code00/src/autotester/CMakeLists.txt:
target_link_options(autotester PUBLIC "-no-pie")

# 3. Other CI tools

If you wish to automate additional processes such as testing, please make use of other CI tools instead, such as TravisCI or AppVeyor.

Please note that these CI tools requires a paid account to automate processes on private repositories.
