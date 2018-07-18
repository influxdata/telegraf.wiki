## Release Branch

On master, update `etc/telegraf.conf` and commit:
```sh
telegraf config > etc/telegraf.conf
```

Create the new release branch:
```sh
git checkout -b release-1.8
```

Update next version strings on master:
```diff
--- a/cmd/telegraf/telegraf.go
+++ b/cmd/telegraf/telegraf.go
@@ -61 +61 @@ var (
-       nextVersion = "1.8.0"
+       nextVersion = "1.9.0"
--- a/scripts/build.py
+++ b/scripts/build.py
@@ -98 +98 @@ supported_packages = {
-next_version = '1.8.0'
+next_version = '1.9.0'
```

Also update the master changelog:
```diff
--- a/CHANGELOG.md
+++ b/CHANGELOG.md
@@ -1,3 +1,5 @@
+## v1.9 [unreleased]
+
+## v1.8 [2018-07-03]
-## v1.8 [unreleased]
```

## Release Candidate

Release candidates are created only for new minor releases (ex: 1.8.0).   Tags
are created but some of the other tasks, such as adding a changelog entry are
skipped.  Packages are added to the github release page and and posted to
community but are not linked on the webpage, repos, or docker hub.
```sh
git checkout release-1.8
git commit --allow-empty -m "Telegraf 1.8.0-rc1"
git tag -s 1.8.0-rc1 -m "Telegraf 1.8.0-rc1"
```

## Release

On master, set the release date in the changelog and cherry-pick the change
back:
```sh
git checkout master
vi CHANGELOG.md
git commit -m "Set 1.8.0 release date"
git checkout release-1.8
git cherry-pick -x <rev>
```

Double check that the changelog was applied as desired, or fix it up and
amend the change before pushing.

Tag the release:
```sh
git checkout release-1.8
# This just improves the `git show 1.8.0` output
git commit --allow-empty -m "Telegraf 1.8.0"
git tag -s 1.8.0 -m "Telegraf 1.8.0"
```

Check that the version was set correctly, the tag can always be altered if a
mistake is made but only before you push it to Github:
```sh
make
./telegraf --version
Telegraf v1.8.0 (git: release-1.8 aaaaaaaa)
```

When you push a branch with a tag to Github, CircleCI will be triggered to
build the packages.
```sh
git push origin master release-1.8 1.8.0
```

Set the release notes on Github.

Update webpage download links.

Update apt and yum repositories hosted at repos.influxdata.com.

Update the package signatures on S3, these are used primarily by the docker images.

Update docker image [influxdata/influxdata-docker](https://github.com/influxdata/influxdata-docker):
```sh
cd influxdata-docker
git co master
git pull
git co -b telegraf-1.8.0
telegraf/1.8/Dockerfile
telegraf/1.8/alpine/Dockerfile
git commit -am "telegraf 1.8.0"
```

Official company post to RSS/community.

Update documentation on docs.influxdata.com
