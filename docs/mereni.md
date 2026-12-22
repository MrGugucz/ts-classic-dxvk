# Jak měříme a rozebíráme

## Kde hra tráví čas

1. Windows Performance Recorder s vlastním profilem: jen `SampledProfile` se zásobníkem volání, k tomu `ProcessThread` a `Loader`. Nahrává se asi 15 sekund jako správce, hra stojí na místě.
2. Převod do textu:

   ```powershell
   tracerpt rw.etl -o rw.csv -of CSV
   ```

3. Vlastní skript v Pythonu sečte vzorky hlavního vlákna podle funkcí a poskládá strom volání.

Vzorek je jednou za milisekundu. Na podíly to stačí, na jednotlivé krátké kroky ne.

## Vzorkování běžící hry bez práv správce

Novější postup, stačí na něj Python a `ctypes`:

1. Hlavní vlákno je to, které za krátkou chvíli spotřebuje nejvíc času procesoru (`GetThreadTimes`).
2. Zhruba každé 2 ms ho `SuspendThread` zastaví, `GetThreadContext` přečte registry, `ReadProcessMemory` zásobník a `ResumeThread` ho pustí dál. Vlákno stojí asi 2,4 % času.
3. Zásobník se rozvine až potom, podle záznamů v `.pdata`. Jeho konec je v TEB vlákna. Až na dno se dostane 98 % vzorků.
4. Podíl vzorků, ve kterých funkce na zásobníku je, krát délka snímku = její čas v ms **včetně všeho, co volá**. Časy funkcí se proto nesčítají, když jedna volá druhou.

## Délka snímku

Hra si počítá snímky na `0x17034cc`. Přečteme počítadlo dvakrát po několika sekundách:

```text
ms na snímek = uplynulý čas / rozdíl počítadla
FPS = 1000 / ms na snímek
```

Počítadlo sedí se záznamem DXVK (1 199 proti 1 200 snímkům). Porovnáváme ms, ne FPS: úspora 2 ms je na každém místě stejná práce, kdežto FPS přidá pokaždé jinak.

## Jména bez symbolů

- **Hranice funkcí** jsou v sekci `.pdata`. Odštěpené kusy se přes `UNW_FLAG_CHAININFO` přiřadí k původní funkci.
- **Jména tříd** dává RTTI: z tabulky virtuálních metod vede odkaz na popis třídy. Funkce pak dostane jméno `třída::vN`.
- **Metody D3DX a d3d9** poznáme z místa volání. `call [registr+posun]` určuje pořadí v tabulce metod rozhraní.
- **Vnitřek D3DX** popisují veřejné symboly Microsoftu.

Používáme `pefile`, `capstone` a `dbghelp`.

## Porovnání ve hře

- Volby `rwzrychleni` se přepínají za běhu, takže se porovnává stejné místo ve stejné chvíli.
- Každý stav běží dvakrát na střídačku a okno, ve kterém došlo k přepnutí, se zahodí.
- Novější měření střídají stavy po několika sekundách, první chvíli po přepnutí zahodí, pořadí v každém kole obrátí a berou medián. Příklad: zhasnutá světla, 7 kol, 29,4 → 27,6 ms.
- Srovnání přes restart hry nestačí. Jednou se tak snímek zkrátil o 5 ms, ale naše úprava z toho byla jen 1,6 ms.
- Při měření nesmí běžet nic náročného. Dvě měření jsme kvůli tomu museli zahodit.
- Podíl v profilu není totéž co zisk FPS. Stíny vyšly lépe než odhad, paměť pro `Call` hůř.

## Obraz mimo hru

Zkušební scéna nádraží kreslí shadery přes stejné `d3d9.dll` jako hra. Hodí se na porovnání dvou verzí pixel po pixelu.

Scéna napodobuje ořez lamp a sdílení cílů kreslení. **Nenapodobuje** přetečení polí enginu, textury, počasí ani zátěž celé hry. Shader, který v ní funguje, proto ve hře fungovat nemusí.
