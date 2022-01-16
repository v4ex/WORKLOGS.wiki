- https://developer.apple.com/library/archive/technotes/tn2420/_index.html
- https://stackoverflow.com/questions/21125159/which-ios-app-version-build-numbers-must-be-incremented-upon-app-store-release

* `Version` `CFBundleShortVersionString`
  - 1
  - 1.0
  - 1.0.0
* `Build number` `CFBundleVersion` length less or equal to 18
  - 1
  - 1.0
  - 1.0.0
* **Release train** `(Version, Build Number)` must be unique


# Suggestions
- https://blog.twitch.tv/en/2016/09/20/ios-versioning-89e02f0a5146/
- https://semver.org

## V4EX Approach
1. `Version` follows Semantic Versioning 2.0.0
2. `Build number` utilize `x.y`
  - x represents incremental reserved serial number, e.g. 1 -> 2 -> 3 -> 4
  - y represents the time difference away from last App Store release in milliseconds
