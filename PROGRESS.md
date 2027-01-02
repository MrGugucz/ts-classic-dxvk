# Přehled postupu

Stav k 2. 1. 2027.

`[x]` hotovo a ověřené, `[ ]` čeká nebo je rozdělané, ~~přeškrtnuté~~ se dělat nebude, nebo to řeší jiný bod.

## Právě teď: vlastní DXVK

Cíl: hra dělá simulaci, kreslení postupně přebírá celé naše DXVK. Pořadí: kreslení všech objektů (hotové), technický základ efektů (dávka 4, dokončuje se), aplikace s instalací pro uzavřené testování, souběžně s testováním grafika (dávka 5), velká optimalizace a vydání v1.

### Důležité, na řadě jako první

- [x] Vlastní načítání do dálky (`krajina_soubory=1`): modely domů a stromů, jejich textury a polohy se čtou přímo ze souborů na vedlejším vlákně, dálka nečeká, až stejný předmět nakreslí hra. Model má 99 % viditelných předmětů 1,9 až 6 km daleko, dřív 49 %. Ve hře ověřené, domy ani stromy při přiblížení a oddálení nemizí. Zbývá delší jízda
- [x] Správné pořadí v dálce (`hloubka_spolecna=1`): domy a náspy prosvítaly přes stromy a naopak, protože hra kreslí blízké a vzdálené věci dvěma různými projekcemi. Ve hře ověřené
- ~~Vlastní načítání domů a předmětů i zblízka~~ Není potřeba. Měření ukázalo, že čtverce s domy hra skládá na vedlejším vlákně. Cukalo jejich umísťování a mazání, a to řeší opravy níž. Co hra ještě nemá, kreslí dálka už od 250 m
- [x] Delší dohled kolejí a náspů (`dohled_trati=2000`), ať v dálce nekončí dřív než krajina kolem nich. Hotové do 2 km, dál je hra nestaví. Ve hře ověřené
- [x] Rozdělit lesy na víc menších částí (128 m a míň): každá se načte a zahodí sama podle vzdálenosti, místo aby naskočil celý les nebo čtverec naráz. Ve hře ověřené
- [x] Všechny lesy kreslit sami od kabiny do 6 km, i ve stínech a v odrazu ve vodě (`lesy_vlastni=1`). Hra z každého lesa postaví jen pár stromů na ukázku. Mimo hru je obraz proti původním lesům stejný až na desítky bodů. Ve hře ověřené
- [x] Lesy a keře při velkém přiblížení mizely i zblízka. Kamera se počítala jen ze vzdáleného terénu a modely byly vypůjčené od hry. Opraveno, ve hře ověřeno
- [x] Stromy při prvním načtení čtverce problikly. Hra les postaví dřív, než zapíše druhý druh stromu, a naše části se kvůli tomu skládaly dvakrát. Opraveno, ve hře ověřeno
- [x] Kruh bez domů a stromů kolem 1,5 až 2 km. Skupina domů je v trati jeden předmět, ve hře je ale každý dům zvlášť: jakmile se první přiblížil, dálka přestala kreslit všechny. Teď se rozhoduje po domech. Ve hře ověřeno: z 2 510 předmětů v záběru nechybí žádný
- [x] Domy ve skupinách stály v dálce všechny v jedné rovině, až 5 m mimo terén. Výška každého domu se teď čte ze souboru trati a sedí s hrou na centimetry. Ve hře ověřeno
- [x] Krajina při letu dozadu na chvilku nezmizí a nenačte se znovu. Příčiny opravené
- [x] Cukání za jízdy. Změřeno 77 záseků za 88 s, průměrně 57 ms. Každá oprava má svůj vypínač, ve hře zapnuté a proletěné:
  - [x] textura terénu se míchá 3× až 6× rychleji, na bod stejně (`podklad=1`)
  - [x] předměty čekající na umístění: hra začínala po každém z nich znovu od začátku, teď 31× méně pokusů (`seznamy=1`)
  - [x] čtverce za kamerou se mažou po kouscích ve víc snímcích, ne celý pruh naráz (`ruseni=1`)
  - [x] čtení modelů pro stíny a dálku z paměti grafiky je asi 10× rychlejší
- [x] Skrytý přepínač hry `-Multicore` (spouštěcí parametry ve Steamu): terén se počítá na 8 dalších vláknech. Ve hře změřeno: běžný snímek 17,9 → 14,5 ms, záseků o něco míň, ale stejně dlouhé
- [x] Nástupiště: při příjezdu ke stanici hra počítala cesty pro cestující všem najednou, zásek až 77 ms. Teď jedno nástupiště za snímek (`nastupiste=1`)
- [x] Druhé kolo proti cukání: velký čtverec (až 1 200 předmětů) se maže po jednotlivých předmětech a čekající předměty mají strop 1,2 ms na snímek. Ve hře zapnuté a proletěné
- [x] Hlavní nádraží v Praze a další velké budovy. Mizení mezi 1 000 a 1 400 m je opravené (`velke=1`). Problikávání při pohybu mělo příčinu v konci našeho dohledu: měřil se každé části budovy zvlášť, takže mizela po kouscích. Teď rozhoduje budova jako celek (`cele_budovy=1`). Ve hře ověřené
- [x] Odraz lesů ve vodě. Odraz kreslí samostatná část hry (`cWaterRenderer`) mimo správce scenérie. Ve hře ověřené
- [x] Domy, 3D stromy a jednotlivé stromy v odrazu ve vodě. Hra do něj bere jen předměty z koule 250 až 625 m podle kvality vody, zbytek do 2 km dokreslí DXVK (`odraz_dohled=2000`). Ve hře ověřené
- [x] Načítání trati na hlavním vlákně: hra mu povoluje 2 ms na snímek, ale měřila je hodinami s krokem 15,6 ms, takže zabralo i 47 ms. Přesné hodiny a limit (`nacitani_ms`), ve hře ověřené. Spolu s úpravou odrazu ve vodě a přebírání předmětů je při rychlém letu záseků nad 50 ms zhruba třikrát méně
- [x] Tečky za obzorem (předměty kreslené kilometry mimo mapu). Příčina: nový předmět na uvolněném místě tabulky zdědil naučený tvar po předchozím. Ve hře ověřené
- [x] Lesy na tratích s miliony stromů mizely a zase se načítaly, hlavně za 1 700 m. V paměti karty bylo místo jen na milion stromů, a když došlo, zahodil se velký kus dálky naráz. Teď odcházejí jen nejvzdálenější části a místa je na tři miliony. Ve hře ověřené, FPS v pořádku
- [x] Stromy, stavby a lesy za hranicí načtené tratě (`krajina=1`, dohled 6 km). Ve hře ověřené

### Technika

- [x] Záloha dosavadních DX9 efektů, ve hře jsou zase originální shadery
- [x] Sestavit DXVK 3.1.1 beze změn. Mimo hru je obraz na pixel stejný, ve hře vypadá jako originál.
- [x] Výchozí měření s originálními shadery: 40–43 FPS, grafika v průměru na 44 %
- [x] ~~Totéž s naším DX9 AO~~ DX9 efekty se už dělat nebudou, AO bude nové v DXVK (dávka 4)
- [x] Zachytit kreslení: modely, polohy, textury, shadery. Jeden snímek má asi 11 000 kreslení.
- [x] Zkušební stínová mapa ze zachycených modelů, počítaná mimo hru: ve čtyřech pohledech chybí nejvýš 0,06 % stínů
- [x] Průhledné textury ve stínech: listí a zábradlí
- [x] Těžší případ: nízké slunce a vysoký předmět celý za kamerou. Hotové (`dlouhe=1`): předmět se nechá, když jeho stín podle výšky slunce dosáhne do obrazu. Ve hře ověřeno v 18 hodin, stíny při otáčení kamery nemizí
- [x] ~~Předmět, který od načtení jízdy nebyl ani jednou v záběru, stín zatím nemá~~ Ve hře to není poznat, nechává se tak
- [x] Stínová mapa přímo v DXVK na grafice. Na přehraných snímcích se obraz od herního liší v 0,04–0,32 % pixelů, v hustém lese v 1,37 %. První zkouška ve hře v Chebu přidala asi 4 FPS. Chybějící stíny řídkých stromů a bran nad kolejemi jsou opravené, kabina i jízda ve hře bez chyb. Stíny vozů mimo záběr řeší další řádek
- [x] Stíny věcí mimo záběr: držáky drátů a vozy ztrácely stín, jakmile na ně kamera neviděla. Držáky naše úprava považovala za jedoucí věc a vozy mimo záběr do stínů nikdo neposílal. Opravené (`vozy_mimo=1`). Ve hře ověřené. Posílají se jen vozy, jejichž stín dosáhne do obrazu, takže to místo 1,7 ms na snímek stojí asi 0,5 ms
- [x] Stíny navíc proti hře: stromy v dálce, zeleň otočená ke kameře, trolejové dráty, dvakrát jemnější mapa. Ve hře projeté v Praze bez chyb
- [x] Hra při našich stínech nepřipravuje svoje: asi o 5 ms kratší snímek. Vlastní stíny jsou teď stejně rychlé jako herní
- [x] Tma v tunelech: díly kolejí stíní z obou stran, vlaky a terén podle herního seznamu
- [x] Problikávání světla v kabině a kolísání FPS za jízdy: opravy nasazené, ve hře bez potíží (časy snímků za jízdy neměřené)
- [x] Vlastní stíny i pro nižší nastavení stínů. Hotové (`stiny_plne=1`): stíny mají všech pět vrstev bez ohledu na volbu ve hře. Uzavřeno s dávkou 3, samotné nižší nastavení se ve hře zvlášť nezkoušelo
- [x] Delší stíny kolejnic (`rezerva_sklon=75`, `koleje_predsun=100`): stín kolejnic mizel kvůli rezervě proti vlastnímu zastínění, teď pokračuje i ve třetí a čtvrté vrstvě
- [x] ~~Propojit DXVK s `rwzrychleni`: slunce, lampy, vlaky a objekty mimo záběr~~ Vlaky a věci mimo záběr jsou hotové, světla jsou v dávce 4

### Kreslení objektů

- [x] Záznam předmětů ze hry: co, kde a v jaké úrovni detailu se má kreslit
- [x] Nehybná scenérie na všechny vzdálenosti: domy, stromy a drobnosti kreslí DXVK po dávkách, včetně stínů a přepínání úrovní detailu
- [x] Zeleň, porosty v lesích a budovy vidět do 1,5 km (hra je často schová už na 250 až 500 m)
- [x] Pražce a generované lesy po dávkách
- [x] Stromy v generovaném lese naskakují po jednom, ne celý les naráz
- [x] Trať se načítá do 2 km místo 1 km
- [x] Přesná hloubka hlavní scény: v dálce už se neperou koleje, zem a domy
- [x] Pražce se v dálce netopí v násypu
- [x] Kolejnice a násyp po dávkách (samy FPS nepřidaly, hra na ně potřebovala jen 0,7 ms)
- [x] Levnější naše kreslení: kolejnice už FPS neubírají
- [x] Výhybky a další kusy trati, za jízdy bez chyb
- [x] Terén a vzdálená krajina: asi 370 kreslení složeno do 10, za jízdy bez chyb
- [x] Tunely zakryté terénem: hra si maže seznam, podle kterého má díru po přestavbě terénu vyříznout znovu. Oprava seznam vrací (`tunely=1`), ústí tunelu v Praze je ve hře otevřené
- [x] Po druhém načtení jízdy bez restartu hry klesly FPS: asi 4 000 domů a stromů zůstalo na hře, protože se jejich polohy počítaly od středu světa z minulé jízdy. Opravené, ve hře ověřené
- [x] S herními stíny (`rezim=0`) mizely stožáry, stromy a domy: počítadlo částí si spletlo frontu stínů s hlavní. Opravené, ve hře ověřené
- [x] Tráva: hra ji rychleji řadí, kreslení jí zatím zůstává. Za jízdy bez chyb
- [x] Pohyblivé věci: vlaky, vozidla a silniční provoz kreslí DXVK s polohou ze hry v každém snímku (`hybne=1`). Mimo hru se liší jen v desítkách osamocených bodů, ve hře běží bez chyb. FPS v kabině nepřidaly, za jízdy bez chyb
- [x] Ovladače kabiny kreslila hra do všech pěti vrstev stínů, celkem přes 700 kreslení na snímek. Do dvou nejvzdálenějších už nejdou (`kabina_stiny=3`). Ve hře změřeno v kabině: 54,5 → 56,8 FPS
- [x] Obsah displejů v kabině po rozjezdu zmizel, protože ho úprava brala jako stojící předmět. Teď se pohyb pozná hned v tom snímku, ve hře ověřeno za jízdy
- [x] Reflektor mašiny skoro neosvítil výhybky, dělá to i samotná hra. Výhybky jsou plochá deska a hra počítá jas jen z úhlu dopadu. DXVK teď přidává, že hrubý povrch vrací část světla ke zdroji (`reflektor=35`). Výhybky svítí jako okolní pražce
- [x] Propad ze 120 na 15 FPS u velkých lesů. Měnitelné buffery se nevešly do 256 MB paměti karty, kam smí procesor přímo psát, a karta je četla přes sběrnici. Navíc šel do každé vrstvy stínů celý les. Buffery jdou teď do běžné paměti karty a les se kreslí po čtvercích. Přehraný snímek: 160 → 14 ms, obraz stejný. Ve hře v lesích 55 až 150 FPS
- [x] Skla vozidel: kreslí je dál hra, protože záleží na pořadí a mlze. Kvůli sklu ale procházela i pevné části, které už kreslí DXVK, a ty se teď přeskakují (`skla=1`), ve hře to ušetří 0,55 ms na snímek. Celá skla převezmeme s vlastní mlhou
- [x] Díly mašiny (cedulka, světla, skla) při zoomu a pohybu kamery poskakovaly: naše DXVK je mělo až o 3 cm jinde než hra a při zoomu je hře vracelo. Opraveno a ve hře ověřeno
- [x] Reflektor při pohledu od mašiny přestal svítit na zem: hra má na světlo tři shadery a naše úprava znala jen jeden. Opraveno a ve hře ověřeno
- [x] Občasný pád při startu hry s hláškou „OUT OF MEMORY“: paměť nechybí. Hra při startu znovu ukládá odebírané scénáře ze Steam Workshopu na všech jádrech naráz a čtení XML na to není stavěné: vlákna si přepisují text i pozice v seznamech. Někdy spadne, a i když nespadne, texty ve scénářích často rozbije. Naše DLL to hlídá (`zamek_cteni=1`, `zamek_seznamu=1`). Mimo hru: bez opravy pád pokaždé, s ní 2 720 souborů bez chyby. Ve hře se od opravy neobjevil a scénáře se zapisují správně (2. 1. 2027 uzavřeno). Zkouška mimo hru po opravě výjimečně přečte jeden soubor ze tří tisíc jinak, příčina zatím není známá
- [x] Rychlejší načítání jízdy: trvalo asi 28 s a brzdí ho procesor, ne disk. Hra se u každého modelu znovu ptala, jestli ve složkách nejsou archivy, teď si odpověď pamatuje (`archivy=1`): první měření asi 25 s. Hra navíc při každém načtení znovu staví celé knihovny, ve kterých je jediný soubor bez použitelného objektu. U jedné velké knihovny to bylo 47 s. Teď se staví, jen když se obsah opravdu změní (`knihovny=1`). Knihovny objektů se čtou na 4 jádrech místo jednoho (`knihovny_vlaken=4`). Ve hře na stejné jízdě: 69 s → 14 s bez zbytečné stavby → 8 s na 4 jádrech
- [x] ~~Velké tratě se pořád načítají asi 130 s~~ Číslo bylo špatně: byl to odhad ze záznamu, ne změřené načítání. Záznam z 27. 12. na trati se 172 tisíci předměty: od spuštění hry po první obraz tratě asi 48 s i s menu, samotné načtení jízdy z toho nejvýš asi 20 s
- [x] Editor scénářů: když kamera stojí a je vidět kurzor, hra každý snímek hledá předmět pod ním a prochází celou kolejovou síť. Snímek tak trvá 23 ms místo 15 (43 místo 65 FPS). Teď hledá po 4 snímcích při pohybu kurzoru a po 16 v klidu (`editor=1`). Ve hře ověřeno

### Dávka 4: technický základ

Samo o sobě to obraz moc nezmění. Má to připravit místo pro grafiku z dávky 5, aby se efekty daly přidávat po jednom a bez předělávání. Dávka 3 je uzavřená, dávka 4 začala 28. 12. 2026.

Pořadí: 1. společný základ, vlastní mlha a barvy země v dálce, 2. zbytek kreslení přes nás, 3. světlo (stíny, AO, PBR, odrazy), 4. počasí.

- [x] Společný popis snímku pro všechny efekty: kamera, slunce, mlha, světla (31. 12. ověřeno ve hře)
- [x] Obraz s větším rozsahem jasu, aby se překrytá světla neořízla dřív, než se k nim dostane bloom
- [x] Vlastní mlha, zatím se stejným vzhledem jako ve hře
- [x] Průhledné věci v našem DXVK: skla vozidel, průhledné části domů, a přesná hloubka i pro ně (31. 12. ověřeno ve hře)
- [x] Voda, obloha, světla a herní efekty (kouř, déšť, sníh) kreslené přes nás. Malá světla přitom nesmí v dálce zhasínat (31. 12. ověřeno ve hře)
- [x] Vlastní obloha, kterou jde za jízdy plynule měnit (1. 1. 2027 ověřeno ve hře)
- [x] Jeden společný stav počasí: déšť, sníh, mokro, teplota, vítr, oblačnost a roční období trati. Vychází z počasí hry a čtou ho všechny efekty (31. 12. ověřeno ve hře)
- [x] Vlastní systém částic na grafické kartě: vítr, proudění za jedoucím vlakem, náraz o zem, osvětlení lampami a reflektorem. Pomůže i FPS: déšť 3D počasí stojí na procesoru asi 3 ms na snímek a jeho mraky dalších 1,6 ms (naměřeno 103 → 68 FPS). Déšť a sníh s větrem a sklonem podle rychlosti hotové, 29. 12. ověřeno ve hře. Proudění kolem jedoucího vlaku a víry za ním 31. 12. ověřeno ve hře
- [x] Mapa zakrytí shora: kam prší a sněží, a kde je sucho (pod střechou, mostem, v tunelu). Déšť zastaví i prosklená střecha a pod úzkými věcmi nezůstávají suché obrysy. 29. 12. ověřeno ve hře
- [x] Vrstva na povrchu věcí (sníh, voda, námraza), u každého vozu zvlášť a s pamětí, aby přibývala a ubývala postupně. Mokro, louže a sníh hotové, 29. 12. ověřeno ve hře. Paměť u každého vozu zvlášť (vzor drží na voze, pod střechou se mění postupně), paměť země pod stojícím vlakem do 256 m a zem zasněžená celá bez meze sklonu 31. 12. ověřeno ve hře
- [x] Pohyb každého bodu mezi snímky a paměť minulých snímků, potřebuje je AO, mraky i rozmazání pohybem (31. 12. ověřeno ve hře)
- [x] Světlo v prostoru: mlha, lampy, slunce a mraky ze stejného výpočtu (první verze). Záře lamp a mlha ve dne 1. 1. 2027 ověřené ve hře, paprsky slunce a hezčí vzhled jsou v dávce 5
- [x] Vlastní stíny s vrstvami nezávislými na nastavení hry. Ovladače kabiny se pak budou do vrstev dělit podle dosahu a velikosti bodu, ne podle pořadí vrstev hry (1. 1. 2027 ověřeno ve hře)
- [x] Barvy země v dálce: za načteným terénem hra kreslí zem jen jednou barvou. Které textury kde leží, je uložené v souborech trati (`MixMap`), takže se z nich dá složit barevná mapa až k obzoru. Kde trať malovaná není, použije se barva trávy, kterou hra dává nablízku
- [x] Základ PBR: výška, normály a lesklost odhadnuté z textur ([návrh](docs/dxvk.md#napodobené-pbr)) a světlo, které s nimi počítá. Až po stínech a AO (1. 1. 2027 ověřeno ve hře)
- [x] Základ AO: výpočet v plném rozlišení, skládaný z více snímků (31. 12. ověřeno ve hře)
- [x] Základ odrazů: obraz okolí pro mokré vozy a louže se bere z toho, co je v záběru. 29. 12. ověřeno ve hře
- [x] Displeje a kontrolky v kabině jako zdroj světla. Displej se má poznat sám podle toho, že svítí a mění obsah, ne podle mašiny (31. 12. ověřeno ve hře)
- [x] Oprava: při rychlé změně pohledu problikávaly kontrolky. Zapnutí každého dílu se teď ověřuje v každém snímku (28. 12. ověřeno ve hře)
- [x] Oprava: při rychlé změně pohledu visela lyžina sběrače chvíli ve vzduchu. Poloha každého dílu se teď ověřuje v každém snímku (28. 12. ověřeno ve hře)
- [x] Oprava: v noci na nádraží v lesích spadlo FPS na polovinu, protože se stromy kreslily znovu do stínů uvnitř kabiny. Na stejném místě teď 30 → 61 FPS
- [x] Oprava: po vypnutí a zapnutí vlastních lesů za jízdy zůstaly lesy prořídlé (1. 1. 2027 ověřeno ve hře)
- [x] Oprava: světlo z lamp mělo na budících ostrý okraj. Úprava pro šikmé světlo teď u blízkých lamp skoro neplatí (31. 12. ověřeno ve hře)
- [x] Lampy osvítí i vzduch kolem sebe v dešti, sněhu a mlze. Ve hře to funguje, síla sedí a jas deště už nebliká. Záře ale ještě mizela podle pohledu kamery, protože ji na obloze zakryly 3D mraky, které hra kreslí až po ní. Teď se přidává až za mraky (`svetlo_nakonec`). Ve velké stanici ale měla záři jen část lamp a občas byla ostře uříznutá: chyba v našem shaderu, kvůli které paprsek po minutí jedné lampy přišel i o další. Opraveno, záře má dohled 300 m (1. 1. 2027 ověřeno ve hře)
- [x] Lampy v kabině: světlo občas samo zhaslo, protože ho zakryla vnější skříň vlastního vozu. Opraveno (1. 1. 2027 ve hře po přepínání pohledů drží)
- [x] Stíny přepínačů, které jsou blízko sebe, se slévaly dohromady. Opraveno (`strecha_okraj=1`, 2. 1. 2027 ověřeno ve hře)
- [x] Rozsvícená kabina brala FPS (ve stejném pohledu zhasnuto 55, rozsvíceno 43 až 45, po opravě 48 až 49). Lampa pod stropem vrhá stíny do všech stran. Hra pro ni připravovala i stíny věcí stovky metrů daleko, i když svítí jen na 4 m (`bodove_orez=2`), a její shader četl stíny 36krát i tam, kam lampa nesvítí (`bodove_rychle`, na kartě 0,5 ms místo 1,55 ms se stejným obrazem). Změřeno ve hře 2. 1. 2027. Zbytek je cena samotné lampy, jak ji má model
- [x] Záře u všech světel občas na čtvrt vteřiny zesílí nebo zhasne. Hra si světla v seznamu za běhu přehazuje a my ho čteme po částech, takže některé světlo chybělo a jiné se počítalo dvakrát. Opraveno (1. 1. 2027 ověřeno ve hře)
- [x] Páky, knoflíky a další malé věci v kabině nemají stín od lamp. Do mapy stínů se braly jen díly větší než 40 cm. Opraveno (1. 1. 2027 ověřeno ve hře)
- [x] ~~U světel vlaků je ve dne vidět lehké problikávání ploch (z-fighting)~~ Chyba modelu: rozsvícené světlo je ploška těsně u skla lampy. Zkoušeli jsme ji přitáhnout ke kameře (`svetla_vpred`), ve hře to nestačí, nechává se tak
- [x] AO dělalo při couvání na voze pruhy a otisky madel a dveří. Koncový vůz jednotky 460 má skříň v modelu otočenou naležato, naše sledování vozů ho proto každý snímek zahodilo a AO jeho bok bralo jako krajinu (2. 1. 2027 ověřeno ve hře)
- [x] AO u sběrače dělalo za jízdy rozmazané skvrny (2. 1. 2027 ověřeno ve hře)
- [ ] Na střeše vozu z některých pohledů chybí stín sběrače a krabic. Příčina nalezena 2. 1. 2027: hra tyhle díly do stínů za jízdy neposílá a naše vlastní jsme u každého vlaku, který se jednou rozjel, vynechávali. Opraveno, zkouška mimo hru prošla, čeká na vyzkoušení ve hře
- [x] Stíny vlaku při velmi pomalé jízdě a couvání neblikají ani nezůstávají pozadu. Vůz pomalejší než asi 2 km/h se bral jako stojící (31. 12. ověřeno ve hře)
- [x] Světlo lamp neprochází střechou a stěnami kabiny. Hra u lamp žádné zakrytí nepočítá, vyřeší to vlastní stíny lamp se skutečnou mapou stínu pro každou lampu. Druhá verze má ve hře hladké okraje, ale stíny pomalu ujížděly a po pár centimetrech cvakly zpátky: i stojící lokomotiva se pořád nepatrně plazí. Poloha dílů kabiny se teď počítá přesně v každém snímku (1. 1. 2027 ověřeno ve hře, stíny drží)
- [x] Světlo displejů a odraz lamp v kabině se počítá na čtvrtině bodů. Dohromady stály přes 3 ms na snímek ve 4K (2. 1. 2027 změřeno ve hře: 0,7 a 1,0 ms)
- [x] Opravy po zkoušce deště a sněhu, 29. 12. ověřeno ve hře:
  - [x] kapky při rychlé jízdě letěly jiným směrem, než mířila jejich čárka
  - [x] tmavé čáry přes celý obraz za rychlého letu v dešti: kapka s jedním koncem za kamerou se roztáhla přes obrazovku
  - [x] kapky a lesk na vozech zmizí, když začne sněžit
  - [x] sníh drží do sklonu 60° a od 25° ho pomalu ubývá
  - [x] když leží sníh, je obraz o něco světlejší (`snih_jas=15`)
- [x] Opravy po druhé zkoušce sněhu, 31. 12. ověřeno ve hře:
  - [x] vločky visí ve světě a kamera mezi nimi proletí, dřív se hýbaly s obrazem. 31. 12. ověřeno ve hře
  - [x] kolem vysoko položené kamery nezůstává čtverec bez sněhu. 31. 12. ověřeno ve hře
  - [x] jemnější sníh na malých věcech, třeba na návěstidlech. 31. 12. ověřeno ve hře
  - [x] zem pod vlakem nebliká mezi bílou a holou, ani když vlak dlouho stojí. 31. 12. ověřeno ve hře
  - [x] vůz po průjezdu tunelem neztratí svůj sníh
  - [x] okraj sněhu u střech nástupišť je rovný. Zuby dělal starý překladač shaderů. 31. 12. ověřeno ve hře
  - [x] po kraji nástupiště podél vlaku nejezdí s kamerou zuby. 31. 12. ověřeno ve hře
  - [x] s vypnutým bloomem sněží také náš sníh a zastaví ho střecha. 31. 12. ověřeno ve hře
- [x] Opravy po třetí zkoušce, 31. 12. ověřeno ve hře:
  - [x] AO za jízdy nedělá na vozech tmavé stíny, které po nich jezdí. 31. 12. ověřeno ve hře
  - [x] sníh se víří kolem celého vlaku najednou, ne u každého vozu zvlášť
  - [x] vločky a zvířený sníh jsou bílé, dřív měly modrý odstín mlhy. 31. 12. ověřeno ve hře
  - [x] sněhová mlha podél jedoucího vlaku a za ním (`snih_mlha=100`)
  - [x] v tunelu je za sněhu tma, světlejší je jen okolí pod širým nebem
  - [x] stěny tunelu nejsou zevnitř bílé. 31. 12. ověřeno ve hře
- [x] Opravy po čtvrté zkoušce, 31. 12. ověřeno ve hře:
  - [x] v tunelu jsou okna kabiny tmavá, ne šedá. Hra vrstvě s kapkami na oknech nedává vědět, že je v tunelu (`sklo_tunel=90`)
  - [x] kolik sněhu vlak smete z koleje, záleží na rychlosti
  - [x] vozy mají paměť, i když je hra zrovna neposílá: drží se sousedů v soupravě. Sníh jim v dešti roztaje a víření ani mlha neodskočí stranou nebo na vedlejší kolej
  - [x] zvířený sníh je hustší, z větších a průhledných chomáčů, a je vidět na dvojnásobnou dálku
  - [x] sněhová mlha sahá podél celého vlaku a za posledním vozem se ohýbá podle trati
  - [x] zvířená voda je tmavší a průhlednější, svítí v ní jen lampy
  - [x] sníh pod vlakem v dešti roztaje za pár minut, dřív za čtvrt hodiny
  - [x] AO se z ostrého úhlu na okamžik nenatáhne
  - [x] mlha a srážky přejdou plynule i tehdy, když hra při přepnutí počasí na chvíli zatuhne (31. 12. ověřeno ve hře)
  - [x] víření a sněhová mlha za vlakem začínají až kolem 40 km/h, volba `vir_od` (31. 12. ověřeno ve hře)
- [ ] Každý efekt s vlastním vypínačem a měřením, kolik stojí. Ceny efektů jsou na jednom řádku v záznamu. Za jasna venku a v noci v kabině ověřeno, zbývá déšť

### Aplikace a uzavřené testování (před dávkou 5)

Aplikace i instalace mají být rovnou v podobě pro vydání, ne zkušební verze. Jakmile budou hotové, začne uzavřené testování (closed beta) a souběžně s ním vývoj dávky 5.

- [ ] Aplikace **RailWulkan**: instalace, odinstalace a nastavení i za běhu hry. Celá v Rustu, jedno malé okno s co nejmíň prvky. Jen pro 64bitovou hru
  - [ ] *(Hotové, čeká na vyzkoušení ve skutečné hře.)* Jedno exe na nastavení, ve kterém se vyzná začátečník i pokročilý: nahoře předvolby nízké až ultra, pod „Podrobné nastavení“ každý dohled zvlášť, u stínů dosah a velikost každé vrstvy, zastínění, déšť a sníh
  - [ ] Změřit, kolik FPS stojí každá ze čtyř kvalit, a podle toho je doladit
  - [ ] *(Hotové, čeká na vyzkoušení ve skutečné hře.)* Počasí, denní doba a sezóna přímo z aplikace, za jízdy. Před první změnou se zeptá, jestli je jízda uložená
  - [ ] Síla světel v noci jako volba, teď jsou o něco silnější, než by měla být
  - [ ] *(Hotové, čeká na vyzkoušení ve skutečné hře.)* Vlastní lesy fungují jen spolu s převzetím kreslení a krajinou do dálky, v aplikaci je to jeden přepínač
  - [ ] *(Hotová, čeká na vyzkoušení ve skutečné hře.)* Instalace sama najde hru, uloží, co v ní bylo předtím, a obě knihovny vymění vždy společně. Zapíše všechny volby, protože bez nich je většina zrychlení vypnutá
  - [ ] *(Hotová, čeká na vyzkoušení ve skutečné hře.)* Odinstalace po sobě uklidí všechno včetně záznamů a vrátí hru do původního stavu
- [ ] Balíček a zkouška na jiném počítači, pokud to půjde i na jiné verzi hry
- [ ] Zkontrolovat zrychlení materiálů ve dne, v dešti, v mlze a na dalších tratích
- [ ] Uzavřené testování: kolem 20 lidí, každý dostane osobní kód na jeden počítač
  - [ ] *(Běží a první verzi si stáhl, zbývá vyzkoušet kódy.)* Server na vlastním počítači: kódy, jejich uvolnění a zablokování, každou novou verzi si sám stáhne a ověří její podpis. Žádnou stránku nemá, mluví jen s aplikací
  - [ ] *(Hotové, čeká na vyzkoušení se skutečným serverem.)* Aplikace novou verzi nabídne, stáhne a vymění i sama sebe. K předchozí verzi se dá vrátit a výpadek serveru nikomu hraní nevezme
  - [ ] *(Hotové, čeká na vyzkoušení ve skutečné hře.)* Mód bez platného kódu se nezapne a hra běží jako bez něj. Kontroluje se jen při startu, za jízdy nikdy. Totéž, když hru aktualizují nebo karta neumí Vulkan, a aplikace řekne proč
  - [x] Nahlášení chyby tlačítkem v aplikaci (2. 1. 2027 přišlo první hlášení od testera). Před odesláním jde vidět, co přesně odejde, a jméno uživatele se odstraní
  - [x] [Návod pro testery](docs/navod-pro-testery.md) a aplikace ke stažení tady na GitHubu. Mód vydá až server, a jen s platným kódem
  - [x] Vyzkoušet na cizím počítači: mód se na něm nainstaloval a běží (2. 1. 2027, NVIDIA)
  - [ ] Vyzkoušet s kartou AMD
- [x] Aplikace 0.4.3: nová verze se nabídne ještě před zadáním kódu, kód jde zkopírovat a vložit, spojení se serverem už náhodně nepadá
- [ ] *(Hotové, čeká na vyzkoušení u testera.)* Aplikace 0.4.4: s upravenými shadery (RW Enhancer) nefunguje počasí, mlha ani světla módu. Aplikace je pozná podle otisků, uloží a vrátí původní, po vypnutí nebo odebrání módu je dá zpátky
- [ ] Další verze aplikace
  - [ ] Mód sám ohlásí, když se některý efekt ve hře nechytil, i z jiného důvodu než kvůli shaderům (třeba vypnuté dynamické osvětlení v nastavení hry), a aplikace poradí, co s tím
  - [ ] Hlášení o pádu se pošle na server samo. Teď odejde, jen když na něj tester klikne. Zároveň upravit návod, který slibuje, že se nic samo neposílá
  - [ ] Dvě větve: veřejná (zatím třeba jen výkon) a soukromá, ve které se zkouší dávka 5
- [ ] Po veřejném vydání kódy zmizí a aktualizace i hlášení chyb půjdou přes GitHub

### Dávka 5: grafika

- [ ] Koleje a náspy dál než 2 km. Hra je staví jen v načtených čtvercích trati, takže je v dálce musíme kreslit sami ze souborů trati, stejně jako už stromy a stavby. Dosah až 6 km
- [ ] Husté lesy až do 6 km: v okolí 11 × 11 km může být i 10 milionů stromů, takže vzdálené části bude potřeba kreslit řidší
- [ ] *(Hotové, čeká na vyzkoušení ve skutečné hře.)* Dosah v dálce zvlášť pro stromy, stavby a lesy. V aplikaci jsou čtyři posuvníky do 6 km, na Ultra všechny naplno. Koleje zatím končí na 2 km
- [ ] Vzhled vlastní mlhy, mlha osvětlená lampami a sluncem. Sněhová mlha za vlakem (`snih_mlha`) už se počítá ve stejném prostoru a má se s ní spojit do jedné. V noci je teď mlha moc světlá, má být tmavá a svítit jen kolem lamp a reflektorů
- [ ] Mlha podle krajiny: drží se v údolích, nad řekou a v zářezech, kopce z ní vyčnívají. Počítá se z výšek terénu, které už čteme kvůli lesům v dálce (bod po 8 m)
  - [ ] tekoucí mlha: vítr a sklon svahu ji ženou, přelévá se přes hřebeny a stéká do údolí. Zjednodušený výpočet shora jako u mělké vody, žádná plná simulace proudění
  - [ ] ráno se v údolích drží nejdéle a se sluncem se pomalu rozpustí, projíždějící vlak ji rozhrne
- [ ] Sníh, který se opravdu usazuje: na náraznících, střechách vozů a na okolí
- [ ] Vysoký sníh: skutečná vrstva 20 až 30 cm i víc, ne jen bílá barva. Výška a síla sněhu půjde nastavit. Kde chodí lidé (perony, přechody, cesty), tam sníh není nebo je vyšlapaný, a koleje zůstanou vyjeté. Ostrá mez sklonu (asi 35°) platí až pro něj, bílá barva sahá do 60° a pomalu slábne
- [ ] Sníh zvířený za soupravou a rozfoukaný větrem. Základ je hotový v dávce 4, zbývá vítr a doladit průhlednost
- [ ] Tlaková vlna kolem rychlého vlaku: čelo odhodí sníh do stran, podél vozů ho to strhává a za posledním vozem se točí, takže průjezd 160 km/h sfoukne sníh i z kraje nástupiště. Jen jednoduchý vzorec podle rychlosti laděný od oka, žádná simulace proudění
- [ ] Projíždějící vlak smete z koleje kus sněhu a za sněžení se zase pomalu zapadne. Pro bílou vrstvu se připravuje, stejně se musí chovat i pozdější vysoký sníh
- [ ] Zamlžená a namrzlá skla
- [ ] Déšť: kapky a stékání po sklech, mokré povrchy, voda zvířená za vlakem. Zvířená voda je teď skoro neviditelná, najít střed mezi ní a původní moc světlou
- [ ] Animované kapky na vozech: přibývají, stékají po bocích a za jízdy je vítr žene dozadu
- [ ] Slunce: paprsky, oslnění, záře v mlze. V denní mlze teď paprsky vidět nejsou
- [ ] Volumetrické světlo: paprsky slunce, lamp a reflektorů ve vzduchu, které přeruší stín stromu, sloupu nebo střechy. Záře lamp z dávky 4 už ve vzduchu je, ale stíny v ní nejsou
- [ ] Volumetrické mraky
- [ ] Hezčí vlastní obloha: barvy, slunce a přechod k obzoru. Základ z dávky 4 je zatím vypnutý (`obloha=0`), změřit i kolik stojí
- [ ] Obloha z HDRI: snímky skutečného nebe s plným rozsahem jasu, které zároveň osvětlují scénu a dávají odrazy. Jen z volně šiřitelných zdrojů
- [ ] Měnící se počasí s vlastní oblohou
- [ ] Přepnutí ročního období bez kousnutí. Hra při něm znovu načítá modely a textury najednou
- [ ] Vítr ve sněhu a dešti: zafoukané srážky se dostanou i tam, kde nad místem něco je, třeba šikmo pod střechu nebo na nástupiště z boku, čím silnější vítr, tím dál. Za překážkou po větru zůstane méně sněhu, před ní závěj
- [ ] Vlastní počasí místo herního: launcher ho půjde vynutit a autoři tratí a scénářů do něj budou moct převést to svoje (až později)
- [ ] Plynulé přepínání úrovní detailu, bez poskočení
- [ ] Ploché 2D stromy zblízka jako 3D modely, které už má hráč nainstalované
- [ ] Měkké stíny a doladění vzhledu AO. Stíny v kabině jemnější a se silným vyhlazením okrajů
- [ ] Co využije PBR: mokré povrchy, námraza, lesk laku, skla a kolejnic
  - [ ] odrazy na kolejnicích: ojetá hlava kolejnice se má lesknout a odrážet oblohu a světla. Teď zrcadlí jen louže a mokré vozy, koleje ne
  - [ ] normálové mapy: drobný reliéf povrchu (spáry, nýty, štěrk), který reaguje na světlo. Kde je model má, vzít ty jeho, jinde odhad z barevné textury, jehož základ je z dávky 4
  - [ ] mapy drsnosti (roughness): každé místo textury má vlastní lesk, takže lak, rez, beton a sklo odrážejí světlo různě
  - [ ] rozptyl světla pod povrchem (subsurface scattering): listí, tráva, sníh a lidská kůže trochu prosvítají, hlavně proti slunci
- [ ] Noc v kabině: displeje a kontrolky svítí na pult a páčky, obrazovky se odrážejí v desce, tunel osvětluje jen reflektor. Hlavně displej vysílačky: teď okolí skoro neosvětlí
- [ ] Světlo od lamp má barvu té lampy: v kabině, na zemi i ve vzduchu. Lampy u trati mají ve hře často nastavené čistě bílé světlo, i když samy svítí třeba do žluta. Barva se proto musí vzít ze vzhledu lampy
- [ ] Rozmazání pohybem, s vypínačem
- [ ] Nový bloom: když se v obraze překryje víc světel (lampy, reflektory vlaku), nesmí se slít do bílé nebo do čisté červené. Světla se musí sčítat s rezervou jasu a teprve nakonec stlačit tak, aby jim zůstala barva. První krok je připravený: záře si drží barvu lampy (`bloom`, `prepaly`), čeká na vyzkoušení ve hře Nejvíc je to vidět, když se reflektor kříží s jiným světlem, a na displeji vysílačky. Sníh na slunci teď svítí až moc
- [ ] Planární odrazy: voda, velké louže a skla přesně zrcadlí i to, co není v záběru. Scéna se kvůli nim kreslí podruhé, takže jen pro vybrané plochy a s vypínačem
- [ ] Barevné ladění obrazu (color grading): kontrast, teplota a nádech barev podle denní doby a počasí, s vypínačem a silou
- [ ] Další efekty: expozice, odrazy, vyhlazování hran

### Velká optimalizace (po dávce 5)

Až bude hotová grafika a bude jasné, co kolik stojí. Stav před dávkou 5 na porovnání: kabina v noci za jasna ve 4K, zhasnuto, 55 FPS. Karta jede na 100 % a snímek jí trvá 18,4 ms: věci 6,8, stíny a světla 8,6, zbytek 3,0. Z toho naše vlastní efekty 4,3 ms.

- [ ] Stíny a světla (8,6 ms): projít herní shadery jeden po druhém, změřit je a ty drahé nahradit levnějšími se stejným obrazem, jako u lampy v kabině
- [ ] Naše efekty (4,3 ms a k tomu všechno z dávky 5): zastínění koutů (AO) 2,1, odraz lamp 1,0, displeje a střecha 0,7, světlo v prostoru 0,3, mlha 0,2
- [ ] Věci (6,8 ms): co je zakryté nebo mimo záběr, nekreslit
- [ ] Déšť, sníh a venkovní pohled: totéž měření a nejdražší kusy
- [ ] Procesor: znovu změřit, co brzdí, až bude mít karta rezervu
- [ ] Kabina: FPS jsou v ní nižší než venku, snímek je o 2,8 ms delší. Kreslení po dávkách by nepomohlo: z 1,35 ms je Direct3D jen asi 0,1 ms, zbytek je procházení modelů. Páky a budíky proto hra kreslí do stínů jednou místo třikrát (`ovladace_jednou=1`), ve hře to ušetří 0,65 ms na snímek. Příprava částí modelů dopředu (`uzly_predem`) ve hře nepomohla a je vypnutá
- [ ] Vzdálené vrstvy našich stínů se překreslují po 8, 16 a 32 snímcích, blízké a pohyblivé věci každý snímek (`mezipamet=1`). Mimo hru ušetří asi 1 ms na snímek, ve hře zatím jen 0,23 ms, protože se obnovují zbytečně často. Po opravě se obnovují skoro tak zřídka, jak mají, ale od té doby, co stíny běží na jiném jádru, to snímek nezkracuje (13,4 ms zapnuté, 12,7 ms vypnuté, kolísání asi 1 ms). Změřit znovu a případně vypnout
- [ ] Víc jader pro procházení scenérie

### Vydání v1 (po velké optimalizaci)

- [ ] Opravit, co najde uzavřené testování
- [ ] Doplnit do aplikace volby z dávky 5
- [ ] Veřejné vydání

### Dávka 6: po vydání v1

- [ ] Panel s nastavením přímo přes obraz hry, se stejnými volbami jako aplikace
- [ ] Kratší načítací obrazovka: modely a textury, které kreslíme sami, už nemusí načítat hra. Simulaci (koleje, vlaky, skripty, scénář) si hra načítá dál. Čtení všech modelů a textur jedné velké trati trvá na 4 vláknech asi 3 s, měřeno bez nahrání do karty a nejspíš z mezipaměti Windows. Hotové a mimo hru ověřené: profily kolejí a silnic (přes tisíc souborů) na víc jádrech (`prurezy=1`). Zbývá zjistit, na co hra asi 2 s jen čeká
- [ ] Úrovně detailu v lese pro každý strom zvlášť
- [ ] Velký čtverec trati se rozebírá najednou, 30 až 105 ms v jednom snímku. Je to 31 z 32 posledních záseků nad 50 ms při rychlém letu, při běžné jízdě přijde vzácně. Rozdělit do více snímků je riziko, hra by viděla rozpracovaný čtverec
- [ ] Nápad: stavba tratí ve víc lidech po síti. Nejdřív scenérie, protože ji už kreslí DXVK. Koleje, návěstidla a terén jsou těžší, počítá s nimi simulace

## Výkon procesoru (`rwzrychleni`)

- [x] Profil hry: brzdí ji jedno jádro procesoru
- [x] Rychlejší volání `Call` ze skriptů vozidel: 35–36 → 36–40 FPS
- [x] Materiály bez zbytečného ukládání stavu grafiky: 41–42 → 47–48 FPS
- [x] Levnější záblesky světel (Headlight Flares): 39 → 41 FPS
- [x] Záblesky na dlouhých tratích: přes 12 000 světel přeteklo paměť s 8 192 místy. Po zvětšení 5,4 → 3,85 ms na snímek
- [x] Zhasnutá světla kontrolovat jen jednou za 8 snímků: 1,9 ms na snímek na dlouhé trati
- [x] Rozsvícení a zhasnutí reflektoru ověřené ve hře v noci
- [x] Tři zrychlení najednou, změřeno ve hře na jednom místě: 48 → 59 FPS
  - záblesky dál, než jsou vidět, se nekontrolují, dokud k nim kamera nemůže dojet: 1,8 ms na snímek
  - hledání předmětu pod myší jen občas místo každého druhého snímku: 1,0 ms
  - paměť pro scenérii se vyžádá dopředu: 0,6 ms
- [x] Úseky trati mimo záběr, kde není co dělat, se neprocházejí. Ve hře ušetří 0,55 ms na snímek
- [x] Rozbor scenérie. ~~Řazení podle materiálů~~ by dalo asi 1 FPS, nevyplatí se.
- [x] Rozbor stínů: na maximu asi 26 % hlavního vlákna
- [x] Prvních 30 s po načtení jízdy jen 15 až 19 FPS: velkou část bralo zapomenuté měření skriptů (další řádek). Po jeho vypnutí už FPS na začátku nízké nejsou
- [x] Zapomenuté měření času skriptů: hra při startu nenastaví jeden příznak, měří pak každý skript a výsledek nikde neukáže. Vypnutí ušetří ve hře 1,15 ms na snímek (51,5 → 54,7 FPS na jednom místě), po načtení jízdy by to mělo být víc. Hotové v `rwzrychleni` (`casovac=1`) a ověřené ve hře
- [x] Skripty přejezdů a návěstidel dál než 2 km běží 8× za vteřinu a dostanou nasčítaný čas (`skripty=1`). Mimo hru se závory zavírají stejně, nejvýš o 0,1 s jinak. Ve hře změřeno v kabině: 50,7 → 54,9 FPS. Uzavřeno s dávkou 3, vzdálené závory se ve hře zvlášť nesledovaly
- [x] Naše kreslení scenerie a stínů běží na dalších jádrech procesoru (`vlakna=7`): v kabině na velkém nádraží 22,3 → 17,7 ms na snímek, asi 45 → 56 FPS. Projeté z hlavního nádraží do Libně
- [x] `bez_stavu`: ve dne bylo slunce bílý čtverec. Opraveno a ověřeno ve hře
- [x] ~~Levnější herní stíny~~ Nahradily je vlastní stíny v DXVK
- [x] Cukání při načítání, rušení kolizí: 2 000 zrušení 64,6 → 0,08 ms (mimo hru), ve hře ze záseků zmizely
- [x] ~~Zbylé krátké záseky při rychlém letu nad tratí~~ Řeší bod „Zbylé cukání při letu“ nahoře
- [x] ~~Ověřit na jiné verzi hry a jiném počítači~~ Je v části „Aplikace a uzavřené testování“

FPS jsou z různých míst a nastavení, takže se nedají sčítat ani porovnávat mezi řádky.
