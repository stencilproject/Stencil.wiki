# Releasing a new version of Stencil

## Prerequisites

To be able to make a release, you need to:
 * Have GitHub push access to `master` (be a maintainer)
 * Have your GitHub credentials/token [stored into your `~/.netrc` file](https://github.com/octokit/octokit.rb#using-a-netrc-file)
 * Be an owner of the pod on CocoaPods' trunk (see `pod trunk info Stencil`)

## Creating the release PR

To prepare a new release, simply run `bundle exec rake release:new`.

_This will prompt you for the version number to make the release for, then run the `release:start[version]` task which will make all the necessary changes and create the PR._

<details>
<summary>Details of the actions automated by <tt>release:start[version]</tt></summary>
 
* Create a new `release/{version}` branch
* Update the version in the [`Stencil.podspec.json`](https://github.com/stencilproject/Stencil/blob/master/Stencil.podspec.json), especially both the `version` AND `source.tag` keys
* Update the header in the [CHANGELOG.md](https://github.com/stencilproject/Stencil/blob/master/CHANGELOG.md) to replace "Master" with the version to release
* Update the versions in the docs, especially:
  * [update this line in `conf.py`](https://github.com/stencilproject/Stencil/blob/master/docs/conf.py#L60-L63)
  * [Update the version about CocoaPods and Carthage instructions in `installation.rst`](https://github.com/stencilproject/Stencil/blob/master/docs/installation.rst)
* Lint the podspec (`pod lib lint Stencil.podspec.json`)
* Push the changes, and create a PR

</details>

## Finishing the release

Once the PR has been merged into `master`, run `bundle exec rake release:finish`.

_This will push the release to trunk, create a GitHub release, then reset the CHANGELOG._

<details>
<summary>Details of the actions automated by <tt>release:finish</tt></summary>

* Create a tag on the merge commit in `master`
* Push the pod to trunk (`pod trunk push Stencil.podspec.json`)
* Create a GitHub release, with the first section of the CHANGELOG (= changes for this version) as its body
* Reset the CHANGELOG by adding a new, empty "## Master" section, and push it to `master`

</details>