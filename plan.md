# Rough Plan

We will do TDD (test driven development) approach, to see how it fits to our taste. First we will write a failing test and then improve it.

## Directory structure

```bash
ash
├── ash-cli
│   ├── Cargo.toml
│   └── src
│       └── main.rs
├── ash-core
│   ├── Cargo.toml
│   └── src
│       ├── crypto # encrypt/decrypt algo
│       ├── stegano # data processing unit
│       └── lib.rs
├── Cargo.lock
├── Cargo.toml
├── README.md
└── target

```

## Things to do

- [ ] write basic algo (caesar for now) test then the implementation.
- [ ] write something on image (later maybe for audio, video data too).
- [ ] read the same message from the image.

