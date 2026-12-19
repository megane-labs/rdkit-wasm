# rdkit-wasm

[RDKit](https://github.com/rdkit/rdkit) compiled to WebAssembly with
Emscripten. It is a thin wrapper over an unmodified RDKit release that adds
the RDKit features the official RDKit.js (`@rdkit/rdkit`, MinimalLib) does not
ship: MinimalLib exposes only 2D coordinate generation (`set_new_coords`).

Today the wrapper exposes 3D conformer embedding (ETKDG) with MMFF94/UFF
minimisation. It started as the "embed a flat sketch in 3D" feature of
[megane](https://github.com/megane-labs/megane) Builder (a pure-JS
alternative, openchemlib-js, measured 10–50× slower than RDKit on the same
molecules) and is maintained alongside megane, but nothing in it is specific
to megane. New features are added as further bindings in
`src/rdkit_wasm.cpp`, each following the same string-in / JSON-out
convention, and RDKit itself is upgraded by changing `RDKIT_TAG` in
`scripts/build.sh`.

> Formerly published as `megane-rdkit` (repository `hodakamori/megane-rdkit`).
> The old GitHub URL redirects here; on npm, install `rdkit-wasm` instead.

## Build

Requirements: git, curl, cmake ≥ 3.20, ninja (optional), a host C++ compiler
for Boost's `bootstrap.sh`, Python 3 (emsdk), Node 22+. Eigen headers are
taken from `/usr/include/eigen3` when present (`apt install libeigen3-dev`)
and cloned otherwise.

```bash
bash scripts/build.sh          # deps → rdkit → wrapper → test
bash scripts/build.sh rdkit    # just rebuild the RDKit libraries
bash scripts/build.sh wrapper  # just relink the wrapper into dist/
node test/smoke.mjs
```

The same steps are exposed as npm scripts (`npm run build`, `npm run
build:rdkit`, `npm run build:wrapper`, `npm test`).

Everything the build downloads or compiles lives in `.deps/` (override with
`RDKIT_WASM_DEPS_DIR`), which the CI workflow caches so only the wrapper
relinks on a normal run. Only the RDKit targets the wrapper links (currently
`DistGeomHelpers`, `ForceFieldHelpers`, `FileParsers`, `SmilesParse`) and
their dependencies are compiled; drawing, fingerprints, reactions, InChI,
coordgen and the other externals are switched off, and RDKit's configure-time
downloads (RingDecomposerLib, …) are disabled so the build also works behind
egress policies that block GitHub release archives. A feature that needs
another RDKit library adds its `*_static` target to `step_rdkit` in
`scripts/build.sh`; `CMakeLists.txt` links every static library it finds.

Outputs: `dist/rdkit-wasm.mjs` (Emscripten ES-module glue) and
`dist/rdkit-wasm.wasm`. Neither is committed; the CI workflow
(`.github/workflows/build.yml`) builds them on every pull request and push to
`main` and uploads them as the `rdkit-wasm-<RDKIT_TAG>` artifact.

## Install

```bash
npm install rdkit-wasm
```

The package ships the loader (`index.mjs`, `index.d.ts`) and the built module
(`dist/rdkit-wasm.mjs`, `dist/rdkit-wasm.wasm`). The `.wasm` is fetched at
runtime, so a bundler has to know where it ends up; pass that URL as
`locateFile`. With Vite (and other bundlers that understand
`new URL(..., import.meta.url)`):

```ts
import { loadRDKit } from "rdkit-wasm";

const wasmUrl = new URL("rdkit-wasm/dist/rdkit-wasm.wasm", import.meta.url).href;
const rdkit = await loadRDKit({ locateFile: () => wasmUrl });
```

In Node the module finds the `.wasm` next to itself and `locateFile` is not
needed. The calls are synchronous and `embed` takes tens to hundreds of
milliseconds for drug-sized molecules, so in the browser load and call it
from a Web Worker.

## API

```ts
import { loadRDKit } from "rdkit-wasm";

const rdkit = await loadRDKit({ locateFile: () => wasmUrl });
rdkit.version(); // "2026.03.6"

const { molblocks, energies, converged, forceField, warnings } = rdkit.embed(molfileFromKetcher, {
  numConfs: 1,          // ETKDG conformers to generate
  forceField: "MMFF94s", // "MMFF94s" | "MMFF94" | "UFF" | "none"; MMFF falls back to UFF when untyped
  maxIters: 500,
  randomSeed: 42,       // the loader's default; -1 lets RDKit pick
  embedParams: { useRandomCoords: true }, // any RDKit EmbedParameters override
});
```

`embed` accepts a SMILES or an MDL mol block (auto-detected). Hydrogens are
added before embedding (`addHs: true`) and kept in the output unless
`removeHs: true`. Stereo from wedge bonds in the mol block is honoured by ETKDG
(`enforceChirality`). The result is one V2000 mol block per conformer, which
any MOL parser reads directly.

## Layout

| Path | What it is |
| --- | --- |
| `src/rdkit_wasm.cpp` | The embind wrapper; one `emscripten::function` per feature (`version`, `setVerbose`, `embed`) |
| `CMakeLists.txt` | Links the wrapper against the RDKit static libraries; Emscripten flags live here |
| `scripts/build.sh` | Fetches the toolchain and dependencies, builds RDKit, links the wrapper, runs the smoke test |
| `index.mjs` / `index.d.ts` | The loader and its TypeScript types |
| `test/smoke.mjs` | Loads `dist/`, embeds a few molecules and asserts the geometry is 3D |
| `test/bench.mjs` | Timing harness (nothing asserted) for comparing against RDKit in Python |

This repository is deliberately separate from the applications that use it
(megane among them): the build takes tens of minutes and needs emsdk, Boost and
a C++ compiler that a web application never touches; the artifact is a
versioned binary consumed as a dependency rather than rebuilt; and RDKit's
release cadence is independent of theirs.

## Releasing

Releases are cut by pushing a version tag; `.github/workflows/publish.yml`
builds the module from the pinned toolchain, checks the tarball, publishes
to npm with provenance and attaches the tarball, the `dist/` files and their
`SHA256SUMS` to a GitHub release.

```bash
npm version 0.3.0 --no-git-tag-version     # bump package.json
git commit -am "chore: release 0.3.0"
git tag v0.3.0
git push origin main v0.3.0
```

The tag must equal `v` + the `package.json` version, and the version must not
be on npm yet, or the workflow stops before building. The package follows
semver for the wrapper's own API; the RDKit release it embeds is reported by
`rdkit.version()` and pinned by `RDKIT_TAG` in `scripts/build.sh`.

### CI security

- **No npm token.** Publishing uses npm trusted publishing (OIDC) only:
  npmjs.com → `rdkit-wasm` → Settings → Trusted publishing trusts
  `megane-labs/rdkit-wasm`, workflow `publish.yml`, environment `npm`.
  Provenance is attached automatically.
- **Build where nothing can be published, publish where nothing is built.**
  emsdk, Boost and RDKit are compiled in a job with a read-only token and no
  `id-token: write`; only the packed tarball reaches the publish job, and only
  the release job may write to the repository.
- **No build cache in releases.** `build.yml` caches `.deps` for pull requests
  and `main`; `publish.yml` builds from scratch so nothing a pull request
  wrote can reach a release.
- **Pinned inputs.** Actions are pinned to commit SHAs (Dependabot keeps them
  current), emsdk is cloned at the `EMSDK_VERSION` tag, RDKit, zlib and Eigen
  at their release tags, and the Boost tarball is checked against its
  published SHA-256. Checkouts do not persist credentials.

Repository settings that go with this (Settings → Environments / Rules):
the `npm` environment allows deployments from `v*` tags only, and a tag
ruleset lets only maintainers create `v*` tags.

The first publish of a new package name cannot use trusted publishing (npm
configures it per existing package). Run the workflow by hand
(Actions → publish → Run workflow), download its `release` artifact, publish
the tarball from a maintainer's machine with
`npm publish rdkit-wasm-<version>.tgz --access public`, then configure
trusted publishing for later releases.

## Licensing

The wrapper is BSD-3-Clause (see `LICENSE`), the same licence as RDKit, so
the package and the RDKit code compiled into it are under one set of terms.
`dist/rdkit-wasm.wasm` statically links RDKit (BSD-3-Clause), Boost
(BSL-1.0), zlib (zlib licence) and Eigen (MPL-2.0, header only);
`THIRD_PARTY_LICENSES.md` carries the notices a redistribution of the binary
must keep, RDKit's in full. All of these are compatible with permissive
application licences such as MIT. Open Babel was ruled out for being GPL-2.
