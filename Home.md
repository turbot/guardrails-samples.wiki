# TDK

Turbot Development Kit (TDK) provides governance architects and developers automation and configuration-as-code resources for effective management of governance at scale for their organization.

The [TDK repository](https://github.com/turbot/tdk) is a Public Open Source Repository.

A forked repository is required by anyone seeking to submit changes to the TDK.
This document is broken up into three parts:

- [Contribution guide](#contribution_guide)
- [Issue management](#issue_management)
- [Fork management](#fork_management)

## Contribution guide

In order to contribute to the TDK, all contributors are expected to fork the repository.
More details on [fork management](#fork_management) can be found later in this document.

TDK contributions should have an accompaning [issue](#issue_management).

TDK requires that each feature or bug submission be on its own branch.
Branch naming convention is `tdk-#<issue-number>`. For example the branch name for issue #123 should be `tdk-#123`.

Once complete, the process to submit a PR is found [below](#submitting_changes)

### Style guide

All code submitted should follow the TDK [style guide](https://github.com/turbot/tdk/wiki/Style-Guide).

## Issue management

This section is broken up into three topics

- [Create the issue](#create_the_issue)
- [Submitting changes](#submitting_changes)

### Create the issue

The following steps detail how you can create a new issue for the TDK.

1. On GitHub, navigate to the TDK repository issue tab
   `https://github.com/turbot/tdk/issues`
2. On top-right corner, click **New issue**
3. Choose the issue type from the list
4. Fill details in the issue
5. If possible, attach the issue to the `Issue Management` project board `https://github.com/turbot/tdk/projects/1`

### Working the issue

The following steps detail how to take ownership of the issue.

1. Open issue in GitHub
2. On top right hand corner, select yourself as the assignee
3. Ensure that issue is on the `Issue Management` project board

**NOTE:** All issues should be on their own branch and not off the fork's master branch

### Branch management

Branch naming convention is `tdk-#<issue-number>`.

Example: the branch name for issue #123 should be `tdk-#123`

### Submitting changes

The following steps detail how you can request for your changes to be merged into the upstream repository.

1. On GitHub, navigate to the TDK repository pull request tab

   `https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/pulls`

2. On top-right corner, click **New pull request**
3. When creating the pull request, ensure that _compare across forks_ is enabled
4. Click the button **Create pull request**
5. The title for the PR should be the same as the title of the issue with the issue number added to the end of the title.
6. Add to the opening discription the phrase `closes #<issue-number>`
7. Click the button **Create pull request**

#### Example: Submitting changes

1. On GitHub, navigate to the [TDK example fork repository](https://github.com/omerosaienni/tdk/pulls) pull request tab

2. Click button **New pull request**

   ![New pull request](https://github.com/turbot/tdk/wiki/contributing/new-pull-request.png)

3. On the comparing change view, ensure that you are **compare across forks** is enabled

   ![Compare across forks](https://github.com/turbot/tdk/wiki/contributing/comparing-changes.png)

4. Click the button **Create pull request**
5. The title for the PR should be the same as the title of the issue with the issue number added to the end of the title.
   Example: `Baseline - Create baseline GCP policies #123`
6. Add to the opening discription the phrase `closes #<issue-number>`
   Example: `closes #123`
7. Click the button **Create pull request**

You should end up with a pull request which will request to commit into _turbot:master_ from _omerosaienni:master_

![Compare across forks](https://github.com/turbot/tdk/wiki/contributing/example-pull-request.png)

### Final commit message

The PR's final comment message will be in the format: `<section> - <short description> #<issue number> (#<PR number>)`.
Example: `Baseline - Create baseline GCP policies #123 (#124)`

## Fork management

To submit changes, you will have to [fork](#creation_of_initial_fork) the repository and apply your changes there.

The process to sync upstream changes are detailed in [synchronising upstream changes](#synchronising_upstream_changes) section.

### Why fork?

- Allows changes to be made without affecting the upstream TDK repository.
- Can fetch updates from the upstream TDK repository.
- Can raise pull requests to submit changes to the upstream TDK repository.

### Creation of initial fork

1. On GitHub, navigate to the [TDK repository](https://github.com/turbot/tdk)
2. On the top-right corner of the page, click **Fork**

   ![Fork](https://github.com/turbot/tdk/wiki/contributing/fork.png "Fork")

3. Choose the user name for the fork

#### Configure upstream synchronization

1. Clone the new repository

   `git clone git@github.com:YOUR_USERNAME/YOUR_FORK.git`

2. Configuring repository to sync with upstream repository

   ```shell
   cd YOUR_FORK/
   git remote add upstream http://github.com/turbot/tdk.git
   ```

##### Example: How to configure upstream synchronization

For this example, I forked the [upstream TDK repository](https://github.com/turbot/tdk) to create the [remote TDK repository](https://github.com/omerosaienni/tdk) under the user name `omerosaienni`.

To configure the synchronization with the upstream repository

1. Open a terminal
2. Clone the repository on your local machine

   `git clone git@github.com:omerosaienni/tdk.git`

3. Navigate to the repository home folder

   `cd tdk`

4. Add a new remote upstream repository

   `git remote add upstream http://github.com/turbot/tdk.git`

5. Check if configured correctly

   `git remote -v`

   Which should output

   ```shell
   > origin    https://github.com/omerosaienni/tdk.git (fetch)
   > origin    https://github.com/omerosaienni/tdk.git (push)
   > upstream  https://github.com/turbot/tdk.git (fetch)
   > upstream  https://github.com/turbot/tdk.git (push)

   ```

This completes the configuration to set up your new fork to track the upstream repository on your local machine.

### Synchronising upstream changes

The following steps detail how you can synchronize your repository with the upstream repository.

1. Open a terminal
2. Navigate to the home folder of the local repository
3. Fetch the latest changes from the upstream repository

   `git fetch upstream`

   You should see a similar message

   ```shell
   remote: Enumerating objects: 4, done.
   remote: Counting objects: 100% (4/4), done.
   remote: Compressing objects: 100% (2/2), done.
   remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
   Unpacking objects: 100% (3/3), done.
   From https://github.com/turbot/tdk
   * [new branch]      master     -> upstream/master
   ```

4. Checkout out master branch

   `git checkout master`

5. Merge the upstream changes to you local branch

   `git merge upstream/master`

6. Push your changes

   `git push origin master`
