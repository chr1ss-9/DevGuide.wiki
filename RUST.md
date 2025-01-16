# What is Rust? ⛓

Rust is a systems programming language focused on **safety** 🦺, **performance** 🏎, and **concurrency** 🔒. It aims to provide memory safety without sacrificing performance, making it ideal for applications that require both speed and reliability, such as operating systems, game engines, and web servers. Rust’s ownership model ensures memory safety at compile time, preventing common bugs like null pointer de-referencing and data races.

- **Memory Safety:** Without a garbage collector, Rust uses ownership and borrowing to track memory use and ensure safe memory management.
- **Concurrency:** Rust makes it easier to write safe concurrent code by preventing data races at compile time.
- **Performance:** Its low-level control and zero-cost abstractions allow it to be as fast as C or C++, often outperforming other languages in performance benchmarks.


## History and Invention

Rust was created by **Graydon Hoare** at Mozilla 🦊 Research in 2006, with the first official release in 2015. The development aimed to create a language that combines the speed of C++ with the safety features of modern languages. Rust quickly gained popularity for its focus on safe concurrency and zero-cost abstractions, appealing to both system developers and those building high-performance applications.

## Usage

Common usage areas include:
- Web Assembly (Wasm): For running high-performance code in the browser.
- Embedded Systems: Rust’s control over hardware resources makes it a great choice for embedded programming.
- Game Development: Thanks to its performance and safety, Rust is a growing choice for game engines.


# Installing Rust on Windows

## System Requirements

System requirements:

- Operating System: Windows 7 or later (64-bit recommended)
- Processor: Any modern x86_64 processor
- Disk Space: At least 1GB free for the installation
- Required Software:
  - MSVC (Microsoft Visual C++ Build Tools): For compiling Rust code on Windows, the MSVC toolchain is required. This can be installed via Visual Studio.

## Installation on Windows

1. Install Rust via rustup
The recommended way to install Rust is through `rustup`, an installer and version management tool for Rust. It installs the necessary components for compiling Rust programs.
- Open PowerShell or Command Prompt as Administrator.
- Run the following command to download and install `rustup`:  
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```
  Alternatively, you can visit the [[official Rust website](https://www.rust-lang.org/tools/install)](https://www.rust-lang.org/tools/install) to download and run the installer directly.
1. Configure Your Path
Once installed, `rustup` adds the necessary Rust binaries to your system’s `PATH`. If the installer asks you to add Rust to your `PATH`, confirm this to enable the use of Rust commands globally.
- Restart your terminal or open a new terminal session to apply changes.
1. Verify Installation
To check if Rust is installed correctly, run the following command:
```bash
rustc --version
```
This should output the installed version of Rust, confirming that the installation was successful.
### Hello World
- Open a new terminal and navigate to a directory where you want to store your Rust projects.
- Create a new directory for your project:
  ```bash
  mkdir hello_world
  cd hello_world
  ```
- Initialize a new Rust project using the `cargo` command:
  ```bash
  cargo init
  ```
  This creates a new project with a basic setup, including a `Cargo.toml` file and a `src/main.rs` file.
- Open `src/main.rs` and edit it to look like this:
  ```rust
  fn main() {
      println!("Hello, World!");
  }
  ```
### Build and Run the Program
- In the terminal, run the following command to compile and run the program:
  ```bash
  cargo run
  ```
  This will output:
  ```bash
  Hello, World!
  ```
