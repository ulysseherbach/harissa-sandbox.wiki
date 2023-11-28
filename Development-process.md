Typical process for updating Harissa:
* For each new feature, create a branch from `main`
* Once the feature is ready, merge the branch into `main` (pull request needed)  
_This will launch deployment to TestPyPI using the following pattern:_  
`{latest tag}.dev{distance}`
* For a new release, create a corresponding tag using the usual pattern:  
`{major}.{minor}.{patch}`  
_This will launch deployment to PyPI using the tag as version name_