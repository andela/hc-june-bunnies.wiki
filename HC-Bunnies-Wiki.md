The purpose of this wiki is to highlight the team's workflow guidelines.

## Git Workflow
- Create a branch off develop, always making sure that you have the latest code(_do this by doing `git pull` in develop_).
- Add changes and push to the feature branch.
- Once done, raise a PR to merge your changes to develop.
- For the PR to be merged, it needs a peer review and all tests on the CI are passing.
- The develop branch will be used as our staging environment.

[How to deal with merge conflicts](https://www.git-tower.com/learn/git/ebook/en/command-line/advanced-topics/merge-conflicts)

#### Branch naming conventions
- The branch name will be prefixed with your initials followed by a short description of the task. eg, if adding a logout feature, the branch name could look like `ek/add-user-logout`
[Some nice read](https://learngitbranching.js.org/)

#### Commit messages
- A commit message heading should be brief and to the point, and in present participle. eg. `Change page title`. If there's need for more information, it can be added to the commit message body.
[Commit messages guideline](https://chris.beams.io/posts/git-commit/)
[Vim 101](https://www.linux.com/learn/vim-101-beginners-guide-vim).

#### Pull requests
- The title should be prefixed with the type of task eg. `CH:` for chore, `FT:` for feature or `BUG:` if it's a bug fix, and followed by a description of the task. 
- The commit message should follow this template..
```markdown
#### Problem
- description of the problem you're trying to solve.

#### Solution
- How you solved the problem and your thought process

#### Screenshots
- This is if the task affects a visible part of the UI. It'll be nice to have a before and after screenshot here.

[Link to Pivital card]
```

### Useful reads
- [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
- [Git Stuff](https://www.atlassian.com/git/tutorials)
- [Vim Stuff](http://www.openvim.com/)
- [Some Unix stuff](http://www.ee.surrey.ac.uk/Teaching/Unix/)