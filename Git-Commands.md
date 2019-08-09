Vaguely ordered by when each command is used in development cycle. 

## Branches
Create new branch on local machine and switch to it:
<pre> git checkout -b [name_of_your_new_branch] </pre>

## Rebasing
Rebase current branch to parent branch and manually resolve conflict:
<pre> git rebase [name_of_parent_branch] </pre>

Rebase our current branch to parent branch (our branch getting rebased and manual merge conflicts favor parent branch:
<pre> git rebase -Xours [name_of_parent_branch] </pre>