# Goofys Release Plan v0.25.0

Proposed release date: October 2022

This document aims to prepare for a v0.25 release of Goofys, so that users can
get the latest updates to Goofys via the binary releases.

It considers which changes are already in and any changes we should try to
merge into the code base before release.

## Current change log

Prepared using:

```sh
git log --format=oneline v0.24.0..HEAD
```

| commit | PR | description |
| --- | --- | --- |
| 829d8e5 | [PR-689](https://github.com/kahing/goofys/pull/689) | switching fuse lib to upstream |
| 08534b2 | [PR-614](https://github.com/kahing/goofys/pull/614) | Fix TestReadMyOwnWriteFuse for gcs |
| e56d250 | [PR-614](https://github.com/kahing/goofys/pull/614) | Minimize go mod changes |
| 12ba1df | [PR-614](https://github.com/kahing/goofys/pull/614) | Change GCS Init to use List (#81) |
| db33ac2 | [PR-614](https://github.com/kahing/goofys/pull/614) | Skip TearDownSuite in GCS test if GCS credentials are not set (#83) |
| c6e678c | [PR-614](https://github.com/kahing/goofys/pull/614) | Add GCS Backend to Goofys |
| 697672b | [PR-562](https://github.com/kahing/goofys/pull/562) | use SetLevel() instead of Level = ? to prevent data race |
| 0c99327 | | output done message for each file |
| 0b22270 | | avoid double closing timeout channel |
| a3542b1 | | update aws-sdk-go |
| ac8dd4b | | upgrade s3proxy |
| 17fb3d4 | | ETag could be nil, regression from previous commit |
| 8af9f7e | [PR-504](https://github.com/kahing/goofys/pull/504) | Update README.md |
| e420181 | [PR-504](https://github.com/kahing/goofys/pull/504) | Add Scaleway to list of compatible non-AWS S3 providers |
| b12cef3 | [PR-549](https://github.com/kahing/goofys/pull/549) | The changes here make it so that there are no longer references being held to the s3 objects allocated during XMLToStruct in the s3 libraries. |
| e3748e3 | | migrate to go module |


## Changes to go in

This is the list of PRs we should try to merge into master and suggestions 
for the next step. The purpose of this list is purely a suggestion, not required work,
and we can update it accordingly.

| issue | PR | next step | actor |
| --- | --- | --- | --- |
| AWS SDK upgrade | [PR-706](https://github.com/kahing/goofys/pull/706) | Review and merge | Maintainer |
| Azure SDK upgrade | [PR-680](https://github.com/kahing/goofys/pull/680) | Rebase and test | Community |
| GCS upgrade | [PR-709](https://github.com/kahing/goofys/pull/709) | Review | Community |
| Update to installation instructions | [PR-700](https://github.com/kahing/goofys/pull/700) | Review and merge | Maintainer |
| Add user agent  | [PR-698](https://github.com/kahing/goofys/pull/698) | Review and merge | Maintainer |
| Set FUSE FS subtype | [PR-675](https://github.com/kahing/goofys/pull/675) | Review and merge | Maintainer |
| IO error with root INode | [PR-672](https://github.com/kahing/goofys/pull/672) | Review and merge | Maintainer |
| Escape the special char in name correctly | [PR-579](https://github.com/kahing/goofys/pull/579) | Rebase and test | Community |
| Fixing the creation of multiple inode creation for the same name | [PR-572](https://github.com/kahing/goofys/pull/572) | Rebase and test | Community |