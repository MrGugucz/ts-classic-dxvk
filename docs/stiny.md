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

### Co ukázal zachycený snímek

Nádraží ve dne, stíny na maximu, stojící kamera. Mapa je jedna textura 5120 × 1024 ve formátu R32F, vrstvy leží vedle sebe.

| Vrstva | Šířka záběru | Kreslení | Trojúhelníků |
|---|---|---|---|
| 1 | 22,5 m | 183 | 507 tisíc |
| 2 | 45 m | 379 | 720 tisíc |
| 3 | 112 m | 763 | 929 tisíc |
| 4 | 337 m | **2 946** | 1 643 tisíc |
| 5 | 1 349 m | 48 | 38 tisíc |

Skutečný dosah od středu je tedy 0,9násobek hodnot v předchozí tabulce. Čtvrtá vrstva má 68 % všech stínových kreslení, což potvrzuje odhad z profilu. Stíny celkem stojí 4 319 kreslení, samotná scéna 5 889.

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

### První zkouška

Ze zachyceného snímku jsme mimo hru spočítali dvě verze stínů: ze všech kreslení do herní mapy a **jen z modelů, které hra kreslí do obrazu**. Podíly jsou z osvětlených pixelů při 1280 × 720:

| Pohled | Stín chybí | Stín navíc |
|---|---|---|
| podél kolejí | 0,04 % | 0,28 % |
| kamera otočená, slunce za zády | 0,02 % | 0,26 % |
| totéž s modely zapamatovanými z prvního pohledu | 0,00 % | 0,26 % |
| strom zblízka, s průhledností textur | 0,06 % | 0,21 % |
| zábradlí zblízka, s průhledností textur | 0,06 % | 0,20 % |

- **Nestačí brát jen hlavní průchod scény.** Brány a stožáry trakčního vedení hra kreslí až po mlze. Bez nich zmizel celý stín brány přes koleje.
- Stín navíc dělají hlavně trolejové dráty. Hra je do stínové mapy nekreslí.

- **Průhlednost** (listí, ploty) jde převzít ze scény: hra tam zahazuje body s alfou do 127, ve stínech do 0,498, tedy na stejné mezi. Barevná textura je v obou případech ve vzorkovači 0.

Omezení: výpočet vynechává postavy. První tři pohledy jsou spočítané ještě bez průhlednosti. Nízké slunce s vysokým předmětem celým za kamerou zatím vyzkoušené není.

### Na grafice v DXVK

Naše mapa se kreslí do herní textury těsně před průchodem slunce. Čísla níž jsou ze snímků přehraných mimo hru. První zkouška ve hře (Cheb, den) přidala asi 4 FPS, jedoucí vlak a kabina ještě vyzkoušené nejsou.

- **Matice** jsou v konstantách `gData` herního shaderu slunce: od registru 4 po dvanácti projekce vrstev, od registru 107 převod z pohledu do světla.
- **Paměť:** modely se ukládají s polohou ve světě. Když má být předmět v záběru a hra ho nenakreslí, zapomene se.
- **Výsledek:** 1 312 kreslení místo 3 155, asi 0,6 ms procesoru na snímek. Obraz se liší v 0,04–0,32 % pixelů, v hustém lese v 1,37 %. Tam je to šum v listí: hra do stínů kreslí jiný stupeň detailu stromu než do obrazu.
- **Co hra do stínů nedává:** trávu a stromky natočené ke kameře, dráty a pražce. Brány nad kolejemi se od drátů poznají podle alfa testu, obojí se kreslí bez ořezu odvrácených stran.
- **Listí číst jen z největší úrovně textury.** Ve zmenšených úrovních řídkému listí klesne alfa pod mez 0,5 (u jedné textury z 12 % plných bodů na 0,8 % ve čtvrté úrovni) a strom z mapy zmizí. Hra má `MIPFILTER` vypnutý. V lese to dělalo rozdíl 6,36 % pixelů proti 1,37 %.
- **Kolejnice** stín vrhají, ale hra posouvá hloubku po vrstvách asi o 4, 9, 21 a 64 cm. Kolejnice je vysoká 17 cm, takže od třetí vrstvy její stín zmizí.

#### Co přidáváme navíc

Všechno jde vypnout v `rw_stiny.ini`. Zatím vyzkoušené jen na přehraných snímcích, ve hře ne.

- **Stromy v dálce.** Hra má v nejvzdálenější vrstvě (dál než asi 170 m) jen terén. My tam kreslíme i stromy a stavby, do 450 m od kamery (`dosah`).
- **Zeleň otočená ke kameře.** Materiály `TrainUprightViewFacingFlora` a `TrainViewFacingFlora` ve hře stín nevrhají. Do stínové mapy je otáčíme ke slunci kolem svislé osy. Strom, který je vidět, ale leží v jiné rovině, takže by si sám zastínil půlku koruny. Proto pixel shader zapisuje hloubku až té viditelné roviny, nejdál však kousek nad zemí. Odsunout celý strom nestačí: spodek i s kmenem zmizí pod zemí a stín má rovný úřez.
- **Trolejové dráty.**
- **Dvakrát jemnější mapa** (10240 × 2048) s polovičním posunem hloubky. Keříky proti slunci mají ve stínu 47–57 % plochy, s herní mapou 20–33 %.

Jemnější mapa se hernímu shaderu podstrčí jen na jedno kreslení. Nestačí změnit `gData.nativeTexelSize`: D3DX si z ní předpočítá převrácenou a poloviční hodnotu do registrů, které v tabulce konstant nemají jméno. Když se vynechají, stíny z obrazu úplně zmizí.

#### Hra si svoje stíny připravovala dál

Zahodit herní kreslení ve stínovém průchodu nestačí. Hra předtím stejně projde scenérii a koleje pro všech pět vrstev, na náročném místě kvůli tomu poslala 4 100 kreslení na snímek úplně zbytečně. Správce stínů se ale u každé vrstvy ptá bitové masky, co do ní patří (1 scenérie, 2 terén, 4 koleje). Modul za běhu v paměti vynuluje bit scenérie a kolejí v těch dvou testech, soubory hry nemění. Když bajty v okolí nesedí, nedělá nic. Po přepnutí na herní stíny vše vrátí. Zbylo 69 kreslení (terén).

Se scenérií zmizí i postavy, proto je kreslíme sami: matice kostí z hlavního průchodu vedou rovnou do světa.

Měřeno ve hře střídáním po 120 snímcích: snímek je asi o 5 ms kratší (zhruba 23,5 → 26,2 FPS na náročném místě). Vlastní stíny jsou tím stejně rychlé jako herní (27,0 a 26,6 FPS), i když mají dvakrát jemnější mapu a stínují víc věcí.

#### Tunely, vlaky a terén

Zkouška v tunelu na hlavním nádraží v Praze ukázala sluneční skvrny na kolejích, které s herními stíny nejsou. Trubka tunelu je díl kolejí a hra ho do stínové mapy kreslí z obou stran, i když ho v obraze kreslí jen z jedné. Pravidlo platí na všech zachycených snímcích: materiál s `normalSampler` a ořezem `D3DCULL_CCW` má ve stínech ořez vypnutý.

Osvětlené body na zemi v tunelu ze zachyceného snímku (z 18 821):

| | Osvětlených |
|---|---|
| Hra | 2 433 |
| Vlastní stíny před opravou | 4 883 |
| Vlastní stíny po opravě | 2 434 |

Další změny ze stejného rozboru:

- **Vlaky a terén** se berou z kreslení, která hra i s vypnutou přípravou dál posílá do své stínové mapy. Jsou v nich i části vlaku mimo záběr. V kabině hra stíní jen asi desetinu dílků, které jsou v obraze.
- **Kamera**, když v záběru není terén ani dost známých předmětů: otočení je v konstantě `WorldViewInverse` shaderu slunce, poloha se odhadne z `CameraPos` minulého snímku.
- **Odraz ve vodě** se kreslí jako druhá zrcadlová scéna do menšího cíle (1024×576) a do stínů se nepočítá.

Ověřeno i ve hře. Časy snímků za jízdy zatím změřené nejsou.

#### Jiné mapy

Modul nerozhoduje podle mapy ani názvu objektu, ale podle shaderu a stavů kreslení. Ve vzorku zeleně z nainstalovaných tratí převažují tyto materiály:

| Materiál | Nálezů | Stín ve hře | Stín u nás |
|---|---|---|---|
| `TrainUprightViewFacingFlora` | 5 537 | ne | ano |
| `TrainBasicObjectDiffuse` | 2 019 | ano | ano |
| `TrainFlora` | 1 617 | ano | ano |
| `TrainViewFacingFlora` | 1 476 | ne | ano |
| `TrainLightMapWithDiffuse` | 685 | neověřeno | neověřeno |

Pět vrstev stínů máme i při nižší volbě ve hře (`stiny_plne=1` v `rwzrychleni.ini`).

#### Vzdálené vrstvy z paměti a delší stíny

Vrstvy z paměti, kolejnice a ovladače jsou vyzkoušené i při jízdě ve hře, vozy mimo záběr zatím ne.

- **Vzdálené vrstvy** (`mezipamet=1`): první dvě vrstvy se kreslí každý snímek, další po 8, 16 a 32 snímcích nebo když se v nich něco změní. Vlaky se do nich kreslí pořád. Na procesoru to ušetří asi 1 ms na snímek.
- **Nízké slunce** (`dlouhe=1`): předmět mimo dosah vrhá stín, když jeho délka podle výšky slunce dosáhne do obrazu.
- **Kolejnice** (`rezerva_sklon=75`, `koleje_predsun=100`): jejich stín mazala rezerva proti vlastnímu zastínění, která počítala s dvakrát hrubší mapou hry. Teď pokračuje i dál než 44 m od kamery.
- **Vozy mimo záběr** (`vozy_mimo=1`): hra je do stínů pošle jednou, jen ty, které se už někdy pohnuly, a do ostatních vrstev si je rozdělíme sami.
- **Co je pohyb:** kus, který zmizí a vedle se objeví stejný, se za pohyb počítá až po dvou podobných krocích. Držáky trolejového vedení visí po dvou a při otáčení kamery vypadaly jako jedoucí věc, takže jejich stín mimo záběr mizel.
- **Páky a budíky v kabině** (`ovladace_jednou=1`): hra je kreslí do jedné vrstvy a do bližších si je rozdělíme sami.

Co bude těžké:

- **Objekty mimo záběr.** Hra je nekreslí, ale jejich stín do záběru padat může.
- **Pohyblivé věci.** Vlaky se nesmí zapamatovat na staré poloze.
- **Listí a ploty.** Stín potřebuje i průhlednost textury.
- **LOD a načítání krajiny.** Zapamatovaný objekt musí zmizet spolu s tím ve hře.
