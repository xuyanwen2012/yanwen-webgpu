# yanwen-webgpu

WebGPU compute experiments in plain HTML files: matrix multiplication in WGSL with half-precision floats (`shader-f16`) and
with subgroup matrices, the WebGPU name for cooperative matrices.

Each page is one self-contained experiment. Open it, and it prints its result in the page.

## Run

You need Python 3.13 or newer, and Chrome. The subgroup matrix pages also need a GPU and driver that offer
`chromium-experimental-subgroup-matrix`, and Chrome started with its experimental WebGPU features:

```sh
python main.py                          # serves the pages at http://localhost:8001

google-chrome http://localhost:8001 --enable-unsafe-webgpu --enable-webgpu-developer-features
```

The [justfile](justfile) has the same commands, and one with the extra flags for an Intel Arc B580 on Linux.

The extension is experimental. Its name and its functions may change with a Chrome release, and then these pages have to follow.

## Pages

| Page | What it does | Matrix | Subgroup tile (M×N×K) | Compared with the CPU |
|---|---|---|---|---|
| `main.html` | Says whether the GPU supports `shader-f16` | | | |
| `hello_world.html` | Requests a GPU device, then runs CPU workers on shared memory | | | |
| `f16.html` | Multiplies matrices with f16, without subgroup matrices | 1024×1024 | | yes |
| `subgroup.html` | The smallest subgroup matrix example | 8×8 | 8×8×8 | prints both |
| `subgroup_tiled.html` | Several tiles make one matrix | 16×16 | 8×8×8 | yes |
| `subgroup_tiled_smem.html` | Tiles read from workgroup shared memory | 1024×1024 | 8×8×8 | yes |
| `subgroup_tiled_smem_generic.html` | The same, with loops instead of fixed tiles | 1024×1024 | 8×8×8 | yes |
| `subgroup_b580.html` | One tile in the shape of the Intel Arc B580 | 8×16 | 8×16×16 | no |
| `subgroup_tyler_macos.html` | A larger tiled kernel, set up for Apple GPUs | 2048×2048 | 8×8×8 | no |
| `subgroup_tyler_one_to_one.html` | The same kernel, set up for subgroups of 32 | 2048×2048 | 8×16×16 | no |

A tile shape works only on a GPU that offers it. The 8×8×8 pages are for Apple GPUs; to try another GPU, change the `SUB_M`,
`SUB_N` and `SUB_K` constants at the top of a page.

## Server

`main.py` only uses the Python standard library. It sends the headers that `SharedArrayBuffer` needs, which `hello_world.html`
uses. It serves every file of the directory, so keep it on `localhost` unless you trust the network.

## License

[MIT](LICENSE)
