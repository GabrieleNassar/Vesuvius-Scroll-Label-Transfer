# Vesuvius Scroll Label Transfer

### Memory-efficient cross-frame surface label caching for the Vesuvius Challenge

**Author:** Gabriele Nassar  
**Version:** CP26  
**Status:** Experimental research prototype  
**License:** MIT (code)

---

## Overview

This project explores a memory-efficient approach to
cross-frame surface label transfer for the Vesuvius
Challenge.

It introduces an optional caching extension for Villa's
CrossFrameZarrDataset, designed to reduce repeated
label computation during volumetric CT training.

Binary surface labels are stored using one bit per
voxel while preserving their original values.

## Key results

- 87.5% reduction in binary label storage requirements.
- 8x reduction in cached binary label payload.
- 39.9% lower training time compared with the
  constrained raw-cache baseline.
- Exact agreement with reference training results
  across 18 measured benchmark runs.

## Benchmark results

| Configuration | Label storage | Median time |
|---|---:|---:|
| Raw limited cache | 512 KiB | 2.205 s |
| Raw full cache | 2 MiB | 1.378 s |
| Packed full cache | 256 KiB | 1.326 s |

The benchmark uses eight 64³ CT patches from
PHerc0841 over four training epochs.

Each configuration was evaluated six times using
a CPU-based training loop.

The main performance improvement comes from
avoiding repeated label computation.

## Visual comparison

![Surface label comparison](planes.png)

Comparison between dense reference labels and
transferred surface labels across three scrolls.

The packing benchmark was conducted on PHerc0841.

## Technical features

- Cross-frame surface label transfer
- Lossless binary label packing
- Configurable cache memory budget
- Native C++ implementation
- Nonlinear coordinate transformation
- Regression testing
- Reproducible benchmark workflow

## Download and documentation

- [Source code and technical documentation](Vesuvius_Candidato_26.zip)
- [Complete benchmark results](train26.json)
- [Visual comparison](planes.png)

Download and extract the source archive, then follow
the included README for installation, testing,
benchmark reproduction and Villa integration.

## Limitations

These results come from a controlled CPU benchmark.

Full-scale Villa training, GPU performance and
multiworker integration remain to be validated.

The labels originate from M7 predictions.
Ancient text recognition accuracy has not been
evaluated.

## References

- [Vesuvius Challenge](https://scrollprize.org/)
- [Official Villa repository](https://github.com/ScrollPrize/villa)
- [Villa Issue #3213](https://github.com/ScrollPrize/villa/issues/3213)
- [Vesuvius Challenge Data](https://scrollprize.org/data)

## License and attribution

The source code is distributed under the MIT license
included in the archive.

Derived data and imagery remain subject to their
respective CC BY-NC 4.0 licensing terms.

Implementation, testing and documentation were
AI-assisted.

This is an independent research contribution
with no official endorsement.

---

**Gabriele Nassar**  
Independent Research Project  
Vesuvius Challenge | 2026
