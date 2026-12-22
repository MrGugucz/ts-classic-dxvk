# Vlastní DXVK

## Proč

- Efekty nesvazují limity enginu (8 textur, 16 průchodů).
- Data ze hry se předají přímo, bez zapisovacích pruhů schovaných v obraze.
- Vlastní stíny můžou běžet mimo přetížené hlavní vlákno hry.
- Soubory hry zůstanou původní.

## Pravidla

- Žádné upravené soubory hry. Když je potřeba jiný shader, vymění ho DXVK za běhu.
- Balíček obsahuje jen vlastní kód a DXVK s jeho licencí, označené jako upravená verze.
- Nic natvrdo pro jeden počítač, jednu grafiku nebo jedno rozlišení.
- Všechno vypnuté = stejný obraz jako s původním DXVK.
- Instalace zkopírováním, odinstalace smazáním.

## Co jde nahradit

- Samo DXVK: stíny, AO, osvětlení, objemová mlha, bloom, barvy, odrazy, vyhlazování hran, hloubka ostrosti.
- S daty z naší DLL: objekty mimo záběr, plynulé LOD, déšť a 3D počasí.
- Nejde: modely, textury a logika hry.

Je to výčet možností, zatím nic z toho není v DXVK vyzkoušené.

## Hlavní riziko

Hra posílá na grafiku jen to, co je v záběru. Stín domu za kamerou tak musí dodat paměť z dřívějších snímků nebo data z naší DLL.

AO nebude v nižším rozlišení s prostým zvětšením, to ve hře vypadalo špatně.
