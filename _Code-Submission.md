# Appendix A: Guidelines for Code Submission

For your convenience (optional, not mandatory), we have provided a python script that will perform some (not all) of the submission requirements. The python script and its accompanying instructions are as described in [Appendix B](#appendix-b-running-check-submissionpy). Nonetheless, you are responsible for ensuring that your submission adheres to the guidelines.

## How to submit

> TLDR; You are to tag the commits that you wish to submit with the following (case sensitive tags):
> 
> * Iteration 1: `iter1`
> * Iteration 2: `iter2`
> * Iteration 3: `iter3`
> 
> *The commit that is tagged must be committed to the remote repository before the deadline.*

In order to tag your commits, you need to identify the commit hash for the particular commit that you wish to submit. The particular version of your code will be used for grading. Firstly, your team will have to identify the commit hash to submit.

1. Add, commit and push all of your changes to your team's Github repository. Make sure the commit that you want to submit is committed to Github *before* the deadline.
1. Select the version of code you wish to submit, using either of the following methods:
    1. Navigate using Github
        1. Go to your Github repository using your browser.
        2. Click on the `commits` on the bottom of the green `Code` button.
        3. Identify the commit with the <commit hash> that you want to use for submission, you can click on the copy icon to copy the <commit hash>
    1. Navigate using command line
        1. Navigate your git history using `git log` and identify the commit with the <commit hash> that you want to use for submission. 
        2. Change to the commit using `git checkout <commit hash>`
1. Verify your source version using the browser using the link: `https://github.com/nus-cs3203/<repository name>/tree/<commit hash>` to view the repository for that particular version. 
1. Tag your commit `iter1` for Iteration 1, `iter2` for Iteration 2 and so on, by using either of the approaches:
    1. Github, Right navigation bar, Create a new release and use the <commit hash> instead of a branch to select the particular commit, and fill in all of the required information. You are not required to include your binary. You may go to `https://github.com/nus-cs3203/<repository name>/releases/new` directly. 
    2. Tag using command line, see [https://git-scm.com/book/en/v2/Git-Basics-Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging).
        1. Make sure you are on the correct version using `git checkout <commit hash>`
        1. Tag the commit `git tag <iter tag>`, e.g. for iteration 2, `git tag iter2`
        1. Push the tag to remote repository `git push origin <iter tag>`, e.g. for iteration 2, `git push origin iter2`

Once the commit is tagged, your submission is complete.
You can verify the files that you have submitted by running the following command, we will be using this command to download your submission, you can test using the following command (assumes you have set up the ssh-key authentication properly, see [Github Docs](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)):

```
git clone --depth 1 --branch <iter tag> git@github.com:nus-cs3203/<repository name>.git
```

## What to submit

You *must* minimally include the following inside your repository: 

1. **README.md**: Please include all of the necessary information: target environment, team members contact details and additional build instructions.

1. **Team\<XX\>**:

    1. **Tests\<XX\>**: Folder containing at least THREE test cases (please put the test cases directly inside this folder, ie. flat folder structure only), written in AutoTester format. Each test case should be a pair of files: SIMPLE program and its corresponding query file, as described below. You should be able to run Autotester using these files as argument, ie: exe Sample\_source.txt Sample\_queries.txt out.xml

        1. **\<TEST-DESCRIPTION\>\_queries.txt**: Queries file that is written in the AutoTester format, each queries.txt includes comprehensive testing for each type of query condition (at least 3 for Follows, at least 3 for Modifies, etc…) and 10 queries for various combinations of query conditions (e.g., two for Follows + pattern, three for Modifies + pattern, etc.).

        2. **\<TEST-DESCRIPTION\>\_source.txt**: Source file for SIMPLE program, corresponding to the queries file.
    
    2. **Code\<XX\>: solution folder** containing (at least):

        1. Source code of SPA.

        2. Required configuration files (and its additional project files and directories). The solution (and all project included) should build without errors in "Release" configuration.

    3. **bonus**: Folder to contain the code and tests for extra features implemented:
        * **source**: Folder to contain the source code for the SPA with bonus features, if it is different from the basic SPA.
        * **txt**: Readme with instructions on how to compile and run your SPA, and any other information we may need in order to test your SPA, with test cases provided by you and our own test cases.
        * **Tests**: Folder to contain test cases in Autotester format (See point B).

## What not to submit

Please exclude any unnecessary files such as temporary files or binaries inside your repository (but not limited to below):

1. **.vs**: Temporary files generated by Visual Studio.
2. **.git**: Git files generated by git, containing your git history.
3. **Debug**: Debug binaries generated by building and linking the project.
4. **Release**: Release binaries generated by building and linking the project.

> **Important notes:**
> 
> * We use **AutoTester** to test your submission. Ensure that your code is integrated and works correctly with AutoTester.
> * We will test your implementation with a set of SIMPLE source codes and PQL queries. Failed test cases will be discussed at your first consultation after the submission.
> * Please use the **sample SIMPLE code** from the [Downloads](Downloads) page to verify that your parser will be able to parse our test cases. Also, note that the source code and queries are **case-sensitive**, so check that your SPA accepts and computes results according to correct casing (see AutoTester examples). In case we cannot compile your code or run SPA at all, we will contact you so that you can fix the problem. For that, please do not forget to include your contact information (see above) and be available after submission.
> * If the SPA does not return an answer for a PQL query after **5,000ms**, we assume an 'infinite loop' situation and the test case is considered failed.

# Appendix B: Running check-submission.py

You may wish (optional, not mandatory) to run a python script to check if your submission adhered to the basic requirements of our guidelines. It will check for existence of certain required items and check of non-existence of certain excluded items according to out guidelines.  This is a tool to help you check your submission and you are still responsible for your submission.  

**Installing and setup:**

* The script `check-submission.py` is included inside your repository.

* Download the latest version of Python from https://www.python.org/downloads/. You may download any version of Python, the script is written to work with both Python 2 and 3.

* Install Python by double clicking on the executable that you have downloaded. You can install with default options, and you would not need to disable path length limits. Once complete you will reach this screen:

![figure-5](images/fig5.png)

* Copy **check-submission.py** to the folder containing **Team\<XX\>**.

![figure-6](images/fig6.png)

**How to use the tool:**
* Right click on **check-submission.py** and select Edit with IDLE 3.7 (32-bit). Your options may defer by the python version.

![figure-7](images/fig7.png)

* In IDLE, select Run > Run Module. You will see a similar output to the screenshot provided below:

![figure-8](images/fig8.png)

* Follow the recommendations to fix your submission, and rerun again (step 2). If successful, the output of the last line will be *Project conforms to basic submission requirements*.

![figure-9](images/fig9.png)
