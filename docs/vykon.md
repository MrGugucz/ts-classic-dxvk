# Kde hra ztrácí výkon

Měřeno profilerem Windows na jedné trati s hustým nádražím. Ryzen 7 5800X, RTX 3060 Ti, 1440p, DXVK 3.1.1.

**Hlavní vlákno běží na 99,5 % jednoho jádra a grafika na něj čeká.** Ostatní vlákna hry skoro stojí.

| Co brzdilo | Podíl hlavního vlákna | Řešení | Výsledek |
|---|---|---|---|
| Stíny na maximu | 26 % | nastavení na minimum, později vlastní stíny | 23 → 35–38 FPS |
| Skripty vozidel: každé `Call` hledá součást vozidla podle jména | 15 % | paměť nalezených součástí | 4,4× levnější volání |
| Ukládání a obnova stavu grafiky u každého materiálu | 8 % | vynechat u materiálů scény | 41–42 → 47–48 FPS |
| Headlight Flares: opakované hledání reflektoru | 10,7 % | paměť výsledku | 39 → 41 FPS |

Podíly jsou z různých nahrávek, nesčítají se.

## Stíny

- Hra kreslí až 5 vrstev kolem kamery a všechny překresluje každý snímek.
- Nejdražší je největší vrstva se scenérií, zhruba 60–190 m daleko.
- Objekt pokrytý menší vrstvou hra sice vynechá, ale až po většině přípravy. U kolejnic výsledek kontroly nepoužije.

## Jak `rwzrychleni` funguje

- Načte se místo `dinput8.dll` a ostatní volání předává systému. Soubory hry nemění, upravuje jen paměť běžící hry.
- Zapne se jen u verze hry, kterou zná. U jiné nechá všechno původní.
- Každé zrychlení má přepínač v ini a občas se samo porovná s původním výpočtem. Ve hře zatím bez jediné neshody.
