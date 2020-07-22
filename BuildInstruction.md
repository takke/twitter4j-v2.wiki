Build Instruction
=================

Guide for Twitter4J-v2 Developers / Contributors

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

- Commit it
```bash
$ git add build.gradle
$ git commit "bump to vX.Y.Z"
```

- git tag
```bash
$ git tag vX.Y.Z
$ git push --tags
```

- Test
```bash
$ ./gradlew clean test
```

- Release to bintray
```bash
$ git ./gradlew clean bintrayUpload
```

- Release [package](https://bintray.com/takke/maven/twitter4j-v2) on bintray
