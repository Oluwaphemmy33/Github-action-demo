# Phemmytest: GitHub Actions and Azure deployment practice

This repository is a small learning project. It contains two GitHub Actions workflows that you can run manually, plus an Azure Resource Manager (ARM) template for creating a storage account. The workflows currently demonstrate basic Actions steps; they do **not** deploy the Azure template.

## What is in this folder?

| File | Purpose |
| --- | --- |
| `.github/workflows/hello.yml` | A manually triggered workflow named **My First Workflow**. It runs on an Ubuntu-hosted GitHub runner and prints `Hello GitHub Actions`. |
| `.github/workflows/mutipleSteps.yml` | A manually triggered workflow named **Multiple Steps**. Its steps print a start message, show the runner's current directory and date, list files, and print a completion message. The filename is spelled `mutipleSteps.yml` in the repository. |
| `azuredeploy.json` | An ARM deployment template that defines one `Microsoft.Storage/storageAccounts` resource. It uses the `swedencentral` region, `StorageV2`, `Standard_LRS`, HTTPS-only traffic, disabled public blob access, TLS 1.2 minimum, and `Owner`/`CostCenter` tags. It expects a `storageAccountName` parameter. |
| `azuredeploy.parameters.json` | Supplies the `storageAccountName` parameter as `femilearningst003`. Azure storage account names must be globally unique and follow Azure's naming rules, so replace this value with an available name before deployment. |
| `.vscode/settings.json` | VS Code workspace configuration enabling several agent skill locations. It does not configure or run GitHub Actions. |
| `README.md` | This guide. |

The `.git` folder contains Git's local repository metadata; it is not application code and should not be edited as part of normal project work.

## Before you start

You will need:

- A GitHub account and permission to push changes to the repository.
- Git installed, or VS Code with its built-in Source Control support.
- For the optional Azure deployment: an Azure subscription, Azure CLI installed, and permission to create resource groups and storage accounts.

## Step 1: Open and understand the project

1. Open the `phemmytest` folder in VS Code.
2. In the Explorer, open `.github/workflows/hello.yml` or `.github/workflows/mutipleSteps.yml`.
3. Notice that both files use `workflow_dispatch`. This means a workflow runs when a person starts it from GitHub; pushing a commit alone does not run either workflow.
4. The `runs-on: ubuntu-latest` setting means GitHub provides a temporary Ubuntu machine for each run. Consequently, the second workflow uses Linux commands such as `pwd`, `date`, and `ls -la`.

## Step 2: Put the project on GitHub

If this project is already connected to a GitHub repository, skip to Step 3.

1. Create an empty repository on GitHub, or use the existing repository you were given.
2. Open a terminal in the project folder. If it is not already a Git repository, initialize it:

   ```powershell
   git init
   ```

3. Stage and commit the project files:

   ```powershell
   git add .
   git commit -m "Add GitHub Actions learning examples"
   ```

4. Connect the local folder to the GitHub repository and push the `main` branch. Replace the URL with your repository's URL:

   ```powershell
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   git push -u origin main
   ```

   If `origin` is already configured, do not add it again; check with `git remote -v` and push with `git push -u origin main`.

5. On GitHub, open the repository and confirm that both workflow files appear under `.github/workflows/`. Actions only discovers workflow files that are committed to the repository.

## Step 3: Run a workflow manually

1. Open the repository on GitHub and select **Actions**.
2. Select **My First Workflow** in the workflow list.
3. Select **Run workflow**, choose the branch (normally `main`), and confirm **Run workflow**.
4. Open the new run and select the `hello` job to see its `Hello GitHub Actions` output.
5. Repeat for **Multiple Steps**. Open the `practice` job and expand each step to inspect its output.

If you cannot see a workflow, first check that its YAML file is in `.github/workflows/` and has been pushed to GitHub. If **Run workflow** is unavailable, confirm that you have repository permission to run Actions and that the workflow is present on the selected branch.

## Step 4: Make and test a change

1. Edit a workflow in VS Code. For example, add another step with a unique `name` and a command under `run`.
2. Save the file, then review the change:

   ```powershell
   git status
   git diff
   ```

3. Commit and push the change:

   ```powershell
   git add .github/workflows/hello.yml
   git commit -m "Update hello workflow"
   git push
   ```

4. Since these workflows are manually triggered, go back to **Actions** and run the changed workflow again to verify it.

You can also use a feature branch and a pull request before merging into `main`. Review the workflow file and the Actions run in the pull request before merging.

## Step 5: Deploy the Azure template manually (optional)

The ARM template is separate from the sample workflows. No current GitHub Actions workflow authenticates to Azure or deploys `azuredeploy.json`. This section deploys it from your own PowerShell terminal using Azure CLI; it does not deploy through GitHub Actions.

1. Install Azure CLI if needed, then sign in and select the subscription where you want the resource:

   ```powershell
   az login
   az account set --subscription "<subscription-name-or-id>"
   az account show
   ```

2. Open `azuredeploy.parameters.json` and change `femilearningst003` to a storage account name that is globally unique. A storage account name must be 3–24 characters, use lowercase letters and numbers only, and be available across Azure. Do not put credentials or other secrets in this parameter file.
3. Create a dedicated resource group in the template's region:

   ```powershell
   az group create --name "rg-phemmytest-learning" --location "swedencentral"
   ```

4. From the project root, deploy the template and its parameter file:

   ```powershell
   az deployment group create `
     --resource-group "rg-phemmytest-learning" `
     --template-file ".\azuredeploy.json" `
     --parameters ".\azuredeploy.parameters.json"
   ```

5. Check the command's result and verify the storage account in the Azure portal under the resource group. The template creates a real Azure resource and may incur charges. Review your subscription's pricing and clean up test resources when no longer needed; only remove a resource group if you have confirmed it contains no resources you need.

## Automating the Azure deployment with GitHub Actions

This is **not configured yet**. To add it safely, you would need to choose an Azure authentication approach (preferably GitHub Actions OpenID Connect/workload identity federation), configure the matching Azure identity and GitHub repository environment/secrets or variables, grant the workflow only the permissions it needs, and add an Azure CLI deployment step. Do not put client secrets, passwords, or subscription credentials directly in workflow YAML or commit them to the repository. Test any future deployment workflow against a dedicated non-production resource group first.

## Troubleshooting

- **Workflow not listed:** Check the exact `.github/workflows/` path and push the YAML file to GitHub.
- **Workflow ran but a step failed:** Open the run, expand the failed step, and read its log. Remember that hosted runners execute the workflow commands on Ubuntu, not in your local PowerShell session.
- **Azure reports an invalid or unavailable storage name:** Update `storageAccountName` in `azuredeploy.parameters.json` to a valid, globally unique name and retry.
- **Azure authorization or subscription error:** Confirm the signed-in account, selected subscription, and permissions to create the requested resources.
- **A change does not automatically start a run:** That is expected with `workflow_dispatch`; start the workflow from the repository's **Actions** tab.
