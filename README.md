# RailWulkan: lepší grafika a výkon pro Train Simulator Classic

Technické poznámky a přehled postupu. Cíl: hezčí a rychlejší Train Simulator Classic (RailWorks, 64bit) **bez úpravy souborů hry**.

Projekt má dvě části:

1. **`rwzrychleni`**: vlastní `dinput8.dll`, která za běhu odstraňuje zbytečnou práci procesoru v enginu.
2. **Upravené DXVK** (`d3d9.dll`): vlastní stíny, AO, mlha a další efekty místo těch ze hry.

## RailWulkan: uzavřené testování

Mód i s aplikací, která ho nainstaluje, nastaví a zase odebere, nejdřív vyzkouší malá skupina lidí.

- [Stáhnout aplikaci](https://github.com/MrGugucz/RailWulkan/releases/latest) (Windows, chce osobní kód testera)
- [Návod pro testery](docs/navod-pro-testery.md)

Bez kódu aplikace nic nenainstaluje. Pro ostatní bude mód, až testování skončí.

## Dokumentace

| Dokument | Obsah |
|---|---|
| [docs/navod-pro-testery.md](docs/navod-pro-testery.md) | instalace, nastavení a hlášení chyb v uzavřeném testování |
| [PROGRESS.md](PROGRESS.md) | co je hotové, co se dělá a co čeká |
| [docs/volby.md](docs/volby.md) | nastavení pro připravovanou aplikaci: dohledy, stíny, počasí, čas a sezóna |
| [docs/mapa-enginu.md](docs/mapa-enginu.md) | hlavní smyčka, kreslení, entity a skripty, s adresami |
| [docs/vykon.md](docs/vykon.md) | kde hra ztrácí výkon, co pomohlo a co se nevyplatí |
| [docs/kresleni.md](docs/kresleni.md) | jak kreslení objektů přebírá naše DXVK, přesná hloubka |
| [docs/stiny.md](docs/stiny.md) | jak hra kreslí stíny a jak je chceme nahradit |
| [docs/rwzrychleni.md](docs/rwzrychleni.md) | jak funguje naše DLL a jaké má pojistky |
| [docs/limity-enginu.md](docs/limity-enginu.md) | limity shaderů a post efektů |
| [docs/efekty-dx9.md](docs/efekty-dx9.md) | co jsme zkoušeli v DX9 shaderech |
| [docs/dxvk.md](docs/dxvk.md) | plán, sestavení a místa k napojení |
| [docs/mereni.md](docs/mereni.md) | jak měříme a rozebíráme hru bez symbolů |

## Co tu není a nebude

- Soubory, shadery ani výpisy kódu hry. Patří Dovetail Games. Dokumentace popisuje jen chování, adresy a struktury.
- Sestavené DLL, dokud neprojdou zkouškou na jiném počítači.
- Osobní údaje. Cesty na disku, jména a účty jsou nahrazené `****`.

Neoficiální projekt, s Dovetail Games ani s autory DXVK nesouvisí. DXVK má licenci zlib/libpng.
