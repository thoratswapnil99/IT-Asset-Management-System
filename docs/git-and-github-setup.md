# Git and GitHub Setup Guide for a C# .NET Project
This guide explains how to create a local C# console project, track it with Git, connect it to a GitHub repository, and upload the project.

The commands use Windows PowerShell. Replace placeholder values such as YourPCUser and YOUR_GITHUB_USERNAME with your own details when following the guide.

## 1. Tools used
- Visual Studio Code – code editor and integrated terminal.
- .NET SDK – creates and runs the C# console application.
- Git – tracks changes to project files.
- GitHub – hosts the remote repository.
- Windows PowerShell – runs the setup commands.

## 2. Create the project folder

Open Visual Studio Code and open its integrated terminal.

Move to the folder where you keep your .NET projects:

```powershell
cd "C:\Users\YourPCUser\Desktop\dotnet projects\CsharpProjects"
```
Create a folder for this project and move into it:

```powershell
mkdir IT-Asset-Management-System
cd IT-Asset-Management-System
```

## 3. Check the .NET SDK
Check whether the .NET SDK is installed:
```powershell
dotnet --version
```
The command should display the installed SDK version. If PowerShell cannot find dotnet, install the .NET SDK before continuing.

## 4. Install Git
Check whether Git is already installed:
```powershell
git --version
```
If Git is not recognized and Windows Package Manager (winget) is available, install Git with:
```powershell
winget install --id Git.Git -e --source winget
```
After installation, completely close and reopen Visual Studio Code so the terminal can refresh its PATH. Then verify the installation:
```powershell
git --version
```

## 5. Configure your Git identity
Set the name and email that Git should associate with your commits. Use your own GitHub username or preferred display name and the email associated with your GitHub account:
```powershell
git config --global user.name "YOUR_GITHUB_USERNAME"
git config --global user.email "YOUR_GITHUB_EMAIL"
```
Verify the configuration:
```powershell
git config --global --list
```
Your name and email are recorded in commit metadata. Avoid publishing a personal email in documentation; use a generic placeholder in public examples.

## 6. Create the C# console application
Make sure the terminal is inside the IT-Asset-Management-System folder. Create a new console application:
```powershell
dotnet new console
```
The command creates the starter project files, including:
- Program.cs – the application's entry point.
- IT-Asset-Management-System.csproj – the C# project configuration file.
- obj/ – generated build and restore files.

Run the starter application:
```powershell
dotnet run
```
Confirm that it runs successfully before continuing.

## 7. Create a .gitignore file
Create a file named .gitignore in the project root. Add the following entries:
```gitignore
bin/
obj/
.vs/
.vscode/
*.user
*.suo
```
This tells Git to ignore common generated build folders and local IDE/user-specific files. These files do not normally need to be committed to the repository.

## 8. Initialize Git
Initialize a Git repository in the project folder:
```powershell
git init
```
Git creates a hidden .git directory to store version-control information.

Check the repository status:
```powershell
git status
```

## 9. Stage and commit the project files
Add the project files to Git's staging area:
```powershell
git add .
```
Create the first commit:
```powershell
git commit -m "Initial commit - IT Asset Management System"
```
A commit is a saved checkpoint of the files tracked by Git. You can create additional commits as the project develops.

## 10. Set the main branch
Rename the current branch to main:
```powershell
git branch -M main
```
The main branch is commonly used as the primary branch of a repository.

## 11. Create the GitHub repository
1. Sign in to GitHub.
2. Select New repository.
3. Enter IT-Asset-Management-System as the repository name.
4. Choose the visibility you want. A public repository can be used as a portfolio project.
5. If you already have local project files, you may create the remote repository with a README if you are comfortable merging the two histories in the next step.
6. Create the repository.
Copy the repository's HTTPS URL. It will look similar to:
[https://github.com/YOUR_GITHUB_USERNAME/IT-Asset-Management-System.git](https://github.com/YOUR_GITHUB_USERNAME/IT-Asset-Management-System.git)

## 12. Connect the local project to GitHub
In the VS Code terminal, confirm that you are still in the local project folder. Add the GitHub repository as the remote named origin:
```powershell
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/IT-Asset-Management-System.git
```
Verify the remote:
```powershell
git remote -v
```
The output should show the GitHub URL for fetch and push.

## 13. Merge an existing GitHub README, if required
If the GitHub repository was created with its own README, while the local project already has a separate initial commit, the local and remote repositories have unrelated histories.

Pull the remote branch and allow Git to merge the histories:
```powershell
git pull origin main --allow-unrelated-histories
```
If Git opens the Vim editor to confirm a merge commit message, press Esc, type :wq, and press Enter to save and close it.

If Git reports merge conflicts, resolve the affected files before proceeding. Do not overwrite files without checking their contents.
If the GitHub repository is completely empty and has no README or other commit, this merge step is not needed.

## 14. Push the project to GitHub
Upload the local main branch and set it to track the remote branch:
```powershell
git push -u origin main
```
The first push may ask you to complete authentication in a browser. Follow GitHub's sign-in/authorization prompt. When authentication is complete, retry the push if necessary.

A successful push displays progress information and confirms that main was uploaded to origin.

## 15. Verify the repository
Refresh the GitHub repository page. Confirm that the expected files are visible, such as:
- `.gitignore`
- `IT-Asset-Management-System.csproj`
- `Program.cs`
- `README.md`
The exact files may differ as the project grows. Confirm that no private credentials, personal files, or unnecessary generated folders have been uploaded.

## 16. Useful Git commands

| Command | Purpose |
|---|---|
| `git status` | Shows changed, staged, and untracked files. |
| `git add .` | Stages changes in the current project folder. |
| `git add filename` | Stages one specific file. |
| `git commit -m "message"` | Saves staged changes as a commit. |
| `git log --oneline` | Shows a compact commit history. |
| `git branch` | Lists local branches. |
| `git remote -v` | Shows configured remote repositories. |
| `git pull` | Downloads and integrates remote changes. |
| `git push` | Uploads local commits to the remote repository. |

## 17. Typical workflow after making changes
After editing your code, use this sequence to save and upload your changes:
```powershell
git status
git add .
git commit -m "Describe the changes"
git push
```
Use a short commit message that explains what changed. For example:
```powershell
git commit -m "Add asset registration model"
```

## 18. Setup completion checklist
- [ ] .NET SDK is installed and available in the terminal.
- [ ] Git is installed and available in the terminal.
- [ ] Git name and email are configured.
- [ ] The project folder and C# console application are created.
- [ ] .gitignore is added.
- [ ] Git is initialized and the first commit is created.
- [ ] The local branch is named main.
- [ ] The GitHub remote is configured.
- [ ] Any existing remote README/history has been merged if needed.
- [ ] The project has been pushed and verified on GitHub.

## 19. Current project scope
This guide covers the initial development-environment setup and publishing the starter project to GitHub. It does not mean that the IT Asset Management application is complete.

Application features such as asset registration, employee assignment, asset allocation and return, status tracking, maintenance history, and reporting still need to be designed and implemented.

## 20. Key learning points
By completing this setup, you practise how to:
- Create and run a C# console project with the .NET CLI.
- Install and configure Git on Windows.
- Track project files using Git commits.
- Use .gitignore to keep generated and local files out of version control.
- Create a GitHub repository and connect it to a local project.
- Resolve the initial-history situation when a remote README already exists.
- Push code to GitHub and verify the uploaded repository.

**Note:** Replace all example placeholders with your own values when executing commands. Never commit passwords, access tokens, private keys, or other secrets to GitHub.
