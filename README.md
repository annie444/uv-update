# UV Updater

A simple python script for updating Python dependencies listed in a `pyproject.toml`

## Overview

1. Parses the toml file for all dependencies (including optional dependencies and dependency groups) and the required python version constraint (if any).
2. If a required python version constraint is defined and the `--update-python` flag is specified, the latest python version that meets all dependency requirements is found
3. A temporary UV project is created, and all the dependencies are installed without any version constraints. This is a hacky way of accessing UV's dependency resolution.
