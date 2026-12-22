# Limity enginu pro shadery ~~TL:DR Vymrdanej starej engine kterej ti ani neřekne že se corruptuje~~

Zjištěno z kódu hry (`cHcPostProcessingMaterialDx`) a zkoušením ve hře. **Hra překročení nehlásí**, jen přepíše vlastní paměť.

## Pevná pole post efektu

| Limit | Co se stane při překročení |
|---|---|
| **8 textur** v efektu (pole na `+0x40`) | devátá a další přepisuje matice, sedmnáctá a další vektory. Končí to pádem s hláškou „out of memory“, i když paměť nedošla |
| **16 průchodů** v technice (pole cílů na `+0x6e8`) | sedmnáctý a další přepisuje příznaky mazání na `+0x728`, takže dřívější průchod před kreslením smaže svou texturu |
| 8 matic | nezkoušeno |
| 16 čísel a 16 vektorů se sémantikou | přebytek se zahodí |

Jak se to projevilo:

- 22 textur: pád uvnitř `D3DX9_43.dll`.
- 19 textur: bez pádu, ale přepsaná barva mlhy a bílá noc.
- 27 průchodů: tabulky v texturách mizely a výsledek se měnil s každým přidaným průchodem.

Obejít se to dá skládáním: víc obrazů v jedné velké textuře a víc kroků v jednom průchodu, kde si pixel podle polohy vybere svůj krok.

## Limity Shader Modelu 3

- 224 konstant v pixel shaderu, jinak chyba `X4507`. Překlad celého efektu může přetéct, i když se samotný shader vejde.
- Smyčka má nejvýš 255 opakování.
- Po asi 65 000 instrukcích na pixel ovladač výpočet utne a vyjde nula. Naměřeno na jedné kartě NVIDIA.

## Cíle kreslení

- Cíle stejné velikosti a stejného `INDEX` jsou **jedna textura, i napříč efekty**. Bloom používá `INDEX` 0 až 2, záře světel 1.
- Ze `Script` hra zná jen `RenderColorTarget=` a `ClearRequired=` (`CLEAR_TARGET`, `CLEAR_ZBUFFER`, `CLEAR_STENCIL`).
- Z formátů rozlišuje jen `R5G6B5`, cokoli jiného je `A8R8G8B8`.

## Co efekty dostávají

- Post efekt umí dostat i `CUSTOMPARAM`, `CUSTOMVECPARAM`, `TIME`, `FRAMETIME`, `VIEWPORTPIXELSIZE`, `GBUFFERPIXELSIZE` a `FOGCOLOUR`.
- Mlha nedostává `GBUFFERVSN` ani `GBUFFERALBEDO`, jsou černé. Má jen hloubku a obraz.
- Lampy nedostávají `FOGDENSITY`.
- Zabalená hloubka se smí číst jen přesně ve středu pixelu, jinak filtrování vrátí nesmysl.

## Pořadí kreslení

1. scenérie do G-bufferu
2. slunce a lampy
3. obloha (`TrainSkyDome`)
4. mlha (`PostTrainVolumetricFog`)
5. trakční vedení a příhradové stožáry (`TrainPostDPPObjectDiffuse`)

Záře lamp tedy na obloze zmizí, protože ji neprůhledná obloha překreslí. Vedení zůstává v mlze ostré.

## Lampy

Hra u nich volá jen `BeginPass(0)`, druhý průchod se nepoužije. Ořez stran a test hloubky nastavuje až po začátku průchodu:

| Světlo | Kreslené stěny a test hloubky |
|---|---|
| bodové, jednotlivě | zadní, „větší nebo rovno“ |
| kužel do 1,11 násobku dosahu | obě, „větší nebo rovno“ |
| kužel dál | přední, „menší nebo rovno“ |

Kdo v shaderu vypne test hloubky, spočítá blízké kužely dvakrát. Projeví se to skokem jasu při přibližování.
