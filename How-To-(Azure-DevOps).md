# Summary
The scripts in this project are designed to facilitate bulk updates in an Azure DevOps code-based wiki. While these scripts have potential uses beyond this specific focus, the instructions below provide an easy guide on how to utilize them with ADO wikis.

To run the scripts, you need a local copy of the ADO repository. It is recommended to use git for this purpose, as it allows you to easily commit and publish your changes.

<hr>

### Setup
Follow these simplified steps to set up the necessary environment:

1. Install [Visual Studio Code](https://code.visualstudio.com/download) ("VS Code"), a free code editor.
1. Install the [PowerShell Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell) for VS Code.
1. Install [Git for Windows](https://gitforwindows.org/) version 2.21.0 or later.

<hr>

### Clone Azure DevOps Repository
Perform the following steps to clone the Azure DevOps repository:

1. Open your web browser and navigate to your Azure DevOps instance and the project/wiki you want to edit.
1. In the left-hand menu, go to **Repos** -> **Branches**.
1. Click **New branch** in the top-right corner.
1. Provide a name for the new branch, base it on your default branch (usually "main" or "master"), and click create.
1. Select the newly created branch.
1. In the top-right, click **Clone**.
1. Click **Clone in VS Code**.
   - If prompted by your browser, select to open VS Code.
1. Specify a location on your hard drive to clone the repository.
   - Remember this location, as you will need it when running the script(s) and providing a value for the `$gitroot` variable.
1. After the cloning process is complete, click **Open** when prompted.
1. In the bottom left corner of VS Code, ensure that you are using the newly created branch.
   - If not, click the currently selected branch and then select your new branch.

<hr>

### Using Scripts to Make Edits
Follow these steps to use the scripts:

1. In VS Code, go to **File** -> **New Text File**. (Or press **Ctrl** + **N**.)
1. Copy and paste the script you want to use into the new file.
   - VS Code should auto-detect it as a PowerShell script, and you will see **PowerShell **in bottom right corner.
   - If it does not auto-detect and still says **Plain Text**, click on "Plain Text" and then search for "PowerShell" in the popup.
1. Fill in the necessary variables within the script.
1. Run the script by click the Run icon (the triangle pointing to the right) in the top-right corner.
   - A terminal window will automatically open and show you the progress of the script, as well as any errors.
   - If you need to abort a running script, click red square at the top of the screen (only visible after clicking Run). Or click anywhere inside the terminal window and press **Ctrl** + **C**.

<hr>

### Review and Commit Changes
After using the scripts to make edits, review and commit your changes by following these steps:

1. In VS Code, go to **Source Control** in the far-left menu.
   - This will display a list of all the edited pages.
1. Click through the pages to ensure that the desired edits have been made.
   - If you need to discard and start again:
      - Right-click **Changes** at the top of the list and choose **Discard All Changes**.
      - Edit the script and variables as needed, then rerun the script.
1. Once you are ready, click the **Commit** button to commit your changes.
   - Provide a note or message for the commit in the screen that appears, then click the checkmark in the top-right corner.
1. At the bottom left, next to the branch name, you should see a sync icon with a "1" and an up arrow. This indicates that you have a local commit that needs to be synchronized with the origin (DevOps). Click the sync icon.
   - If you see anything greater than 0 next to the down arrow, that means there were changes on the "origin" (i.e., DevOps) that you will also be sync'ed to your local copy.
1. Your changes are now synced to your branch in Azure DevOps. Follow your team's regular process to create a PR (Pull Request) for merging your branch into the default branch.

<br>

**Note:**<br>
If this is your first time committing with git, you may get an error and need to do the following:
1. In the top menu bar, click **Terminal** and then **New terminal**
1. Run the following command, substituting your own name: `git config --global user.name "FirstName LastName"`
1. Run the following command, substituting your own email: `git config --global user.email user@domain.com`