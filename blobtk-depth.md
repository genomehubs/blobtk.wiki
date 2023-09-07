Calculate sequencing coverage depth

## Command line

```
blobtk depth -b test/test.bam -O test/test.bed

blobtk depth -b test/test.bam -s 1000 -O test/test.1000.bed
```

## Python module

```
from blobtk import depth

# generate bed file of coverage depths
depth.bam_to_bed(bam="test/test.bam", bed="test/pytest.bed")
depth.bam_to_bed(bam="test/test.bam", bin_size=1000, bed="test/pytest.1000.bed")

binned_covs = depth.bam_to_depth(bam="test/test.bam")
for cov in binned_covs:
    print({cov.seq_name: cov.bins[0]})
```