# TDK

Turbot Development Kit (TDK) provides governance architects and developers automation and configuration-as-code resources for effective management of governance at scale for their organization.

The [TDK repository](https://github.com/turbot/tdk) is a Public Open Source Repository.

A forked repository is required by anyone seeking to submit changes to the TDK.
This document is broken up into three parts:

- [Style guide](#style-guide)
- [Issue management](#issue-management)
- [Creating TDK fork](#creating-tdk-fork)

## Style guide

All code submitted should follow the TDK [style guide](https://github.com/turbot/tdk/wiki/Style-Guide)

## Issue management

This section is broken up into three topics

- [Create the issue](#create-the-issue)
- [Create the PR](#create-the-pr)
- [Submitting changes](#submitting-changes)

### Create the issue

TO DO

### Create the PR

TO DO

### Submitting changes

The following steps detail how you can request for your changes to be merged into the upstream repository

1. On GitHub, navigate to the TDK repository pull request tab

   `https://github.com/YOUR_USERNAME/YOUR_REPOSITORY/pulls`

2. On top-right corner, click **New pull request**
3. When creating the pull, ensure that _compare across forks_ is enabled
4. Click the button **Create pull request**
5. Add details

   **Note:** The settings for **Allow edits from maintainers** is up to you

6. Click the button **Create pull request**

#### Example: Submitting changes

1. On GitHub, navigate to the [TDK example fork repository](https://github.com/omerosaienni/tdk/pulls) pull request tab

2. Click button **New pull request**

   ![New pull request](https://github.com/turbot/tdk/wiki/contributing/new-pull-request.png)

3. On the comparing change view, ensure that you are **compare across forks** is enabled

   ![Compare across forks](https://github.com/turbot/tdk/wiki/contributing/comparing-changes.png)

4. Click the button **Create pull request**
5. Add details
6. Click the button **Create pull request**

You should end up with a pull request which will request to commit into _turbot:master_ from _omerosaienni:master_

![Compare across forks](https://github.com/turbot/tdk/wiki/contributing/example-pull-request.png)

## Creating TDK fork

To submit changes, you will have to fork the repository and apply your changes there. The process of how to get your changes synced back to the upstream repository is detailed in this document.

### Why fork?

- Allows changes to be made without affecting the upstream TDK repository.
- Can fetch updates from the upstream TDK repository.
- Can raise pull requests to submit changes to the upstream TDK repository.

### How to fork TDK repository

1. On GitHub, navigate to the [TDK repository](https://github.com/turbot/tdk)
2. On the top-right corner of the page, click **Fork**

   ![Fork](https://github.com/turbot/tdk/wiki/contributing/fork.png "Fork")

3. Choose the user name for the fork

### How to configure upstream synchronization

1. Clone the new repository

   `git clone git@github.com:YOUR_USERNAME/YOUR_FORK.git`

2. Configuring repository to sync with upstream repository

   ```shell
   cd YOUR_FORK/
   git remote add upstream http://github.com/turbot/tdk.git
   ```

#### Example: How to configure upstream synchronization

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

### How to sync upstream changes into your fork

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
