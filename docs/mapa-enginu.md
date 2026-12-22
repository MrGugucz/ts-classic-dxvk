# Mapa enginu

Jádro 64bitové hry je `plugins/GameManagerVC64.dll`. Všechny adresy jsou RVA (posun od začátku knihovny) a platí **jen pro tuto verzi**:

| Údaj | Hodnota |
|---|---|
| `TimeDateStamp` | `0x68f73e30` |
| `SizeOfImage` | `0x27a6000` |
| Obvyklý základ v paměti | `0x180000000` |

Symboly ke knihovně nejsou. Jména tříd pocházejí z RTTI (3 634 tříd). Zápis `cTrida::v5` znamená šestou položku tabulky virtuálních metod (počítáno od nuly), `sub_…` je funkce beze jména. Význam funkcí je odvozený z chování, kde si nejsme jistí, je to napsané.

## Snímek na hlavním vlákně

```text
snímek
├─ cSchedulerModule::v24  aktualizace
│  ├─ skripty Lua (cScriptState) → Call → hledání součásti vozidla
│  ├─ zvuk
│  └─ okna, výběr objektu pod myší (cPick)
└─ cSchedulerModule::v27  kreslení
   ├─ cShadowMapManager::v1            stínové mapy
   ├─ cSceneryManager::v32             scenérie
   ├─ cNetworkRenderer::Network::v10   koleje
   └─ cHeadLightFlareComponent::v1     záblesky světel
```

Podíly času jsou v [vykon.md](vykon.md).

| RVA | Co to je |
|---|---|
| `0x5e97d0` | `cSchedulerModule::v24`, aktualizace |
| `0x5eae40` | `cSchedulerModule::v27`, kreslení; záblesky volá smyčka kolem `0x5eb1bd` |
| `0x95cdf0` | `cLightManager::v40`, slunce a lampy |
| `0x9411d0` | `cNetworkRenderer::Network::v10`, koleje |
| `0xa135c0` | průchod díly kolejí; seznam projde i u částí mimo záběr (`0xa13d63`, `0xa13d90`) |
| `0xd03760` | `cScriptManager::v4`, skripty |
| `0x9c76f0` | `cHeadLightFlareComponent::v1`, záblesky |

## Čas a počítadlo snímků

| Kde | Co to je |
|---|---|
| `0x17007f8` | ukazatel na `cTimeOfDay` (tabulka metod na `0x121e2c8`), dokud není načtená jízda, je nulový |
| `cTimeOfDay` `+0x18` | herní čas, `double`, sekundy od půlnoci |
| `0x60f860` | `cTimeOfDay::v15`, nastavení času: převede `float` na `double` a uloží ho na `+0x18`, nic dalšího nedělá |
| `0x17034cc` | počítadlo snímků, 32 bitů |

Zápis času se projeví hned: hodiny, slunce i osvětlení. Časy v jízdním řádu se nepřepočítají. Adresa se našla podle kódu, který posílá hodnoty 406–408 (hodiny, minuty, sekundy) do `RailDriver64.dll` (`0xd988d8`). Před zápisem je dobré ověřit tabulku metod a uložit jízdu.

## Kreslení scenérie

| RVA | Co to je |
|---|---|
| `0x937cb0` | `cSceneryManager::v32`, zapne řadicí frontu a spustí průchod |
| `0xa06640` | průchod pásem scenérie |
| `0xa061e0` | blízký pás, volaný vždy z `0xa067bd` |
| `0xa063e0` | jeden kruh buněk, pro každou volá `0xa061e0` |
| `0xa06354` | uvnitř `0xa061e0`, volání ořezu záběrem; výsledek 2 = buňka mimo záběr |
| `0xa06879`, `0xa068b3` | výpočet počtu kruhů; přepsáním se dá omezit dohled scenérie bez vlivu na LOD zblízka |
| `0xa049b0` | průchod spojovým seznamem objektů, pro každý zavolá `cSceneryRender::v3` |
| `0x76e177` | uvnitř `cHcSGBoundingSphere::v1`, ořez |
| `0x76ee50` | uvnitř `cHcSGNodeMaterial::v1`, rozhodnutí fronta / přímé kreslení |
| `0x75b780` | nastavení materiálu (správa, materiál, průchod, …) |
| `0x78c3c0` | vložení do řadicí fronty |
| `0x78c5e0` | vykreslení fronty |

Scenérie je v mřížce 64 × 64 buněk po 96 m kolem kamery (`cSceneryManager` `+0x98`). Hra projde buňku kamery a pak kruhy 1 až 31.

Každý objekt projde celý strom při každém průchodu, tedy i pro každou vrstvu stínů:

```text
cSceneryRender::v3 → cGraphicsEngine::v32 → cHcGeometry::v2
  → cHcSGBoundingSphere (viditelnost) → cHcSGNodeLODSelector (LOD)
  → cHcSGNodeMaterial (materiál) → fronta nebo přímé kreslení
```

### Řadicí fronta

- 512 přihrádek od `+0xe8`, klíč dává metoda materiálu na `vtable+0x40`. Záznam nese i ukazatele prvních čtyř textur (`+0x40` až `+0x58`).
- Stejný ukazatel materiálu a průchodu hra přeskočí. Stejný efekt s jiným materiálem nastavuje celý znovu.
- Materiál frontu obejde, když má nastavené `+0x14e`. To platí pro objekty s vlastní texturou a v našem měření to byl jediný důvod obejití.

## Stavy grafiky a D3DX

- Materiály scenérie kreslí `cHcEffectMaterialDx::v2`. Efekt spouští na `0x776330` voláním `ID3DXEffect::Begin(&n, 0)`.
- Příznak 0 znamená, že D3DX při každém `Begin` uloží stav zařízení a při `End` ho obnoví.
- Stavy materiálu hra nastavuje před `BeginPass`, takže stav nastavený v průchodu efektu vyhraje.
- Dalších asi 40 volání `Begin` patří obloze, mrakům, menu a post efektům.

## Entity a rozhraní

Hra se u objektů ptá na rozhraní podle 16bajtového identifikátoru, podobně jako COM.

| RVA | Co to je |
|---|---|
| `0x6f9b00` | `cEntity::v5`, `GetInterface`: projde všechny součásti entity |
| `0x6efaf0` | `cDynamicEntity::v5`, volá `cEntity::v5` |
| `0x6e1260` | vlastník komponenty |

- Seznam součástí entity je mezi ukazateli na `+0x30` a `+0x38`, prochází se lineárně.
- Děti jsou ve dvou vektorech po 16 bajtech: `+0x40..+0x48` a `+0x78..+0x80`.
- Jméno uzlu: ukazatel na `+0xb0`, znaky začínají na `+0x14`.

## `Call` ze skriptů Lua

| RVA | Co to je |
|---|---|
| `0xd0e440` | globální funkce Lua `Call` |
| `0x6f8c50` | `cDynamicEntity::v17`, rozdělí `Jmeno:Metoda` a vyleze na kořen vozidla |
| `0x6faee0` | hledání podle jména do hloubky |
| `0x6fc570` | `cSearch::ScanEntities`, funktor pro děti |
| `0x6fb0d0` | provedení metody na nalezeném uzlu |

Hledání začíná při každém volání znovu od kořene. U každého uzlu vyrobí kopii jména a porovná ji. Když součást neexistuje, projde celý strom a nestane se nic. Jméno `*` znamená všechny uzly.

Hra používá Lua 5.0. Podle textů v knihovně hledá skript nejdřív jako `jméno.out`, pak `jméno.lua`. Ve hře jsme to neověřovali.

## Záblesky světel

`cHeadLightFlareComponent::v1` se na `0x9c781c` každý snímek ptá vlastníka, jestli má reflektor (identifikátor rozhraní na `0x17b2808`). Když nemá, skončí. Samotný dotaz tvořil 8,4 z 10,7 % času, který záblesky braly.

Potom se na `0x9c787e` zeptá reflektoru, jestli svítí (`vtable+0xa0`). Když ne, skončí bez jakékoli změny. Vzdálenost od kamery porovnává až na `0x9c7a86`. Funkce je v tabulce metod na `0x1275bc8`.

## Post efekty

Třída `cHcPostProcessingMaterialDx` má pevná pole bez kontroly mezí. Rozpis je v [limity-enginu.md](limity-enginu.md).

Stíny mají vlastní stránku: [stiny.md](stiny.md).
