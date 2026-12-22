# Vlastní DXVK

## Proč

- Efekty nesvazují [limity enginu](limity-enginu.md).
- Data ze hry se předají přímo, bez pruhů schovaných v obraze.
- [Vlastní stíny](stiny.md) můžou běžet mimo přetížené hlavní vlákno.
- Soubory hry zůstanou původní.

## Pravidla

- Žádné upravené soubory hry. Když je potřeba jiný shader, vymění ho DXVK za běhu podle otisku původního bajtkódu. Neznámý otisk znamená originál.
- Balíček obsahuje jen vlastní kód a DXVK s jeho licencí, označené jako upravená verze.
- Nic natvrdo pro jeden počítač, jednu grafiku nebo jedno rozlišení. Chybějící rozšíření Vulkanu efekt vypne, hru neshodí.
- Všechno vypnuté znamená stejný obraz jako s původním DXVK.
- Instalace zkopírováním, odinstalace smazáním.

## Sestavení

Základ je DXVK `v3.1.1`. Hra potřebuje jen 64bitové `d3d9.dll`. Sestavujeme na Windows pomocí llvm-mingw, glslang, Meson a Ninja:

```bash
git clone --branch v3.1.1 --recurse-submodules https://github.com/doitsujin/dxvk
meson setup build dxvk --cross-file dxvk/build-win64.txt --buildtype release \
  -Denable_dxgi=false -Denable_d3d8=false -Denable_d3d10=false -Denable_d3d11=false
ninja -C build
x86_64-w64-mingw32-strip -o d3d9.dll build/src/d3d9/d3d9.dll
```

Výsledek závisí jen na systémových knihovnách. Ve zkušební scéně kreslí v noci i ve dne na pixel stejně jako předchozí sestavení. Ve hře běží a obraz vypadá stejně jako bez úprav.

## Zachycení snímku

Naše verze umí na povel zapsat celý snímek: každé kreslení se stavem, konstantami shaderů, texturami a použitou geometrií. Bez složky `rw_zachyt` vedle hry je vypnuté.

Co se z toho dá poznat:

- **Stínová mapa:** cíl R32F 5120 × 1024, vrstva podle výřezu.
- **Scéna:** kreslení do čtyř cílů najednou.
- **Kamera:** bajtkód shaderů obsahuje jména konstant, takže se dají najít `View`, `ViewProj` i `WorldView`. Poloha modelu ve světě je `inv(View) · WorldView`.
- **Slunce:** stejný model je ve scéně i ve stínové mapě. Z obou poloh vyjde matice vrstvy.

## Kde se napojit

Vše v `src/d3d9/d3d9_device.cpp`, řádky platí pro `v3.1.1`:

| Funkce | Řádek | K čemu |
|---|---|---|
| `Present` | 539 | konec snímku |
| `SetRenderTarget` | 1638 | rozpoznání G-bufferu, stínů a post efektů |
| `Clear` | 1895 | začátky průchodů |
| `DrawPrimitive` | 3023 | kreslení bez indexů |
| `DrawIndexedPrimitive` | 3072 | kreslení modelů |
| `CreateVertexShader` | 3523 | otisk vertex shaderu |
| `SetVertexShaderConstantF` | 3605 | matice a polohy |
| `CreatePixelShader` | 3882 | otisk pixel shaderu |
| `PrepareDraw` | 7365 | úplný stav těsně před kreslením |
| `CreateShaderModule` | 7893 | výměna shaderu podle otisku |

## Co jde nahradit

- **Samo DXVK:** stíny, AO, osvětlení, objemová mlha, bloom, barvy, odrazy, vyhlazování hran, hloubka ostrosti.
- **S daty z `rwzrychleni`:** objekty mimo záběr, plynulé LOD, déšť a 3D počasí.
- **Nejde:** modely, textury a logika hry.

Je to výčet možností, zatím nic z toho není v DXVK vyzkoušené.

## Napodobené PBR

Nápad, zatím nic hotového. Přijde na řadu po stínech a AO.

DXVK vidí obsah textur i shader, který je kreslí. Může k nim tedy doplnit mapy, které hra nemá, bez zásahu do jejích souborů:

1. **Výška** odhadnutá ze světlosti textury.
2. **Normály** spočítané z výšky. Materiály, které už vlastní normálovou mapu mají, si ji nechají.
3. **Lesklost** podle typu materiálu a textury: kolejnice a lak lesklé, beton a štěrk matné.
4. **Osvětlení** sluncem a lampami novějším modelem, lesklé plochy odrážejí oblohu.
5. **Parallax** zblízka na štěrku a dlažbě.

Kde to má smysl: štěrk, nástupiště, silnice, cihly, pražce, kolejnice, lak vozidel. Vynechat stromy, trávu, cedule a postavy.

Rizika:

- Barva není výška. Skvrna od oleje by byla díra, nápis by vystupoval a stín namalovaný v textuře by vypadal jako prohlubeň.
- Lesklost se z textury spolehlivě nepozná.
- Příliš silný efekt vypadá jako plast.
- Další mapy zaberou paměť grafiky, takže jen pro blízké a velké plochy.

První zkouška: štěrk a nástupiště na zachyceném snímku, porovnání před a po mimo hru.
