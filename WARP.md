# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Overview

This repository currently only contains `README.md` and no implementation code or configuration files. As the project evolves, update this file to reflect the actual tech stack, commands, and architecture.

## Commands

At present there are no build, lint, or test commands defined (no `package.json`, `pyproject.toml`, `Makefile`, or similar files exist).

When build/test tooling is added, document the key commands here. For example:

- **Install dependencies**: _add the appropriate command once a package manager is chosen (e.g. `npm install`, `pip install -r requirements.txt`, etc.)_
- **Run all tests**: _document the test runner and command once it exists_
- **Run a single test**: _include the canonical way to run focused tests in the chosen test framework_
- **Lint / format**: _capture the main linting/formatting commands when configured_

## Architecture and Structure

There is currently no source code, so there is no project architecture to document yet.

As code is added, update this section with:

- The primary entry points (e.g. `src/main.*`, top-level services or binaries)
- Major modules/packages and how they interact (only at a high level)
- Any important cross-cutting concerns (e.g. shared utilities, core domain models, or adapters) that require reading multiple files to understand

Avoid listing every file; focus on the big-picture structure that will help future agents navigate the code quickly.
