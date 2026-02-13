# note

note is a simple CLI memo tool written in Rust.

It allows you to create, edit, and manage plain text memos from the terminal.

## Features

- Create, read, edit, and delete memos
- Append content to existing memos
- Fuzzy finder support with fzf
- Configurable editor
- Stores memos locally in plain text

## Quick Example

```bash
note create ideas
note add ideas "Build a Rust CLI tool"
note read ideas
