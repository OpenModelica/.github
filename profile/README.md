<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg">
  <img alt="OpenModelica" src="logo.svg" width="500">
</picture>

[OpenModelica](https://openmodelica.org) is an open-source environment for modeling, compiling and simulating [Modelica®](https://modelica.org) models. It is free software, available as source code and as executables, and is used for research, teaching and in industry. It supports most of the Modelica language, including equations, algorithms, event handling, functions and packages. It also includes a graphical user interface (OMEdit), scripting interfaces for Python, Julia, MATLAB and other languages, FMI and SSP support, and an electronic notebook for teaching.

OpenModelica is available under the [AGPLv3](https://www.gnu.org/licenses/agpl-3.0.html) and under the [OSMC Public License](https://openmodelica.org/osmc-pl/osmc-pl-1.8.txt).

[![Run in the browser](https://img.shields.io/badge/Run_in_the_browser-23afe5?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik03IDR2MTZsMTMtOHoiLz48L3N2Zz4=)](https://playground.openmodelica.org/latest/)
[![Download](https://img.shields.io/badge/Download-23afe5?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMSAzaDJ2MTAuMTdsMy41OS0zLjU4TDE4IDExbC02IDYtNi02IDEuNDEtMS40MUwxMSAxMy4xN3pNNSAxOWgxNHYySDV6Ii8+PC9zdmc+)](https://openmodelica.org/download/)
[![User documentation](https://img.shields.io/badge/User_documentation-23afe5?style=for-the-badge&logo=readthedocs&logoColor=white)](https://openmodelica.org/doc/OpenModelicaUsersGuide/latest/)
[![Discussions](https://img.shields.io/badge/Discussions-23afe5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OpenModelica/OpenModelica/discussions)
[![Report a bug](https://img.shields.io/badge/Report_a_bug-23afe5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OpenModelica/OpenModelica/issues)

## Governance: the Open Source Modelica Consortium

The long-term development of OpenModelica is supported by the [Open Source Modelica Consortium (OSMC)](https://openmodelica.org/home/consortium), a non-profit, non-governmental organization of companies, universities and research institutes. OSMC develops and promotes OpenModelica and its tools and libraries, and the related standards [FMI](https://fmi-standard.org/), [SSP](https://ssp-standard.org) and [DCP](https://dcp-standard.org/). The Modelica language and the Modelica Standard Library are developed by the [Modelica Association](https://modelica.org), not by OSMC.

- The **Annual Meeting** of the organizational members is the highest governing body.
- The **Board** makes the budget and the plan of operation and approves new members.
- The **Director** and the **Technical Coordinator** do the day-to-day work and coordinate the contributions.

OSMC holds the copyright of OpenModelica. Companies and universities can [join the consortium](https://openmodelica.org/home/consortium) to support the development and take part in the decisions.

## Contribute

Everyone is welcome to contribute: bug reports, documentation, tests, libraries and code.

- **Ask and discuss** in [GitHub Discussions](https://github.com/OpenModelica/OpenModelica/discussions).
- **Report bugs** in the issue tracker of the repository the bug is in. When you are not sure, use [OpenModelica/OpenModelica](https://github.com/OpenModelica/OpenModelica/issues). Include a small model or script that shows the problem.
- **Test the nightly builds** ([Windows](https://openmodelica.org/download/download-windows/), [Linux](https://openmodelica.org/download/download-linux/)) and tell us what broke.
- **Send pull requests** from your fork of the repository. Read the [contribution guidelines](https://github.com/OpenModelica/OpenModelica/blob/master/CONTRIBUTING.md) first. For larger changes, open an issue to discuss the change before you start.
- **License:** all contributions are made under the [contributor license agreement](https://openmodelica.org/osmc-pl/osmc-pl-1.8.txt).

Pull requests are reviewed by the developer team of each group of repositories (see below).

## Repositories

### OpenModelica

The main project: the compiler `omc`, the graphical editor OMEdit, the simulation runtimes, OMShell, OMNotebook and OMPlot. **Start here** if you want to install, use or build OpenModelica.

| Repository | Description |
| --- | --- |
| [OpenModelica](https://github.com/OpenModelica/OpenModelica) | Compiler, GUI clients, simulation runtimes and testsuite |
| [OMOptim](https://github.com/OpenModelica/OMOptim), [OMSens](https://github.com/OpenModelica/OMSens) | Optimization and sensitivity analysis of Modelica models |

### OMSimulator

[OMSimulator](https://github.com/OpenModelica/OMSimulator) is the FMI- and SSP-based co-simulation environment, with C and Python interfaces. It is included in OpenModelica and is also available on its own.

### Scripting interfaces and library testing

Use OpenModelica from other languages, install Modelica libraries and test them.

| Repository | Description |
| --- | --- |
| [OMPython](https://github.com/OpenModelica/OMPython) | Python interface |
| [OMJulia.jl](https://github.com/OpenModelica/OMJulia.jl) | Julia interface |
| [OMMatlab](https://github.com/OpenModelica/OMMatlab), [OMOctave](https://github.com/OpenModelica/OMOctave) | MATLAB and Octave interfaces |
| [OMPackageManager](https://github.com/OpenModelica/OMPackageManager) | Index of the open-source Modelica libraries for the package manager |
| [setup-openmodelica](https://github.com/OpenModelica/setup-openmodelica) | GitHub Action: install OpenModelica and Modelica libraries in CI |
| [openmodelica-library-testing-action](https://github.com/OpenModelica/openmodelica-library-testing-action) | GitHub Action: test your Modelica library with OpenModelica |
| [OpenModelicaLibraryTesting](https://github.com/OpenModelica/OpenModelicaLibraryTesting) | Scripts for the [library coverage reports](https://github.com/OpenModelica/OpenModelica/wiki/Library-Coverage-Testing) |
| [OMWebbook](https://github.com/OpenModelica/OMWebbook) | Interactive online notebook |

### Editors and language tools

| Repository | Description |
| --- | --- |
| [modelica-language-server](https://github.com/OpenModelica/modelica-language-server) | Modelica language server and VS Code extension |
| [metamodelica-language-server](https://github.com/OpenModelica/metamodelica-language-server) | MetaModelica language server and VS Code extension |
| [tree-sitter-modelica](https://github.com/OpenModelica/tree-sitter-modelica), [tree-sitter-metamodelica](https://github.com/OpenModelica/tree-sitter-metamodelica) | Tree-sitter parsers |
| [mocoal-rs](https://github.com/OpenModelica/mocoal-rs) | Automatic diagram layout for Modelica models |

### Installers

| Repository | Description |
| --- | --- |
| [OpenModelicaSetup](https://github.com/OpenModelica/OpenModelicaSetup) | Windows installer |
| [openmodelica-crossbuild](https://github.com/OpenModelica/openmodelica-crossbuild) | Docker image to cross-compile FMUs |

### CRML

Tools for the Common Requirement Modeling Language.

| Repository | Description |
| --- | --- |
| [CRML](https://github.com/OpenModelica/CRML) | CRML to Modelica compiler |
| [crml-lsp](https://github.com/OpenModelica/crml-lsp) | Language server and VS Code extension for CRML |
| [CRML-diagram](https://github.com/OpenModelica/CRML-diagram) | draw.io diagrams from CRML files |

### Julia

A Modelica environment written in Julia, and its packages. 
These are registered in the Julia general registry but are also available in [OpenModelicaRegistry](https://github.com/OpenModelica/OpenModelicaRegistry).

| Repository | Description |
| --- | --- |
| [OMJL](https://github.com/OpenModelica/OM.jl) | Modelica compiler in Julia [![MSL 4.1.0 coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fopenmodelica.github.io%2FOMLibraryTesting.jl%2Fmsl-4.1.0%2Fbadge.json)](https://openmodelica.github.io/OMLibraryTesting.jl/msl-4.1.0/) |
| [OMFrontend.jl](https://github.com/OpenModelica/OMFrontend.jl), [OMBackend.jl](https://github.com/OpenModelica/OMBackend.jl) | Frontend and backend |
| [OpenModelicaParser.jl](https://github.com/OpenModelica/OpenModelicaParser.jl), [MetaModelica.jl](https://github.com/OpenModelica/MetaModelica.jl) | Parser and MetaModelica language support |
| [BaseModelicaLibraryTesting.jl](https://github.com/OpenModelica/BaseModelicaLibraryTesting.jl), [OMLibraryTesting.jl](https://github.com/OpenModelica/OMLibraryTesting.jl) | Library testing |

[OMJL Library coverage is tracked here](https://openmodelica.github.io/OMLibraryTesting.jl/)
