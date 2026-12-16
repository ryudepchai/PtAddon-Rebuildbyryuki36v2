# PT Addon build package — Minecraft 1.21.11

Java 21 | Fabric Loader 0.18.4 | Fabric API 0.141.3+1.21.11 | Meteor Client 1.21.11-SNAPSHOT

## Build locally

Windows:
```bat
gradlew.bat --no-daemon clean build
```

Linux/macOS:
```sh
./gradlew --no-daemon clean build
```

The JAR should appear in `build/libs/`.

## GitHub Actions

The workflow in `.github/workflows/build.yml` builds on push, pull request, or manual dispatch and uploads the non-sources JAR as an Actions artifact.

## Verified and not verified

The source tree, metadata JSON, mixin JSON, access widener path, wrapper files, and existence of the Meteor 1.21.11 snapshot artifact have been checked.

This ZIP is not itself a compiled JAR. A successful Gradle build is still needed to verify plugin resolution, source compilation, remapping and runtime loading.
