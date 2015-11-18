There are two options, each has different pros and cons:
* [Download a copy of the repository, and initialize a new Git repository](#copying-and-discarding-history)
* [Clone it, keep Este master as a remote and frequently merge upstream changes](#clone-the-este-repository-and-keep-it-as-remote)

# Copying and discarding history
Just download the repository as a ZIP archive, run `git init` and commit all the files in initial commit. Or clone it and delete `/.git`.

## Pros
- The history of your repository will not be cluttered with commits of people outside of your team.
- Total control over the implementation.

## Cons
- You are on your own with updates.
- You need to watch changes in Este and manually apply patches.
- It is harder to submit your work as patches to Este.

# Clone the Este repository and keep it as *remote*
How to start a new project:
```bash
git clone git@github.com:este/este.git YOUR_PROJECT
cd YOUR_PROJECT
git remote remove origin
git remote add origin YOUR_GIT_REPO_ADDRESS # git@github.com:me/MY_PROJECT.git
git remote add upstream git@github.com:este/este.git # add Este as remote named upstream
git push -u origin master # push copy of Este into your repository
```

How to merge upstream changes:
```bash
git fetch upstream # upstream is by convention the original remote from where you cloned the repo
git checkout -b update-este-upstream master # create a new branch from your master
git merge upstream/master # merge the upstream changes into it
git push -u origin 
```

Another possibility is to use `git rebase`. This has the advantage of keeping the Este code-base clean, by separating the framework commits from your own. Your own commits will always be on top, no mix ups with framework-related noise. Also, it'll avoid having 2 merge commits (upstream/master -> branch -> master).

## Pros
- Easy to keep up to date with Este master, especially when performed in weekly intervals.
- No need to refer to original repository when using `git blame` and similar.
- Very easy to create PRs to Este from your commits and sharing your work with the community.

## Cons
- You will see commits of people outside of your team in the Repository history.
- Slightly bigger size of the repository (but who cares?).

## Pro-Tip: Fix conflicts only once using Git rerere
When keeping up with the Este code-base, sometimes you may find yourself resolving the same merge/rebase conflicts over and over again, which can be tiresome. In that case [Git rerere may help you](https://medium.com/@porteneuve/fix-conflicts-only-once-with-git-rerere-7d116b2cec67); enable it like so:
`git config --global rerere.enabled 1`

Just be aware, that when *rerere* is enabled, Git will learn and write those returning code-lines for you. If you always want total control over your merges, don't use it.
