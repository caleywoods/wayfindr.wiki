# GitHub Actions Release Workflow

## Overview

This GitHub Actions workflow automates the process of building and releasing the Wayfindr mod whenever a new version tag is pushed to the repository. It simplifies the release process by automatically creating GitHub releases with the compiled JAR files.

## Workflow Configuration

The workflow is defined in `.github/workflows/release.yml` and is triggered when tags matching the pattern `v*` (e.g., `v1.0.0`) are pushed to the repository.

```yaml
name: Release

on:
  push:
    tags:
      - 'v*' # Trigger on tags that start with 'v', e.g., v1.0.0

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        
      - name: Validate gradle wrapper
        uses: gradle/actions/wrapper-validation@v4
        
      - name: Setup JDK
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'microsoft'
          
      - name: Make gradle wrapper executable
        run: chmod +x ./gradlew
        
      - name: Build
        run: ./gradlew build
        
      - name: Extract version from tag
        id: get_version
        run: echo "VERSION=${GITHUB_REF#refs/tags/v}" >> $GITHUB_OUTPUT
        
      - name: Create Release
        id: create_release
        uses: softprops/action-gh-release@v2
        with:
          name: Wayfindr-v${{ steps.get_version.outputs.VERSION }}
          draft: false
          prerelease: false
          generate_release_notes: true
          files: |
            build/libs/*.jar
```

## How It Works

1. **Trigger**: The workflow runs whenever a tag starting with `v` is pushed to the repository
2. **Build Process**:
   - Checks out the code repository
   - Validates the Gradle wrapper for security
   - Sets up JDK 21 using Microsoft's distribution
   - Makes the Gradle wrapper executable
   - Builds the project using Gradle
3. **Release Creation**:
   - Extracts the version number from the tag (removing the 'v' prefix)
   - Creates a GitHub release with the name "Wayfindr-v[version]"
   - Attaches all JAR files from the `build/libs/` directory as release assets
   - Automatically generates release notes based on commits since the previous tag

## Usage Instructions

### Preparing a Release

1. **Update the version number** in `gradle.properties`:
   - Manually edit the `mod_version` property
   - Or use the custom Gradle task: `./gradlew setversion -Pargs="minor"` (for minor version bump)

2. **Commit your changes**:
   ```bash
   git add gradle.properties
   git commit -m "Bump version to X.Y.Z"
   ```

3. **Create and push a tag**:
   ```bash
   git tag vX.Y.Z  # Should match your mod_version in gradle.properties
   git push origin vX.Y.Z
   ```

4. **Monitor the workflow**:
   - Go to the "Actions" tab in your GitHub repository
   - Watch the "Release" workflow execute
   - Once completed, a new release will appear in the "Releases" section

## Benefits

- **Automation**: Eliminates manual steps in the release process
- **Consistency**: Ensures every release follows the same build process
- **Visibility**: Automatically generates release notes for better changelog tracking
- **Separation of Concerns**: Regular builds still happen on every push and pull request, but releases only occur when explicitly tagged

## Troubleshooting

If the workflow fails:
1. Check the workflow run logs in the GitHub Actions tab
2. Ensure your tag format follows the `vX.Y.Z` pattern
3. Verify that the build process succeeds locally before pushing tags