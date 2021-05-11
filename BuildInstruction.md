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

- mavenLocal : deploys to ```~/.m2/repository/jp/takke/twitter4j-v2/```.
```bash
$ ./gradlew publishToMavenLocal
```


Release
-------

- Modify version name
  - update ```versionName```  in [build.gradle](https://github.com/takke/twitter4j-v2/blob/master/build.gradle)

- Add entry to [CHANGELOG.md](https://github.com/takke/twitter4j-v2/blob/master/CHANGELOG.md)

- Commit it
```bash
$ git add build.gradle CHANGELOG.md
$ git commit "bump to vX.Y.Z"
```

- Test
```bash
$ ./gradlew clean test
```

- git tag
```bash
$ git tag vX.Y.Z
$ git push --tags
```

- Release to bintray
```bash
$ ./gradlew clean :twitter4j-v2-support:bintrayUpload
```

- Publish [package](https://bintray.com/takke/maven/twitter4j-v2) on bintray
