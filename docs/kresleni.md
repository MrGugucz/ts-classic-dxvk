# Kreslení objektů v našem DXVK

Hra kreslí každou věc zvlášť a brzdí ji jedno jádro procesoru. Kreslení proto po kouscích přebírá naše DXVK. Hra dál dělá simulaci
a rozhoduje, co kde je. Každý kus má vlastní vypínač, takže se dá za běhu porovnat s původním kreslením.

## Jak převzetí funguje

1. `rwzrychleni` (naše `dinput8.dll`) se před kreslením předmětu zeptá našeho `d3d9.dll`, jestli ho už umí.
2. Neznámý předmět nakreslí hra. DXVK si přitom zapamatuje model, materiál a polohu.
3. Když je na dvou snímcích na stejném místě, hra ho přeskočí a na konci scenérie ho nakreslí DXVK v dávce se stejnými předměty.
4. Občas se předmět nechá znovu projít hrou, aby se poznala změna, třeba osvětlená okna v noci.
5. Vlaky, vozidla a provoz kreslí také DXVK, polohu dostává ze hry v každém snímku. Skla a další průhledné věci zůstávají hře.
6. Lesy a krajinu za hranicí načtené trati si DXVK kreslí samo, polohy a modely čte ze souborů trati.

Naše stíny dostávají převzaté předměty stejnou cestou.

## Co se cestou ukázalo

- **Samotné převzetí FPS nezvedne.** Co ušetří hra, může zase spotřebovat kreslení předmětů po jednom. Zisk přišel až s dávkami:
  z 795 na 169 dávek pomohlo oddělit konstanty, které se mění s kamerou.
- **Paměť grafiky se z procesoru čte velmi pomalu.** Čtení poloh stromů odtud dělalo 85 % času záseků při letu. Hra má stejné polohy i v RAM.
- **Rušení předmětů při načítání** hledalo kolizní záznam v dlouhém seznamu. S rejstříkem trvá 2 000 zrušení 0,08 ms místo 64,6 ms (mimo hru).
- **Generovaný les** hra zapíná celý podle vzdálenosti jeho kraje. Vybíráme stromy po jednom, takže naskakují postupně.

## Výhybky a terén

Obojí běží ve hře za jízdy bez chyb.

- **Výhybky** hra kreslí jednu po druhé ze společné fronty. DXVK se naučí model z jejího kreslení a pak kreslí všechny stejné naráz.
- **Terén** se nepřebírá po předmětech. Hra ho nakreslí jako vždycky, ale DXVK kreslení chvíli drží a ta, která se liší jen maticemi
  a geometrií, složí do jednoho. Geometrie dílku se jednou zkopíruje do společného bufferu, matice se berou beze změny, a obraz je proto stejný.
  Když se má změnit cokoli dalšího, nejdřív se nakreslí to, co čeká. Místo asi 370 kreslení jich zbude 10.
- **Tráva** zůstává hře, kreslí se jen několika desítkami průhledných kusů. `rwzrychleni` jí zkrátil řazení políček.

## Přesná hloubka

V dálce se praly koleje, zem a domy. Příčiny byly dvě:

- Hloubka D24 s blízkou rovinou 0,25 m rozliší na 1 km asi 24 cm, na 2 km kolem metru.
- Projekce je zaokrouhlená v matici každého předmětu zvlášť, předměty se tím proti sobě posunou na 1 km asi o 12 cm.

Hlavní scéna má proto hloubku v plovoucí čárce (blízko 1, daleko 0) a na konci vertex shaderu se počítá přímo ze vzdálenosti, pro všechny předměty
stejnými čísly. Hra tuhle hloubku nikde nečte jako texturu, efektů se změna netýká.

Násyp a kolejnice hra předsouvá stálým `DEPTHBIAS`, pražce ne. Předsunutí v metrech roste se čtvercem vzdálenosti, a násyp proto pražce v dálce
pohltil. Teď je předsunutí úměrné vzdálenosti a mají ho i pražce.

## Zkoušení

- Zachycený snímek se přehraje mimo hru s převzetím a bez něj a obrazy se porovnají bod po bodu.
- Tentýž snímek dokola nesmí blikat: dva po sobě jdoucí obrazy musí být stejné.
- Části `rwzrychleni` se zkoušejí na skutečném kódu hry načteném mimo hru, s náhodnými předměty.
