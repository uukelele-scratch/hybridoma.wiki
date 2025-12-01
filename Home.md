<h1 align="center">
  <img src="https://raw.githubusercontent.com/uukelele-scratch/hybridoma/refs/heads/main/.github/assets/hybridoma.png" height="300">
  <br>
  Hybridoma
</h1>
<h3 align="center">Write Python, get a reactive frontend - no JS framework required</h3>

<h3 align="center">
  <img alt="GitHub Actions Workflow Status" src="https://img.shields.io/github/actions/workflow/status/uukelele-scratch/hybridoma/publish.yml?label=PyPI%20builds">
  <img alt="GitHub Actions Workflow Status" src="https://img.shields.io/github/actions/workflow/status/uukelele-scratch/hybridoma/publish-svelte.yml?label=NPM%20builds">
  <img alt="GitHub Actions Workflow Status" src="https://img.shields.io/github/actions/workflow/status/uukelele-scratch/hybridoma/deploy-readme.yml?label=README%20builds">

  <img src="https://img.shields.io/github/issues/uukelele-scratch/hybridoma" alt="GitHub Issues or Pull Requests">
  <img src="https://img.shields.io/github/issues-pr/uukelele-scratch/hybridoma" alt="GitHub Issues or Pull Requests">
  <img src="https://img.shields.io/pypi/l/hybridoma" alt="PyPI - License">
  <img src="https://img.shields.io/github/stars/uukelele-scratch/hybridoma" alt="GitHub Repo stars">
  <img src="https://img.shields.io/pypi/v/hybridoma" alt="PyPI - Version">
</h3>

***

- **[Quick Start Guide](https://github.com/uukelele-scratch/hybridoma/wiki/Quick-Start-Guide)**
- **[Guided Example](https://github.com/uukelele-scratch/hybridoma/wiki/Guided-Full-Example)**
- **[API Reference](https://github.com/uukelele-scratch/hybridoma/wiki/API-Reference)**

***

Hybridoma is a Python web framework that lets you build modern, reactive user interfaces with zero JavaScript. It's also a drop-in replacement for Flask/Quart apps. Hybridoma prioritizes the developer experience over anything else -- making it great to work with regardless of your skill level.

### Features

* Build reactive UI/UX in pure Python (MMVM structure)
* Replace your REST API with client-side callable functions
* Drop-in replacement for Flask and Quart - just change the import!
* No JavaScript build tools required
* Designed for maximal efficiency with ASGI

### Getting Started

Installing Hybridoma is as easy as this:
```
$ pip install hybridoma
```

And using it is even easier! All you need to do is replace your imports:

```diff
- from flask import Flask, ...
+ from hybridoma import App, ...
```

Ready to build your first app? Head to the [Quick Start Guide](https://github.com/uukelele-scratch/hybridoma/wiki/Quick-Start-Guide) to learn how to create a new project, or the [Migration Guide](https://github.com/uukelele-scratch/hybridoma/wiki/Migration-Guide) to migrate an existing Flask or Quart app!