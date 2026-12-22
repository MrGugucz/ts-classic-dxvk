# Výkon

Měřeno vzorkováním procesoru, postup je v [mereni.md](mereni.md). Sestava: Ryzen 7 5800X, RTX 3060 Ti, 2560×1440, DXVK 3.1.1. Místo: velké nádraží v noci.

## Hlavní závěr

**Hlavní vlákno běží na 99,5 % jednoho jádra a grafika na něj čeká.** Ostatní vlákna hry skoro stojí. Vykreslovací vlákno DXVK bere asi 17 % jádra a nebrzdí.

- `-threads 16` hlavní smyčku nerozdělí.
- Vytížení grafiky bylo 33 až 59 %.
- D3DX a d3d9 dohromady tvoří asi 17 % hlavního vlákna. I kdyby zmizely úplně, FPS by stouplo jen asi 1,2×.

## Co pomohlo

| Úprava | Podíl před úpravou | Výsledek ve hře |
|---|---|---|
| Stíny z maxima na minimum | 26,5 % | 23 → 35–38 FPS |
| Headlight Flares vypnuté | 10,7 % | 36 → 40 FPS |
| Paměť pro `Call` | 15 % | 35–36 → 36–40 FPS, 11 100 → 2 520 taktů na volání |
| `Begin` bez ukládání stavu | asi 8 % | 41–42 → 47–48 FPS |
| Paměť pro Headlight Flares | 10,7 % | 39 → 41 FPS, záblesky přitom zůstanou zapnuté |

Řádky pocházejí z různých měření, takže se nesčítají.

## Výchozí stav pro DXVK

Vlastní sestavení DXVK beze změn, originální shadery, `rwzrychleni` zapnuté, stejné nádraží, 46 sekund na místě:

| FPS | Vytížení grafiky | Takt grafiky | Příkon |
|---|---|---|---|
| 40–43 | průměr 44 %, nejvýš 62 % | 1 950 MHz | 125 W |

Pro efekty v DXVK tedy na grafice zbývá místo, dokud nepřidají práci hlavnímu vláknu.

## Kam jde čas

Stíny na minimu, bez našich úprav:

| Část | Podíl hlavního vlákna |
|---|---|
| kreslení celkem | 62,6 % |
| scenérie | 33,6 % (procházení stromu 17,8 %, odesílání 14,5 %) |
| koleje | 11,1 % |
| záblesky světel | 10,7 % |
| aktualizace celkem | 29,7 % |
| skripty Lua | 17 % |
| okna | 4,2 % |
| zvuk | 2,7 % |

### Volání D3DX a d3d9

| Volání | Podíl |
|---|---|
| `BeginPass` | 2,9 % |
| `End` | 2,2 % |
| `DrawIndexedPrimitive` | 2,1 % |
| `CommitChanges` | 2,0 % |
| `Begin` | 1,9 % |
| `SetStreamSource` | 0,9 % |

V hustší scéně vyrostly `End` na 5,1 %, `BeginPass` na 4,4 % a `Begin` na 4,2 %.

### Skripty vozidel

U jedné složité lokomotivy jsme naměřili asi **60 000 volání `Call` za sekundu**. Zhruba 23 % z nich hledalo součást, která ve vozidle není, a pokaždé prošlo celý strom.

## Co se nevyplatí

**Řazení scenérie podle materiálů.** Zkusili jsme ho nejdřív spočítat, bez zásahu do kreslení:

| Pohled | Průchod scenérií | Nastavení mimo frontu | Změn materiálu |
|---|---|---|---|
| kabina, 42 FPS | 7,5 ms | 1,15 ms | 1 680, z toho 1 117 různých |
| venku, 46 FPS | 5,0–5,2 ms | 0,04 ms | 38–41 |

Úspora by byla nejvýš 0,4 ms, tedy asi 1 FPS. Zbytek průchodu je rozptýlený mezi viditelnost, LOD a příkazy ke kreslení.

## Otevřené otázky

- S našimi DX9 efekty včetně AO jsme viděli asi 20 FPS, bez nich asi 35, přitom grafika hlásila nejvýš 40 %. Příčinu neznáme.
- Procházení stromu scenérie by teoreticky šlo rozdělit na víc jader. Skripty Lua ne, sahají přímo do enginu.

## Dlouhá trať a terén

Domněnka: na dlouhé trati je málo FPS, protože hra drží terén celé trati (4 706 dílků po 1 km). Měření hlavního vlákna na velkém nádraží (29,6 FPS, 33,8 ms na snímek) ji nepotvrdilo:

| Část | Čas na snímek |
|---|---|
| scenérie | 8,4 ms |
| záblesky světel | 5,4 ms |
| skripty | 4,3 ms |
| slunce a vlastní stíny | 3,9 ms |
| koleje | 3,4 ms |
| **terén** | **0,9 ms** |

Vzdálený terén se kreslí desítky kilometrů daleko, je to ale jen 110–266 kreslení na snímek.
