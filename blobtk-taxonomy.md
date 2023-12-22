# Command line

```sh help text
[experimental] Process a taxonomy and lookup lineages. Called as `blobtk taxonomy`

Usage: blobtk taxonomy [OPTIONS]

Options:
  -t, --taxdump <PATH>                     Path to backbone taxonomy file/directory
  -f, --taxonomy-format <TAXONOMY_FORMAT>  [possible values: ncbi, gbif]
  -r, --root-id <ROOT_TAXON_ID>            Root taxon/taxa for filtered taxonomy
  -b, --base-id <BASE_TAXON_ID>            Base taxon for filtered taxonomy lineages
      --taxdump-out <OUT>                  Path to output filtered backbone taxonomy
  -c, --config <CONFIG_FILE>               Path to YAML format config file
  -h, --help                               Print help
```
