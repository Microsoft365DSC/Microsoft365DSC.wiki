If you want to add or update some content to the [microsoft365dsc.com website](https://microsoft365dsc.com/), you can update the content in the repository and submit a Pull Request. Follow the below steps to implement and test your changes.

## Implement changes to the website

First make sure your fork has all the latest changes of the main Microsoft365DSC repository:

1. Make sure you have a local clone of your fork
2. Opening an elevated Command Prompt and browse to the local clone
3. Run the following commands:
    ```
    git checkout Dev
    git fetch upstream Dev
    git rebase upstream/Dev
    git push
    ```

All website pages are located in the /docs folder of the repository. The docs folder contains a file and a folder:
- mkdocs.yml: File that specifies the website structure
- docs: Folder that contains all the markdown and images files

Add or update the content to the docs structure and add your changes to the [Changelog](../blob/Dev/CHANGELOG.md)

## Test your changes

You can test your changes locally by running a temporary web server that serves the content. Do this by:

1. Download and install the [most recent version of Python](https://www.python.org/downloads/)
2. Install the required components by opening an elevated Command Prompt and running the following commands:
    ```
    pip install mkdocs
    pip install mkdocs-material
    pip install mkdocs-include-dir-to-nav
    ```
3. Browse to the /docs folder in the cloned repository, e.g. 'C:\src\Microsoft365DSC\docs'
4. Start the web server by running `mkdocs serve`
5. Open a browser and browse to the url `http://127.0.0.1:8000/Microsoft365DSC/`
6. Test if the implemented changes are correct

## Create and submit your changes as a Pull Request

When you are done with implementing and testing your changes, create a new commit and push this to your fork. Then create a new Pull Request (PR) to the main Microsoft365DSC repository.

Once submitted, the PR is then reviewed by the Microsoft365DSC team. When changes are required, they will let you know. You can simply implement these changes and push the new commit to your fork, after which this is automatically added to the PR.

When your PR is accepted, it will be merged after which the changes are automatically pushed to the website.