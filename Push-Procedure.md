## How to push new changes without breaking anything
1. Pick an issue to work on.
2. `git pull` to make sure all code is up to date
3. Make a small change to the code, on the way to closing the issue.
4. Click `Ctrl+Shift+F` to format the code (line breaks, indentations, etc.)
5. Make sure there are zero errors, zero warnings and zero tips shown in the Problems tab.
6. Make sure the test run in your eclipse - `Run As -> JUnit test`
7. `git pull` again to bring all the changes of other team members
8. `git add .` to add all your changed files to the staging area
9. `git commit -m "{message}"` commit your changes, with a well documenting message. Make sure the message references the issue your are working on (this is done by writing `#{issue-number}` in the message). If the commit closes the issue add `close #{issue-number}` to the message.
10. `git push` to add your commit to the remote branch
11. Make sure Travis CI build is successful - link in the read-me.
12. If the work on the issue is complete - good. If not, go back to stage 3 above.