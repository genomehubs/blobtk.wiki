# BlobTk

## About

BlobTk contains a set of core functions used by BlobToolKit tools. Implemented in Rust, these functions are intended to be accessible from the command line, as python modules and will include web assembly code for use in javascript.

## Installing

### Command line tool

The command line tool is available as a linux/macos binary from the latest release page.

linux:

```
curl -Ls "https://github.com/blobtoolkit/core/releases/download/0.4.1/blobtk-linux" > blobtk &&
chmod 755 blobtk
```

macos:

```
curl -Ls "https://github.com/blobtoolkit/core/releases/download/0.4.1/blobtk-macos" > blobtk &&
chmod 755 blobtk
```

### Python module

The python module can be installed using pip:

```
pip install blobtk
```