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

- Release to github.io
```bash
# first time only
$ mkdir release_to_github_io
$ cd release_to_github_io
$ git clone git@github.com:takke/takke.github.io.git
$ cd ../

# after the second time
$ cd release_to_github_io/takke.github.io.git/
$ git pull
$ cd ../../

# generate artifacts to `release_to_github_io/takke.github.io.git/maven/jp/takke/twitter4j-v2/...`
$ ./gradlew clean publish -x test

$ cd release_to_github_io/takke.github.io.git/
$ git status
$ git add maven
$ git status
$ git commit -m "twitter4j-v2 vX.Y.Z"
$ git push
```

- Check released files: 
  - https://github.com/takke/takke.github.io
  - https://takke.github.io/maven/jp/takke/twitter4j-v2/twitter4j-v2-support/maven-metadata.xml