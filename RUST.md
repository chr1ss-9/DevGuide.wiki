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
Here's a draft for the "Cargo" page, explaining what Cargo is and how to use it in Rust:

---

# Cargo: Rust's Package Manager and Build System

Cargo is the official package manager and build system for Rust. It simplifies the process of managing Rust projects, handling dependencies, compiling code, and running tests. 

## What is Cargo?

Cargo is a command-line tool that automates several aspects of the Rust development process:

- **Dependency Management:** Cargo makes it easy to add external libraries (called "crates") to your project.
- **Build and Compilation:** Cargo compiles your Rust code, automatically managing compilation dependencies.
- **Testing and Documentation:** Cargo supports running tests and generating documentation for your code.
- **Project Initialization:** Cargo helps you create new Rust projects with a standardized structure.

## Key Commands


### cargo new

This command creates a new Rust project with a default structure, including a `Cargo.toml` file for managing dependencies.

```bash
cargo new my_project
```

### cargo build

This command compiles your project. It checks for any changes in your code and rebuilds only the necessary parts, which speeds up the process during development.

```bash
cargo build
```

To build the project in release mode (optimizing the code for performance):

```bash
cargo build --release
```

### cargo run

Once your project is built, you can run the compiled code:

```bash
cargo run
```

### cargo test

Rust has built-in support for unit tests. The `cargo test` command runs the tests defined in your project.


```bash
cargo test
```

This will search for functions marked with `#[test]` and run them automatically.

### cargo update

This command updates the dependencies of your project to the latest compatible versions specified in `Cargo.toml`.

```bash
cargo update
```

### **cargo clean**

If you want to remove the compiled artifacts from your project (e.g., to free up space or force a rebuild), you can use the `cargo clean` command:

```bash
cargo clean
```

### **cargo install**

This command is used to install Rust-based executables. For example, if you want to install a tool or utility written in Rust, you can use:

```bash
cargo install <crate_name>
```

## Cargo.toml: The Configuration File

The `Cargo.toml` file is the configuration file for your Rust project. It contains metadata about your project, such as:

- **Project name, version, and authors**
- **Dependencies:** External libraries your project needs
- **Build settings and custom configurations**

```toml
[package]
name = "hello_world"
version = "0.1.0"
edition = "2018"

[dependencies]
serde = "1.0"
```

Cargo will automatically fetch and compile the necessary dependencies when you build your project.

## Crates and the Rust Ecosystem

A "crate" is a package of Rust code. Crates can be libraries or executables, and they are published to [[crates.io](https://crates.io/)](https://crates.io), the official Rust package registry. You can add crates to your project by specifying them in the `Cargo.toml` file.

You can also use `cargo search` to search for crates:

```bash
cargo search <crate_name>
```

Cargo is a powerful tool that streamlines many aspects of Rust development, from managing dependencies to building and testing code. Mastering Cargo is essential for any serious Rust developer, as it simplifies many complex tasks and enhances productivity.

Here's a draft for the "Syntax and Variables" page in the Rust wiki:

---

# Syntax and Variables

## **Basic Syntax**

### **Functions**

In Rust, functions are declared using the `fn` keyword. The `main` function is the entry point for every Rust program.

```rust
fn main() {
    println!("Hello, World!");
}
```

### 2. **Comments**

Comments in Rust start with `//` for single-line comments. Multi-line comments are wrapped with `/* */`.

```rust
// This is a single-line comment

/*
This is a
multi-line comment
*/
```

### 3. **Control Flow**

Rust supports typical control flow constructs like `if`, `else`, and `loop`.

```rust
let number = 5;

if number < 10 {
    println!("The number is less than 10");
} else {
    println!("The number is 10 or greater");
}
```

Rust also supports pattern matching using `match`, which is similar to switch statements in other languages but more powerful.

```rust
let number = 3;

match number {
    1 => println!("One"),
    2 => println!("Two"),
    _ => println!("Other"),  // _ is a catch-all pattern
}
```

## Variables in Rust

Rust has a strong focus on memory safety and ownership, and variables are a key part of this.

### Immutable Variables (Default)

By default, variables in Rust are **immutable**. This means once a value is assigned to a variable, it cannot be changed.

```rust
let x = 5;  // Immutable variable
println!("The value of x is: {}", x);

// Uncommenting the following line would cause an error:
// x = 10;
```

### 2. Mutable Variables

To make a variable mutable, use the `mut` keyword.

```rust
let mut y = 10;  // Mutable variable
println!("The initial value of y is: {}", y);

y = 20;  // Changing the value
println!("The new value of y is: {}", y);
```

### Data Types and Type Inference

Rust is statically typed, but it has powerful **type inference**. This means that in most cases, you don’t need to explicitly specify the type of a variable—Rust can figure it out.

```rust
let z = 3.5;  // Rust infers that z is of type f64 (floating-point)
let name = "Rust";  // Rust infers name as &str (string slice)
```

You can also explicitly specify the type if needed:

```rust
let a: i32 = 42;  // Explicitly specifying the type
let b: f64 = 3.14;
```

Rust provides several basic data types, including:

- **Integers:** `i8`, `i16`, `i32`, `i64`, `i128` (signed) and `u8`, `u16`, `u32`, `u64`, `u128` (unsigned)
- **Floating-point numbers:** `f32`, `f64`
- **Boolean:** `bool` (true or false)
- **Characters:** `char` (a single Unicode character)
- **Strings:** `String` (owned) and `&str` (string slice)

### Shadowing

Rust allows **shadowing** of variables, meaning you can reuse the name of a variable, which can be useful for transforming values. Shadowing works with both mutable and immutable variables.

Example:

```rust
let x = 5;  // Immutable variable
let x = x + 1;  // Shadowing with a new value
let x = x * 2;  // Further shadowing

println!("The value of x is: {}", x);  // Prints 12
```

Shadowing is different from mutability because it doesn't modify the original variable—it creates a new one in the same spot.

### 5. **Constants

In addition to variables, Rust allows you to define constants using the `const` keyword. Constants must have an explicit type, and their values must be determined at compile time.

```rust
const MAX_POINTS: u32 = 100_000;

println!("The maximum points are: {}", MAX_POINTS);
```

Constants are always immutable and typically written in uppercase letters with underscores for readability.

## Conclusion

Rust’s syntax and variable system provide a balance of flexibility and safety. By leveraging its powerful type system and memory management model, you can write efficient and reliable code. Understanding the basics of variables—such as mutability, data types, and shadowing—is a key step toward becoming proficient in Rust.
