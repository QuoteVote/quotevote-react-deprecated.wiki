When submitting a pull request, we ask that you squash any commits you may have into just one.
Here are the instructions:

1. Navigate to your repository from terminal and go into the branch with the commits you want to squash.
2. Start the squashing with  `git rebase -i HEAD~#` where # is the number of commits on your pull request.
3. Leave the top commit untouched and for the rest change from `pick` to `squash`.
4. Save and exit. Next is time to push with `git push` if you haven't push before or `git push -f` otherwise.