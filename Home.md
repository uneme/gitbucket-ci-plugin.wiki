## What's the difference compared to an original version of gitbucket-ci-plugin

Original version of gitbucket-ci-plugin is not able to run a build on merge of pull reequests.

This version of gitbucket-ci-plugin is able to run a build when we merge a pull requests.

In the case of merge, base fork branch will be used as a environmental variable like CI_COMMIT_ID.