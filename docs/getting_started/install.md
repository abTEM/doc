(getting_started:install)=
# Installation

There are many ways to install the *ab*TEM package, for example conda or pip:

`````{tab-set}

````{tab-item} conda
Install *ab*TEM using conda:
```{code-block}
conda install -c conda-forge abtem
```
(Instructions on how to install miniconda can be found [here](https://docs.conda.io/en/latest/miniconda.html).)
````
````{tab-item} pip
Install *ab*TEM using pip:
```{code-block}
pip install abtem
```

Alternatively, if you have git and want to use unreleased features, you can install directly from GitHub:
```{code-block}
pip install git+https://github.com/abTEM/abTEM
```
````
`````

## Optional dependencies

A few optional Python packages are bundled as pip *extras*, so they can be installed together with *ab*TEM:

- `abtem[gpaw]` installs [hankel](https://hankel.readthedocs.io/) and [sympy](https://www.sympy.org/), the Python-side requirements of the DFT-based features — the form factors for core-loss EELS, and the potential parametrization fitted to an all-electron calculation. GPAW itself is *not* installed by this extra, see below.
- `abtem[extra]` installs [bokeh](https://bokeh.org/), [ipycytoscape](https://ipycytoscape.readthedocs.io/) and the [Dask labextension](https://github.com/dask/dask-labextension), used for the task-graph visualizations and the diagnostics dashboard shown in the [parallelization walkthrough](walkthrough:parallelization).
- `abtem[all]` installs both of the above.

```{code-block}
pip install abtem[all]
```

With conda, install the packages by name instead, for example:

```{code-block}
conda install -c conda-forge hankel sympy bokeh ipycytoscape
```

```{note}
Before version `1.1.0`, the `gpaw` extra was called `core-loss` and installed only `sympy`.
```

The GPU packages ([CuPy](https://cupy.dev/) and, for several GPUs, `dask-cuda`) are not part of `abtem[all]`: their wheels are specific to a CUDA or ROCm version, and on AMD to the GPU. They are installed as described under *GPU* below, on NVIDIA GPUs through the `cuda12` and `cuda13` extras.

### GPAW (not available on Windows)

Some features of *ab*TEM, such as calculating potentials from DFT, require a working installation
of [GPAW](https://wiki.fysik.dtu.dk/gpaw/index.html). See [here](https://wiki.fysik.dtu.dk/gpaw/install.html) for
detailed installation instructions.

`````{tab-set}
````{tab-item} conda
Install GPAW using conda:
```{code-block}
conda install -c conda-forge gpaw
```
````
````{tab-item} pip

Install GPAW using pip:
```{code-block}
pip install gpaw
```
Install the PAW datasets into the folder `<dir>` using this command:
```{code-block}
gpaw install-data <dir>
```
````
`````

The `hankel` and `sympy` packages that the DFT-based features need on top of GPAW itself come from the `abtem[gpaw]` extra above.

### GPU

#### NVIDIA (CUDA)

GPU calculations with *ab*TEM require a working installation of [CuPy](https://cupy.dev/) and compatible hardware.
See [here](https://docs.cupy.dev/en/stable/install.html) for detailed installation instructions.

`````{tab-set}

````{tab-item} conda
Install CuPy using conda:
```{code-block}
conda install -c conda-forge cupy
```
````
````{tab-item} pip
Install *ab*TEM with the extra for your CUDA version:
```{code-block}
pip install "abtem[cuda12]"   # or "abtem[cuda13]"
```
The extra installs CuPy together with the CUDA libraries as pip wheels, so only a recent enough NVIDIA driver is needed, not the CUDA Toolkit. `nvidia-smi` shows the highest CUDA version the driver supports (top right): choose `cuda13` if it shows 13.0 or higher, and `cuda12` if it shows 12.x.

Install only one of the two extras: both install CuPy, and two CuPy packages in one environment conflict. Both extras are for NVIDIA GPUs only.

```{note}
The `cuda12` and `cuda13` extras are new in version `1.1.0`; an older *ab*TEM does not have them, and pip then only warns and installs no CuPy. With an older *ab*TEM, install the same packages directly: `pip install "cupy-cuda12x[ctk]>=14.2.0"` or `pip install "cupy-cuda13x[ctk]>=14.2.0"`.
```
````
`````

To distribute a calculation across **several GPUs** on a node, also install
[`dask-cuda`](https://docs.rapids.ai/api/dask-cuda/stable/install/) (NVIDIA GPUs,
Linux only), matched to your CUDA/RAPIDS version. See
{ref}`Multiple GPUs <walkthrough:parallelization:multigpu>` in the walkthrough.

```{note}
`dask-cuda` pins `dask` and `distributed` to the versions of its own RAPIDS
release, which may not be the versions *ab*TEM was installed with. If pip
insists on downgrading `dask` (or refuses to resolve the environment at all),
install `dask-cuda` without its dependencies and keep the versions you already
have:

    pip install --no-deps dask-cuda

Both packages track `dask` closely, so it is worth checking that a simple
multi-GPU computation runs after installing this way.
```

#### AMD (ROCm, experimental)

*ab*TEM runs on AMD GPUs through CuPy built for [ROCm](https://rocm.docs.amd.com/), on Linux. ROCm support is experimental: it has been tested on the two GPUs in the table below. There is no CuPy wheel for current ROCm releases on PyPI, so CuPy is built from source for your GPU. This needs a ROCm installation with its development headers (HIP and `hipcc`, hipBLAS, hipFFT, hipRAND, hipSPARSE, rocSOLVER, rocThrust, hipCUB) and the Python headers. The build takes 5 to 20 minutes, depending on the number of CPU cores.

Find your GPU's target name (for example `gfx90a` for an MI250X, `gfx1151` for a Radeon 8050S):

```{code-block}
rocminfo | grep -o -m1 'gfx[0-9a-f]*'
```

Then build and install CuPy with that target:

```{code-block}
CUPY_INSTALL_USE_HIP=1 ROCM_HOME=/opt/rocm HCC_AMDGPU_TARGET=gfx1151 \
    pip install --no-cache-dir --no-binary cupy cupy==14.2.0
```

Do not also install the `cuda12` or `cuda13` extra: they install CuPy for NVIDIA GPUs. This command is for ROCm 7, where CuPy 14.1.0 or newer is needed: 14.0.0 builds but fails at run time, and 13.5.1 does not build. On ROCm 6, CuPy 13.5.1 is the tested version.

`--no-cache-dir` matters: pip caches the built wheel by CuPy version, not by GPU target, and would otherwise reuse a wheel built for another GPU. To build for several GPUs, give a comma-separated list (`HCC_AMDGPU_TARGET=gfx90a,gfx1151`). CuPy's own [ROCm notes](https://docs.cupy.dev/en/stable/install.html#building-cupy-for-rocm-from-source) list further build options.

Check that the build has code for your GPU, including the sort kernels that come precompiled:

```{code-block}
python -c "import cupy as cp; print(cp.sort(cp.random.random(1000))[:3])"
```

Tested CuPy versions:

| ROCm | GPU | CuPy | Result |
|---|---|---|---|
| 7.2.4 | Radeon 8050S (gfx1151) | 14.1.0, 14.1.1, 14.2.0 | builds; *ab*TEM's GPU tests pass (charge-density tests not run) |
| 7.2.4 | Radeon 8050S (gfx1151) | 14.0.0 | builds; many kernels fail to compile at run time |
| 7.2.4 | any | 13.5.1 | does not build (`hipblasDatatype_t` was removed in ROCm 7) |
| 6.3.3 | MI250X (gfx90a) | 13.5.1 | builds; *ab*TEM's GPU tests pass |

With these CuPy versions, a Bloch-wave calculation on an AMD GPU that diagonalizes the structure matrix (`solver="eigh"`, and `solver="auto"` below the size at which it takes the band solver) is slower than on the CPU at 1000 beams and above: CuPy's ROCm build solves it with rocSOLVER's QR-iteration eigensolver, which took 9 s for 1000 beams and 193 s for 3000 on an MI250X. *ab*TEM warns once when this happens; run such calculations with `device="cpu"`. A change merged into CuPy's development branch ([cupy/cupy#10513](https://github.com/cupy/cupy/pull/10513)) switches to rocSOLVER's divide-and-conquer eigensolver; with it, the same two sizes took 0.04 s and 0.28 s on the same GPU. The change is scheduled for CuPy 14.3.0, and CuPy releases that include it solve this much faster than the QR iteration.

### Metal on Apple silicon (experimental)

*ab*TEM can run on the GPU of an Apple silicon Mac through their
[Metal API](https://developer.apple.com/metal/), using [PyTorch](https://pytorch.org/) the way it uses CuPy
for CUDA. Metal support is experimental. Operations without a Metal implementation raise an error naming the
operation rather than quietly moving your data back to the CPU, so an unsupported path is visible rather than
merely slow.

Install *ab*TEM with the `mps` extra, which pulls in PyTorch:

```{code-block}
pip install "abtem[mps]"
```

The extra is restricted to macOS on Apple silicon, since Metal exists nowhere else.

Nothing needs enabling: *ab*TEM imports PyTorch the first time the `mps` device is used, so importing *ab*TEM
stays as fast as without it.

You can verify that Metal support is available using the code below:

```python
import torch
assert torch.backends.mps.is_available()

import abtem
wave = abtem.PlaneWave(energy=100e3, gpts=128, sampling=0.05)
assert wave.build(lazy=False).copy_to_device("mps").array.device.type == "mps"
```

Then pass `device="mps"` where you would otherwise pass `"gpu"`:

```python
potential = abtem.Potential(atoms, gpts=512, device="mps")
probe = abtem.Probe(energy=200e3, semiangle_cutoff=20, device="mps")
```

or make Metal the default device, with `abtem.config.set({"device": "mps"})` or in `~/.config/abtem/abtem.yaml`:

```{code-block}
device: mps
```

```{note}
Import *ab*TEM (or PyTorch) before importing `pyfftw` yourself. PyTorch and FFTW each bundle their own copy of
`libomp`, and PyTorch's has to be loaded first; *ab*TEM arranges that when it is imported. If `pyfftw` was
imported earlier, using the `mps` device raises an error explaining this, rather than letting PyTorch crash.
```

#### Double precision

Metal has no `float64`, so with `precision="float32"` the arrays live on the GPU in single precision. With
`precision="float64"`, `device="mps"` instead means *emulated* double precision: the data stay `float64` NumPy
arrays on the host, while the heavy loops run on the GPU in double-float arithmetic (pairs of `float32`),
accurate to about 10⁻¹⁴ relative, as in NumPy's `float64`, rather than the 10⁻⁷ of `float32`:

```python
with abtem.config.set({"device": "mps", "precision": "float64"}):
    potential = abtem.Potential(atoms, gpts=512)
    exit_waves = abtem.PlaneWave(energy=100e3).multislice(potential).compute()
```

Nothing needs enabling, but this path compiles *ab*TEM's own Metal kernels, which needs a PyTorch that has
`torch.mps.compile_shader`; a PyTorch without it raises an error saying so. The multislice (also for
core-loss), the potential and large FFTs run on the GPU. The Fourier-space multislice with tilt axes and
frozen-phonon ensembles is included. Whatever cannot, such as the real-space multislice, runs on the CPU in the
same `float64` and issues a `SlowFFTSizeWarning`. The Bloch-wave method always stays on the CPU, which is faster
there. On an Apple M2, a 512² multislice with 16 probes took 2.9 s instead of 35 s on the CPU in `float64`.
To measure your own machine, run `benchmarks/benchmark_metal_float64.py` from the *ab*TEM repository.

The key `torch.emulate-float64` asks for the same emulation with `device="cpu"`; it does nothing in single
precision. Like any configuration key it is read when the computation runs, so set it around `compute()`, not
only around building the graph.

#### Grid sizes

The automatic grid is the same on every device. Because grid size matters more on Metal, *ab*TEM warns, once per
grid, with a `SlowFFTSizeWarning` when your grid is slow there, and suggests another:

- **In single precision**, Metal's FFT is much faster for powers of two, and degrades sharply on sizes with
  prime factors above 7. A grid of 272 (which is 16 times 17) can be no faster than the CPU, where 256 or 512 runs
  several times faster.
- **In emulated double precision**, powers of two are not faster. Factors of 7 cost 1.3 to 3.6 times more per
  pixel, and sides longer than 2048 take about twice as long; sides with a prime factor above 7 are not run on
  the GPU at all.

Choose `gpts` accordingly, or set `grid.round-to-fast-fft`.

### Development installation

See [our guide to contributing](contributing:clone_and_install) for instructions on a development installation of 
*ab*TEM.