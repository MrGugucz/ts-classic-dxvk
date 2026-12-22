# Lepší grafika a výkon pro Train Simulator Classic

Soukromý přehled postupu. Cíl: hezčí a rychlejší Train Simulator Classic (RailWorks, 64bit) **bez úpravy souborů hry**.

Projekt má dvě části:

1. **`rwzrychleni`**: vlastní `dinput8.dll`, která za běhu odstraňuje zbytečnou práci procesoru v enginu.
2. **Upravené DXVK** (`d3d9.dll`): vlastní stíny, AO, mlha a další efekty místo těch ze hry.

| Dokument | Obsah |
|---|---|
| [PROGRESS.md](PROGRESS.md) | co je hotové, co se dělá a co čeká |
| [docs/vykon.md](docs/vykon.md) | kde hra ztrácí výkon a co pomohlo |
| [docs/limity-enginu.md](docs/limity-enginu.md) | limity shaderů a post efektů, na které jsme narazili |
| [docs/dxvk.md](docs/dxvk.md) | plán vlastního DXVK a pravidla pro šíření |

## Co tu není a nebude

- Soubory, shadery ani jiný kód hry. Patří Dovetail Games.
- Sestavené DLL, dokud neprojdou zkouškou na jiném počítači.
- Osobní údaje. Cesty na disku, jména a účty jsou nahrazené `****`.

Neoficiální projekt, s Dovetail Games ani s autory DXVK nesouvisí. DXVK má licenci zlib/libpng.
