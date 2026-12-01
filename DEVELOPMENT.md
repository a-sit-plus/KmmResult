# Development

## Publishing

Create a GPG key with `gpg --gen-key`, and export it with `gpg --keyring secring.gpg --export-secret-keys > ~/.gnupg/secring.gpg`. Be sure to publish it with `gpg --keyserver keyserver.ubuntu.com --send-keys <your-key-id>`. See also the information in the [Gradle docs](https://docs.gradle.org/current/userguide/signing_plugin.html).

Generate a [Central Portal user token](https://central.sonatype.org/publish/generate-portal-token/) with an account that can publish to the project's namespace. Use the token username and password as `sonatypeUsername` and `sonatypePassword`.

Configure your `~/.gradle/gradle.properties`:

```properties
signing.keyId=<last-8-chars>
signing.password=<private-key-password>
signing.secretKeyRingFile=<path-of-your-secring>
sonatypeUsername=<user-token-name>
sonatypePassword=<user-token-password>
```

To run the pipeline from Github, export your GPG key with `gpg --export-secret-keys --armor <keyid> | tee <keyid>.asc` and set the following environment variables:

```shell
ORG_GRADLE_PROJECT_signingKeyId=<last-8-chars>
ORG_GRADLE_PROJECT_signingKey=<ascii-armored-key>
ORG_GRADLE_PROJECT_signingPassword=<private-key-password>
ORG_GRADLE_PROJECT_sonatypeUsername=<user-token-name>
ORG_GRADLE_PROJECT_sonatypePassword=<user-token-password>
```

The GitHub workflow reads these values from repository secrets. Set `PUBLISH_SONATYPE_USER` and `PUBLISH_SONATYPE_PASSWORD` to the Central Portal token username and password.

To stage a release for review in the [Central Publisher Portal](https://central.sonatype.com/publishing), run the same command as the GitHub workflow:

```shell
./gradlew clean publishToSonatype closeSonatypeStagingRepository
```

Publish the validated deployment from the Portal, or stage and release it from Gradle in one command:

```shell
./gradlew clean publishToSonatype closeAndReleaseSonatypeStagingRepository
```
