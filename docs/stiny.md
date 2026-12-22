# Stíny ve hře

Rozbor z profilu se stíny na maximu. Adresy platí pro verzi uvedenou v [mapa-enginu.md](mapa-enginu.md).

## Cena

Na maximu **26,5 % hlavního vlákna**, na minimu 0,2 %. Ve hře to bylo 23 → 35–38 FPS.

| Část | Podíl hlavního vlákna |
|---|---|
| scenérie | 20,4 % (průchod 9,6 %, fronta kreslení 10,1 %) |
| koleje | 5,5 % |
| terén | 0,3 % |

## Vrstvy

`cShadowMapManager::v1` (`0x964120`) v každém snímku překreslí všechny vrstvy funkcí `0x968060`, od největší po nejmenší. Střídání vrstev mezi snímky jsme nenašli.

| Tabulka | RVA |
|---|---|
| počet vrstev podle kvality | `0x126e008` |
| rozsahy vrstev (× 2500, nejspíš metry) | `0x126de80`, `0x126df20` |
| co se do vrstvy kreslí | `0x16568e0` |

Bity masky: 1 scenérie, 2 terén, 4 koleje, 8 neurčeno.

Nejvyšší kvalita má 5 vrstev:

| Vrstva | Dosah asi | Obsah |
|---|---|---|
| 1 | 12 m | vše |
| 2 | 25 m | vše |
| 3 | 62 m | vše |
| 4 | 187 m | scenérie, terén, koleje |
| 5 | 750 m | jen terén |

Nejdražší je čtvrtá vrstva, hrubým odhadem až 16 z 26,5 %. Je to horní mez: vzorky jsou po 1 ms a sousední vrstvy se v nich slévají.

## Zbytečná práce

- `cShadowMapManager::v6` (`0x9632d0`) pozná objekt, který už celý pokryla menší vrstva. U scenérie se ale ptá až `cHcSGBoundingSphere::v1`, tedy po většině přípravy.
- Koleje (`0xa135c0`) výsledek použijí jen pro vedlejší příznak. Kolejnice se kreslí i tam, kde už jsou v menší vrstvě.
- Seznam úseků kolejí se prochází i pro neviditelné úseky. Přeskočit ho nejde jen tak, průchod má vedlejší účinky.

## Možné úpravy herních stínů

Nic z toho není vyzkoušené. Odložili jsme je kvůli vlastním stínům v DXVK.

1. Zahazovat pokryté objekty hned na začátku. Obraz by se neměl změnit.
2. Překreslovat čtvrtou vrstvu jen každý druhý snímek. Musela by se zachovat mapa i její matice a při rychlém otočení ji překreslit hned.

## Vlastní stíny v DXVK

DXVK vidí každé vykreslení: geometrii, matice v konstantách shaderu i textury. Plán:

1. zachytit kreslení a poznat modely a jejich polohy ve světě;
2. pamatovat si nehybné objekty mezi snímky;
3. vykreslit z nich vlastní stínovou mapu mimo hlavní vlákno hry;
4. použít ji místo herní, která zůstane na minimu.

Co bude těžké:

- **Objekty mimo záběr.** Hra je nekreslí, ale jejich stín do záběru padat může.
- **Pohyblivé věci.** Vlaky se nesmí zapamatovat na staré poloze.
- **Listí a ploty.** Stín potřebuje i průhlednost textury.
- **LOD a načítání krajiny.** Zapamatovaný objekt musí zmizet spolu s tím ve hře.
