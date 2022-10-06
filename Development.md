# Setup

```console
make setupdev
```

# Test

```console
make test
```

# Check

```console
make
pip install dist/kenetsu-0.1.4.tar.gz
kenetsu 120 tests/sample.txt
```

# Build

```console
make build
```

To build RPM, disable pyenv or any virtual environment.

# Release

```console
make clean
make build
make upload-test

make upload
```
