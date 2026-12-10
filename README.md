name: Build THE LEGENDS ROLE PLAY APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'THE_LEGENDS_ROLE_PLAY_ANDROID_STUDIO.zip'
      - '.github/workflows/build-apk.yml'

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle 8.9
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract Android project
        run: |
          test -f THE_LEGENDS_ROLE_PLAY_ANDROID_STUDIO.zip
          mkdir -p source
          unzip -q THE_LEGENDS_ROLE_PLAY_ANDROID_STUDIO.zip -d source
          test -f source/THE_LEGENDS_ROLE_PLAY_Android_Studio/app/build.gradle

      - name: Build debug APK
        working-directory: source/THE_LEGENDS_ROLE_PLAY_Android_Studio
        run: gradle --no-daemon --stacktrace assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: THE-LEGENDS-ROLE-PLAY-APK
          path: source/THE_LEGENDS_ROLE_PLAY_Android_Studio/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
          retention-days: 14
