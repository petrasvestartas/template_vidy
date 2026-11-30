# template_vidy

The Vidy pavilion: origami shells of plates with their node joints. A template of [wood](https://github.com/petrasvestartas/wood), the timber joinery library: its code
lives here, its documentation in wood's docs: [Vidy](https://petrasvestartas.github.io/wood/templates_vidy.html).

## Build and run on its own

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel 6
ctest --test-dir build -C Release --output-on-failure
./build/templates_vidy_1_main_mesh
```

On Windows with Visual Studio the programs are `build\Release\<name>.exe`. They write their scenes to wood's
`data/output/pb/`, which the viewer opens. wood comes from `WOOD_LOCAL` (cache or environment), else `../wood` beside this checkout, else a clone of wood main;
laika_cpp from wood's own rules (`LAIKA_CPP_LOCAL`, a checkout beside wood, or a clone).
It builds on [template_folding_flat](https://github.com/petrasvestartas/template_folding_flat): `../template_<name>` beside this checkout when it is there, else a clone of its main.

## Inside wood

wood holds this repository as the submodule `templates/vidy` and builds it with everything else:

```bash
git clone --recursive https://github.com/petrasvestartas/wood.git
cd wood
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target templates_vidy_1_main_mesh --parallel 6 && ./build/templates_vidy_1_main_mesh
```

## Layout

The paths are wood's, so a header is included the same way in both builds (`#include "src/templates/vidy/...`):

- `src/templates/vidy/`: the template's classes, guides and their sources
- `examples/`: one program per docs case, `templates_<family>_<n>_<name>.cpp`
- `tests/`: the template's tests, run by ctest

The house style, the class constructor pattern and the floor pattern every template follows are wood's
[CLAUDE.md](https://github.com/petrasvestartas/wood/blob/main/CLAUDE.md).
