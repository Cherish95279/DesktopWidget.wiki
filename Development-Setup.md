## Development Setup

This page explains how to prepare a local development environment for DesktopWidget.

### Requirements

DesktopWidget is developed with Python and PyQt6.

The recommended development environment includes:

* Windows 10 or later
* Python 3.10 or later
* Python 3.12 recommended
* Git
* pip

### Clone the Repository

Clone the DesktopWidget repository:

```powershell
git clone https://github.com/Cherish95279/DesktopWidget.git
cd DesktopWidget
```

### Create a Virtual Environment

Create a Python virtual environment:

```powershell
python -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, adjust the execution policy according to your Windows configuration or activate the environment using another supported method.

### Install Dependencies

Install the project's dependencies using the project's dependency configuration.

If a `requirements.txt` file is provided:

```powershell
pip install -r requirements.txt
```

### Run DesktopWidget

After installing the required dependencies, run the application using the project's normal Python entry point.

For example:

```powershell
python main.py
```

The exact entry point may change as the project evolves. Check the current source tree if the entry point has changed.

### Recommended Development Tools

The following tools can be useful when developing DesktopWidget:

* Visual Studio Code
* PyCharm
* Git
* PyInstaller

Additional tools may be required for packaging and release builds.

### Project Structure

The source code is organized into several functional areas.

Important directories include:

* `src/` — application source code
* `icons/` — application icons and related resources
* `skins/` — theme resources
* `docs/` — project documentation

The project structure may change during development.

### Debugging

When investigating a problem:

1. Reproduce the problem in the development environment.
2. Check the terminal output and error messages.
3. Identify the affected component.
4. Make the smallest appropriate change.
5. Test the affected feature again.

Avoid making unrelated changes while debugging.

### Development Builds

Development builds should be tested before creating a release build.

Before publishing a release, verify:

* The application starts correctly.
* Settings can be opened.
* Themes load correctly.
* Weather functions work correctly.
* System monitoring works correctly.
* Update checking works correctly.
* The packaged application contains all required resources.

### Contributions

If you want to contribute to DesktopWidget, first review the project's current Issues and Discussions to understand existing work and known problems.

For theme development, see **Theme Development**.
