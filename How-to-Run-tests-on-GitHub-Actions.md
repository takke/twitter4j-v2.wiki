How To Run tests on GitHub Actions
==================================

- Fork this repository
- Fill consumer key/secret, access token/secret to `twitter4j-v2-support/src/test/resources/twitter4j.properties.template`
- Project's `Settings > Secrets`
  - add `New secret`, fill base64-ed twitter4j.properties named `TWITTER4J_PROPERTIES_BASE64`
```bash
cat twitter4j-v2-support/src/test/resources/twitter4j.properties | base64
```
**notice: Please combine on a single line, not including line breaks.**
