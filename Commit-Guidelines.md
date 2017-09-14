Whenever you add a new feature that's worth committing, commit. You added a working method? Commit. You fixed a typo? Commit. You fixed a file wrong indentation? Commit. There's nothing wrong committing small changes, as soon as the commit is relevant.

What is wrong is committing a huge number of changes, with no relations between each other’s. It makes it very hard to detect the commit source of a given regression.

Sometimes, that means 20 commits a day, other times only  once a day, depending of the amount of code that was modified.

Making small commits allows you to use very powerful tools like git-bisect.

Always push your commits to remote. 3 reasons for this

1. **Your not going to break anything because you can't commit to the master or stable branches**. 
1. **If your away, someone can pick up where you left off**
1. **If you have a catastrophic hardware failure, you won't lose any code**

## Writing Good Committ Messages

The seven rules of a great git commit message
Keep in mind: This has all been said [[before | https://github.com/erlang/otp/wiki/writing-good-commit-messages]]
1.	Separate subject from body with a blank line
2.	Limit the subject line to 50 characters
3.	Capitalize the subject line
4.	Do not end the subject line with a period
5.	Use the imperative mood in the subject line (Fix, Add, Change) instead of (Fixed, Added, Changed)
6.	Wrap the body at 72 characters 
7.	Use the body to explain what and why vs. [[how | https://github.com/erlang/otp/wiki/writing-good-commit-messages]]


## Closing Task/Issues with your commits.

When a pull request or commit references a keyword and issue number, it creates an association between the pull request and the issue. When the pull request is **merged into your repository's default branch**, the corresponding issue is automatically closed.

To close an issue in the same repository, use one of the keywords in the list below followed by a reference to the issue number in the commit message. 
For example, a commit message with Fixes #45 will close issue 45 in that repository once the commit is merged into the default branch.

* close
* closes
* closed
* fix
* fixes
* fixed
* resolve
* resolves
* resolved

### Closing Multiple Issues
To close multiple issues, preface each issue reference with one of the above keywords. You must use the keyword before each issue you reference for the keyword to work.

For example, This closes #34, closes #23, and closes example_user/example_repo#42 would close issues #34 and #23 in the same repository, and issue #42 in the "example_user/example_repo" repository.


For more details, checkout [[GitHub's documentation|https://help.github.com/articles/closing-issues-using-keywords/]]

