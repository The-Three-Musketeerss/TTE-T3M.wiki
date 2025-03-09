# Repository Settings  

The repository is configured to enforce a structured and secure development workflow with the following settings:  

1. **Protected `main` Branch** – Direct pushes to `main` are **not allowed**. All changes must go through a **Pull Request (PR)**.  
2. **Mandatory Code Review** – A PR must receive **at least two approvals** from other team members before merging.  
3. **CI/CD Pipeline Enforcement** – PRs must pass all automated tests and checks before they can be merged.  
4. **Automatic Branch Deletion** – After merging a PR into `main`, the feature branch is **automatically deleted** to keep the repository clean.  
