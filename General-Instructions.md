For the first six weeks of class, you'll be working on your assignments locally, and copy and paste your assignment into a file in your GitHub repository.  Once we cover git version control and how that works with a cloud-based git repository (GitHub in this case) you'll connect your repository to a folder on your local computer so you can send changes you make on your local computer to the cloud-based git repository in GitHub.  From that point on you'll want to be sure you're following the below instructions for every coding assignment each week of class. 

## Before each Lesson

1. On GitHub, merge your pull request on from the previous lesson into `main`.

**[View tutorial on how to merge](https://github.com/Code-the-Dream-School/common-instructions/blob/main/common/how-to-merge.md)**

2. In your local development environment, checkout your main branch and pull changes:

```bash
git checkout main
git pull
```

3. Create a new branch for the lesson:

```bash
git checkout -b <branch>
```

*Note: Replace `<branch>` with your new branch name (ex. `lesson-2-1`)*

4. Open the project directory in your code editor and begin the lesson.

## After each Lesson

1. Make sure your code works in your browser before submission.
2. Perform code cleanup:

- [ ] remove any private comments, commented-out code, leave in/rephrase comments that are helpful or outline the instructions of the assignment
- [ ] ensure formatting (indentation, spaces around brackets, etc.) is consistent

3. Check the status of your local repository to double-check the changes you made:

```bash
git status
```

4. Stage the file(s) that you edited:

```bash
git add .
```

5. Check the status again and notice that the changes from before are now staged:

```bash
git status
```

6. Create a commit for the changes you made and add a message describing the changes you made:

*Note: Replace `<message>` with your message*

```bash
git commit -m "<message>"
```

7. Push your commit to the remote repository (visible in GitHub):

```bash
git push
```

8. Check the log to make sure your commit has been published:

```
git log --oneline
```

9. Go to the repo in GitHub and create a pull request.

10. Copy the link of the pull request in the browser's URL bar for assignment submission. The structure of the link should resemble:

```text
                  |username      |repo name          |contains "pull" in URL
https://github.com/yourGitHubUsername/intro-portfolio/pull/#
```

*Note: PRs increment so the number does not represent the lesson number. The example above uses `#` in place of the PR increment number.*

[Visual instructions to create PR](https://github.com/Code-the-Dream-School/common-instructions/blob/main/common/how-to-pull-request-sq2-link.md)

## Common Mistakes

A common mistake is submitting links that are not to a PR:

```text
INCORRECT: wrong types of links; not PRs

https://github.com/yourGitHubUsername/intro-portfolio  <-- this just links to your repository page 
https://github.com/yourGitHubUsername/intro-portfolio/tree/main  <-- this links to the main branch of your repository
https://github.com/yourGitHubUsername/intro-portfolio/blob/main/index.js  <-- this links to the index.js file of your repository

```
