This page illustrates how to contribute to the <NAME_REPOSITORY> repository.

Please follow the steps listed below.

# 1. Create Issue & Branch
* From the GitHub repository page, go to the `Projects` tab
* Select the GitHub Project `<PROJECT_NAME>` (or go directly to [<PROJECT_NAME>](https://))
* Under the `In Progress` column, select `Add Item`
* Give the issue a proper name following the convention `<Jira Ticket> <Name>` (e.g., VPADSS-168 Implement New Feature)
* Click on the new created issue
* Click on `Convert to an issue` and select the `vg-ds-utils` GitHub repository
* Fill the following fields:
  * Description
    * Feature Description (As a ..., I want do ..., In order to ...)
    * Changelog (list of changes)
  * Assignees
  * Labels
  * Milestones (Choose the topic more related to your feature. If not present, contact the repository admin to create a new milestone. Otherwise select `General Utils`)
  * Priority
  * Size
* Click on `Open in a new tab`
* Select `Create a new branch` with the following convention `<Jira Ticket>_name-of-the-branch` (e.g., VPADSS-168_implement-new-feature) and ensure to use the `dev` branch as the source
* Change the status of the Issue to _In Progress_ (If not already done)

# 2. Implement Feature
* Ensure to select the correct path/file to implement the new feature
* If you are creating a new module, ensure to include a **Docstring** module description before the imports as in the below example:
```python
"""
This test module includes all the tests for the
module src.general.general_utils
"""
# Import Standard Modules
import pytest
```
* Ensure to include **Docstrings** and **Typing** as in the following sample code:
```python
def test_general_utils(name: str) -> str:
    """
    Test the import of general_utils function

    Args:
        name: String name to return

    Returns:
        message: String sentence to display
    """
``` 
* Include all the necessary **PyTest tests** under the appropriate file in `src.test.<file_name>.py`. If the appropriate `<file_name>.py` does not exist, create a new one following the convention `test_<module_name>.py`. If in doubt, consult the repository admin. Implement the tests as in the following sample code:
```python
@pytest.mark.parametrize('input_status, expected_output', [
    ('OK', 'Generaul utils dummy function  execution result: OK'),
    ('KO', 'Generaul utils dummy function  execution result: KO')
])
def test_general_utils_dummy_function(input_status: str, 
                                      expected_output: str) -> bool:
    """
    Test the function src.general.general_utils.general_utils_dummy_function

    Args:
        input_status: String status value
        expected_output: String expected output sentence

    Returns:
    """

    assert expected_output == general_utils_dummy_function(input_status)
```
* After any push, the GitHub Workflow `Pre-commit Workflow` is triggered. Check its execution in order to ensure everything is okay
* Where necessary, include any special installation requirement for your function in the `README.md` file (e.g., install a library in the OS, etc.)
* Document the new function in the `Wiki` section of the GitHub Repository. Use the example below:
```md
# src
## general
### general_utils
* **general_utils_dummy_function** - It is used to test the import of the whole package and to construct the first issue of the repository.
```

# 3. Create the Pull Request
* Go under the `Pull Requests` tab in the GitHub Repository page
* Click `New Pull Request`
* Ensure to select the `base` branch as `dev` and the `compare` branch as the your feature branch (**NOTE:** No PR from a feature branch to the `main` branch is allowed and it would be automatically rejected)
* Click on `Create Pull Request`
* Ensure to fill the name of the PR with the name of the Issue WITHOUT the Jira Toclet (e.g., Implement New Feature)
* Ensure to fill the comment below as in the example below:
```md
# Description
The PR resolves https://github.com/deliveryhero/vg-ds-utils/issues/1 issue, which is related to implement contributing guidelines for this repository.

# Changelog
- Poetry init
- Refactor test_genera_utils name
- Define the pytest for the above function
- Remove unnecessary folders (model and notebooks and, maybe, configuration also)
- Add function specs in the wiki
- Add GitHub Workflow for pre-commit (PyLint)
- Add GitHub Workflow for PR (PyTest)
- Test Workflow for PR
```
* Fill the following fields:
  * Reviewers (Damir Valput should always be a reviewer)
  * Assignees (at least yourself)
  * Labels
  * Projects
  * Milestone
* Create the PR

# 4. Push Package to the Artifact Repository
**NOTE:** This operation can potentially interrupt several operations. Do not perform this actions from any other branch than `main`. When in doubt, consult with the admin of the repository.
* Ensure to have `gcloud` installed
* Ensure to have the following Python Libraries (They are already in the `poetry.lock`
```bash
poetry add twine keyring keyrings.google-artifactregistry-auth
```
* Follow [this guide](https://cloud.google.com/artifact-registry/docs/python/authentication?_ga=2.246859213.-858896186.1676536949#keyring) to setup the Authentication to the Artifact Repository
  * Run the command
  ```bash
  gcloud artifacts print-settings python --project=PROJECT \
    --repository=REPOSITORY \
    --location=LOCATION
  ```
  * Copy the output to the respective files (`$HOME/.pypirc` and `./venv/pip.conf`
    * The `./venv/pip.conf` might be in the repository folder or in the `$HOME/Library/Caches/pypoetry/virtualenvs/<name_of_the_venv`)
* Ensure to have set the correct account and project id
```bash
# Login
gcloud auth login

# Set the default project
gcloud config set project <project_id>
```
* Set the Artifact Repository
```bash
gcloud config set artifacts/repository <artifact_repository_name>
```
* Set the artifacts location
```bash
gcloud config set artifacts/location <location_name>
```
* Build the project to generate the `dist/<file_name>.whl` from inside the root dir
```bash
# Update the Python Package version
poetry version <version_number>

# Build the Python Package
poetry build
```
* Update the GitHub Release accordingly with the Package version
  * Release name: `Release <version>`
  * Description
  ```markdown
  # Changelog
  - Added module `logging_module`
  ```
* Upload the `.whl` Python Package to the Artifact Registry
```bash
twine upload --verbose --repository-url https://<LOCATION>-python.pkg.dev/<PROJECT_ID>/<ARTIFACT_REPOSITORY_NAME>/ dist/<WHL_FILE.whl>
```
**NOTE:** Sometimes you need to add a `/simple/` at the end of the URL. Try first without it
* Ensure that the Python Package has been uploaded with the correct version 