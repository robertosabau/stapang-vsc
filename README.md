# Stapang Language Support

Visual Studio Code extension providing syntax highlighting for the [Stap​​ang programming language](https://github.com/robertosabau/Stap​​ang).

## Features

- Syntax highlighting for `.stp` files.
- Recognition of Stapang keywords and instructions.
- Highlighting of data types, numbers, strings, booleans and comments.
- Support for Stapang operators and function declarations.

## Installation

### From VSIX

1. Download the latest `.vsix` file from the [Releases](https://github.com/robertosabau/stapang-vsc/releases) page.
2. Open Visual Studio Code.
3. Open the Extensions panel (`Ctrl + Shift + X`).
4. Select `Install from VSIX...` from the menu.
5. Select the downloaded file.

## Supported Syntax

The extension currently recognizes the following elements:

| Category | Elements |
|---|---|
| Control flow | `if`, `else`, `while` |
| Instructions | `push`, `pop`, `copy`, `print`, `println`, `read`, `var`, `arr` |
| Operators | `add`, `sub`, `mult`, `div`, `mod`, `equal`, `greater`, `less`, `greaterEqual`, `lessEqual`, `and`, `or`, `not` |
| Data types | `int`, `uint`, `float`, `str`, `bool`, `any` |
| Constants | Numbers, `true`, `false` |
| Other | Strings and comments |

## Requirements

- Visual Studio Code 1.80.0 or later.

## Related Project

- [Stap​​ang Interpreter](https://github.com/robertosabau/Stap​​ang) – The official Stapang interpreter.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
