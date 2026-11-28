<p align="center"><img src="docs/assets/banner.png" alt="cl-confee: Planned configuration file generator in Common Lisp, with only a stub so far" width="880"></p>

<p align="center"><strong>Planned configuration file generator in Common Lisp, with only a stub so far</strong></p>

<p align="center"><a href="https://github.com/conao3/cl-confee/stargazers"><img src="https://img.shields.io/github/stars/conao3/cl-confee?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#installation">Installation</a> | <a href="#usage">Usage</a> | <a href="#development">Development</a> | <a href="#license">License</a></p>

<h1>cl-confee</h1>

A configuration file generator written in Common Lisp.

## Overview

Confee is a utility for generating configuration files. It provides a command-line interface built with Roswell for easy integration into your workflow.

## Requirements

- [Roswell](https://github.com/roswell/roswell)
- [Qlot](https://github.com/fukamachi/qlot) (for dependency management)

## Installation

Clone the repository:

```bash
git clone https://github.com/conao3/cl-confee.git
cd cl-confee
```

Install dependencies and build:

```bash
qlot install
qlot exec ros build roswell/confee.ros
```

## Usage

Run the CLI tool:

```bash
./roswell/confee
```

Or install globally with Roswell:

```bash
ros install conao3/cl-confee
confee
```

## Development

Load the system in your REPL:

```lisp
(ql:quickload :confee)
(confee:cli)
```

## License

Apache-2.0

## Author

Naoya Yamashita (conao3@gmail.com)
