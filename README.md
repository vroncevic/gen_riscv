# Create Riscv project skeleton

<img align="right" src="https://raw.githubusercontent.com/vroncevic/gen_riscv/dev/docs/gen_riscv_logo.png" width="25%">

**gen_riscv** is tool for creating Riscv project skeleton.

Developed in **[python](https://www.python.org/)** code.

The README is used to introduce the tool and provide instructions on
how to install the tool, any machine dependencies it may have and any
other information that should be provided before the tool is installed.

[![gen_riscv python checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_python_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_python_checker.yml) [![gen_riscv package checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_package_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_package_checker.yml) [![gen_riscv interface checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_interface_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_interface_checker.yml) [![gen_riscv isp checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_isp_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_isp_checker.yml) [![gen_riscv srp checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_srp_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_srp_checker.yml) [![GitHub issues open](https://img.shields.io/github/issues/vroncevic/gen_riscv.svg)](https://github.com/vroncevic/gen_riscv/issues) [![GitHub contributors](https://img.shields.io/github/contributors/vroncevic/gen_riscv.svg)](https://github.com/vroncevic/gen_riscv/graphs/contributors)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [🚀 Installation](#-installation)
    - [Install using pip](#install-using-pip)
    - [Install using build](#install-using-build)
    - [Install using docker](#install-using-docker)
- [📦 Dependencies](#-dependencies)
- [📁 Tool structure](#-tool-structure)
  - [✨ Features](#-features)
- [📊 Code coverage](#-code-coverage)
- [🛠 Usage](#-usage)
- [📚 Docs](#-docs)
- [👥 Contributing](#-contributing)
- [📄 Copyright and licence](#-copyright-and-licence)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### 🚀 Installation

Used next development environment

![debian linux os](https://raw.githubusercontent.com/vroncevic/gen_riscv/dev/docs/debtux.png)

[![gen_riscv python3 build](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_python3_build.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_python3_build.yml) [![gen_riscv_interface_checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_interface_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_interface_checker.yml) [![gen_riscv_isp_checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_isp_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_isp_checker.yml) [![gen_riscv_srp_checker](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_srp_checker.yml/badge.svg)](https://github.com/vroncevic/gen_riscv/actions/workflows/gen_riscv_srp_checker.yml)

Currently there are three ways to install package
* Install process based on using pip mechanism
* Install process based on build mechanism
* Install process based on docker mechanism

##### Install using pip

**gen_riscv** is located at **[pypi.org](https://pypi.org/project/gen_riscv/)**.

You can install by using pip

```bash
# python3
pip3 install gen_riscv
```

##### Install using build

Navigate to release **[page](https://github.com/vroncevic/gen_riscv/releases/)** download and extract release archive.

To install **gen_riscv** type the following

```bash
tar xvzf gen_riscv-x.y.z.tar.gz
cd gen_riscv-x.y.z/
# python3
wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py
python3 -m pip install --upgrade pip setuptools packaging build
pip3 install -r requirements.txt
python3 -m build --no-isolation --wheel
pip3 install ./dist/gen_riscv-*-py3-none-any.whl
rm -f get-pip.py
```

##### Install using docker

You can use Dockerfile to create image/container.

### 📦 Dependencies

**gen_riscv** requires next modules and libraries

* [ats-utilities - Python App/Tool/Script Utilities](https://pypi.org/project/ats-utilities/)

### 📁 Tool structure

**gen_riscv** is based on OOP.

Tool structure

<details>
<summary><b>Click to expand framework structure</b></summary>

```bash
    gen_riscv/
         ├── core/
         │   ├── __init__.py
         │   ├── model/
         │   │   ├── __init__.py
         │   │   └── project_setup.py
         │   └── service/
         │       ├── engine.py
         │       ├── __init__.py
         │       ├── iservice.py
         │       └── isubprocessor.py
         ├── engine.py
         ├── infrastructure/
         │   ├── cli/
         │   │   ├── engine.py
         │   │   ├── icli.py
         │   │   ├── __init__.py
         │   │   └── setup/
         │   │       ├── bundle.py
         │   │       ├── dep_validator.py
         │   │       ├── dependencies.py
         │   │       ├── factory.py
         │   │       ├── __init__.py
         │   │       ├── keys.py
         │   │       ├── opt_validator.py
         │   │       ├── options.py
         │   │       ├── registry.py
         │   │       └── validator.py
         │   ├── command/
         │   │   ├── command.py
         │   │   ├── gen_riscv_command_definition.py
         │   │   ├── gen_riscv_command_executor.py
         │   │   ├── icommand_definition.py
         │   │   ├── icommand_executor.py
         │   │   └── __init__.py
         │   ├── config/
         │   │   ├── gen_riscv.cfg
         │   │   ├── gen_riscv.logo
         │   │   ├── scheme.json
         │   │   └── templates.tgz
         │   └── subprocessor.py
         ├── __init__.py
         └── setup/
             ├── bundle.py
             ├── dep_validator.py
             ├── dependencies.py
             ├── factory.py
             ├── __init__.py
             ├── keys.py
             ├── opt_validator.py
             ├── options.py
             ├── registry.py
             └── validator.py

     10 directories, 43 files
```
</details>

#### ✨ Features

* Automatically scaffolds Riscv projects with build/make files.
* Provides a modular and extensible architecture based on OOP and SOLID principles.
* Includes command line interface (CLI) support via a command/executor structure.
* Robust validation of project bundles, dependencies, and options.
* Comes with configurable templates and JSON schema definitions.
* High code quality with full type checking and 100% unit test coverage.

### 📊 Code coverage

<details>
<summary><b>Click to expand code coverage</b></summary>

| Name | Stmts | Miss | Cover |
|------|-------|------|-------|
| `gen_riscv/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/core/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/core/model/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/core/model/project_setup.py` | 14 | 0 | 100%|
| `gen_riscv/core/service/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/core/service/engine.py` | 27 | 0 | 100%|
| `gen_riscv/core/service/iservice.py` | 14 | 0 | 100%|
| `gen_riscv/core/service/isubprocessor.py` | 14 | 0 | 100%|
| `gen_riscv/engine.py` | 58 | 0 | 100%|
| `gen_riscv/infrastructure/cli/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/infrastructure/cli/engine.py` | 41 | 0 | 100%|
| `gen_riscv/infrastructure/cli/icli.py` | 14 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/bundle.py` | 22 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/dep_validator.py` | 37 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/dependencies.py` | 18 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/factory.py` | 35 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/keys.py` | 26 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/opt_validator.py` | 37 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/options.py` | 15 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/registry.py` | 24 | 0 | 100%|
| `gen_riscv/infrastructure/cli/setup/validator.py` | 44 | 0 | 100%|
| `gen_riscv/infrastructure/command/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/infrastructure/command/command.py` | 16 | 0 | 100%|
| `gen_riscv/infrastructure/command/gen_riscv_command_definition.py` | 24 | 0 | 100%|
| `gen_riscv/infrastructure/command/gen_riscv_command_executor.py` | 23 | 0 | 100%|
| `gen_riscv/infrastructure/command/icommand_definition.py` | 14 | 0 | 100%|
| `gen_riscv/infrastructure/command/icommand_executor.py` | 14 | 0 | 100%|
| `gen_riscv/infrastructure/subprocessor.py` | 55 | 0 | 100%|
| `gen_riscv/setup/__init__.py` | 9 | 0 | 100%|
| `gen_riscv/setup/bundle.py` | 23 | 0 | 100%|
| `gen_riscv/setup/dep_validator.py` | 37 | 0 | 100%|
| `gen_riscv/setup/dependencies.py` | 19 | 0 | 100%|
| `gen_riscv/setup/factory.py` | 49 | 0 | 100%|
| `gen_riscv/setup/keys.py` | 27 | 0 | 100%|
| `gen_riscv/setup/opt_validator.py` | 35 | 0 | 100%|
| `gen_riscv/setup/options.py` | 12 | 0 | 100%|
| `gen_riscv/setup/registry.py` | 32 | 0 | 100%|
| `gen_riscv/setup/validator.py` | 49 | 0 | 100%|
| **Total** | 941 | 0 | 100% |

</details>

### 🛠 Usage

Install package

```bash
pip3 install gen_riscv
```

Prepare main entry point by downloading [main.py](https://raw.githubusercontent.com/vroncevic/gen_riscv/main/main.py) or create your own.

```bash
wget -O main.py https://raw.githubusercontent.com/vroncevic/gen_riscv/main/main.py
```

Running tool for creating new Riscv project skeleton

```bash
python3 main.py create --name mytool --type base --output ./demo/
```

### 📚 Docs

[![Documentation Status](https://readthedocs.org/projects/gen-riscv/badge/?version=latest)](https://gen-riscv.readthedocs.io/en/latest/?badge=latest)

More documentation and info at

* [gen_riscv.readthedocs.io](https://gen-riscv.readthedocs.io)
* [www.python.org](https://www.python.org/)

### 👥 Contributing

[Contributing to gen_riscv](CONTRIBUTING.md)

### 📄 Copyright and licence

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0) [![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Copyright (C) 2025 - 2027 by [vroncevic.github.io/gen_riscv](https://vroncevic.github.io/gen_riscv/)

**gen_riscv** is free software; you can redistribute it and/or modify
it under the same terms as Python itself, either Python version 3.x or,
at your option, any later version of Python 3 you may have available.

Lets help and support PSF.

[![Python Software Foundation](https://raw.githubusercontent.com/vroncevic/gen_riscv/dev/docs/psf-logo-alpha.png)](https://www.python.org/psf/)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.python.org/psf/donations/)
