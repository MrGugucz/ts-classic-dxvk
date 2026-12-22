# Co jsme zkoušeli v DX9 shaderech

Tyhle efekty už ve hře nejsou, nahradí je DXVK. Zdrojáky tu nejsou, protože vycházejí ze shaderů Dovetailu. Poznatky ale platí dál.

## Co fungovalo

- **Lampy se sčítají přes `1 - cíl`** místo prostého součtu. Obraz se nepřepálí a barva se neposune.
- **Bloom, který nezávisí na jasu pixelu.** Původní přidával tmavým pixelům víc, takže trakční vedení v záři zbělelo.
- **Záře podle hustoty mlhy.** Za jasna je vzduch čistý a měkké světlo dopadá jen na plochy.
- **Měkčí stíny slunce:** u paty ostré, dál od předmětu měknou.
- **Mizení trakčního vedení v mlze** podle vzdálenosti a hustoty.

## Předání lamp do mlhy

Mlha polohy lamp nezná. Lampy si je proto zapisovaly do pruhu pixelů v rohu obrazu a mlha je odtud četla.

- 2 048 míst v pruhu 1024 × 8 pixelů, u každé lampy poloha, barva, dosah a kontrolní součet.
- Mlha z nich složila seznam až 160 lamp a 240 tvarů spojeného světla.
- Hra nekreslí lampy, jejichž světlo je celé mimo záběr. Seznam se proto musel pamatovat mezi snímky.

Ve hře to fungovalo, ale je to křehké: pruh se musí zakrýt a jiný efekt ho může přepsat. V DXVK se data předají přímo.

## Co nefungovalo

| Problém | Příčina nebo podezření |
|---|---|
| AO v menším rozlišení vypadá hrubě | prosté zvětšení bez ohledu na hrany |
| AO a spojené světlo při některých pohledech problikávají | neověřeno, podezřelá je paměť lamp |
| Pruhy ve stínech v mlze | málo kroků na paprsku, všechny pixely začínají stejně |
| Pásy stínu na nástupišti při pohledu shora | hledání překážek v obraze bralo i nosníky vysoko nad lampou |
| Malá světla v dálce zhasínají | neověřeno, možná LOD lamp |

## Z toho plyne pro DXVK

- AO v plném rozlišení, s málo vzorky na snímek a skládáním z více snímků.
- Paprsky v mlze začínat u každého pixelu jinde a výsledek vyhladit podle hloubky.
- Překážky světla brát ze stínové mapy, ne z obrazu.

## Cena na RTX 3060 Ti ve 1440p

| Efekt | Originál | Úprava |
|---|---|---|
| slunce se stíny | 0,35 ms | 0,74 ms |
| slunce s AO | 0,38 ms | 1,14 ms |
| velký reflektor | 0,09 ms | 0,50 ms |
| malá lampa | 0,04 ms | 0,14 ms |

Měřeno mimo hru u jedné ze starších verzí efektů.
