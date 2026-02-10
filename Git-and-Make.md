## How to Install

0. To prepare the light sail for research machines, do this:
```
   sudo apt install python3-pip
   sudo pip install uv 
   sudo apt install python3-dev
```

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