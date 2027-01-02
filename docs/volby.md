# Volby pro aplikaci

Stav k 29. 12. 2026. Jen nastavení, která uvidí uživatel v připravované aplikaci. Vypínače pro případ potíží a zkušební volby tu nejsou.

Volby jsou ve dvou souborech vedle `RailWorks64.exe`:

| Soubor | Sekce | Kdo ho čte | Kdy změna platí |
|---|---|---|---|
| `rwzrychleni.ini` | `[rwzrychleni]` | `dinput8.dll` | do vteřiny |
| `rw_stiny.ini` | `[stiny]` | `d3d9.dll` | zhruba do vteřiny (kontroluje se každých 30 snímků) |

- **Oba soubory musí existovat už při startu hry**, jinak nejsou zapnuté vlastní stíny ani kreslení.
- „Bez klíče“ platí, když řádek v souboru chybí. U `rwzrychleni.ini` to často znamená původní chování hry, aplikace proto musí zapsat všechny řádky.
- Hodnoty v `rwzrychleni.ini` se samy oříznou na rozsah. V `rw_stiny.ini` rozsah většinou hlídá až aplikace.

## Kreslení přes naše DXVK

V aplikaci jeden přepínač, protože části fungují jen spolu. Zapnuto zapíše do `rwzrychleni.ini`:

```ini
prevzeti=1
prevzeti_od=0
hromady=1
kolejnice=1
vyhybky=1
hybne=1
teren=1
krajina=1
krajina_lesy=1
krajina_soubory=1
lesy_vlastni=1
```

Vypnuto zapíše všude 0. Dohledy níž pak neplatí a hra kreslí sama.

## Dohled (`rwzrychleni.ini`)

| Volba | Rozsah | Bez klíče | Doporučeno | Co dělá |
|---|---|---|---|---|
| `dohled_zelene` | 0–3000 m | 0 | 1500 | Stromy a keře. 0 = jako hra. |
| `dohled_budov` | 0–3000 m | 0 | 1500 | Stavby s poloměrem aspoň 5 m. 0 = jako hra. |
| `dohled_lesu` | 0–3000 m | 0 | 1500 | Generované lesy. 0 = jako hra. |
| `strop_lesu` | 0–4000 m | 0 | 1900 | Nejzazší vzdálenost stromů v lesích, které kreslí hra. S `dlazdice=1` držet pod 2048, jinak pod 1024. |
| `dohled_trati` | 0–6000 m | 0 | 2000 | Koleje, náspy a další kusy trati. Dál než 2 km je hra nestaví, takže víc zatím nic nepřidá. 0 = jako hra (375 až 1 250 m). |
| `krajina_dohled` | 0–20000 m | 6000 | 6000 | Stromy, stavby a lesy za hranicí načtené trati. |
| `krajina_dohled_stromu`, `krajina_dohled_budov`, `krajina_dohled_lesu` | 0–20000 m | jako `krajina_dohled` | – | Totéž zvlášť pro stromy a keře, pro stavby a pro generované lesy. |
| `krajina_stromu` | 0–8000000 | 3000000 | 3000000 | Nejvíc stromů v paměti grafiky, milion zabere 64 MB. Když nestačí, chybí ty nejvzdálenější. |
| `dlazdice` | 0 / 1 | 0 | 1 | 1 = trať se načítá na 2 km místo 1 km a bere víc paměti. Nutné pro dohledy nad 1 000 m. **Platí až po novém startu hry.** |

## Hloubka a načítání (`rwzrychleni.ini`)

| Volba | Rozsah | Bez klíče | Doporučeno | Co dělá |
|---|---|---|---|---|
| `hloubka` | 0–2 | 0 | 1 | Přesná hloubka, v dálce neproblikávají koleje, zem a domy. 0 = jako hra, 2 = předsunutí kolejí jako ve hře. |
| `hloubka_spolecna` | 0 / 1 | 0 | 1 | Vzdálené věci se neukazují přes blízké. Jen s `hloubka=1`. |
| `hloubka_predsun` | 0–1000 | 30 | 30 | Předsunutí kolejí v stotisícinách vzdálenosti (30 = 3 cm na 100 m). Zvýšit, když v dálce kolejemi prosvítá zem. |
| `prazce_predsun` | 0 / 1 | 0 | 1 | Pražce se v dálce neztrácejí v náspu. |
| `knihovny_vlaken` | 1–8 | 1 | 4 až 6 | Kolik knihoven se při načítání jízdy čte najednou. 1 = jako hra. |

## Stíny (`rw_stiny.ini`)

| Volba | Rozsah | Bez klíče | Doporučeno | Co dělá |
|---|---|---|---|---|
| `rezim` | 0 / 1 | 1 | 1 | 1 = vlastní stíny slunce, 0 = herní. Ve hře přepíná i Scroll Lock. |
| `jemnost` | 1–3 | 2 | 2 | Kolikrát je mapa stínů jemnější než herní. |
| `velikost1` až `velikost5` | 25–400 % | 100 | 100 | Dosah každé vrstvy stínů zvlášť, od nejbližší po nejvzdálenější. Větší = stíny dál, ale hrubší. |
| `dosah` | m | 450 | 450 | Dál stíní už jen terén. |
| `dalka` | 0 / 1 | 1 | 1 | Stíny předmětů i v nejvzdálenější vrstvě. |
| `dlouhe` | 0 / 1 | 1 | 1 | Dlouhé stíny při nízkém slunci i od věcí mimo `dosah`. |
| `kvetena` | 0 / 1 | 1 | 1 | Stíny plochých stromů a keřů. |
| `koleje` | 0 / 1 | 1 | 1 | Stíny kolejnic. |
| `prazce` | 0 / 1 | 0 | 0 | Stíny pražců. |
| `draty` | 0 / 1 | 1 | 1 | Stíny trolejového vedení. |
| `rezerva_sklon` | 0–100 % | 75 | 75 | Méně = víc drobných stínů v dálce, pod 75 hrozí pruhy. 100 = jako hra. |
| `koleje_predsun` | 0–100 % | 100 | 100 | Aby stín kolejnic na dálku nezmizel. 0 = vypnuto. |

## Světlo a vzduch (`rw_stiny.ini`)

| Volba | Rozsah | Bez klíče | Doporučeno | Co dělá |
|---|---|---|---|---|
| `ao` | 0–200 % | 100 | 100 | Zastínění koutů a míst u země. 0 = AO podle hry. |
| `ao_dosah` | cm | 150 | 150 | Do jaké vzdálenosti AO hledá, co místo zakrývá. |
| `reflektor` | 0–100 % | 35 | 35 | Jak dobře reflektor osvětlí ploché věci v dálce: výhybky, štěrk, silnice. 0 = jako hra. |
| `mlha` | 0 / 1 | 1 | 1 | Mlhu kreslí náš shader, zatím se stejným vzhledem jako hra. |
| `bloom` | 0 / 1 | 1 | 1 | Záře kolem světel si drží barvu lampy, herní bloom kolem nich dělá červené a zelené kruhy. Funguje jen se zapnutým bloomem ve hře. 0 = jako hra. |
| `prepaly` | 0–100 % | 100 | 100 | Silné světlo (třeba lampa na sněhu) si nechá odstín a jen zbledne, nepřeteče do žluté. Potřebuje `rozsah_jasu=1`. 0 = vypnuto. |
| `rozsah_jasu` | 0 / 1 | 1 | 1 | Větší rozsah jasu pro budoucí bloom. Při 2560 × 1440 zabere 15 MB paměti grafiky. |

## Počasí (`rw_stiny.ini`)

| Volba | Rozsah | Bez klíče | Doporučeno | Co dělá |
|---|---|---|---|---|
| `srazky` | 0 / 1 | 1 | 1 | Déšť, sníh a kroupy kreslí naše DXVK, pod střechou neprší. 0 = jako hra. |
| `srazky_mnozstvi` | 0–300 % | 100 | 100 | Kolik kapek a vloček. |
| `srazky_vlak` | 0–300 % | 100 | 100 | Jak silně jedoucí vlak víří déšť a sníh kolem sebe a za sebou, zvedá ho ze země a smetá z koleje. 0 = vypnuto. |
| `snih_mlha` | 0–300 % | 100 | 100 | Sněhová mlha podél jedoucího vlaku a za ním, když leží sníh. 0 = vypnuto. |
| `vir_od` | km/h | 40 | 40 | Od jaké rychlosti vlak víří déšť a sníh a táhne za sebou sněhovou mlhu. 0 = skoro od rozjezdu. |
| `srazky_svetla` | 0–400 % | 100 | 100 | Jak moc na ně svítí lampy. |
| `sklo_tunel` | 0–100 % | 90 | 90 | O kolik se v tunelu ztlumí denní světlo na oknech kabiny. 0 = jako hra (okna jsou šedá). |
| `povrch_snih` | 0–100 % | 100 | 100 | Nejvyšší síla sněhu na zemi a věcech. |
| `voda` | 0 / 1 | 1 | 1 | Vodní hladinu kreslí náš shader, za deště s kruhy od kapek. |
| `hloubka_vse` | 0 / 1 | 1 | 1 | Déšť a sníh správně zmizí i za dráty, zábradlím a skly. |

## Počasí, denní doba a sezóna

Tyhle tři věci nejsou v ini. Mění se přímo v rozjeté jízdě a po jejím konci se neukládají.

| Co | Hodnoty | Jak se nastaví |
|---|---|---|
| Počasí | poskytovatel, produkt a soubor | řádek `poskytovatel\|produkt\|soubor` v `rw_pocasi.txt` |
| Sezóna | 1 jaro, 2 léto, 4 podzim, 8 zima | řádek `obdobi 1`, `obdobi 2`, `obdobi 4` nebo `obdobi 8` v `rw_pocasi.txt` |
| Denní doba | 0:00:00 až 23:59:59 | řádek `cas 18:30` nebo `cas 18:30:00` v `rw_pocasi.txt`, `cas vrat` vrátí původní čas |

**`rw_pocasi.txt`** patří do složky hry. `dinput8.dll` povel do vteřiny provede a do `rwzrychleni.log` napíše řádek `pocasi:` s tím, co hra opravdu nastavila. Soubor obsahuje vždy jeden povel, v kódování Windows (ANSI). Aplikace ho má zapsat pod jiným jménem a pak přejmenovat, aby ho hra nečetla napůl.

- **Počasí:** soubor je cesta uvnitř produktu, třeba `Weather\blueprint\jmeno.xml`. Seznam si aplikace složí ze složky `Assets` i z archivů `.ap`. Počasí je dvojí, běžné a 3D. 3D funguje jen se zapnutými dynamickými mraky, jinak ho hra tiše nahradí běžným.
- **Návrat:** povel `vrat` vrátí počasí, které měla jízda původně.
- **Sezóna:** hned se změní stromy a keře. Louky a další textury terénu až při novém načtení jízdy. Podle sezóny se pozná i déšť se sněhem.
- **Denní doba:** číslo `double`, sekundy od půlnoci, adresa je v [mapě enginu](mapa-enginu.md) (`cTimeOfDay`). Lepší bude přidat povel do `rw_pocasi.txt`, aby aplikace nemusela sahat do paměti hry.
- Změna času může rozhodit jízdní řád scénáře. Aplikace na to má upozornit.

## Co do aplikace ještě přibude

- Síla světel v noci. Volba zatím neexistuje.
- Výška sněhu, až bude sníh skutečná vrstva a ne jen barva.
- Předvolby od nízké po ultra. Vyplní volby výše, pod „pokročilé“ půjde každou změnit zvlášť.
