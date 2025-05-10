# Guideline: Avoid Direct Merges to main Branch
## 🎯 Goal:
Prevent accidental merges or commits to main. All changes must go through code reviews and proper processes to maintain code quality and stability.
 
## ✅ General Rules
Never commit or push directly to main.
All code must go through a Pull Request (PR).
PRs must be reviewed and approved before merging.
Only authorized team members should merge to main.
 
## 🔁 Workflow to Follow
1. Create a Branch
Always create a new branch from main for each feature, bug fix, or task.
git checkout main


`git pull`


* git checkout -b feature/your-task-name
* 2. Work Locally & Commit Often
* Make atomic commits with clear messages.
* git commit -m "Add login button validation"
* 3. Push to Remote
git push origin feature/your-task-name
4. Open a Pull Request
Go to GitHub → Create a PR from your feature branch → into main.
5. Review & Approval
At least 1–2 team members must review and approve before merging.
Use inline comments for suggestions or changes.
6. Merge the PR
Only merge via UI.
Use “Squash and Merge” or “Merge Commit” strategy (as per team standard).
Delete the feature branch after merge.



<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-9bc3c800-7fff-bf8f-c47b-b513088d571a"><div dir="ltr" style="margin-left:0pt;" align="left">
a | b | c
-- | -- | --
d | e | f

</div></b>