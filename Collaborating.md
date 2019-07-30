# Instructions

These are the instructions to be able to collaborate as a team using GitHub.

1. Fork this repository (button on the upper right side of the repository page)
2. This gives you a copy of the repository on your own profile. Head down there, or just edit <username> in this link and paste it on your address bar: `https://github.com/username/bioinformatics-uni`. Once there, you can find the link to clone this repository on your own computer by clicking on the green link that says _"Clone or download"_. Copy that link and clone using this command:

    `git clone https://github.com/username/patternlab.git`

3. After you have made changes to the code (which is still in your local computer), you should now push it to your GitHub profile page. To do that, you need to __add__ the modified file to git, __commit__ the file with a meaningful message that describes the changes made, and then __push__ the changes to your online GitHub repo. Commands that can be used are:

    `git add -A`

    `git commit -m "A message that describes the new changes. For ex: now implements/corrects this/that"`

    `git push`

4. And then finally, ask the main author of the repo to merge your changes with code in his own repo. This is called, _"Sending a Pull Request"_ since you are asking the main author to _pull_ your changes to his codebase. Go back to your own repo on GitHub and click on the green button that says, _"Pull Request."_

## Git commands quick and dirty

Whenever you are ready to submit your changes, just do the following

```
git add -A
git commit -m "Now implements/corrects this/that"
git push
```

And then send a Pull Request to the main repo.