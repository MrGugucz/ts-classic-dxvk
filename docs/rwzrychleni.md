# `rwzrychleni`

Vlastní `dinput8.dll` ve složce hry. Hra si ji načte místo systémové, knihovna předá všechna volání dál a v paměti běžící hry upraví pár míst. **Soubory hry se nemění.**

## Pojistky

- Porovná `TimeDateStamp`, `SizeOfImage` a bajty na všech místech, která používá. Když něco nesedí, nezapojí nic.
- Každá úprava má přepínač v `rwzrychleni.ini` a jde měnit za běhu hry.
- Paměti pracují jen na hlavním vlákně, jiná vlákna jdou původní cestou.
- Část odpovědí se pravidelně počítá i původním způsobem a porovnává. Neshody jdou do logu, ve hře jich bylo zatím 0.

## Vypínače prvních úprav

Nastavení pro uživatele popisují [volby pro aplikaci](volby.md).

| Volba | Hodnoty |
|---|---|
| `call_pamet` | 0 vypnuto, 1 jen sleduje a porovnává, 2 zrychluje |
| `bez_stavu` | 0 původní, 1 neukládá stav, 2 neukládá jen shadery a samplery |
| `svetla` | 0 vypnuto, 1 sleduje, 2 zrychluje |
| `scenerie` | 1 zapne počítadlo změn materiálu, kreslení nemění |

Vyzkoušené nastavení: `call_pamet=2`, `bez_stavu=1`, `svetla=2`, `scenerie=0`.

## Paměť pro `Call`

Klíč je trojice kořen vozidla, jméno a metoda. Ukládá se **cesta** od kořene k uzlu, ne jen ukazatel.

1. Při dalším volání se cesta projde po živých datech a ověří se každý krok i jméno uzlu.
2. Když sedí, metoda se provede rovnou.
3. Když nesedí, proběhne původní hledání a záznam se obnoví.

Pamatují se i prázdné výsledky. Ty hlídá otisk kořene: tabulka metod, jméno a začátky seznamů dětí. Každý 256. zásah projde i původním hledáním, u prázdných výsledků každý 32.

**Známé omezení:** když se ve vozidle objeví druhá součást se stejným jménem dřív ve stromu, může do další kontroly odpovídat ta původní. Ve hře se to nestalo.

## Paměť pro záblesky

Klíč je vlastník záblesku. Zásah platí jen tehdy, když se nezměnil začátek ani konec jeho seznamu součástí. Každý 64. zásah se ověří celým hledáním.

Hra se ptá na záblesky všech vozidel na trati, ne jen těch v okolí. Na dlouhé trati jich bylo přes 12 000 na snímek, původních 8 192 míst přetékalo a 57 % dotazů se hledalo znovu. Paměť má teď 65 536 míst. Test mimo hru:

| Světel | Bez paměti | 8 192 míst | 65 536 míst |
|---|---|---|---|
| 7 000 | 0,5 ms | 0,23 ms | 0,13 ms |
| 12 345 | 2,2–3,2 ms | 2,45 ms | 0,27 ms |
| 30 000 | 8,5–9,0 ms | 12,2 ms | 1,35 ms |

Ve hře na stejném místě: znovu hledáno 0 %, světla 5,4 → 3,85 ms na snímek. Celkem 29,6 → 34,8 FPS, ale část rozdílu dělají skripty a nové spuštění hry.

Zhasnutá světla se navíc kontrolují jen jednou za 8 snímků (`svetla_po=8`, 1 = původní chování, mění se za běhu). Světlo, které svítilo v posledních 300 snímcích, se kontroluje pořád, takže rozsvícení se zpozdí nejvýš o 7 snímků. Střídáním za běhu na jednom místě: 29,4 → 27,6 ms na snímek (34,0 → 36,3 FPS). Z 12 300 světel jich hra 2 800 hlásí jako svítící i v poledne, zbylá cena je hlavně v nich.

Záblesky dál, než je jejich dosah, hra zahodí až po všech dotazech. `svetla_daleko=1` si po kontrole pamatuje, o kolik je záblesk za hranicí, a ptá se znovu, až když tu vzdálenost mohla dohnat kamera (měří se každý snímek, i skok) nebo světlo samo (počítá se 8 m na snímek), nejdéle za 64 snímků. Zkouška mimo hru: vynechá se 93 % dotazů a nechybí ani jeden záblesk. Ve hře na jednom místě ušetří 1,8 ms na snímek.

**Známé omezení:** zapnutí reflektoru u existující součásti se na seznamu nepozná, projeví se až při další kontrole.

## `Begin` bez ukládání stavu

Jediné volání na `0x776330` dostane `D3DXFX_DONOTSAVESTATE`. Ostatní volání, třeba menu a post efekty, zůstávají. V noční scéně se obraz lišil jen počítadlem FPS, hodinami a chodci. Déšť a další tratě ještě systematicky ověřené nejsou.

### Chyba: slunce jako bílý čtverec

Ve dne se ukázalo, že tudy jde i obloha.

- **Příčina:** hned po obloze hra kreslí dvě kartičky slunce bez vlastních shaderů a spoléhá na to, že je D3DX po obloze vypnul. Bez ukládání na nich zůstal pixel shader oblohy. Ten vrátí barvu vrcholu, tedy neprůhlednou bílou.
- **Důkaz:** zachycený snímek s volbou 0, 1 a 2. Jen s 0 mají kartičky pixel shader vypnutý. Jiné kreslení se zbylým shaderem v těch snímcích není.
- **Oprava:** efekt s parametrem `sunGlare` se pozná při `Begin`. Knihovna před ním vypne shadery a stav nechá uložit, takže ho `End` vrátí vypnutý. Samotné uložení nestačí, protože před oblohou je nastavený zbytek po předchozím materiálu.
- **Cena:** asi 3 ns na materiál. Mimo hru vyzkoušeno se skutečným D3DX, naším DXVK i `d3d9.dll` z Windows. Ve hře je slunce zase kulaté.

## Hledání pod myší a trať mimo záběr

Myš a trať jsou vyzkoušené mimo hru na skutečném kódu hry. Ve hře na jednom místě ušetřila myš 1,0 ms a `predem` 0,6 ms na snímek.

- `mys=1`: při pohledu zvenku hra každý druhý snímek hledá, na co ukazuje myš, a projde kvůli tomu trať i scenérii. Určuje tím jen tvar kurzoru. Stačí to po 4 snímcích při pohybu myši a jinak po 16.
- `trat_mimo=1`: hra prochází i úseky trati, které nejsou vidět. Něco udělat tam může jen u mostů, tunelů a při dopočítání velikosti úseku. Kde nic z toho není, seznam dílků se přeskočí a občas se ověří znovu. První verze ve hře nic nepřeskočila, opravená zatím není změřená.
- `predem=1`: předměty scenérie chodí každý snímek skoro ve stejném pořadí, takže se jejich paměť vyžádá dopředu.

## Zapomenuté měření skriptů

Hra umí měřit čas každého skriptu a vypsat ho na obrazovku. Měření zapíná jeden bajt ve správci skriptů, konstruktor ho ale nenastaví. Zůstane v něm náhodný zbytek paměti, a když není nula, hra měří všechny skripty v každém snímku a výsledek hned zahodí.

- `casovac=1`: bajt se po vzniku správce vynuluje, kód hry se nemění. Střídáním za běhu na jednom místě 19,4 → 18,3 ms na snímek (51,5 → 54,7 FPS).
- **Kde:** ukazatel na správce `0x1700ad8`, bajt `+8`, čte se na `0xd0ce6a`, čas ukládá `0xd046c0`, maže se na `0xd04639`.
- Na chybu upozornil popis modu [Correctif de FPS pour TSC](https://www.rwcentral.com/files/file/897-correctif-de-fps-pour-tsc/) (Camel28310). Příčina a oprava jsou z vlastního rozboru.

## Vzdálené skripty

Na velké trati hra každý snímek pouští i skripty přejezdů a návěstidel, které jsou mnoho kilometrů od kamery. Na jednom místě to bylo 416 přejezdů a 98 návěstidel dál než 5 km.

- `skripty=1`: takový skript běží 8× za vteřinu a dostane nasčítaný čas. Skripty jsou rozložené do různých snímků. `skripty_dalka` je hranice v metrech, bez klíče 2000.
- Zastavit je úplně nejde, závory se musí stihnout zavřít. Hlášení o blížícím se vlaku proto chodí beze změny.
- Vozidla, neznámé skripty a vše blízko kamery běží jako ve hře. Při vypnutí se dlužný čas doplatí.
- **Mimo hru:** se skutečnými skripty přejezdů a vlakem 60 a 160 km/h se závory zavírají stejně, nejvýš o 0,1 s jinak.
- **Ve hře:** v kabině na velkém nádraží 19,7 → 18,2 ms na snímek (50,7 → 54,9 FPS).
- **Kde:** `cScriptComponent::v5` `0xd07710`, `cScriptState::v15` `0xd0d3f0`, čas snímku se čte na `0xd0d4a9`.

## Vozidla a provoz

- `hybne=1` (jen s naším DXVK): vlaky, vozidla a silniční provoz kreslí DXVK po dávkách, polohu dostává ze hry každý snímek.
- Hra je posílá do společné fronty `0x78c5d0`. Provoz ji vyprazdňuje na `0xd578e8`, soupravy na `0xbc4e1b`, vozidla mezi domy na `0x937d70`.
- Hře zůstávají skla, modely s kostmi, věci s vlastními hodnotami materiálu a věci s jinou projekcí.
- **Mimo hru:** obraz se liší v desítkách osamocených bodů na hranách, i když vozidla mezi snímky poskočí. Ve hře běží bez chyb, FPS v kabině nemění.

## Tráva a terén

Vyzkoušené i ve hře za jízdy, bez chyb.

- `trava=1`: hra každý snímek řadí podle vzdálenosti 1024 políček kolem kamery, i když většinou žádnou trávu nemají. Teď se řadí jen ta plná. Pořadí kreslení je stejné, řazení trvá v průměru necelou polovinu.
- `teren=1`: knihovna jen řekne našemu DXVK, kdy se kreslí terén. Skládání popisuje [kreslení objektů](kresleni.md#výhybky-a-terén).

## Zazděné tunely

Terén někdy zakryje ústí tunelu. Hra do terénu pro tunel vyřízne díru a po každé přestavbě kusu terénu ji má vyříznout znovu. Tunely se proto u terénu přihlásí k odběru hlášení o přestavbách. Terén ale potom celý seznam odběratelů smaže, takže se tunely o dalších přestavbách nedozví a kus postavený po prvním řezu zůstane celý.

- `tunely=1`: každý snímek se zkontroluje, že jsou tunely k odběru přihlášené. Když nejsou, přihlásí se znovu funkcí hry a všechny se vyříznou ještě jednou. Zkouška mimo hru se skutečným kódem hry chybu vyvolá a s opravou zmizí.
- **Ve hře ověřeno** na tunelu, který byl předtím zazděný. Za dvě minuty od načtení přišlo 1 149 hlášení o přestavbě, stačilo na ně 16 řezů a nejdelší trval 0,69 ms.
- První verze hlídala jen přestavbu během řezání a ve hře nepomohla. Řez i přestavba tam běží na jednom vlákně, takže se nepotkají. Hlídání v kódu zůstalo.
- **Související chyba v DXVK:** když se kreslí z bufferu, který hra právě přepisuje, dokončená změna se na grafiku už nenahrála. Naše DXVK ji teď po dopsání nahraje znovu.

## Jak se kód zapojuje

- Pětibajtové `call rel32` se přesměruje na kousek paměti do 2 GB od knihovny hry a odtud skokem do naší funkce.
- Virtuální metody se mění v tabulce metod.
- Před každým přepsáním se kontroluje původní cíl volání.

## Zkoušky mimo hru

- `Call`: 200 000 volání nad náhodně měněným stromem, včetně uvolněné a znovu použité paměti, vnořených volání a přerušení chybou Lua.
- Záblesky: 2 miliony dotazů, změny seznamů a nahrazení součásti na stejném místě.

Obě zkoušky ověřují hlavně to, že se nikdy nesáhne na objekt, který už neexistuje.
