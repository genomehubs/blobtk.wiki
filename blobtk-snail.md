# blobtk snail

Produce a snail plot from a BlobDir or directly from FASTA (+ optional BUSCO).

```sh
blobtk snail --help
```

## Usage

```sh
blobtk snail [OPTIONS]
```

`blobtk snail` is a convenience entry point:

- if `--blobdir` is provided, it plots from that BlobDir;
- otherwise it builds/reuses a BlobDir from FASTA/BUSCO and then generates snail output.

## Filter syntax

Preferred syntax:

```text
<field>:<type>=<value>
```

Examples:

- `--filter length:min=1000`
- `--filter gc:max=0.6`
- `--filter buscogenes_phylum:keys=Arthropoda,Chordata`
- `--filter buscogenes_phylum:inv=Arthropoda,Chordata`

Legacy BlobToolKit URL-compatible syntax is also accepted:

```text
<field>--<Type>=<value>
```

Type names are case-insensitive.

## Examples

### Snail plot from existing BlobDir

```sh
blobtk snail \
  --blobdir /path/to/blobdir \
  --output snail.svg
```

### Build snail plot from FASTA + BUSCO

```sh
blobtk snail \
  --fasta assembly.fna.gz \
  --busco full_table.tsv \
  --output snail.svg
```

### Build snail plot from FASTA + BUSCO with explicit output BlobDir

```sh
blobtk snail \
  --fasta assembly.fna.gz \
  --busco full_table.tsv \
  --blobdir ./assembly.blobdir \
  --output snail.svg
```

### Snail plot with reference assembly (BlobDir)

```sh
blobtk snail \
  --fasta assembly.fna.gz \
  --busco full_table.tsv \
  --reference /path/to/reference.blobdir \
  --output snail_vs_ref.svg
```

### Snail plot with reference assembly (FASTA)

```sh
blobtk snail \
  --fasta assembly.fna.gz \
  --busco full_table.tsv \
  --reference reference.fna.gz \
  --output snail_vs_ref.svg
```

### Snail plot with filtering options

```sh
blobtk snail \
  --fasta assembly.fna.gz \
  --busco full_table.tsv \
  --filter length:min=1000 \
  --filter gc:max=0.6 \
  --filter phylum:inv=Arthropoda,Chordata \
  --output snail_filtered.svg
```

### Show score in legend and choose score type

```sh
blobtk snail \
  --fasta assembly.fna.gz \
  --busco full_table.tsv \
  --show-score \
  --score-type ags \
  --max-span 800000000 \
  --max-scaffold 50000000 \
  --output snail_scored.svg
```

For plotting an already prepared BlobDir, see [blobtk plot](blobtk-plot).
