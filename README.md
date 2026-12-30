# Create Your First Git Repository, Staging Area and First Commit
Our folder structure will look like this:
git-practice/
│
├── README.md
├── index.html
└── app.txt
Git will track changes inside this folder.
mkdir git-practice
cd git-practice
/c/Users/YourUsername/git-practice
git init (Initialized empty Git repository- Git created a hidden directory .git (The .git directory stores Git's internal repository data, including its history and configuration.
Important: git init converts your normal project folder into a Git repository.
ls -la
touch README.md
echo "# My First Git Project" > README.md
touch index.html
echo "<h1>Hello Git</h1>" > index.html
touch app.txt
echo "Learning Git step by step" > app.txt
ls
git status (Git knows these files exist, but they haven't been added to Git's tracking/staging process yet)

Add one file to the staging area
git add README.md (Git selects only README.md for the next commit.)
•	README.md → Staged.
•	app.txt → Untracked.
•	index.html → Untracked.
Add all files to staging
git add . (. means the current directory and its contents, Git stages all eligible changes under the current directory.)
  new file: README.md
  new file: app.txt
  new file: index.html
All three files are now staged.
Difference between git add commands
Command	Meaning
git add README.md	Stage one file
git add app.txt	Stage one file
git add .	Stage changes in current directory
git add -A	Stage all changes in the working tree

What is a Git commit?
A commit is a snapshot of your staged changes.
Think about a project:
First version → Commit 1
Second version → Commit 2
Third version → Commit 3
Git maintains this history so you can inspect how your project evolved.
Create your first commit
git commit -m "Initial commit"
Explanation:
•	git commit → Create a commit.
•	-m → Provide a commit message.
•	"Initial commit" → Description of the changes.
Expected output:
[main (root-commit) abc1234] Initial commit
 3 files changed

Important interview questions
Q1. What is the staging area in Git?
The staging area is an intermediate area where changes are selected before committing them.
Q2. What is the difference between git add and git commit?
git add stages changes. git commit records staged changes in the local repository.
Q3. Can we commit without git add?
Normally, you stage changes first. There are special options such as git commit -a for tracking modified and deleted files, but it doesn't include new untracked files.
Q4. What is a commit message?
A short description explaining the changes included in a commit.
Q5. What does working tree clean mean?
There are no outstanding tracked changes or untracked files reported by Git.
