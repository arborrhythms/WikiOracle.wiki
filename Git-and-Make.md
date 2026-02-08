## How to Install

1. **Clone the repository with submodules**:
```bash
   git clone --recursive https://github.com/arborrhythms/WikiOracle.git
   cd WikiOracle
```

   If you already cloned without `--recursive`, initialize submodules:
```bash
   git submodule update --init --recursive
```

2. **Build the project**:
```bash
   make setup
```

3. **Verify installation**:
```bash
   make test
```

## Development

To update submodules to latest:
```bash
git submodule update --remote
```