# Releasing a new version of Stencil

## Preparing the release PR

Simply run `rake release:new`

> This script automates the following actions:
> 
> * Create a new `release/x.y.z` branch
> * Update the version in the [`Stencil.podspec.json`](https://github.com/stencilproject/Stencil/blob/master/Stencil.podspec.json), especially both the `version` AND `source.tag` keys
> * Update the header in the [CHANGELOG.md](https://github.com/stencilproject/Stencil/blob/master/CHANGELOG.md) to replace "Master" with the version to release
> * Update the versions in the docs, especially:
>   * [update this line in `conf.py`](https://github.com/stencilproject/Stencil/blob/master/docs/conf.py#L60-L63)
>   * [Update the version about CocoaPods and Carthage instructions in `installation.rst`](https://github.com/stencilproject/Stencil/blob/master/docs/installation.rst)
> * Lint the podspec (`pod lib lint Stencil.podspec.json`)
> * Push the changes, and create a PR

## Finishing the release

Once the PR has been merged into `master`, you need to:

* Create a tag on the merge commit in `master`
* Push the pod to trunk (`pod trunk push Stencil.podspec.json`)
* Reset the CHANGELOG by adding a new, empty "## Master" section like below, and push it to `master`

```markdown
## Master

 ### Breaking

 _None_

 ### Enhancements

 _None_

 ### Deprecations

 _None_

 ### Bug Fixes

 _None_

 ### Internal Changes

 _None_
```