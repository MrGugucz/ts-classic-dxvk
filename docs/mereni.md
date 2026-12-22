# Jak měříme a rozebíráme

## Kde hra tráví čas

1. Windows Performance Recorder s vlastním profilem: jen `SampledProfile` se zásobníkem volání, k tomu `ProcessThread` a `Loader`. Nahrává se asi 15 sekund jako správce, hra stojí na místě.
2. Převod do textu:

   ```powershell
   tracerpt rw.etl -o rw.csv -of CSV
   ```

3. Vlastní skript v Pythonu sečte vzorky hlavního vlákna podle funkcí a poskládá strom volání.

Vzorek je jednou za milisekundu. Na podíly to stačí, na jednotlivé krátké kroky ne.

## Jména bez symbolů

- **Hranice funkcí** jsou v sekci `.pdata`. Odštěpené kusy se přes `UNW_FLAG_CHAININFO` přiřadí k původní funkci.
- **Jména tříd** dává RTTI: z tabulky virtuálních metod vede odkaz na popis třídy. Funkce pak dostane jméno `třída::vN`.
- **Metody D3DX a d3d9** poznáme z místa volání. `call [registr+posun]` určuje pořadí v tabulce metod rozhraní.
- **Vnitřek D3DX** popisují veřejné symboly Microsoftu.

Používáme `pefile`, `capstone` a `dbghelp`.

## Porovnání ve hře

- Volby `rwzrychleni` se přepínají za běhu, takže se porovnává stejné místo ve stejné chvíli.
- Každý stav běží dvakrát na střídačku a okno, ve kterém došlo k přepnutí, se zahodí.
- Při měření nesmí běžet nic náročného. Dvě měření jsme kvůli tomu museli zahodit.
- Podíl v profilu není totéž co zisk FPS. Stíny vyšly lépe než odhad, paměť pro `Call` hůř.

## Obraz mimo hru

Zkušební scéna nádraží kreslí shadery přes stejné `d3d9.dll` jako hra. Hodí se na porovnání dvou verzí pixel po pixelu.

Scéna napodobuje ořez lamp a sdílení cílů kreslení. **Nenapodobuje** přetečení polí enginu, textury, počasí ani zátěž celé hry. Shader, který v ní funguje, proto ve hře fungovat nemusí.
