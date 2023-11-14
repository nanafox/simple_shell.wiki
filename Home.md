# MSH (Minimal Shell) - User Documentation

## Overview

MSH is a minimalistic shell that provides a simple command-line interface for interacting with your operating system. This section will guide you through the process of downloading, building and using MSH on your system.

## Table of Contents

1. [Prerequisites](#1-prerequisites)
2. [Download and Installation](#2-download-and-installation)
3. [Basic Usage](#3-basic-usage)
4. [Advanced Features](#4-advanced-features)
5. [Troubleshooting](#5-troubleshooting)

---

### 1. Prerequisites

Before using MSH, ensure you have the following prerequisites installed on your system:

- [GCC (GNU Compiler Collection)](https://gcc.gnu.org/)
- [Make](https://www.gnu.org/software/make/)

### 2. Download and Installation

You have two options, either install it globally or use it from the projects folder

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/nanafox/simple_shell.git
   cd simple_shell
   ```

2. **Build MSH (Limited to the folder):**
   ```bash
   make
   ```
   This command will compile the source code and generate the `msh` executable.

OR

2. **Install MSH(Globally):**
   ```bash
   sudo bash install.sh
   ```
   This script will install `msh` on the system at `/usr/bin/msh` so you can access it from anywhere. <br />
   If you used this method, you'll execute with `msh`, you don't need the full path.

### 3. Basic Usage

1. **Run MSH:**
   ```bash
   ./msh
   ```

2. **Execute Commands:**
   Enter commands directly into the shell prompt and press `Enter` to execute.

   ```bash
   ls -l
   cd /path/to/directory
   echo "Hello, MSH!"
   ```

3. **Exit MSH:**
   To exit the shell, use the `exit` command.

### 4. Advanced Features

MSH supports several advanced features:

- **Alias Commands:**
  ```bash
  alias cls='clear'
  alias md='mkdir'
  unalias cls
  ```

- **Logical Operators:**
  ```bash
  command1 && command2
  command1 || command3
  ```

- **Environment Variables:**
  ```bash
  setenv MY_VARIABLE my_value
  unsetenv MY_VARIABLE
  ```

- **File as Input:**
  ```bash
  ./msh script.txt
  ```

- **Variable Expansion:**
  ```bash
  echo "Process ID: $$"
  command
  echo "Exit Status: $?"
  ```

- **Command Separator (;):**
  ```bash
  command1 ; command2
  ```

- **Custom Env**
  ```bash
  env
  ```

### 5. Troubleshooting

If you encounter any issues or have questions, refer to the [Issues](https://github.com/nanafox/simple_shell/issues) section on the GitHub repository. Feel free to open a new issue if your problem hasn't been addressed.

---