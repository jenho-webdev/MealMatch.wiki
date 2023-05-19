### All the Git stuff~
Welcome to our Issue Resolution Knowledge Base! This comprehensive resource serves as a centralized repository to document the issues we encounter and the corresponding solutions for various scenarios. With this knowledge base, we aim to streamline issue resolution, promote knowledge sharing, and empower our team to overcome challenges effectively. Explore the wealth of information contained within this knowledge base to find step-by-step guides, troubleshooting techniques, and best practices for resolving common issues. Together, we can build a stronger and more efficient problem-solving culture within our team. Let's dive in and leverage our collective expertise to conquer any obstacles we encounter!

## Table of contents
- [Git Pull vs Git Pull Origin Main under a sub-branch](#git-pull-vs-git-pull-origin-main-under-a-sub-branch)
- [How to Link Multiple Scripts Files](#How-to-"link"-multiple-script-files-to-a-page)
-
-
-
-





## Git pull vs Git pull origin main under a sub-branch

When working with Git, the commands git pull and git pull origin main have slightly different behaviors, especially when you're on a sub-branch. Let's examine their differences:

### git pull:

When you're on a sub-branch (i.e., not on the main branch), git pull integrates changes from the remote branch associated with your current branch.
It combines two operations: git fetch, which retrieves the latest changes from the remote repository, and git merge, which merges those changes into your current branch.
If you're on a sub-branch, git pull will fetch changes from the remote branch associated with your current branch and automatically attempt to merge them into your sub-branch.

### git pull origin main:

This command explicitly specifies the branch from which to pull changes, in this case, the main branch.
Irrespective of the branch you're currently on, it fetches the latest changes from the main branch of the remote repository and attempts to merge them into your current branch.
If you're on a sub-branch, using git pull origin main will bring the changes from the main branch into your sub-branch. It essentially performs a merge operation.
In summary, git pull fetches and merges changes from the remote branch associated with your current branch, while git pull origin main fetches and merges changes from the main branch into your current branch, regardless of whether it's a sub-branch or the main branch itself.

!source: Chat.GPT 

## How to "link" multiple script files to a HTMl page

In JavaScript, you can link script files to each other using the following steps:

1. **Ensure both scripts are in the same directory:** Make sure that both script files are located in the same directory within your repository.

2. **Add a script tag to the HTML file:** If you're working with JavaScript in a browser environment, open the HTML file where you want to use the functions from another script. Add a `<script>` tag to the HTML file's `<head>` or `<body>` section. Specify the `src` attribute of the `<script>` tag with the relative path to the script file you want to import. For example:

   ```html
   <script src="path/to/other_script.js"></script>
   ```

   Replace `"path/to/other_script.js"` with the relative path to the script file you want to import.

3. **Access the functions from the imported script:** Once the script is linked, you can access the functions defined in the imported script. You can call the functions directly in the JavaScript code of the current script file. For example:

   ```javascript
   const result = functionFromOtherScript();
   ```

   Replace `functionFromOtherScript` with the actual name of the function you want to use from the imported script.

Ensure that the file paths specified in the `<script>` tag are accurate, considering the directory structure of your repository. This method works for linking JavaScript files within the same repository in a web browser environment.


