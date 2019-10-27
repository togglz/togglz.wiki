# Togglz Release

Prepare environment (fixed various issues with old `maven-release-plugin` version):

    $ export LANG=C

Verify the OSGi version is correct:

    $ grep osgi.bundles.version pom.xml 

Create local release branch 

    $ git checkout master
    $ git pull
    $ git checkout -b release

First a dry run (the `maven-gpg-plugin` defaults to `gpg`, which didn't work on my box back then)

    $ mvn clean release:clean
    $ mvn release:prepare -Dgpg.executable=gpg2 -DdryRun=true

Now the real release:

    $ mvn clean release:clean
    $ mvn release:prepare -Dgpg.executable=gpg2
    $ mvn release:perform -Dgpg.executable=gpg2

Log into Sonatype OSS. Then "close" and "release" the staging repository.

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
