# Verify external player picker fix and diagnose detection bug

**Date**: 2026-12-01
**Checkpoint**: 01
**Context**: 60% used at checkpoint
**Project**: /home/othman/work/forks/NuvioMobile-Enhanced

Checked out fix/android-external-player-picker, installed Android SDK 37.1/NDK/build-tools and Gradle deps. :composeApp:compileAndroidMain BUILD SUCCESSFUL; merged fullDebug manifest contains <queries> entries. Root cause of picker showing only Android System: missing package-visibility declarations (target SDK 36). Added <queries> for all 15 known player packages, added Robolectric detection test (compiles, cannot run due to pre-existing broken test sources), and fixed build-unsigned-release.yml which used invalid 'minified' flavor/task (now full|playstore with assemble<target>Release). Changes are uncommitted; test suite remains broken at HEAD independently.
