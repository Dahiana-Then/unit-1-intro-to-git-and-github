<h1>
  <span class="prefix"></span>
  <span class="subhead">Lab Activity</span>
</h1>


## Instructions
Please pair up with someone and follow the instructions below.
We should have 5 groups of 2 people.

### Setup (Both Teammates)
1. Create a new repository on GitHub:
   - Go to github.com
   - Click "New repository"
   - Name it `unit-1-git-lab`
   - Make it public
   - Don't initialize with any files

2. Clone your repository:
```bash
git clone https://github.com/YOUR-USERNAME/unit-1-git-lab.git
cd unit-1-git-lab
```

3. Create and switch to a development branch:
```bash
git checkout -b development
```

### Adding Content
1. Create a README.md file. 

```bash
touch README.md
```

2. Open VSCode:
```bash
code .
```

3. In the README.md file, add what you've learned about CLI and Git/GitHub yesterday and today. For example:
   - CLI commands you learned
   - Git commands you learned
   - The difference between Git and GitHub etc.

### Commit and Push Changes
1. Stage your changes:
```bash
git add .
```

2. Commit your changes:
```bash
git commit -m "Add learnings from Git/GitHub lessons"
```

3. Push your branch to GitHub:
```bash
git push --set-upstream origin development
```

### Create and Review Pull Requests
1. Go to your GitHub repository
2. Click "Compare & pull request" for your development branch
3. Create the pull request with a description of your changes
4. Share your repository URL with your teammate
5. Review each other's pull requests:
   - Read through their learnings
   - Leave a comment
   - Approve the PR
6. After approval, merge the PR into the main branch

Remember to communicate with your teammate throughout the process!


