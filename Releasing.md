# Togglz Release

## Prepare environment

Make sure your `~/.m2/settings.xml` contains your Sonatype OSS credentials:

    ...
    <servers>
      <server>
        <id>sonatype-nexus-staging</id>
        <username>...</username>
        <password>...</password>
      </server>
      <server>
        <id>sonatype-nexus-snapshots</id>
        <username>...</username>
        <password>...</password>
      </server>
    </servers>
    ...

Prepare your shell environment (this fixes various issues with older `maven-release-plugin` version):

    $ export LANG=C

Verify the OSGi version is correct:

    $ grep osgi.bundles.version pom.xml 

Now you are ready to proceed.

## Push the release to Sonatype OSSRH

Create local release branch 

    $ git checkout master
    $ git pull
    $ git checkout -b release

First a dry run (the `maven-gpg-plugin` defaults to invoke `gpg`, which didn't work on my box back then. But `gpg2` worked fine.)

    $ mvn clean release:clean
    $ mvn release:prepare -Dgpg.executable=gpg2 -DdryRun=true

If everying worked fine, perform the full release to the staging repo:

    $ mvn clean release:clean
    $ mvn release:prepare -Dgpg.executable=gpg2
    $ mvn release:perform -Dgpg.executable=gpg2

## Release artifacts to staging repository

Log into Sonatype OSS. Then "close" and "release" the staging repository.

## Final steps

Now create javadocs and distribution ZIPs

    $ git checkout 1.0.0.Final
    $ mvn -DskipTests clean install javadoc:aggregate

Copy resulting files to the `togglz-site` repo: [here](https://github.com/togglz/togglz-site/tree/master/apidocs) and [here](https://github.com/togglz/togglz-site/tree/master/downloads). Then update versions [here](https://github.com/togglz/togglz-site/blob/master/_config/site.yml).

Merge everything to master:

    $ git checkout master
    $ git merge release
    $ git branch -d release
    $ git push
    $ git push --tags
