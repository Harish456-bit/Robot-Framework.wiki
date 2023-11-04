Welcome to the Robot-Framework wiki!

# Robot Framework Installation and Web Automation Setup

## Introduction

This document provides a step-by-step guide for setting up Robot Framework for web automation using the Selenium library. We'll also cover integrating Robot Framework with the PyCharm IDE for test case development and execution. This guide is designed to be easily understandable and followable.

## Prerequisites

Before we begin, make sure you have the following prerequisites installed on your system:

- Python (Version 3.6 or higher)
- PyCharm IDE
- Chrome or Firefox web browser (for Selenium WebDriver)
- An internet connection to download necessary dependencies

## Installation Steps

### Step 1: Install Python

If you haven't already installed Python, download and install it from the official Python website: [Python Downloads](https://www.python.org/downloads/).

### Step 2: Install Robot Framework

1. Open your terminal or command prompt.

2. Install Robot Framework using pip:

   ```bash
   pip install robotframework
   ```

### Step 3: Install SeleniumLibrary

1. Install the SeleniumLibrary using pip:

   ```bash
   pip install robotframework-seleniumlibrary
   ```

### Step 4: Install a WebDriver

You need a WebDriver to automate web browsers. You can choose either Chrome or Firefox.

#### For Chrome:

1. Install the ChromeDriver matching your Chrome browser version. Download it from [ChromeDriver Downloads](https://sites.google.com/chromium.org/driver/).

2. Add the ChromeDriver executable to your system's PATH or specify its location in your test cases.

#### For Firefox:

1. Install the GeckoDriver matching your Firefox browser version. Download it from [GeckoDriver Downloads](https://github.com/mozilla/geckodriver/releases).

2. Add the GeckoDriver executable to your system's PATH or specify its location in your test cases.

### Step 5: Create a New Robot Framework Project in PyCharm

1. Open PyCharm.

2. Create a new project for your Robot Framework tests.

3. Inside your project, create a new directory to store your test cases and resource files.

### Step 6: Create a Robot Test Suite

1. Inside your project directory, create a new `.robot` file for your test suite.

2. You can use PyCharm's built-in Robot Framework support to create and edit test cases.

### Step 7: Write and Run Test Cases

1. Write your test cases using Robot Framework syntax in the `.robot` file.

2. Save your test case file.

3. Right-click on your test case file and select "Run 'your_test_case.robot'" to execute the test case.

### Step 8: Viewing Test Reports

Robot Framework generates test reports in HTML format. You can view the report by opening the `.html` file created in your project's directory.

## Conclusion

You have successfully installed Robot Framework, set up web automation using the Selenium library, and integrated it with PyCharm for creating and running test cases. You can now automate web testing using Robot Framework. Make sure to consult the Robot Framework documentation for more details on syntax and libraries: [Robot Framework User Guide](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html).

Happy testing!