This document outlines instructions to set up a development environment for Windows. In order to install project related dependencies and build the templates, Node.js and Git for Windows is required. If you are already familiar with Node.js and Git, you can skip respective installation instructions and proceed to [Clone and install sstv-html-templates](#clone-and-install-sstv-html-templates).

## Install Node.js

> Node.js is an open-source, cross-platform JavaScript run-time environment for executing JavaScript code.
> -- <cite>[Node.js - Wikipedia](https://en.wikipedia.org/wiki/Node.js)</cite>

- Go to https://nodejs.org/ and download the latest Long-term support (LTS) Windows Installer either 32-bit or 64-bit. At the time of this writing, this is v6.10.2 LTS, Recommended For Most Users.
- Run the installation wizard and install with default settings.
- Validate installation in Command Prompt, enter `node --version`:
```
> node --version
v6.10.2
```

## Install Git for Windows

> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
> -- <cite>[Git](https://git-scm.com/)</cite>

- Go to https://git-scm.com/download/win and download 32-bit or 64-bit "Git for Windows Setup".
- Run the installation wizard and install with default settings.
- Validate installation in Command Prompt, enter `git --version`:
```
> git --version
git version 2.12.2.windows.2
```

## Clone and install sstv-html-templates

- Open a Command Prompt and change current directory to your projects directory, i.e. `C:\Users\John\Documents\Projects`.
- Enter `git clone https://github.com/indr/sstv-html-templates.git`.
- Change current directory `cd sstv-html-templates`.
- Install project dependencies:
```
npm install -g gulp
npm install
```
- Validate installation by building the templates with `gulp build`.

## Run development server

- Open a Command Prompt and change to your `sstv-html-templates` directory.
- Enter `gulp serve`. This builds the templates and starts a development web server.
- Open your browser and go to http://localhost:4200/, where you see a list of folders and html files.
- Click on a html file, i.e. `lower-third.html`. Append `?debug` in your address bar to reveal the template control interface. Click `Play` and see the template in action.
- Back in the Command Prompt, stop the development server with `Ctrl-C`.

## Build templates for production

- Open a Command Prompt and change to your `sstv-html-templates` directory.
- Enter `gulp dist`. This builds the templates and creates a zip file.
- Find the templates and their dependencies (images, js, css) in build\ directory or as a zip file in dist\ directory.

## Bonus: Development with live CasparCG preview

You can change the path where CasparCG looks for templates in `casparcg.config`. Unter `<paths>`, set the value in `<template-path>` to your project directory, i.e. `C:\Users\John\Projects\sstv-html-templates\build\`.

Use `gulp serve` to build the templates and have them automatically built whenever you change the source of the templates. Use your CasparCG client to load, play and stop the templates.