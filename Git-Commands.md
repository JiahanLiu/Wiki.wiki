Vaguely ordered by when each command is used in development cycle. 

## Branches
Create new branch on local machine and switch to it:
<pre> git checkout -b [name_of_your_new_branch] </pre>

## Creating a Commit
Displays information on how the index will be modified:
<pre> git status </pre>

Adding all updated tracked files:
<pre> git add -u </pre>

Remove a deleted file form the index:
<pre> git rm --cached [relative_path_to_file] </pre>

## Modify/Squash Commits
Squash commits by rebasing through the last X commits:
<pre> git rebase -i HEAD~X </pre>

## Rebasing
Rebase current branch to parent branch and manually resolve conflict:
<pre> git rebase [name_of_parent_branch] </pre>

Remove a deleted during a conflict:
<pre> git rm [relative_path_to_file] </pre>

Rebase our current branch to parent branch (our branch getting rebased and manual merge conflicts favor parent branch:
<pre> git rebase -Xours [name_of_parent_branch] </pre>

Resolve merge conflicts by accepting ours (or theirs) for an whole file:
Find all conflicted files: ```grep -lr '<<<<<<<' .```
<pre> git rebase --ours [relative_path_to_file] </pre>

## Resetting
Reset local to be exactly like origin:
<pre> git reset --hard origin/[branch_to_reset] </pre>

Interactively clean untracked files under current directory:
<pre> git clean -di </pre>