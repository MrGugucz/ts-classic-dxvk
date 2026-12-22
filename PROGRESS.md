# Přehled postupu

Stav k 22. 12. 2026.

`[x]` hotovo a ověřené, `[ ]` čeká nebo je rozdělané, ~~přeškrtnuté~~ zamítnuto.

## Právě teď: vlastní DXVK

Pořadí: nejdřív technika (stíny, vzdálená krajina), aby se chyby hledaly najednou, a až potom vzhled.

### Technika

- [x] Záloha dosavadních DX9 efektů, ve hře jsou zase originální shadery
- [x] Sestavit DXVK 3.1.1 beze změn. Mimo hru je obraz na pixel stejný, ve hře vypadá jako originál.
- [x] Výchozí měření s originálními shadery: 40–43 FPS, grafika v průměru na 44 %
- [ ] Totéž s naším DX9 AO. Hlášený propad 35 → 20 FPS zatím nemá vysvětlení.
- [x] Zachytit kreslení: modely, polohy, textury, shadery. Jeden snímek má asi 11 000 kreslení.
- [x] Zkušební stínová mapa ze zachycených modelů, počítaná mimo hru: ve čtyřech pohledech chybí nejvýš 0,06 % stínů
- [x] Průhledné textury ve stínech: listí a zábradlí
- [ ] Těžší případ: nízké slunce a vysoký předmět celý za kamerou
- [ ] **Rozdělané:** Stínová mapa přímo v DXVK na grafice. Na přehraných snímcích se obraz od herního liší v 0,04–0,32 % pixelů, v hustém lese v 1,37 %. První zkouška ve hře v Chebu přidala asi 4 FPS. Chybějící stíny řídkých stromů a bran nad kolejemi jsou opravené, ve hře zatím neověřené. Zbývá jedoucí vlak a kabina
- [ ] Stíny navíc proti hře: stromy v dálce, zeleň otočená ke kameře, trolejové dráty, dvakrát jemnější mapa. Hotové na přehraných snímcích, zbývá ověřit ve hře a na jiné trati
- [x] Hra při našich stínech nepřipravuje svoje: asi o 5 ms kratší snímek. Vlastní stíny jsou teď stejně rychlé jako herní
- [x] Tma v tunelech: díly kolejí stíní z obou stran, vlaky a terén podle herního seznamu
- [x] Problikávání světla v kabině a kolísání FPS za jízdy: opravy nasazené, ve hře bez potíží (časy snímků za jízdy neměřené)
- [ ] Vlastní stíny i pro nižší nastavení stínů (jiný počet vrstev)
- [ ] Delší stíny kolejnic: ověřit s jemnější mapou
- [ ] Propojit DXVK s `rwzrychleni`: slunce, lampy, vlaky a objekty mimo záběr
- [ ] Vzdálená krajina: blízko kreslí dál hra, dál (zkusmo od 400 m) my, hromadně a s vlastními LOD
  - Změřeno: bez scenérie za 430 m je snímek o 3,3 ms kratší (57 → 71 FPS), za 910 m o 1,8 ms. Je to horní mez, naše kreslení z ní část spotřebuje. Na pomalém místě (velké nádraží z kabiny) 30,5 → 36,5 a 33 FPS
  - [x] Polohy scenérie z tratě mimo hru: trať Ústí nad Labem – Cheb, 121 297 objektů za 18 s. 99,9 % zeleně stojí do 2,5 km od kolejí.
  - [ ] Najít v kódu hry, kde se rozhoduje o viditelnosti a LOD, a přeskočit tam vzdálené věci. Posuvník dohledu nechat nahoře, jinak se zhorší i LOD zblízka.
  - [ ] Zkouška jen se vzdálenými stromy: stejné světlo, mlha a noc, plynulý přechod, změřit FPS
  - [ ] Domy a ostatní nehybná scenérie. Vlaky, postavy, návěstidla a světla zůstanou hře.
  - [ ] Stromy za hranicí dohledu hry (asi 2,5 km)
  - [ ] Lesy tam, kde je autor tratě nepostavil, z mapových podkladů

### Vzhled

- [ ] Vlastní měkké stíny
- [ ] AO v plném rozlišení, skládané z více snímků
- [ ] Mlha osvětlená lampami
- [ ] Napodobené PBR: výška, normály a lesklost odhadnuté z textur ([návrh](docs/dxvk.md#napodobené-pbr)). Až po stínech a AO.
- [ ] Další efekty: bloom, expozice, odrazy, vyhlazování hran

### Nakonec

- [ ] Balíček a zkouška na jiném počítači

## Výkon procesoru (`rwzrychleni`)

- [x] Profil hry: brzdí ji jedno jádro procesoru
- [x] Rychlejší volání `Call` ze skriptů vozidel: 35–36 → 36–40 FPS
- [x] Materiály bez zbytečného ukládání stavu grafiky: 41–42 → 47–48 FPS
- [x] Levnější záblesky světel (Headlight Flares): 39 → 41 FPS
- [x] Záblesky na dlouhých tratích: přes 12 000 světel přeteklo paměť s 8 192 místy. Po zvětšení 5,4 → 3,85 ms na snímek
- [x] Zhasnutá světla kontrolovat jen jednou za 8 snímků: 1,9 ms na snímek na dlouhé trati
- [x] Rozsvícení a zhasnutí reflektoru ověřené ve hře v noci
- [x] Rozbor scenérie. ~~Řazení podle materiálů~~ by dalo asi 1 FPS, nevyplatí se.
- [x] Rozbor stínů: na maximu asi 26 % hlavního vlákna
- [ ] Zkontrolovat zrychlení materiálů ve dne, v dešti, v mlze a na dalších tratích
- [x] `bez_stavu`: ve dne bylo slunce bílý čtverec. Opraveno a ověřeno ve hře
- [ ] Levnější herní stíny. Odloženo, nahradí je vlastní stíny v DXVK.
- [ ] Víc jader pro procházení scenérie
- [ ] Ověřit na jiné verzi hry a jiném počítači

FPS jsou z různých míst a nastavení, takže se nedají sčítat ani porovnávat mezi řádky.

## DX9 efekty (odložené)

Nahradí je DXVK. Co se povedlo a co ne, slouží jako zadání pro nové efekty.

- [x] Barvy a bloom bez ztráty sytosti
- [x] Lampy a reflektory bez skákání jasu
- [x] Světlo v mlze podle počasí a denní doby
- [x] Měkčí stíny slunce
- [ ] **Rozdělané:** AO: při některých pohledech problikává a v menším rozlišení vypadá špatně
- [ ] **Rozdělané:** Spojené světlo lamp: občas zhasne
- [ ] Pruhované stíny v mlze
- [ ] Malá světla v dálce zhasínají
- [ ] Plynulé přepínání LOD
