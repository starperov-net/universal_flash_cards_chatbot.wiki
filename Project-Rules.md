***
### Common commit format: 

1. run `git commit -s`
2. {#number_branch} **Initial commit**.         (on the first commit in the current branch) 

   _or_

   {#number_branch} **Short description**.      (otherwise)
3. Full description.


***
### Preparation for PR:

Before creating a PR you need to run (in the order given):
1. `mypy` 
2. `black`
3. `flake8`


***
### PR without changing the code:
1. Create a branch.
2. Add a new comment to the task with the result as a link and/or description.
3. Add an entry to the notes.md file at the root of the project: 
- task number with links to the task, 
- task description, 
- links to a result.
4. Commit
5. PR. Add a link to the result in a comment in the PR.