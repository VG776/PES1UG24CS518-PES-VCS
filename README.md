# PES-VCS — A Git-Inspired Version Control System in C

A lightweight, local version control system implemented from scratch in **C** on Linux, modeling Git's core content-addressable filesystem, staging index, tree snapshots, and commit DAG.

---

## Key Features

- **Content-Addressable Object Store** (`object.c`): Stores file blobs, tree objects, and commit objects indexed by their **SHA-256** hash (OpenSSL `libcrypto`) under `.pes/objects/`.
- **Hierarchical Tree Snapshots** (`tree.c`, `tree.h`): Deterministic serialization and parsing of directory trees into immutable snapshots, deduplicating unchanged files across commits.
- **Staging Area / Index** (`index.c`, `index.h`): Text-based staging index tracking file paths, permissions, and blob hashes prior to committing.
- **Commit History & DAG** (`commit.c`, `commit.h`): Creates commit objects linking tree snapshots, parent commit hashes, author metadata (`PES_AUTHOR`), timestamps, and commit messages.
- **CLI Interface** (`pes.c`): Supports `init`, `add`, `commit`, `log`, `status`, and `cat-file` style operations.

---

## Architecture

```text
PES1UG24CS518-PES-VCS/
├── pes.c / pes.h          # CLI entry point & core data structures
├── object.c               # SHA-256 content-addressable object store
├── tree.c / tree.h        # Tree serialization, parsing & index conversion
├── index.c / index.h      # Staging area management
├── commit.c / commit.h    # Commit creation & history traversal
├── test_objects.c         # Unit tests for blob storage & deduplication
├── test_tree.c            # Unit tests for tree serialization roundtrips
├── test_sequence.sh       # End-to-end CLI integration test
├── Makefile               # Build system (gcc + OpenSSL)
├── REPORT.pdf             # Technical design & implementation report
└── LICENSE                # MIT License
```

---

## Build & Run

### Prerequisites
```bash
sudo apt update && sudo apt install -y gcc build-essential libssl-dev
```

### Build
```bash
make          # Build the `pes` binary
make all      # Build `pes` and test binaries (`test_objects`, `test_tree`)
make clean    # Remove build artifacts
```

### Run Tests
```bash
./test_objects
./test_tree
bash test_sequence.sh
```

### Usage Example
```bash
export PES_AUTHOR="VG776 <vg776@users.noreply.github.com>"
./pes init
./pes add hello.txt
./pes commit -m "Initial commit"
./pes log
```

---

## Author & License
- **Author**: [VG776](https://github.com/VG776) *(originally developed as an Operating Systems / Systems Programming project)*
- **License**: [MIT](LICENSE)
