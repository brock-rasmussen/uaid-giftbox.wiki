#Getting Started with GitHub

To get started working with GitHub you will need:

1. A GitHub Account
2. One of the following:
  * The [GitHub Desktop App](https://desktop.github.com/)
  * [Git](https://git-scm.com/downloads) for the command line

The GitHub Desktop App installs Git as well, so there is no need to install both.

## Forking
>A fork is a personal copy of another user's repository that lives on your account. Forks allow you to freely make changes to a project without affecting the original. Forks remain attached to the original, allowing you to submit a pull request to the original's author to update with your changes. You can also keep your fork up to date by pulling in updates from the original.

Source: [GitHub Glossary][glossary]

>Most commonly, forks are used to either propose changes to someone else's project or to use someone else's project as a starting point for your own idea.

Source: [Fork a Repo](https://help.github.com/articles/fork-a-repo/)

Forking can only be done in the browser.

1. Navigate to the repository you want to fork.
2. In the top-right corner of the page, click `Fork`

## Cloning
>A clone is a copy of a repository that lives on your computer instead of on a website's server somewhere. With your clone you can edit the files in your preferred editor and use Git to keep track of your changes without having to be online. It is, however, connected to the remote version so that changes can be synced between the two. You can push your local changes to the remote to keep them synced when you're online.

Source: [GitHub Glossary][glossary]

### Cloning with the Desktop App

### Cloning in the Command Line
1. On GitHub, navigate to your repository (or your fork of a repository).
2. Copy the clone URL.
3. Open the command line.
4. Type `git clone` and paste in the copied URL.
5. Press `Enter`.

## Branch
>A branch is a parallel version of a repository. It is contained within the repository, but does not affect the primary or `master` branch allowing you to work freely without disrupting the "live" version. When you've made the changes you want to make, you can merge your branch back into the `master` branch to publish your changes.

Source: [GitHub Glossary][glossary]

### Branching with the Desktop App

### Branching in the Command Line

[glossary]: https://help.github.com/articles/github-glossary/