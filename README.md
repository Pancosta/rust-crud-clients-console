# Rust CRUD Clients Console

Command-line customer manager in Rust: an interactive terminal menu to create, list, edit and delete customers, with input validation.

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![CLI](https://img.shields.io/badge/CLI-4D4D4D?style=flat-square&logo=gnubash&logoColor=white)

**Live demo:** [pancosta.noprumo.workers.dev/clientes-console](https://pancosta.noprumo.workers.dev/clientes-console/) (the original binary running in a browser terminal)

## Features

- Create customers (ID, name, CPF and address).
- List all customers.
- Edit a customer by ID.
- Delete a customer by ID, with confirmation.
- Input validation so invalid menu options or IDs don't crash the program.

Data lives in memory only: closing the program clears the customers.

## Tech stack

Rust (edition 2024), Cargo and the [`clearscreen`](https://crates.io/crates/clearscreen) crate.

## Project structure

```
src/
├── main.rs
├── models/
│   └── cliente.rs              # Cliente struct
└── tela/                       # terminal "screens"
    ├── menu.rs                 # main loop and options
    ├── servico_cliente.rs      # create / list / edit / delete
    ├── ler.rs                  # input reading and parsing
    └── operacoes_basicas.rs    # clear screen, pauses, separators
```

## Getting started

Requirements: [Rust](https://www.rust-lang.org/tools/install).

```bash
git clone https://github.com/Pancosta/rust-crud-clients-console.git
cd rust-crud-clients-console
cargo run            # or: cargo run --release
```

```
============ Menu ===========

1 - Cadastrar cliente
2 - Listar clientes
3 - Editar cliente
4 - Excluir cliente
0 - Sair do programa
```

## What it practices

Modules, structs, `Vec`, ownership and borrowing, mutable references, input handling, control flow and loops.

## Status

Finished study project. Possible next steps: persistence (file or database), search by name, CPF validation and automated tests.
