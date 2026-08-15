Problem Statement
Build a web application that enables non-technical users to create a basic Android app (APK, version v1) by answering a series of UI prompts. The system must:

Collect structured app requirements from the user via a website.

Send these requirements to a Large Language Model (LLM) to generate:

A minimal Android project specification.

Source code for a basic template Android app.

Assemble the generated code into a buildable Android project, compile it server-side, and provide the resulting APK as a downloadable file.

The end result is a “text-to-APK” website where a user describes their app idea through guided prompts and downloads an initial APK (v1) without writing any code.

Scope (v1)
Input: User responses from web forms (e.g., app name, description, features, theme).

Processing:

Convert form data into a structured prompt for an LLM.

LLM returns:

File tree (paths + contents) for a minimal Android project.

Output:

Server builds the project (e.g., using Gradle in an isolated environment).

Server provides a download link for the generated app-v1.apk.
