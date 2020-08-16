To release a new version of Stencil:

* update the versions in the docs, especially:
  * [update this line in `conf.py`](https://github.com/stencilproject/Stencil/blob/master/docs/conf.py#L60-L63)
  * [Update the version about CocoaPods and Carthage instructions in `installation.rst`](https://github.com/stencilproject/Stencil/blob/master/docs/installation.rst)
* Update the header in the [CHANGELOG.md](https://github.com/stencilproject/Stencil/blob/master/CHANGELOG.md) to replace "Master" with the version to release
* Update the version in the [`Stencil.podspec.json`](https://github.com/stencilproject/Stencil/blob/master/Stencil.podspec.json)
  * On line 3 (`"version"`) AND on line 16 (`"tag"`)
* Push the pod to trunk (`pod trunk push Stencil.podspec.json`)
* Reset the CHANGELOG with a new, empty "Master" section for the new sprint