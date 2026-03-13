# Command line

```sh help text
Core utilities for BlobToolKit.

Usage: blobtk <COMMAND>

Commands:
  depth     Calculate sequencing coverage depth. Called as `blobtk depth`
  filter    Filter files based on list of sequence names. Called as `blobtk filter`
  index     [experimental] Index files for GenomeHubs. Called as `blobtk index`
  plot      Process a BlobDir and produce static plots. Called as `blobtk plot`
  snail     Produce a snail plot from a BlobDir or FASTA file. Called as `blobtk snail`
  taxonomy  Process a taxonomy and lookup lineages, or start the API server with --api Called as `blobtk taxonomy [--api] ...`
  validate  Validate BlobToolKit and GenomeHubs files. Called as `blobtk validate`
  create    Create a minimal BlobDir from input files (FASTA and optional BUSCO) Called as `blobtk create`
  help      Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version
```

## Command pages

- [blobtk plot](blobtk-plot)
- [blobtk snail](blobtk-snail)
- [blobtk filter](blobtk-filter)
- [blobtk depth](blobtk-depth)
- [blobtk taxonomy](blobtk-taxonomy)
