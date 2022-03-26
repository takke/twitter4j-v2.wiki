Build Instruction
=================

Guide for Twitter4J-v2 Developers / Contributors

Use `IntelliJ IDEA Community Edition`.

Build
-----

- makes ```jar```, ```javadoc.jar``` and ```sources.jar```

```bash
$ ./gradlew clean build -x test
```

- mavenLocal : deploys to `deploy to ~/.m2/repository/io/github/takke/jp.takke.twitter4j-v2/`.
```bash
$ ./gradlew :twitter4j-v2-support:publishToMavenLocal
```


Release
-------

- Modify version name
  - update ```VERSION_NAME```  in [gradle.properties](https://github.com/takke/twitter4j-v2/blob/master/gradle.properties)

- Add entry to [CHANGELOG.md](https://github.com/takke/twitter4j-v2/blob/master/CHANGELOG.md)

- Commit it
```bash
$ git add gradle.properties CHANGELOG.md
$ git commit -m "bump to vX.Y.Z"
```

- Test
```bash
$ ./gradlew clean test
```

- git tag
```bash
$ git tag vX.Y.Z
$ git push --tags
$ git push
```

- Publish to staging
```bash
$ ./gradlew :twitter4j-v2-support:publish
```

- Release
  - Visit https://s01.oss.sonatype.org/ and login
  - See `Build Promotion` -> `Staging Repositories`
  - Check it and click `Close` button, then click `Refresh` button, finally click `Release` button

- Check released files: 
  - https://repo1.maven.org/maven2/io/github/takke/jp.takke.twitter4j-v2/

- Add to `Releases`
  - https://github.com/takke/twitter4j-v2/releases