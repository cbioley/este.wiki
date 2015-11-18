There are two options, each has different pros and cons:
* [Download a copy of the repository, and initialize a new Git repository](#copying-and-discarding-history)
* [Clone it, keep Este master as a remote and frequently merge upstream changes](#clone-the-este-repository-and-keep-it-as-remote)

# Copying and discarding history
Just download the repository as a ZIP archive, run `git init` and commit all the files in initial commit. Or clone it and delete the `.git` folder.

## Pros
- The history of your repository will not be cluttered with commits of people outside of your team.
- Total control over the implementation.

## Cons
- You are on your own with updates.
- You need to watch changes in Este and manually apply patches.
- It is harder to submit your work as patches to Este.

# Clone the Este repository and keep it as a *remote*
How to start a new project:
```bash
git clone https://github.com/este/este.git -o upstream YOUR_PROJECT
cd YOUR_PROJECT
git remote add origin git@github.com:USER_NAME/YOUR_PROJECT.git
git push -u origin master
```

How to merge upstream changes to the current branch:
```bash
git fetch upstream
git merge upstream/master
```

Another possibility is to use `git rebase`. This has the advantage of keeping the Este code-base clean, by separating the framework commits from your own. Your own commits will always be on top, no mix ups with framework-related noise. Also, it'll avoid having 2 merge commits (upstream/master -> branch -> master).

## Pros
- Easy to keep up to date with Este master, especially when performed in weekly intervals.
- No need to refer to original repository when using `git blame` and similar.
- Very easy to create PRs to Este from your commits and sharing your work with the community.

## Cons
- You will see commits of people outside of your team in the Repository history.
- Slightly bigger size of the repository (but who cares?).

**Tip:** [Fix conflicts only once with git rerere](https://medium.com/@porteneuve/fix-conflicts-only-once-with-git-rerere-7d116b2cec67).
