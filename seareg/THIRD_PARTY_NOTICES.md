# Third-party components

## SIMBA peak–motif scanner

SEAReg's `scanners/scan_for_kmers_motifs` adapts
[SIMBA's R scanner](https://github.com/pinellolab/simba/blob/7b25fd089873aba9580f9923f2e412d375de9a46/R_scripts/scan_for_kmers_motifs.R) by Huidong Chen (Pinello Lab).
SEAReg uses JASPAR 2024 and adds motif score weighting and edge filtering.
The SIMBA-derived portions retain the original copyright notice, conditions,
and disclaimer in [`scanners/SIMBA_LICENSE`](scanners/SIMBA_LICENSE).
The [upstream BSD 3-Clause license](https://github.com/pinellolab/simba/blob/7b25fd089873aba9580f9923f2e412d375de9a46/LICENSE) applies to those portions.

## NVIDIA CUDA Toolkit ptxas 11.8.89

SEAReg includes NVIDIA Corporation's unmodified Linux x86_64 `ptxas` executable
at `_compiler/cuda11/ptxas` for the optional CUDA 11 scoring path. This NVIDIA
component is distributed under the separate NVIDIA CUDA Toolkit End User
License Agreement, including its supplement and third-party notices. It is
not covered by SEAReg's MIT license.

The complete terms supplied with NVIDIA's official CUDA 11.8 archive are
included at [`_compiler/cuda11/LICENSE`](_compiler/cuda11/LICENSE).
The corresponding official documentation is the
[CUDA Toolkit 11.8 EULA](https://docs.nvidia.com/cuda/archive/11.8.0/eula/index.html).

The bundled executable is 19,369,040 bytes with SHA-256
`c0ad17863f2b18bba806c39381977df75ff5f255855ddaed44f0e7206dc69166`.
Its contents match `bin/ptxas` in NVIDIA's official
[`cuda_nvcc-linux-x86_64-11.8.89-archive.tar.xz`](https://developer.download.nvidia.com/compute/cuda/redist/cuda_nvcc/linux-x86_64/cuda_nvcc-linux-x86_64-11.8.89-archive.tar.xz).
NVIDIA publishes the archive's checksum in the
[CUDA 11.8 redistribution manifest](https://developer.download.nvidia.com/compute/cuda/redist/redistrib_11.8.0.json).
Component, archive, binary and license identities are recorded in
[`_compiler/cuda11/provenance.json`](_compiler/cuda11/provenance.json).
