Welcome to the ccs wiki!

## Release process

Cutting a release and pushing artifacts to Maven is driven by the Github release tagging process and Travis CI build, based on a process described [here][1].

Release tags should be formatted `v1.2.3`, when a release is tagged, the Travis build will be kicked off and will push artifacts through Sonatype to Maven Central. It takes a few minutes after the build completes for artifacts to appear in Maven, the whole thing should be finished in about ten minutes.

Following a release, the only manual step to prepare for the next development cycle is:

    $ mvn -q versions:set -DnewVersion=1.2.4-SNAPSHOT
    $ git commit -am "Update to version 1.2.4-SNAPSHOT"
    $ git push origin master

Alternatively, you can just change the version in `pom.xml` by hand. `SNAPSHOT` builds in Maven need have no relationship with release build numbers, so it really doesn't matter too much what the new version number is: it can always be reconsidered when cutting the next release.

[1]: https://bpodgursky.com/2019/07/31/using-travisci-to-deploy-to-maven-central-via-git-tagging-aka-death-to-commit-clutter/