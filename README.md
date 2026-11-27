# Telephone Directory using Hash Tables

A command-driven telephone directory in Java, built on **9 hash tables** with **linear probing** for collision resolution. Each record holds a name, a 7-digit phone number and an address.

> Assignment 1 for the *Advanced Data Structures & Algorithms Lab* (JCP7181), IIT Delhi.

## Project structure

```
.
├── src/
│   └── Directory.java          # Hash-table directory and command interpreter
├── examples/
│   ├── basic/                  # Insert / delete / modify / print walkthrough
│   │   ├── input.txt
│   │   └── output.txt
│   └── validation/             # Invalid phone numbers and failure messages
│       ├── input.txt
│       └── output.txt
├── docs/
│   └── design-choices.pdf      # Design choices and data structures
└── README.md
```

## Design

- **Table selection:** the first digit of the phone number (1–9) picks one of the 9 tables.
- **Hash function:** the remaining six digits modulo the table size (20 slots).
- **Collisions:** linear probing, wrapping around the table.
- **Deletion:** slots are marked `DELETED` (tombstones), so later searches keep probing past them and later insertions reuse them.

See [`docs/design-choices.pdf`](docs/design-choices.pdf) for the full write-up.

## Requirements

- Java JDK 8 or later

## Build and run

```sh
javac -d out src/Directory.java
java -cp out Directory examples/basic/input.txt output.txt
```

Usage: `java Directory [inputFile] [outputFile]`. With no arguments the program reads `input.txt` and writes `output.txt` in the current directory.

## Input format

One command per line:

```
Insert <Name> <PhoneNumber> <Address>
Delete <PhoneNumber>
Modify <PhoneNumber> <NewAddress>
Modify <PhoneNumber> <NewAddress> <NewPhoneNumber>
Print
```

Fields are separated by single spaces, so use underscores inside names and addresses (for example `456_Oak_Street`).

Example:

```
Insert Bob 5482930 456_Oak_Street
Insert Alice 5482362 452_Oak_Street
Modify 5482362 452_Brown_Street
Modify 5482930 452_Brown_Street 5482934
Delete 5482362
Print
```

## Output format

Each command writes one line, `Success` or `Failure: <reason>`. `Print` writes every slot of all 9 tables (`EMPTY`, `DELETED`, or the stored record).

```
Success
Success
Failure: Record unavailable
```

## Phone number validation

A phone number is valid only if it:

- has exactly **7 characters**,
- contains **only digits**, and
- does **not start with 0**.

Invalid numbers are rejected before any table is touched. The failure reason says which rule was broken, as shown in [`examples/validation`](examples/validation).
