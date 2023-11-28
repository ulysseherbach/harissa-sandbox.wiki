Typical process for updating Harissa:

### Development

* For each new feature, create a branch from `main`

### Merging

* Once a feature is ready, merge the branch back into `main` (pull request needed)

> This will launch deployment to TestPyPI with version pattern `{latest_tag + 0.0.1}.dev{distance}`  
> This will also deploy the documentation for the corresponding version

_NB: It is possible to associate a tag with the commit (CLI or GUI but not web)_

### Releasing

For a new release, it is required to use a tag:
* Option 1: use an existing tag (e.g., from the latest commit)
* Option 2: create a new tag using the standard pattern `{major}.{minor}.{patch}`

> This will launch deployment to PyPI using the tag as version name  
> This will also deploy the documentation for the corresponding version