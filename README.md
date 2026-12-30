# Vesuvius Scroll Label Transfer

### Memory-efficient cross-frame surface label caching for the Vesuvius Challenge

**Author:** Gabriele Nassar  
**Version:** CP26  
**Status:** Experimental research prototype  
**License:** MIT (code)

---

## Overview

This project introduces a memory-efficient approach
to cross-frame surface label caching for the
Vesuvius Challenge.

The implementation extends Villa's
CrossFrameZarrDataset to reduce repeated label
computation during volumetric CT training.

Binary surface labels are stored using one bit
per voxel while preserving their original values.

The objective is to reduce computational overhead
and memory requirements in workflows involving
repeated access to registered surface labels.

## Key results

- 87.5% reduction in binary label storage.
- 8x smaller cached binary label payload.
- 22.6% to 39.9% lower training time compared
  with the constrained raw-cache baseline.
- Exact agreement with reference training results
  across both benchmark experiments.
- 75 offline regression tests passed.

## Methodology

The implementation combines nonlinear coordinate
transformation, native C++ processing and lossless
binary label packing.

Transferred surface labels are cached before
augmentation, allowing repeated access without
recomputing the complete transformation.

The cache memory budget is configurable.

Binary labels containing values of 0 and 255
are packed into a one-bit representation.
Other supported integer labels retain their
original representation.

## Benchmark results

Both experiments used eight 64³ CT patches
from PHerc0841 over four training epochs.

Each configuration was evaluated six times
using a CPU-based training loop.

| Configuration | Label storage | First median | Second median |
|---|---:|---:|---:|
| Raw limited cache | 512 KiB | 2.205 s | 1.794 s |
| Raw full cache | 2 MiB | 1.378 s | 1.331 s |
| Packed full cache | 256 KiB | 1.326 s | 1.390 s |

### Performance improvement

| Metric | Result |
|---|---:|
| Binary label storage reduction | 87.5% |
| First benchmark time reduction | 39.9% |
| Second benchmark time reduction | 22.6% |
| Offline regression tests passed | 75/75 |

Time reductions are measured against the
constrained raw-cache baseline.

The primary performance improvement comes
from avoiding repeated label computation.

## Reproducibility and validation

A second benchmark was performed after a fresh
extraction and rebuild of the project.

Both experiments reproduced identical model
parameter hashes, losses and cache hit counts
for corresponding configurations.

The primary advantage is the reduction in
binary label storage while preserving numerical
equivalence.

Performance depends on cache capacity and
data reuse. The packed configuration was
slightly slower than the full raw cache
in the second experiment.

Detailed replay results are available in
`path26/replay.json` inside the source archive.

## Visual comparison

![Surface label comparison](planes.png)

Comparison between dense reference labels
and transferred surface labels across
three scrolls.

The displayed central XY planes show zero
differing pixels in the illustrated samples.

The packing benchmark was conducted on
PHerc0841. The other scroll images illustrate
the underlying transfer method.

## Technical features

- Cross-frame surface label transfer
- Lossless binary label packing
- Configurable cache memory budget
- Native C++ implementation
- Nonlinear coordinate transformation
- Zarr-based data access
- Regression testing
- Reproducible benchmark workflow

## Potential contribution

Reducing the memory footprint of transferred
surface labels may enable researchers to retain
more training patches within a fixed cache budget.

This could benefit iterative experimentation
and repeated-access training workflows involving
volumetric CT data.

Further evaluation is required to establish
the impact on production-scale training.

## Download and documentation

- [Source code and technical documentation](Vesuvius_Candidato_26.zip)
- [Primary benchmark results](train26.json)
- [Visual comparison](planes.png)

## Getting started

1. Download and extract the source archive.
2. Open the included README.
3. Install the documented dependencies.
4. Build the native C++ extension.
5. Run the regression tests.
6. Reproduce the benchmark using the provided scripts.

The archive includes implementation files,
integration instructions, benchmark records
and reproducibility documentation.

## Limitations

These results come from controlled CPU
experiments with repeated patch access.

Storage measurements refer to cached label
payloads and exclude metadata, temporary arrays,
tensors and other process memory.

Some Villa components were substituted in the
experimental benchmark environment.

Full-scale Villa training, GPU performance,
augmentation and production multiworker
integration remain to be validated.

The surface labels originate from M7 predictions.

Ancient text recognition accuracy has not
been evaluated.

## References

- [Vesuvius Challenge](https://scrollprize.org/)
- [Official Villa repository](https://github.com/ScrollPrize/villa)
- [Villa Issue #3213](https://github.com/ScrollPrize/villa/issues/3213)
- [Vesuvius Challenge Data](https://scrollprize.org/data)

## License and attribution

The source code is distributed under the MIT
license included in the archive.

Public metadata, transformations and derived
imagery remain subject to their respective
licensing terms, including CC BY-NC 4.0.

Implementation, testing and documentation
were AI-assisted.

This is an independent research contribution
with no official endorsement.

---

**Gabriele Nassar**  
Independent Research Project  
Vesuvius Challenge | 2026
