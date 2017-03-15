Welcome to the sw_asgmt_2 wiki!

## Members of the project
Pavel Anistratov `oneyoke`  
Erik Jakobsson `mrejster`  
Victor Fors `victor-fors`  

## Brief discussion from Iteration 1, task 9:
What  was  your background  expertise  on  version  control  systems?   
- Not so high. Some minor usage of Git during the autonomous systems course.

What  tasks  were  easy?   
- Finding substitution tools for python (instead of Java).

Were  there  problems that were difficult to sort out?  
- Some issue with access rights due to poor virtual environment configurations.

What surprised you?  
- How well Travis work out of the box

## Brief discussion from Iteration 2, task 8:
What went well?  
- Writing tests and then solve them.

What would you like to improve or do differently?  
- Merging "the correct way" when there is conflict seems very complicated! The best way should be the easiset (default) way.

What surprised you?
- Git's crappy merge.

The way we've tried:
http://tech.novapost.fr/merging-the-right-way-en.html
> Here is a recipe to replace some git checkout master && git pull origin master with merges in the right direction:
```
# We are working on master branch...
git checkout master
# Fetch changes from the remote.
git fetch origin master
# Place yourself on top of the fetched commits (special "FETCH_HEAD"
# reference), in a new branch ("origin-head").
git checkout --track -b origin-head FETCH_HEAD
# Apply your changes on top of remote's... and resolve conflicts if any.
git merge master
# Now, let's come back to master. The merge should be fast-forward now.
git checkout master
git merge origin-head
# And cleanup temporary merge branch.
git branch -d origin-head
```
## Discussion from Iteration 3, task 1:
### Is the code clean?
Basically.  
### Is there a need for larger refactorings?
Not really, some minor cleanup maybe.  
### Do you need to agree on some design issues or coding conventions?
Spaces or tabs?
Naming of variables, underscores or CamelCase?

## Discussion from Iteration 3, task 4:
### What went well?
Branching and fixing bugs.

### What would you like to improve or do differently?
Understand squashing better. What's the difference between rebase-ing, squashing etc.? When are they to be used?
  
### What surprised you?
How hard it is to keep a clean Network tree.

## Discussion from Iteration 4, task 6:
### What  is  your  general  opinion  on  the  assignment:   
We thought it was a good way to learn Github and Travis functionality. The possibility to choose language also made it more useful in future research project. It was worthwhile, and a good level of difficulty.  

### Extra tasks
We did some investigation on merge and rebase.
We also did start on iteration 2...

### Suggestions for improving the task:
Not really, we thought it was pretty good.

We now consider the task done!