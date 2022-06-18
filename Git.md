# Git strategy :chart_with_upwards_trend:
On this page you can find what standards we use for git
## Git commit :speech_balloon:
When commiting changes we always use 4 different types of keywords before the actual message.
The keywords we use are:
* [Added:] [message], this keyword is used when I solely added new code/files to the repo.
* [removed:] [message] this keyword is used when I solely removed code and/or files from the repo.
* [updated:] [message] this keyword is used when I either updated existing file names or code.
* [fixed:] [message] this keyword is used when I solely fixed existing code, this message can only occur when fixing 1 file.

If the event occurs where you added code/files and simultaneously removed and/or changed code/files, then chain the keywords and messages like so:
* [Added:] [message], [removed:] [message]

## Git branching :palm_tree:
During setup of the project we will use a development branch where we can safely push code to from feature branches.
Therefore it is mandatory that when working on the project you always checkout to a feature branch.

To create a new branch in Git use the following line of code:
~~~
git checkout -b "feature-[branchName]"
~~~

After testing feature branch please merge the feature branch with the development branch.
First.
~~~
git checkout development
~~~

Last
~~~
git merge "feature-[branchName]"
~~~

Because this is a convention Michel learned in the past during an internship, there are no sources. 
