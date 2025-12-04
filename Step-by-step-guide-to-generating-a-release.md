# Introduction 

This page describes how to do a release of crawler-commons. As we are using pure Maven, it is drop dead easy :0). So hold on to your hats, here we go!

# Details

First, checkout a fresh version of the ENTIRE Crawler-Commons Github repository

It is pretty small (< 1/2 GB) and this saves time later on. The following command can be used:

    git clone https://github.com/crawler-commons/crawler-commons.git

You may also be prompted for your password here.

Make sure you're on the right branch (master)

    git checkout master


# Check/Update CHANGES.txt

Please ensure that the details in CHANGES.txt are accurate.

You can see a list of issues tagged for a given release via this URL (replace `NN` by the version number)

    https://github.com/crawler-commons/crawler-commons/milestone/NN

All milestones are listed on
    https://github.com/crawler-commons/crawler-commons/milestones

You can also list all commits since a given tag using this git command (again, update the version number):

    git rev-list crawler-commons-0.6^..HEAD --pretty

Then edit the header for the top-most list of changes (which will say something like "Current Development 1.5-SNAPSHOT (yyyy-mm-dd)") to have the correct release number and date:

   Release 1.5 (2025-06-27)

then commit that change.


# Check formatting 

    mvn java-formatter:format

then commit if necessary.


# Prepare the Release Artifacts

    rm -rf ~/.m2/repository/com/github/crawler-commons/crawler-commons/

    mvn release:clean release:prepare -DdryRun=true

Executing the above makes life a breeze for us. It does the following:

* cleans out all previous release-related module directories
* prepares us for a release, stating that this is a dryRun of the actual release. This gives us the opportunity to review the artifacts. 

At this stage it is imperative to check the resulting artifacts as we wish to iron out any discrepancies.

We now do the release proper.

    mvn release:clean release:prepare

This will create and commit the release tag and bump the development version in the pom.xml file.

N.B. If the final command fails this may be due to non-interactive mode being activated in your local Git client or Github authentication errors.


# Build and Deploy to Sonatype

This will build the pom, jar, javadoc, signatures and sources, and push them to the Sonatype staging repository

    mvn release:perform

If this command fails, ensure that you have the sonatype server configuration within your ~/.m2/settings.xml as follows

```xml
    <settings>
      <servers>
      ...
        <server>
          <id>central</id>
          <!-- tokens (username and password) can be generated at
               https://central.sonatype.com/usertoken -->
          <username>${central_username}</username>
          <password>${central_password}</password>
        </server>
      ...
```

In order to upload the release artifacts you need a sonatype account which is linked to the crawler-commons project:
1. create a sonatype user account at https://central.sonatype.org/register/central-portal/
2. ask to be added as a user to the namespace `com.github.crawler-commons` by ...?
   Note: the old method - commenting on https://issues.sonatype.org/browse/OSSRH-15721 followed by confirmaton by an existing crawler-commons project member - is not possible anymore after the migration from OSSRH to Central, cf. [#510](https://github.com/crawler-commons/crawler-commons/issues/510).


# Review the Deployment

> Note: with the move to Central Sonatype ([#510](https://github.com/crawler-commons/crawler-commons/issues/510)), this and the following sections have changed.

Go to <https://central.sonatype.com/publishing/deployments> and verify whether the deployment has succeeded.

You might also download the artifacts and inspect them, verify the checksums, etc.

Note that the unpublished deployment is private and cannot be viewed by other committers.

# Hold a Community VOTE

> tbd. - how to do a community vote on a deployment which is not publicly visible?

* Head over to the Crawer-Commons mailing list and create a thread which details the tag and staging release.
* Collect votes, give it time to bake.
* If all is good head back to the staging deployment

# Update the Javadoc

Go back to the yet unpublished [deployment](https://central.sonatype.com/publishing/deployments) and download the jar containing the javadoc.

# Publish the Deployment

Click the _Publish_ button when the previous steps are done. This will publish the artifacts to Maven central.

Then back to the console:

```
git checkout gh-pages
git pull
mkdir 1.5
```

Extract the content of the jar in the newly created directory, add the files and commit:
```
unzip -d 1.5 .../path-to-crawler-commons-1.5-artifacts/crawler-commons-1.5-javadoc.jar

git add 1.5/
git commit -m "Javadoc 1.5"
git push
```

You can then go back to the master branch and update the README:
- Add a link to the location of the new Javadoc.
- Update the version number in the code snippets for using crawler-commons as a Maven and Gradle dependency.
- Update the [News section](https://github.com/crawler-commons/crawler-commons#news) to include the latest release.


# Update CHANGES.txt

Create a new "current release" block at the top of the file, which will say something like:

    Current Development x.x-SNAPSHOT (yyyy-mm-dd)

And then commit this to the master branch. Make sure that this commit is on top of the commits created by `mvn:release` in the steps above. Push the commits on the master branch upstream, so that the development there can continue.

# GitHub

Close the previous milestone and open a new one in <https://github.com/crawler-commons/crawler-commons/milestones>.

Draft a new release on <https://github.com/crawler-commons/crawler-commons/releases>, pointing at the tag created earlier in the process.

# Publicize

Post to the [Crawler-Commons mailing list](https://groups.google.com/u/1/g/crawler-commons), as well as Nutch, StormCrawler, LinkedIn?, BlueSky, etc.

# Additional Information

It is common for developers unfamiliar with staging, snapshot and release repositories to encounter difficulties when attempting to release artifacts. Much more information on the Sonatype Central Portal can be found [here](https://central.sonatype.org/publish/publish-portal-maven/).