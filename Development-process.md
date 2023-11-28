Typical process for updating Harissa:
* For each new feature, create a branch from `main`
* Once the feature is ready, merge the branch into `main` (pull request needed)  
_This will launch deployment to TestPyPI with version pattern `{latest_tag+1}.dev{distance}`_  
_This will also deploy the documentation for the corresponding version_  
Note: it is possible to choose the tag (CLI or GUI but not web)
* For a new release, it is required to use a tag:  
Option 1: use an existing tag (e.g., from the latest push)  
Option 2: create a new tag using pattern `{major}.{minor}.{patch}`  
_This will launch deployment to PyPI using the tag as version name_  
_This will also deploy the documentation for the version_