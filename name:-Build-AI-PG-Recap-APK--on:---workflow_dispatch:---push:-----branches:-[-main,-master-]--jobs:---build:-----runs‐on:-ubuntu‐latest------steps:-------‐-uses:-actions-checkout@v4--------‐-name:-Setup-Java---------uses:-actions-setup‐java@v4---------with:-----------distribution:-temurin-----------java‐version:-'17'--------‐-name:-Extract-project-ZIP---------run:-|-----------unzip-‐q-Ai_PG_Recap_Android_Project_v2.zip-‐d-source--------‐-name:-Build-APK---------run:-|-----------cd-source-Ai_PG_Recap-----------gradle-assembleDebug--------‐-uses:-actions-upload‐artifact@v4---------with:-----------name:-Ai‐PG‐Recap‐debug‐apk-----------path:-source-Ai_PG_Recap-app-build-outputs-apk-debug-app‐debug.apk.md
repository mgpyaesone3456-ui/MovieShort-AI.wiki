name: Build AI PG Recap APK

on:
  workflow_dispatch:
  push:
    branches: [ main, master ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract project ZIP
        run: |
          unzip -q Ai_PG_Recap_Android_Project_v2.zip -d source

      - name: Build APK
        run: |
          cd source/Ai_PG_Recap
          gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: Ai-PG-Recap-debug-apk
          path: source/Ai_PG_Recap/app/build/outputs/apk/debug/app-debug.apk### 