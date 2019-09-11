Original version of gitbucket-ci-plugin is not able to run a build on merge of pull requests.
This version of gitbucket-ci-plugin is able to run a build when we merge a pull requests.
In the time of merge, base fork branch will be used as a environmental variable like CI_COMMIT_ID.

* CI (true)
* HOME (root of the build directory)
* CI_BUILD_DIR (same as HOME)
* CI_BUILD_NUMBER
* CI_BUILD_BRANCH (name of base fork branch)
* CI_COMMIT_ID (latest commitId of base fork branch)
* CI_COMMIT_MESSAGE
* CI_REPO_SLUG ("owner/repo")
* CI_PULL_REQUEST (pull request id or "false")
* CI_PULL_REQUEST_SLUG ("owner/repo" or "")