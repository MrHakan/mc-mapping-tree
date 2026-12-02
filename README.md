# Mapping Tree

A web browser for the Minecraft Java Edition 1.21.11 code base: search any class, read its fields and method signatures, and see which other classes use it, with readable (unobfuscated) names.

[![Live demo](https://img.shields.io/badge/live%20demo-mrhakan.github.io%2Fmc--mapping--tree-22c55e?style=for-the-badge&logo=githubpages&logoColor=white)](https://mrhakan.github.io/mc-mapping-tree/)
![React](https://img.shields.io/badge/react-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)

![Class page for net.minecraft.world.phys.Vec3 with members and usages](docs/screenshot.webp)

Useful for mod and plugin developers who want to look up where something lives in
Minecraft's code without opening a decompiler.

## Features

- **Search** across about 10,300 indexed classes and interfaces (open it anywhere with `Ctrl + K`)
- **Package browser** for the `net.minecraft` and `com.mojang` package trees
- **Class pages** with every field and method signature (generics included) and the class structure
- **Usages**: the list of classes that reference the current class, built from bytecode references
- Breadcrumb navigation between packages and classes

## How it works

1. `1.21.11_unobfuscated/` holds the extracted contents of the unobfuscated Minecraft 1.21.11 JAR.
2. `scripts/index-codebase.js` runs `javap -p -c -s` on every `.class` file (4 at a time), parses
   members and the classes each one references, and writes:
   - `public/data/search_index.json` - name, package and type of every class
   - `public/data/package_tree.json` - the package hierarchy
   - `public/data/classes/<package>/<Class>.json` - members and usages per class
3. The React app (Vite, Tailwind CSS, React Router) loads these JSON files on demand. There is no backend.

The generated data is committed, so you only need to re-index when the source classes change.

## Run locally

Requirements: Node.js 20+ (Java with `javap` only if you re-index).

```bash
git clone https://github.com/MrHakan/mc-mapping-tree.git
cd mc-mapping-tree
npm ci
npm run dev
```

The checkout is large (about 210 MB on disk) because it contains the class files and the generated index.

Other scripts:

```bash
node scripts/index-codebase.js   # rebuild public/data from 1.21.11_unobfuscated/
npm run build                    # production build into dist/
npm run preview                  # serve the production build
npm run lint                     # ESLint
```

## Deployment

`.github/workflows/deploy.yml` runs `npm ci` and `npm run build` and publishes `dist/` to GitHub
Pages on every push to `main`. The Vite `base` is `/mc-mapping-tree/`.

## Project structure

```text
src/
  components/   Layout, PackageBrowser, SearchBar
  pages/        HomePage, PackagePage, ClassPage
  App.jsx       routes
scripts/
  index-codebase.js   javap-based indexer
public/data/          generated JSON index
1.21.11_unobfuscated/ Minecraft 1.21.11 class files and assets (input for the indexer)
```

## Disclaimer

Not an official Minecraft product and not affiliated with Mojang Studios or Microsoft.
Minecraft code and assets belong to Mojang.

## License

The viewer code is MIT. See [LICENSE](LICENSE).
