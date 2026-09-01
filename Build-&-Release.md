## Build & Release

This page describes the general process for building and releasing DesktopWidget.

### Development Build

Before creating a release build, make sure the application works correctly in the development environment.

Recommended checks include:

* Application starts normally
* Settings work correctly
* Themes load correctly
* Weather functions work correctly
* System monitoring works correctly
* Network information works correctly
* All required resources are included

### Build with PyInstaller

DesktopWidget can be packaged as a Windows executable using PyInstaller.

A release build should include all required:

* Python modules
* Hidden imports
* Icons
* Theme resources
* Other application data

The exact PyInstaller command may change as the project evolves. Use the current project configuration when creating a build.

### Test the Executable

After packaging, test the generated executable on the target Windows environment.

Check at least:

* Application startup
* Settings
* Themes
* Weather
* System information
* Network information
* System tray
* Windows startup
* Update checking

It is recommended to test the packaged application separately from the development environment.

### Version Number

DesktopWidget uses semantic-style version numbers such as:

`1.5.0`

Version numbers should be updated consistently across the application, package metadata, and release information.

### GitHub Release

After the release build has been tested:

1. Commit the release-related changes.
2. Create the appropriate version tag.
3. Push the tag to GitHub.
4. Build or upload the release artifacts.
5. Create the GitHub Release.
6. Add the release notes.
7. Verify the published files.

Release files should clearly indicate the application version and architecture when necessary.

### Microsoft Store

DesktopWidget can also be distributed through the Microsoft Store.

Store releases require an appropriate MSIX package and corresponding package metadata.

Before submitting a package, verify:

* Package identity
* Version number
* Architecture
* Minimum supported Windows version
* Manifest configuration
* Application resources

Microsoft Store certification and publication are handled through Microsoft Partner Center.

### Release Checklist

Before publishing a release, verify:

* [ ] Version number is correct
* [ ] Release build starts correctly
* [ ] Required resources are included
* [ ] Main features have been tested
* [ ] No development-only configuration remains
* [ ] Git tag matches the release version
* [ ] GitHub Release notes are ready
* [ ] Release files are correct
* [ ] Microsoft Store package is correct, if applicable

### After Release

After publishing a release, verify the final distributed version rather than relying only on the development build.

Check that users can:

* Download the release
* Install the application
* Start the application
* Use the main features
* Update to newer versions when available
