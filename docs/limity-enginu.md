# Limity enginu pro shadery

Zjištěno zkoušením ve hře a rozborem chování. Hra překročení nehlásí.

| Limit | Co se stane při překročení |
|---|---|
| 8 textur v efektu | přepíšou se matice a vektory, pád s hláškou „out of memory“ |
| 16 průchodů v technice post efektu | textury se mažou ve špatnou chvíli |
| 16 čísel a 16 vektorů se sémantikou | přebytek hra zahodí |
| 224 konstant v pixel shaderu (ps_3_0) | shader se nepřeloží |

- Cíle kreslení stejné velikosti a stejného `INDEX` jsou jedna textura, i napříč efekty.
- Post efekt mlhy dostává jen hloubku a obraz, ne normály ani barvu povrchu.
- Obloha se kreslí až po lampách, trakční vedení až po mlze.
- Lampy nedostávají hustotu mlhy.

Efektů v DXVK se tyhle limity netýkají.
