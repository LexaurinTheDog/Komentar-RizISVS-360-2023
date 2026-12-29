# Kapitola 1 — Části první a druhá (hlavy I až III): předmět, pojmy, informační koncepce, řízení informatiky, provozní dokumentace (§ 1–13)

**Téma kapitoly:** Kapitola komentuje část první (§ 1 a 2) a hlavy I až III části druhé (§ 3 až 13) vyhlášky č. 360/2023 Sb., o dlouhodobém řízení informačních systémů veřejné správy, v místní konsolidaci účinné od 1. července 2024 (původní znění; zdroj neuvádí konec účinnosti a novela v místní sbírce nalezena nebyla, pozdější změny nelze ani tvrdit, ani vyloučit). Vyhlášku vydala Digitální a informační agentura (dále jen „Agentura“), která je podle § 2 bodu 17 zákona č. 2/1969 Sb. jedním z dalších ústředních orgánů státní správy, a to podle § 12 odst. 1 písm. a) až c) zákona č. 365/2000 Sb., o informačních systémech veřejné správy a o změně některých dalších zákonů (dále jen „zákon“), ve znění zákona č. 261/2021 Sb. a zákona č. 471/2022 Sb., k provedení § 5 odst. 2 písm. j) a k), § 5a odst. 2 až 4 a § 6o odst. 4 zákona. Jde o prováděcí právní předpis jiného správního úřadu ve smyslu čl. 79 odst. 3 Ústavy, který smí být vydán jen „na základě a v mezích zákona“: vyhláška konkretizuje povinnosti, které zákon orgánům veřejné správy již ukládá (vytvářet a vydávat informační koncepci, provozní dokumentaci, hodnotit ekonomickou výhodnost a zajistit si atestaci), nové povinnosti nad rámec zákona však zakládat nemůže. Zákon je v komentáři ověřován v místní konsolidaci účinné od 1. listopadu 2026, v níž zmocňovací ustanovení § 12 odst. 1 písm. a) až c) dosud platí. Vyhláška č. 529/2006 Sb., o požadavcích na strukturu a obsah informační koncepce a provozní dokumentace a o požadavcích na řízení bezpečnosti a kvality informačních systémů veřejné správy (vyhláška o dlouhodobém řízení informačních systémů veřejné správy), byla zrušena § 32 vyhlášky č. 360/2023 Sb.; podle jejího znění se však v přechodném období dosud postupuje (§ 31 odst. 2).

Kapitola pokrývá tři vrstvy dlouhodobého řízení. První vrstvou je **informační koncepce orgánu veřejné správy** (§ 3 a 4), strategický dokument podle § 5a odst. 2 zákona, v němž orgán stanoví dlouhodobé cíle a obecné principy pořizování, architektonických změn, vytváření, správy, provozování, užívání a rozvoje svých informačních systémů. Druhou vrstvou je **řízení informatiky** v pěti oblastech (§ 5 až 10) – strategie a organizace, pořízení a změny, provoz včetně povinnosti státních orgánů užívat doménu .gov.cz, poskytování služeb a útlum a ukončování systémů. Třetí vrstvou je **provozní dokumentace** jednotlivých informačních systémů (§ 11 až 13), kterou orgány podle § 5a odst. 3 zákona vytvářejí „na základě vydané informační koncepce“; splnění obou povinností prokazují atestem (§ 5a odst. 4 zákona), jehož postupy stanoví vyhláška č. 530/2006 Sb., o postupech atestačních středisek při posuzování dlouhodobého řízení informačních systémů veřejné správy (v místní konsolidaci účinné od 1. července 2024, ve znění vyhlášky č. 153/2024 Sb.), která na vyhlášku č. 360/2023 Sb. odkazuje v poznámce pod čarou. Řízení životního cyklu, dekomponování, strukturování dat, technické požadavky, hodnocení ekonomické výhodnosti a závěrečná ustanovení jsou předmětem kapitoly [02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md), příloha s metodou celkových nákladů na vlastnictví kapitoly [03-priloha.md](03-priloha.md).

**ÚVODNÍ USTANOVENÍ**

### § 1 — Předmět úpravy

> **§ 1 — Předmět úpravy**
>
> Tato vyhláška stanoví
>
> - a) požadavky na strukturu a náležitosti informační koncepce orgánu veřejné správy a postupy orgánů veřejné správy při jejím vytváření, vydávání a při vyhodnocování jejího dodržování,
>
> - b) požadavky na řízení informačních systémů veřejné správy (dále jen „informační systém“) a dekomponování informačních systémů,
>
> - c) technické požadavky na informační systémy,
>
> - d) pravidla pro strukturování dat v informačních systémech,
>
> - e) požadavky na strukturu a náležitosti hodnocení ekonomické výhodnosti způsobu provozu informačních systémů, hodnocení ekonomické výhodnosti provozu informačních systémů a hodnocení ekonomické výhodnosti využití poptávaného cloud computingu a postup při jejich provádění a
>
> - f) požadavky na strukturu a náležitosti provozní dokumentace a na rozsah provozní dokumentace předkládané při atestaci.

**Výklad:**

#### Funkce ustanovení a vazba na zmocnění

§ 1 je vymezovací ustanovení: samo práva a povinnosti nezakládá, ale určuje šest okruhů úpravy, z nichž každý odpovídá konkrétnímu titulu zmocnění v § 12 odst. 1 zákona a konkrétnímu prováděnému ustanovení zákona:

| § 1 | Prováděné ustanovení zákona | Zmocnění (§ 12 odst. 1 zákona) | Provedení ve vyhlášce |
|---|---|---|---|
| písm. a) informační koncepce | § 5a odst. 2 | písm. b) | § 3 a 4 |
| písm. b) řízení informačních systémů a dekomponování | § 5a odst. 2 | písm. b) | § 5 až 10, § 14 až 21, § 22 |
| písm. c) technické požadavky | § 5a odst. 2 | písm. b) | § 24 až 27 |
| písm. d) strukturování dat | § 5a odst. 2 | písm. b) | § 23 |
| písm. e) hodnocení ekonomické výhodnosti | § 5 odst. 2 písm. j) a k), § 6o odst. 4 | písm. a) | § 28 až 30, příloha |
| písm. f) provozní dokumentace a její rozsah při atestaci | § 5a odst. 3 a 4 | písm. c) | § 11 až 13 |

Zmocnění podle § 12 odst. 1 písm. b) zákona v místní konsolidaci účinné od 1. listopadu 2026 zahrnuje vedle informační koncepce, řízení, dekomponování, technických požadavků a strukturování dat také „bezpečnostní požadavky na zajištění důvěrnosti, integrity a dostupnosti informací zpracovávaných v informačních systémech veřejné správy spravovaných orgány veřejné správy, které nejsou orgány nebo osobami, kterým se ukládají povinnosti v oblasti kybernetické bezpečnosti podle zákona upravujícího kybernetickou bezpečnost“. § 1 vyhlášky tento okruh výslovně neuvádí, věcně jej však provádí § 12 odst. 5 (minimální obsah bezpečnostní dokumentace). Zda byl tento titul součástí zmocnění již ve znění citovaném v úvodní větě, nelze bez historických konsolidací zákona v místní sbírce ověřit; jde o místo k ověření. Ostatní tituly § 12 odst. 1 zákona vyhláška nevyužívá – zejména postupy atestačních středisek (§ 12 odst. 1 písm. d) zákona) upravuje samostatná vyhláška č. 530/2006 Sb., která provádí § 6d odst. 1 písm. b) zákona.

#### Osobní a věcná působnost

Adresátem vyhlášky je „orgán veřejné správy“ ve smyslu legislativní zkratky § 1 odst. 1 zákona, tj. státní orgány, orgány územních samosprávných celků a státní právnické osoby (vymezené v § 2 odst. 2 písm. e) zákona). Legislativní zkratka „informační systém“ zavedená v § 1 písm. b) vyhlášky označuje informační systém veřejné správy ve smyslu § 2 odst. 1 písm. b) zákona. Prováděcí předpis nemůže dopadat šířeji než zákon, a proto se vyhláška neuplatní na informační systémy, na které se zákon nevztahuje: systémy podle § 1 odst. 2 zákona (utajované informace, zpravodajské služby, Národní bezpečnostní úřad, Národní úřad pro kybernetickou a informační bezpečnost), systémy podle § 1 odst. 3 zákona s výjimkou jejich vazeb na jiné informační systémy veřejné správy a provozní informační systémy (§ 2 odst. 1 písm. q) zákona), ledaže jde o státními orgány spravované systémy pro řízení lidských zdrojů a odměňování, elektronické systémy spisové služby, systémy pro účetnictví nebo řízení finančních zdrojů a systémy elektronické pošty (§ 1 odst. 4 zákona). Vazby provozních informačních systémů na neprovozní informační systémy veřejné správy zákonu podléhají (§ 1 odst. 5 zákona).

Některé povinnosti vyhláška adresuje vnitřním rolím orgánu – „správci informačního systému“ (§ 11 odst. 4), „věcnému správci“ a „technickému správci“ (§ 14 a násl.). Odpovědnost navenek však nese orgán veřejné správy jako správce informačního systému ve smyslu § 2 odst. 1 písm. c) zákona.

#### Důsledky rozporu se zákonem a vynucování

Vyhláška může zákon jen provádět (čl. 79 odst. 3 Ústavy). Soud je podle čl. 95 odst. 1 Ústavy vázán zákonem a je oprávněn posoudit soulad jiného právního předpisu se zákonem; ustanovení vyhlášky, které by meze zmocnění překročilo, by soud při přezkumu například opatření Agentury nepoužil. Dodržování povinností kontroluje Agentura (§ 4 odst. 2 písm. a) zákona) a při zjištění nedostatků ukládá opatření k nápravě s lhůtou nejvýše 6 měsíců, u nesouladu informační koncepce orgánu s informační koncepcí České republiky nejvýše 3 měsíce (§ 5c odst. 1 a 2 zákona); orgán je povinen zjištěné nedostatky odstranit (§ 5 odst. 2 písm. e) zákona). Porušení povinností podle vyhlášky samo o sobě přestupkem není – § 7 odst. 5 zákona vymezuje přestupky orgánu veřejné správy jen v oblasti využívání cloud computingu. Druhým vynucovacím mechanismem je atestace (§ 5a odst. 4 zákona), bez níž orgán splnění povinností podle § 5a odst. 2 a 3 zákona neprokáže.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický státní fond, zřízený zákonem za účelem poskytování dotací a financovaný převážně státem, spravuje dva systémy: agendový dotační systém, v němž žadatelé podávají žádosti s využitím přístupu se zaručenou identitou, a personální a mzdový systém pro vlastní zaměstnance. Nový ředitel odboru informatiky se táže, zda musí pro oba systémy zpracovat provozní dokumentaci podle vyhlášky a zahrnout je do atestace.

**2. Právní otázka.** Vztahuje se vyhláška č. 360/2023 Sb. na oba systémy státní právnické osoby, a pokud ano, v jakém rozsahu?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 1 písm. a), b) a f) vyhlášky (informační koncepce, řízení informačních systémů, provozní dokumentace a atestace).
- *Související ustanovení zákona:* § 1 odst. 1, 4 a 5, § 2 odst. 1 písm. b) a q), § 2 odst. 2 písm. e), § 5a odst. 2 až 4 zákona.
- *Ústavní rámec:* čl. 79 odst. 3 Ústavy (vyhláška jen v mezích zákona).

**4. Subsumpce.** Státní fond je státní právnickou osobou (§ 2 odst. 2 písm. e) zákona), a tedy orgánem veřejné správy. Dotační systém je informačním systémem veřejné správy a vyhláška na něj dopadá plně. Personální systém je provozním informačním systémem (§ 2 odst. 1 písm. q) zákona); výjimka z vynětí podle § 1 odst. 4 písm. a) zákona se týká jen systémů spravovaných státními orgány, jímž státní fond není.

**5. Řešení.** Fond zahrne dotační systém do informační koncepce, zpracuje k němu provozní dokumentaci a zajistí si atestaci. Personální systém zákonu ani vyhlášce nepodléhá; jeho vazby na dotační systém (například předávání údajů o oprávněných uživatelích) však zákonu podléhají (§ 1 odst. 5 zákona) a musí být popsány v dokumentaci dotačního systému.

**6. Varianty.** (a) Stejný personální systém spravuje ministerstvo – jde o státní orgán, systém zákonu podléhá (§ 1 odst. 4 písm. a) zákona), musí být zahrnut do informační koncepce a mít provozní dokumentaci, z atestace je však vyňat (§ 5a odst. 4 věta první zákona). (b) Malá obec vykonávající přenesenou působnost jen v základním rozsahu – povinnosti podle vyhlášky plní, atestaci si zajišťovat nemusí (§ 5a odst. 4 věta třetí zákona).

#### G. Protiargumenty a rizika

- *„Vyhláška dopadá na všechny systémy, které orgán provozuje.“* Neutralizace: působnost prováděcího předpisu je omezena působností zákona; vynětí podle § 1 odst. 2 až 4 zákona vyhláška rozšířit nemůže.
- *„Provozní systém nepodléhá ničemu.“* Neutralizace: vazby provozních systémů na neprovozní informační systémy veřejné správy zákonu podléhají (§ 1 odst. 5 zákona).
- *Riziko:* hranice mezi provozním a agendovým systémem (informační činnosti „nutné pro vnitřní provoz“) je u smíšených systémů neostrá – výkladová otázka; doporučuje se zdokumentovat důvody zařazení.
- *Riziko:* výslovné neuvedení bezpečnostních požadavků v § 1 může být namítáno proti § 12 odst. 5; jeho oporou je však text § 12 odst. 1 písm. b) zákona v dnešním znění.

#### H. Praktický závěr

§ 1 je mapou vyhlášky: přiřazuje každému okruhu povinností prováděné ustanovení zákona a titul zmocnění. Působnost vyhlášky se kryje s působností zákona.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je subjekt orgánem veřejné správy podle § 1 odst. 1 zákona?
- [ ] Je systém informačním systémem veřejné správy, nebo jde o vyňatý či provozní systém (§ 1 odst. 2 až 4 zákona)?
- [ ] Do kterého okruhu § 1 písm. a) až f) posuzovaná povinnost spadá a jaké ustanovení zákona provádí?
- [ ] Nepřekračuje konkrétní požadavek vyhlášky meze § 12 odst. 1 zákona?
- [ ] Vztahuje se na subjekt povinnost atestace, nebo výjimka podle § 5a odst. 4 zákona?

**Typicky rozhodné podklady:** zřizovací listina nebo zákon o zřízení orgánu, záznam v rejstříku informačních systémů veřejné správy, popis účelu systému a jeho vazeb.

### § 2 — Vymezení pojmů

> **§ 2 — Vymezení pojmů**
>
> Pro účely této vyhlášky se rozumí
>
> - a) řízením informatiky činnost související s vytvářením, správou, provozováním, užíváním a rozvojem informačních systémů,
>
> - b) architekturou orgánu veřejné správy použití metody architektury úřadu na orgán veřejné správy jako celek,
>
> - c) metodou architektury úřadu poznání a popis celkové struktury a chování úřadu jakožto systému, který je vyjádřen výčtem jeho prvků, klíčových vlastností těchto prvků, vazeb mezi nimi, klíčových vazeb těchto prvků na okolí, a který je zároveň vyjádřen principy navržení a budoucího vývoje tohoto systému,
>
> - d) metodou architektury řešení poznání a popis architektury informačního systému vypovídající o tom, jak tento informační systém naplňuje požadavky na něj kladené,
>
> - e) centrální sdílenou službou služba informačního systému poskytovaná prostřednictvím informačního systému, který je spravovaný ústředním správním úřadem, a který je určený k poskytování služeb těm informačním systémům, které spravují jiní správci,
>
> - f) komponentou část informačního systému, která je jednoznačně oddělitelná od jiných částí informačního systému a zabezpečuje cílevědomou a systematickou informační činnost,
>
> - g) otevřeným zdrojovým kódem eGovernmentu zdrojový kód komponenty určený pro další využití jiným orgánem veřejné správy,
>
> - h) prostředím informačního systému výskyt sady jeho komponent splňující určitý účel v rámci životního cyklu informačního systému,
>
> - i) produkčním prostředím prostředí, v rámci kterého je provozován informační systém ve fázi produkčního provozu a zkušebního provozu,
>
> - j) produkčním provozem provoz, při kterém jsou poskytovány služby informačního systému, s výjimkou zkušebního provozu,
>
> - k) produkčním údajem
>
> - 1. údaj, jehož vedení v informačním systému je důvodem vytvoření informačního systému a
>
> - 2. údaj zajišťující integritu, důvěrnost a dostupnost údaje podle bodu 1,
>
> - l) sdíleným prvkem technologické a komunikační infrastruktury orgánu veřejné správy součást informačního systému, která je sdílena alespoň s jedním dalším informačním systémem,
>
> - m) etapou životního cyklu informačního systému nebo jeho části období mezi dvěma okamžiky uvedení do produktivního provozu nové nebo výrazně obměněné sady služeb tohoto systému,
>
> - n) fází životního cyklu informačního systému nebo jeho části část etapy životního cyklu, která má od jiných částí etapy odlišný účel, metody, činnosti a výstupy.

**Výklad:**

#### Povaha definic a vztah k pojmům zákona

§ 2 zavádí pojmy jen „pro účely této vyhlášky“; pojmy definované zákonem (zejména informační systém veřejné správy, správce, provozovatel, uživatel, vytváření, rozvoj a služba informačního systému veřejné správy, provozní dokumentace, atestace a dálkový přístup v § 2 odst. 1 zákona, bezpečnostní úroveň, cloud computing a architektonická změna v § 2 odst. 2 zákona) vyhláška nepředefinovává a přebírá je. Definice vyhlášky lze rozdělit do čtyř skupin.

**Řízení a architektura (písm. a) až d)).** „Řízení informatiky“ je vymezeno výčtem činností, které kopírují předmět zákona (vytváření, správa, provozování, užívání a rozvoj informačních systémů, § 1 odst. 1 zákona); jeho obsah rozvádějí § 5 až 10. Pojmy architektury jsou odstupňovány: metoda architektury úřadu popisuje úřad jako systém – prvky, jejich vlastnosti, vazby mezi nimi a na okolí a principy návrhu a budoucího vývoje; architekturou orgánu veřejné správy je použití této metody na orgán jako celek; metoda architektury řešení popisuje jednotlivý informační systém z hlediska naplnění požadavků na něj kladených. Na tyto pojmy navazuje plán rozvoje informačních systémů (§ 3 odst. 2 – stávající a cílový stav architektury orgánu), popis architektury v provozní dokumentaci (§ 12 odst. 3) a činnost technického správce (§ 17 odst. 2 písm. b)).

**Sdílení a komponenty (písm. e) až g), l)).** Centrální sdílenou službou je služba informačního systému spravovaného ústředním správním úřadem, určená k poskytování služeb informačním systémům jiných správců; pojem je použit v § 8 odst. 1 písm. f) (vyhodnocování možnosti využití) a v § 26 (povinné využití pro identifikaci, autentizaci, autorizaci a publikování služeb). Komponenta je jednoznačně oddělitelná část informačního systému, která sama „zabezpečuje cílevědomou a systematickou informační činnost“ – formulace je převzata z definice informačního systému veřejné správy (§ 2 odst. 1 písm. b) zákona), takže komponentou není libovolný technický modul, ale funkčně samostatný celek. Pojem je klíčový pro dekomponování (§ 22), pro dělení projektu na dílčí plnění (§ 18 odst. 3) a pro charakteristiku systému v provozní dokumentaci (§ 12 odst. 2 písm. c)). Otevřeným zdrojovým kódem eGovernmentu je zdrojový kód komponenty určený pro další využití jiným orgánem veřejné správy (§ 7 písm. f), § 18 odst. 2 písm. c)). Sdíleným prvkem technologické a komunikační infrastruktury je součást informačního systému sdílená alespoň s jedním dalším systémem.

**Prostředí, provoz a údaje (písm. h) až k)).** Prostředím je výskyt sady komponent sloužící určitému účelu v životním cyklu (například vývojové, testovací, produkční prostředí). Produkční prostředí zahrnuje provoz ve fázi produkčního i zkušebního provozu, kdežto produkční provoz zkušební provoz výslovně vylučuje; zkušební provoz vyhláška nedefinuje a přebírá jej ze zákona (§ 5 odst. 2 písm. h) a § 5 odst. 5 zákona). Produkční údaj je vymezen dvojím způsobem: jde o údaj, jehož vedení je důvodem vytvoření systému, a o údaj zajišťující jeho integritu, důvěrnost a dostupnost (například řídicí, auditní nebo kryptografická data). Definice se váže k povaze údaje, nikoli k místu jeho uložení, což má význam pro oddělení produkčních údajů (§ 22 odst. 4, § 25 odst. 1).

**Životní cyklus (písm. m) a n)).** Etapa je období mezi dvěma okamžiky uvedení nové nebo výrazně obměněné sady služeb do provozu; fáze je část etapy s odlišným účelem, metodami, činnostmi a výstupy. Fáze vyjmenovává § 15; provozní dokumentace se podle § 11 odst. 1 zpracovává pro každou etapu. Písmeno m) používá výraz „produktivního provozu“, zatímco písm. i) a j) hovoří o „produkčním provozu“; z kontextu lze dovodit, že jde o tentýž pojem a odchylka je terminologická (výkladová otázka bez zjevného věcného dopadu).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický krajský úřad provozuje agendový systém pro správní řízení. Dodavatel pro účely ladění nové verze navrhne pravidelně kopírovat celou produkční databázi (včetně osobních údajů účastníků a auditních záznamů) do testovacího prostředí, které spravuje na svém serveru a k němuž mají jeho vývojáři přístup se stejnými přihlašovacími údaji jako do produkce.

**2. Právní otázka.** Jsou kopírovaná data i v testovacím prostředí „produkčními údaji“ a je testovací prostředí „produkčním prostředím“ ve smyslu § 2 vyhlášky?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 2 písm. h) až k) vyhlášky.
- *Navazující ustanovení vyhlášky:* § 22 odst. 4 (jednoznačná identifikace prostředí, nemožnost měnit produkční údaje z neprodukčního prostředí), § 25 odst. 1 a 2 (oddělení produkčních údajů, zákaz shodných autentizačních údajů, pseudonymizace nebo anonymizace).
- *Související předpisy:* předpisy o ochraně osobních údajů, na které odkazuje § 23 odst. 5 vyhlášky.

**4. Subsumpce.** Testovací prostředí není produkčním prostředím, neboť v něm systém není provozován ve fázi produkčního ani zkušebního provozu (písm. i)). Kopírovaná data však zůstávají produkčními údaji: definice v písm. k) se váže k povaze údaje (údaj, jehož vedení je důvodem vytvoření systému, a údaje zajišťující jeho integritu), nikoli k prostředí. Auditní záznamy spadají pod bod 2.

**5. Řešení.** Navržený postup je v rozporu s požadavkem oddělit produkční údaje od ostatních a s pravidly pro propojování prostředí. Úřad by měl požadovat anonymizovaná nebo pseudonymizovaná testovací data a oddělené přístupové údaje a změnu promítnout do provozní dokumentace (§ 12 odst. 4 písm. d)).

**6. Varianty.** (a) Testovací prostředí slouží ke zkušebnímu provozu před spuštěním nové verze – jde o produkční prostředí (písm. i)) a platí pro ně režim produkce. (b) Kopie obsahuje jen číselníky bez vazby na konkrétní případy – zda jde o produkční údaje, závisí na tom, zda jejich vedení je důvodem vytvoření systému (výkladová otázka).

#### G. Protiargumenty a rizika

- *„Mimo produkci nejde o produkční údaje.“* Neutralizace: písm. k) definuje produkční údaj obsahově, nikoli místně.
- *„Zkušební provoz není produkční provoz, proto se na něj požadavky produkce nevztahují.“* Neutralizace: zkušební provoz probíhá v produkčním prostředí (písm. i)); vyloučení v písm. j) se týká jen pojmu produkčního provozu, nikoli prostředí.
- *Riziko:* hranice „komponenty“ (jednoznačná oddělitelnost a samostatná informační činnost) není technicky normována; nejednotné vymezení komponent oslabuje dekompozici i dělení zakázek – výkladová otázka, kterou je vhodné řešit v architektuře orgánu.

#### H. Praktický závěr

§ 2 zavádí pojmový aparát vyhlášky; pojmy zákona přebírá. Pro praxi jsou nejdůležitější komponenta, prostředí a produkční údaj, na nichž stojí dekompozice, oddělení prostředí a dělení zakázek.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je pojem definován zákonem (§ 2 zákona), nebo jen vyhláškou?
- [ ] Jde o produkční údaj podle obsahu (bod 1 nebo 2 písm. k)) bez ohledu na umístění?
- [ ] Je prostředí produkční (produkční nebo zkušební provoz), nebo neprodukční?
- [ ] Jsou komponenty vymezeny jako funkčně samostatné celky?
- [ ] Odpovídá popis architektury metodám architektury úřadu a řešení?

**Typicky rozhodné podklady:** architektonický popis systému, seznam prostředí a komponent, smlouva s dodavatelem o přístupu k prostředím, záznamy o přístupových oprávněních.

**ČÁST DRUHÁ**

**DLOUHODOBÉ ŘÍZENÍ INFORMAČNÍCH SYSTÉMŮ**

**HLAVA I**

**INFORMAČNÍ KONCEPCE ORGÁNU VEŘEJNÉ SPRÁVY**

### § 3 — Struktura a náležitosti informační koncepce orgánu veřejné správy

> **§ 3 — Struktura a náležitosti informační koncepce orgánu veřejné správy**
>
> (1) Informační koncepci orgánu veřejné správy tvoří
>
> - a) plán rozvoje informačních systémů orgánu veřejné správy,
>
> - b) plán řízení informatiky a
>
> - c) dokumentace o správě informační koncepce orgánu veřejné správy.
>
> (2) Plán rozvoje informačních systémů orgánu veřejné správy obsahuje
>
> - a) popis stávajícího stavu architektury orgánu veřejné správy,
>
> - b) popis důvodů pro změny architektury orgánu veřejné správy,
>
> - c) navržený cílový stav architektury orgánu veřejné správy a
>
> - d) plán realizace změn informačních systémů orgánu veřejné správy.
>
> (3) Plán řízení informatiky obsahuje
>
> - a) popis stávajícího stavu řízení informatiky,
>
> - b) popis důvodů pro změny řízení informatiky,
>
> - c) navržený cílový stav řízení informatiky a
>
> - d) plán realizace změn pro dosažení cílového stavu řízení informatiky.
>
> (4) Dokumentace o správě informační koncepce orgánu veřejné správy obsahuje
>
> - a) dobu platnosti informační koncepce orgánu veřejné správy,
>
> - b) postupy při vyhodnocování dodržování informační koncepce orgánu veřejné správy,
>
> - c) postupy při provádění změn informační koncepce orgánu veřejné správy a
>
> - d) změnové listy, kterými byla informační koncepce orgánu veřejné správy změněna.

**Výklad:**

#### Zákonný rámec informační koncepce

Povinnost vytvářet a vydávat informační koncepci orgánu veřejné správy, uplatňovat ji v praxi a vyhodnocovat její dodržování stanoví § 5a odst. 2 zákona. Zákon určuje její obsahové jádro (dlouhodobé cíle v oblasti řízení spravovaných informačních systémů a obecné principy jejich pořizování, architektonických změn, vytváření, správy, provozování, užívání a rozvoje), stanoví, že pro všechny orgány téhož územního samosprávného celku se vytváří jedna informační koncepce, a ukládá předložit ji Agentuře do 3 měsíců ode dne vydání nebo aktualizace. Strukturu a náležitosti svěřuje prováděcímu předpisu – tím je § 3. Informační koncepce orgánu je navázána na informační koncepci České republiky (§ 5a odst. 1 zákona); nesoulad s ní je nedostatkem, k jehož odstranění může Agentura stanovit lhůtu nejvýše 3 měsíců (§ 5c odst. 2 zákona). Agentura dále posuzuje, zda informační systémy splňují požadavky informační koncepce orgánu (§ 4 odst. 2 písm. h) zákona); informační koncepce je tedy měřítkem, podle něhož se hodnotí konkrétní systémy.

#### Tři části informační koncepce (odst. 1)

Informační koncepci „tvoří“ tři části – výčet je úplný a každá část musí být obsažena. Plán rozvoje informačních systémů (odst. 2) a plán řízení informatiky (odst. 3) mají shodnou čtyřkrokovou logiku: popis stávajícího stavu, popis důvodů pro změny, navržený cílový stav a plán realizace změn. Dokumentace o správě informační koncepce (odst. 4) je procedurální částí, která zajišťuje, že dokument je živý a dohledatelný.

**Plán rozvoje informačních systémů (odst. 2)** se týká architektury orgánu veřejné správy, tj. použití metody architektury úřadu na orgán jako celek (§ 2 písm. b) a c)). Nestačí tedy seznam systémů; vyžaduje se popis struktury a chování úřadu jako systému – jeho prvků, vazeb a principů budoucího vývoje – ve stávajícím a cílovém stavu. Plán realizace změn (písm. d)) je vstupem pro strategické plánování jednotlivých systémů, které věcný správce provádí „prostřednictvím aktualizace informační koncepce“ (§ 16 odst. 1 písm. a)), a pro investiční záměr (§ 16 odst. 1 písm. b)).

**Plán řízení informatiky (odst. 3)** popisuje stav a cílový stav řízení informatiky v oblastech podle § 5 (strategie a organizace, pořízení a změny, provoz, poskytování služeb, útlum a ukončování); obvykle zahrnuje organizaci útvaru pověřeného řízením informatiky (§ 6 písm. c)), procesy a nástroje (§ 6 písm. d)).

**Dokumentace o správě (odst. 4)** obsahuje dobu platnosti (v návaznosti na pětileté období podle § 4 odst. 1), postupy vyhodnocování dodržování (srov. dvouletý interval podle § 4 odst. 5), postupy provádění změn a samotné změnové listy (§ 4 odst. 3 písm. a)). Změnové listy jsou tak součástí informační koncepce a tvoří její auditní stopu.

#### Atestace a přechodné období

Při atestaci posuzuje atestační středisko mimo jiné úplnost informační koncepce, tj. zda „má stanovenou strukturu a náležitosti“ podle vyhlášky č. 360/2023 Sb. (§ 4 písm. a) vyhlášky č. 530/2006 Sb.), a obsah a logickou konzistenci informační koncepce a provozní dokumentace (§ 4 písm. c) téže vyhlášky). Neúplnost vede k výsledku „nesplňuje“, pokud ji žadatel v průběhu posuzování neodstraní (§ 6 odst. 4 písm. a) vyhlášky č. 530/2006 Sb.). Strukturu podle § 3 musí orgán zavést do 4 let ode dne nabytí účinnosti vyhlášky, tj. ode dne 1. července 2024; do té doby musí mít informační koncepci ve struktuře a s náležitostmi podle vyhlášky č. 529/2006 Sb. ve znění účinném přede dnem nabytí účinnosti vyhlášky č. 360/2023 Sb. (§ 31 odst. 1 a 2).

#### F. Kazuistika

**1. Modelová situace.** Hypotetické město, obec s rozšířenou působností, připravuje v roce 2026 novou informační koncepci. Odbor informatiky navrhuje dokument, který obsahuje seznam provozovaných systémů s dodavateli a smluvními termíny a plán nákupů na pět let. Městská policie trvá na vlastní informační koncepci a tajemník úřadu se ptá, zda postačí převzít strukturu dosavadní koncepce zpracované podle vyhlášky č. 529/2006 Sb.

**2. Právní otázka.** Splňuje navržený dokument strukturu a náležitosti podle § 3 a lze vydat samostatnou koncepci pro městskou policii?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 3 odst. 1 až 4 vyhlášky.
- *Související ustanovení vyhlášky:* § 2 písm. b) a c), § 4, § 16 odst. 1, § 31 odst. 1 a 2.
- *Související ustanovení zákona:* § 5a odst. 2 zákona (jedna koncepce pro orgány téhož územního samosprávného celku, předložení Agentuře do 3 měsíců), § 4 odst. 2 písm. h) a § 5c odst. 2 zákona.
- *Atestace:* § 4 písm. a) a c) a § 6 odst. 4 písm. a) vyhlášky č. 530/2006 Sb.

**4. Subsumpce.** Seznam systémů a plán nákupů nenaplňuje popis stávajícího a cílového stavu architektury orgánu podle metody architektury úřadu (odst. 2 písm. a) a c)), chybí důvody změn (odst. 2 písm. b)), celý plán řízení informatiky (odst. 3) i dokumentace o správě (odst. 4). Městská policie je orgánem obce; podle § 5a odst. 2 zákona se pro všechny orgány územního samosprávného celku vytváří jedna koncepce.

**5. Řešení.** Dokument je třeba doplnit o všechny tři části podle odst. 1, každou ve čtyřkrokové struktuře, a o dokumentaci o správě. Potřeby městské policie se promítnou do společné koncepce města. Dosavadní strukturu podle vyhlášky č. 529/2006 Sb. lze užívat jen do uplynutí čtyřleté lhůty podle § 31 odst. 1; nově vydávaná koncepce by však s ohledem na blížící se konec přechodného období měla odpovídat § 3. Vydanou koncepci je třeba do 3 měsíců předložit Agentuře.

**6. Varianty.** (a) Příspěvková organizace města (například technické služby) není orgánem územního samosprávného celku ani státní právnickou osobou; zda a jak její systémy do koncepce zahrnout, záleží na tom, zda je spravuje orgán města (výkladová otázka). (b) Ministerstvo – vydává vlastní koncepci za sebe jako orgán; pravidlo jedné koncepce se týká jen orgánů územního samosprávného celku.

#### G. Protiargumenty a rizika

- *„Zákon požaduje jen cíle a principy, podrobná struktura jde nad jeho rámec.“* Neutralizace: § 5a odst. 2 zákona strukturu a náležitosti výslovně svěřuje prováděcímu předpisu a § 12 odst. 1 písm. b) zákona k tomu zmocňuje.
- *„Plán řízení informatiky je interní věcí.“* Neutralizace: je obligatorní součástí koncepce (odst. 1 písm. b)) a podléhá zveřejnění (§ 4 odst. 4).
- *Riziko:* vyhláška nestanoví metodiku ani hloubku popisu architektury; přiměřenost podrobnosti je výkladovou otázkou, kterou při atestaci posuzuje atestační středisko z hlediska úplnosti a konzistence.
- *Riziko:* nesoulad s informační koncepcí České republiky vede ke krátké lhůtě k nápravě (nejvýše 3 měsíce, § 5c odst. 2 zákona).

#### H. Praktický závěr

Informační koncepce má tři povinné části; dvě plánovací (rozvoj systémů, řízení informatiky) se stejnou logikou stávající stav – důvody – cílový stav – plán realizace a jednu správní (platnost, vyhodnocování, změny, změnové listy).

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Obsahuje koncepce všechny tři části podle odst. 1?
- [ ] Popisuje plán rozvoje stávající i cílový stav architektury orgánu jako celku (nejen seznam systémů)?
- [ ] Obsahuje plán řízení informatiky stav, důvody, cílový stav a plán změn?
- [ ] Jsou v dokumentaci o správě doba platnosti, postupy vyhodnocování a změn a změnové listy?
- [ ] U územního samosprávného celku: je koncepce jedna pro všechny jeho orgány?
- [ ] Byla koncepce předložena Agentuře do 3 měsíců od vydání nebo aktualizace?

**Typicky rozhodné podklady:** vydaná informační koncepce a změnové listy, usnesení nebo rozhodnutí o jejím vydání, doklad o předložení Agentuře, protokol z atestace.

### § 4 — Vydávání a vyhodnocování dodržování informační koncepce orgánu veřejné správy

> **§ 4 — Vydávání a vyhodnocování dodržování informační koncepce orgánu veřejné správy**
>
> (1) Orgán veřejné správy vydává informační koncepci orgánu veřejné správy na období 5 let.
>
> (2) Orgán veřejné správy uvádí informační koncepci orgánu veřejné správy do souladu se skutečným stavem, a to nejpozději do 6 měsíců ode dne, kdy informační koncepce orgánu veřejné správy přestala odpovídat skutečnému stavu.
>
> (3) Orgán veřejné správy uvádí informační koncepci orgánu veřejné správy do souladu se skutečným stavem
>
> - a) změnovými listy, které obsahují části informační koncepce orgánu veřejné správy, které jsou měněny, nebo
>
> - b) vydáním nové informační koncepce orgánu veřejné správy.
>
> (4) Orgán veřejné správy zveřejňuje informační koncepci orgánu veřejné správy způsobem umožňujícím dálkový přístup.
>
> (5) Orgán veřejné správy provádí vyhodnocení dodržování informační koncepce orgánu veřejné správy alespoň jednou za 2 roky ode dne jejího vydání nebo změny.

**Výklad:**

#### Doba platnosti (odst. 1)

Informační koncepce se vydává na období 5 let. Délka odpovídá období, na které se podle § 5a odst. 1 zákona přijímá informační koncepce České republiky; synchronizace obou dokumentů však předepsána není, a orgán proto musí zajistit soulad své koncepce i s koncepcí České republiky přijatou v průběhu jejího období (§ 5c odst. 2 zákona). Doba platnosti se uvádí v dokumentaci o správě (§ 3 odst. 4 písm. a)). Kdo za orgán koncepci vydává, vyhláška neupravuje; určení příslušné osoby nebo orgánu se řídí předpisy o organizaci daného orgánu veřejné správy a jeho vnitřními předpisy.

#### Uvádění do souladu se skutečným stavem (odst. 2 a 3)

Koncepce musí odpovídat skutečnému stavu. Jakmile mu přestane odpovídat, má orgán 6 měsíců na nápravu, a to buď změnovými listy obsahujícími měněné části, nebo vydáním nové koncepce. Počátek lhůty („ode dne, kdy … přestala odpovídat skutečnému stavu“) je vázán na objektivní okamžik, nikoli na zjištění nesouladu orgánem; typicky jde o uvedení nového systému do provozu, ukončení systému, změnu organizace řízení informatiky nebo změnu dodavatelského modelu. Přesné určení tohoto okamžiku je výkladovou otázkou; lze doporučit evidovat rozhodné události v dokumentaci o správě. Změna koncepce je „aktualizací“ ve smyslu § 5a odst. 2 zákona, a proto i změnové listy je třeba předložit Agentuře do 3 měsíců. Aktuálnost koncepce je samostatným hlediskem atestace (§ 4 písm. f) vyhlášky č. 530/2006 Sb.) a její nesplnění vede k výsledku „nesplňuje“ (§ 6 odst. 4 písm. e) téže vyhlášky).

#### Zveřejnění (odst. 4)

Koncepce se zveřejňuje způsobem umožňujícím dálkový přístup, tj. prostřednictvím sítě nebo služby elektronických komunikací (§ 2 odst. 1 písm. n) zákona), typicky na internetových stránkách orgánu. Na rozdíl od provozní dokumentace (§ 11 odst. 3) odst. 4 výslovnou výjimku pro případy, kdy zveřejnění vylučuje jiný právní předpis, neobsahuje. Plán rozvoje přitom popisuje architekturu orgánu, jejíž zveřejnění může být citlivé z hlediska bezpečnosti. Zda lze výluky podle zvláštních předpisů (zejména o ochraně utajovaných informací a o kybernetické bezpečnosti) uplatnit i zde, je výkladovou otázkou; prováděcí předpis nemůže prolomit zákonnou povinnost mlčenlivosti či ochranu utajovaných informací, a proto se nabízí zveřejnit koncepci v rozsahu, který tyto předpisy nevylučují, a citlivé části vést v neveřejné příloze.

#### Vyhodnocování dodržování (odst. 5)

Vyhodnocení se provádí alespoň jednou za 2 roky „ode dne jejího vydání nebo změny“. Z textu plyne, že každá změna (i změnový list) zahajuje nový dvouletý interval; zda se tak děje i u dílčí změny jediné části, je výkladovou otázkou, výsledek vyhodnocení však bývá podkladem pro další změnu. Postupy vyhodnocování obsahuje dokumentace o správě (§ 3 odst. 4 písm. b)); vyhodnocování je současně hlediskem atestace (§ 4 písm. e) a § 6 odst. 4 písm. d) vyhlášky č. 530/2006 Sb.) a zákonnou povinností (§ 5a odst. 2 věta první zákona).

#### F. Kazuistika

**1. Modelová situace.** Hypotetické ministerstvo vydalo informační koncepci dne 1. 3. 2025. Dne 1. 9. 2025 uvedlo do produkčního provozu nový agendový systém, který koncepce nepředpokládala, a současně převedlo provoz dvou systémů do cloud computingu. Koncepci nezměnilo; v březnu 2026 zahajuje atestaci a ptá se, zda postačí přiložit vyhodnocení plánované na rok 2027.

**2. Právní otázka.** Porušilo ministerstvo povinnosti podle § 4 a jaký to má dopad na atestaci?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 4 odst. 2, 3 a 5 vyhlášky.
- *Související ustanovení:* § 3 odst. 4 písm. d) vyhlášky; § 5a odst. 2 a 4, § 5c zákona; § 4 písm. e) a f) a § 6 odst. 4 písm. d) a e) vyhlášky č. 530/2006 Sb.

**4. Subsumpce.** Ke dni 1. 9. 2025 koncepce přestala odpovídat skutečnému stavu (nový systém, změna způsobu provozu). Šestiměsíční lhůta podle odst. 2 uplynula ke dni 1. 3. 2026 bez vydání změnového listu nebo nové koncepce. Dvouletý interval vyhodnocení (odst. 5) dosud neuplynul, takže samotné vyhodnocení porušeno není.

**5. Řešení.** Ministerstvo je v prodlení s uvedením koncepce do souladu. Před atestací by mělo vydat změnový list s měněnými částmi plánu rozvoje (stávající a cílový stav architektury, plán realizace), zařadit jej do dokumentace o správě, zveřejnit jej a do 3 měsíců předložit Agentuře. Pokud by nesoulad trval i v průběhu posuzování, atestační středisko by muselo stanovit výsledek „nesplňuje“ pro nesplnění požadavku aktuálnosti. Agentura může při kontrole uložit opatření k nápravě (§ 5c zákona).

**6. Varianty.** (a) Změny jsou tak rozsáhlé, že by změnové listy učinily koncepci nepřehlednou – vhodnější je vydat novou koncepci (odst. 3 písm. b)), která zahájí nové pětileté období. (b) Nový systém koncepce předpokládala v plánu realizace změn – skutečný stav jí odpovídá a změna není nutná.

#### G. Protiargumenty a rizika

- *„Lhůta běží až od zjištění nesouladu.“* Neutralizace: odst. 2 váže lhůtu na den, kdy koncepce přestala odpovídat skutečnému stavu, tedy na objektivní skutečnost.
- *„Změnový list stačí zveřejnit, Agentuře se předkládá jen nová koncepce.“* Neutralizace: § 5a odst. 2 zákona hovoří o vydání „nebo aktualizaci“.
- *Riziko:* zveřejnění popisu architektury může být bezpečnostně citlivé a odst. 4 výjimku neobsahuje (výkladová otázka); doporučuje se oddělit neveřejné přílohy a důvod omezení zdokumentovat.

#### H. Praktický závěr

Koncepce platí 5 let, nesoulad se skutečným stavem je třeba odstranit do 6 měsíců změnovým listem nebo novou koncepcí, koncepce se zveřejňuje a vyhodnocuje alespoň jednou za 2 roky od vydání nebo změny.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Kdy koncepce naposledy přestala odpovídat skutečnému stavu a byla do 6 měsíců změněna?
- [ ] Je změna provedena změnovým listem obsahujícím měněné části, nebo novou koncepcí?
- [ ] Je aktuální znění koncepce zveřejněno dálkovým přístupem?
- [ ] Bylo provedeno vyhodnocení dodržování v dvouletém intervalu od vydání nebo poslední změny?
- [ ] Byla změna předložena Agentuře do 3 měsíců?

**Typicky rozhodné podklady:** datum vydání a změnové listy, data uvedení systémů do provozu a jejich ukončení, zprávy o vyhodnocení, snímky zveřejnění na internetových stránkách, korespondence s Agenturou.

**HLAVA II**

**ŘÍZENÍ INFORMATIKY**

### § 5 — Oblasti řízení informatiky

> **§ 5 — Oblasti řízení informatiky**
>
> Oblastmi řízení informatiky jsou
>
> - a) strategie, plánování a organizace informatiky,
>
> - b) pořizování a změny informačních systémů,
>
> - c) provozování informačních systémů,
>
> - d) poskytování služeb informačních systémů a
>
> - e) útlum, konzervace a ukončování informačních systémů.

**Výklad:**

§ 5 otevírá hlavu II a člení řízení informatiky (definované v § 2 písm. a)) do pěti oblastí. Výčet je úplný („Oblastmi … jsou“) a každé oblasti odpovídá jedno z následujících ustanovení, které stanoví minimální činnosti orgánu:

| Oblast (§ 5) | Povinnosti orgánu | Navazující fáze životního cyklu (§ 15) |
|---|---|---|
| a) strategie, plánování a organizace | § 6 | strategické plánování (§ 16) |
| b) pořizování a změny | § 7 | plánování a příprava, realizace (§ 17 a 18) |
| c) provozování | § 8 | produkční provoz (§ 19) |
| d) poskytování služeb | § 9 | produkční provoz a jeho vyhodnocení (§ 19 a 20) |
| e) útlum, konzervace a ukončování | § 10 | ukončení životního cyklu (§ 21) |

Přiřazení fází v posledním sloupci je výkladové – § 5 až 10 upravují řízení informatiky na úrovni orgánu jako celku, kdežto § 14 až 21 upravují činnosti věcného a technického správce u jednotlivého systému. Obě roviny se doplňují: plán řízení informatiky v informační koncepci (§ 3 odst. 3) popisuje stávající a cílový stav ve všech pěti oblastech a provozní dokumentace jednotlivých systémů (§ 11 a 12) dokládá, jak se řízení projevuje u konkrétního systému. Zákonným základem je § 5a odst. 2 zákona („požadavky na řízení informačních systémů veřejné správy“) a zmocnění podle § 12 odst. 1 písm. b) zákona.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická státní příspěvková organizace zřízená ministerstvem, která je státní právnickou osobou, připravuje plán řízení informatiky. Návrh popisuje pouze provoz a nákupy; o útlumu a ukončování systémů se nezmiňuje s odůvodněním, že žádný systém v příštích pěti letech ukončovat nehodlá.

**2. Právní otázka.** Musí plán řízení informatiky pokrýt všech pět oblastí podle § 5?

**3. Použitelné právo.** § 5 a § 3 odst. 3 vyhlášky; § 10 vyhlášky (strategie ukončování provozu); § 5a odst. 2 zákona.

**4. Subsumpce.** Výčet oblastí je úplný a každá oblast je spojena s povinností orgánu (§ 6 až 10). Povinnost vytvářet a průběžně aktualizovat strategii ukončování provozu (§ 10) nezávisí na tom, zda je ukončení konkrétního systému plánováno.

**5. Řešení.** Plán řízení informatiky musí popsat stav, důvody změn, cílový stav a plán změn ve všech pěti oblastech, včetně útlumu a ukončování; absence oblasti je neúplností koncepce.

**6. Varianty.** (a) Orgán spravuje jediný systém – rozsah popisu může být stručný, oblasti však musí být pokryty. (b) Provoz zajišťuje externí provozovatel – řízení provozu jako oblast zůstává orgánu, mění se jen způsob jejího zajištění.

#### G. Protiargumenty a rizika

- *„Oblasti jsou jen doporučená struktura.“* Neutralizace: § 6 až 10 v každé oblasti formulují povinnosti orgánu („zavádí“, „zajišťuje“, „vytváří“).
- *Riziko:* vyhláška nestanoví hloubku popisu jednotlivých oblastí; přiměřenost je výkladovou otázkou.

#### H. Praktický závěr

§ 5 dává řízení informatiky pevnou osnovu pěti oblastí, které se musí promítnout do plánu řízení informatiky i do provozní praxe.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Pokrývá plán řízení informatiky všech pět oblastí?
- [ ] Jsou v každé oblasti doloženy činnosti podle § 6 až 10?
- [ ] Odpovídá řízení na úrovni orgánu činnostem věcných a technických správců podle § 14 až 21?

**Typicky rozhodné podklady:** plán řízení informatiky, organizační řád, procesní mapy útvaru informatiky.

### § 6 — Strategie, plánování a organizace řízení informatiky

> **§ 6 — Strategie, plánování a organizace řízení informatiky**
>
> Orgán veřejné správy v oblasti strategie, plánování a organizace řízení informatiky
>
> - a) zavádí a uplatňuje strategické řízení informatiky,
>
> - b) plánuje a v porovnání s plánem vyhodnocuje činnosti informatiky, zejména pořízení, změny a provoz informačních systémů,
>
> - c) určí útvar pověřený řízením informatiky a blíže vymezuje jeho úkoly a
>
> - d) nastavuje a udržuje procesy řízení informatiky a zajišťuje k tomu potřebné nástroje.

**Výklad:**

§ 6 stanoví čtyři povinnosti v první oblasti řízení informatiky (§ 5 písm. a)).

**Strategické řízení (písm. a)).** Orgán strategické řízení informatiky „zavádí a uplatňuje“; nestačí tedy dokument vytvořit, musí se podle něj rozhodovat. Hlavním nástrojem je informační koncepce (§ 3), na kterou navazuje strategické plánování jednotlivých systémů (§ 16) a jejich soulad s informační koncepcí České republiky (§ 5a odst. 1 zákona).

**Plánování a vyhodnocování (písm. b)).** Orgán plánuje činnosti informatiky, zejména pořízení, změny a provoz systémů, a vyhodnocuje je „v porovnání s plánem“. Povinnost předpokládá existenci měřitelného plánu (rozpočet, harmonogram, kapacity) a pravidelné porovnání skutečnosti s ním; navazuje na vyhodnocování dodržování informační koncepce (§ 4 odst. 5).

**Útvar pověřený řízením informatiky (písm. c)).** Orgán útvar „určí“ a „blíže vymezuje jeho úkoly“. Vyhláška nepředepisuje velikost, název ani postavení útvaru; jde o organizační útvar orgánu, jehož úkoly se vymezují vnitřním předpisem (organizační řád, směrnice). Z povahy povinnosti plyne, že řízení informatiky nelze přenést zcela mimo orgán: externí dodavatel může zajišťovat činnosti, nikoli být „útvarem“ orgánu; zda u malých orgánů postačí pověřit jednoho zaměstnance, je výkladovou otázkou – text tomu nebrání, pokud je pověření jednoznačné a úkoly vymezené. Útvar pověřený řízením informatiky je třeba odlišit od rolí věcného a technického správce, které orgán určuje pro každý systém zvlášť (§ 14 odst. 1).

**Procesy a nástroje (písm. d)).** Orgán nastavuje a udržuje procesy řízení informatiky a zajišťuje potřebné nástroje (například evidenci požadavků, správu konfigurace, řízení změn). Na tyto procesy navazují postupy uváděné v provozní dokumentaci (§ 12 odst. 1 písm. f)).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností nemá vlastní oddělení informatiky; veškeré služby zajišťuje na základě smlouvy externí společnost, jejíž technik dochází na úřad dvakrát týdně. Organizační řád úřadu informatiku nezmiňuje a tajemník se domnívá, že smlouva s dodavatelem povinnost podle § 6 písm. c) splňuje.

**2. Právní otázka.** Splňuje uzavření smlouvy s externím dodavatelem povinnost určit útvar pověřený řízením informatiky?

**3. Použitelné právo.** § 6 písm. a) až d) vyhlášky; § 14 odst. 1 vyhlášky; § 2 odst. 1 písm. c) a d) zákona (správce a provozovatel – provozováním lze pověřit jiné osoby, pokud to jiný zákon nevylučuje).

**4. Subsumpce.** Zákon umožňuje svěřit jiné osobě provozování systému (§ 2 odst. 1 písm. d) zákona), nikoli odpovědnost správce. Útvar podle písm. c) je součástí organizace orgánu, který „blíže vymezuje jeho úkoly“; smlouva s dodavatelem vymezuje plnění dodavatele, nikoli úkoly útvaru orgánu.

**5. Řešení.** Úřad by měl v organizačním řádu nebo vnitřní směrnici určit útvar (případně odbor, do něhož bude řízení informatiky začleněno) a vymezit jeho úkoly – včetně řízení externího dodavatele. Smluvní zajištění činností tím zůstává zachováno.

**6. Varianty.** (a) Úřad pověří řízením informatiky jednoho zaměstnance kanceláře tajemníka s vymezenými úkoly – text vyhlášky tomu nebrání (výkladová otázka přiměřenosti). (b) Úřad určí útvar, ale nevymezí jeho úkoly – povinnost podle písm. c) splněna není.

#### G. Protiargumenty a rizika

- *„Vyhláška nemůže zasahovat do organizační samostatnosti obce.“* Neutralizace: vyhláška nepředepisuje strukturu ani počet zaměstnanců, pouze vyžaduje určení odpovědného útvaru; opírá se o zmocnění k požadavkům na řízení informačních systémů (§ 12 odst. 1 písm. b) zákona).
- *Riziko:* plné převedení řízení na dodavatele vytváří závislost, kterou má orgán podle § 29 odst. 2 vyhlášky zohledňovat při hodnocení ekonomické výhodnosti (dostupnost vlastních personálních kapacit).

#### H. Praktický závěr

Orgán musí strategicky řídit informatiku, plánovat a vyhodnocovat ji, určit odpovědný útvar s vymezenými úkoly a nastavit procesy a nástroje.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje strategické řízení informatiky uplatňované v rozhodování (informační koncepce)?
- [ ] Jsou činnosti informatiky plánovány a porovnávány s plánem?
- [ ] Je útvar pověřený řízením informatiky určen a jsou jeho úkoly vymezeny vnitřním předpisem?
- [ ] Jsou nastaveny procesy řízení informatiky a nástroje k nim?

**Typicky rozhodné podklady:** organizační řád, směrnice o řízení informatiky, roční plán a jeho vyhodnocení, smlouvy s dodavateli služeb.

### § 7 — Pořízení a změny informačních systémů

> **§ 7 — Pořízení a změny informačních systémů**
>
> Orgán veřejné správy v oblasti pořízení a změn informačních systémů
>
> - a) zajišťuje zdroje potřebné pro pořízení nebo změny informačních systémů,
>
> - b) identifikuje požadavky na informační systémy a podmínky jejich zajištění,
>
> - c) vyhodnocuje a v případě potřeby zajišťuje podmínky pro vytvoření ověřovacích konceptů sloužících pro ověření realizovatelnosti pořízení nebo změn informačních systémů,
>
> - d) zajišťuje řízení programů a projektů potřebných pro pořízení a změny informačních systémů,
>
> - e) zajišťuje řízení změn informačního systému na organizační a procesní úrovni a
>
> - f) vyhodnocuje využitelnost existujících řešení a komponent s otevřeným zdrojovým kódem eGovernmentu pro jím spravované informační systémy.

**Výklad:**

§ 7 vymezuje šest povinností v oblasti pořízení a změn informačních systémů (§ 5 písm. b)). Jde o řídicí povinnosti orgánu; samotné zadání zakázky se řídí zákonem č. 134/2016 Sb., o zadávání veřejných zakázek, který vyhláška nemění.

**Zdroje (písm. a)).** Orgán zajišťuje finanční, personální a technické zdroje potřebné pro pořízení nebo změnu. Na úrovni systému tuto povinnost konkretizuje věcný správce (§ 17 odst. 1 písm. c), § 18 odst. 1 písm. a)).

**Požadavky a podmínky (písm. b)).** Identifikace požadavků na systém a podmínek jejich zajištění předchází výběru řešení; na úrovni systému ji provádí věcný správce (§ 17 odst. 1 písm. a)) a požadavky se zaznamenávají v podrobném popisu systému v provozní dokumentaci (§ 12 odst. 4 písm. a)).

**Ověřovací koncepty (písm. c)).** Orgán vyhodnocuje potřebu ověřovacích konceptů ověřujících realizovatelnost a „v případě potřeby“ zajišťuje podmínky pro jejich vytvoření. Povinnost je podmíněná – ověřovací koncept není vyžadován vždy, orgán však musí jeho potřebu posoudit. Výstupy využívá technický správce (§ 17 odst. 2 písm. c)) a navazuje na ně studie proveditelnosti (§ 17 odst. 1 písm. f)).

**Programy a projekty (písm. d)).** Orgán zajišťuje řízení programů a projektů. U určených informačních systémů (§ 2 odst. 1 písm. v) zákona) se řízení prolíná s povinnostmi vůči Agentuře: předložení návrhů dokumentací programů vypracovaných podle rozpočtových pravidel (zákon č. 218/2000 Sb.), investičních záměrů a projektů k vyjádření (§ 5 odst. 2 písm. b) a f) zákona) a jejich uskutečnění až po souhlasném vyjádření Agentury nebo rozhodnutí vlády (§ 5 odst. 2 písm. g) zákona); realizace bez něj se považuje za porušení rozpočtové kázně (§ 5c odst. 3 zákona). Na projektové řízení navazuje požadavek dělit projekt s dodávkou více komponent na dílčí plnění (§ 18 odst. 3).

**Řízení změn na organizační a procesní úrovni (písm. e)).** Jde o řízení dopadů změny systému na organizaci a procesy orgánu (úpravy pracovních postupů, školení, organizační změny), nikoli jen o technické řízení změn, které zajišťuje technický správce (§ 18 odst. 2 písm. d)).

**Otevřený zdrojový kód eGovernmentu (písm. f)).** Orgán vyhodnocuje využitelnost existujících řešení a komponent s otevřeným zdrojovým kódem eGovernmentu (§ 2 písm. g)) pro své systémy. Povinnost je vyhodnocovací, nikoli povinností takové řešení použít; souvisí s povinností zveřejnit zdrojový kód vytvořený v projektu (§ 18 odst. 2 písm. c)) a s posouzením možnosti využít stávající systémy (§ 17 odst. 2 písm. a)). Zákonem stanovenou povinnost hodnotit ekonomickou výhodnost před pořízením nebo architektonickou změnou (§ 5 odst. 2 písm. k) zákona) provádějí § 28 až 30.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj připravuje pro výkon přenesené působnosti nový systém pro sociální agendu s předpokládanými více než 5 000 uživateli ročně přistupujícími se zaručenou identitou. Odbor informatiky chce ihned vyhlásit zadávací řízení na jednu dodávku „na klíč“ (portál, spisový modul, integrace na základní registry a analytický modul); vyhodnocení existujících řešení s otevřeným zdrojovým kódem eGovernmentu ani ověřovací koncept neprovedl.

**2. Právní otázka.** Jaké povinnosti musí kraj splnit před zahájením zadávacího řízení a lze zakázku zadat jako jeden celek?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 7 písm. b), c), d) a f) vyhlášky.
- *Související ustanovení vyhlášky:* § 16 odst. 1 písm. b), § 17, § 18 odst. 3, § 29 odst. 1.
- *Související ustanovení zákona:* § 2 odst. 1 písm. v) (určený informační systém), § 4 odst. 2 písm. g), § 5 odst. 2 písm. f), g) a k), § 5c odst. 3 zákona.
- *Související předpis:* zákon č. 134/2016 Sb., o zadávání veřejných zakázek.

**4. Subsumpce.** Systém je určeným informačním systémem (bod 3 písm. v)) spravovaným orgánem kraje k výkonu přenesené působnosti; jeho projekt podléhá vyjádření Agentury a realizace je možná až po souhlasném vyjádření. Orgán musí identifikovat požadavky (písm. b)), posoudit potřebu ověřovacího konceptu (písm. c)) a vyhodnotit využitelnost řešení s otevřeným zdrojovým kódem (písm. f)); před pořízením musí provést hodnocení ekonomické výhodnosti (§ 5 odst. 2 písm. k) zákona). Dodávka čtyř komponent musí být rozdělena na dílčí plnění tak, aby bylo možné projekt po každé komponentě ukončit (§ 18 odst. 3).

**5. Řešení.** Před zahájením zadávacího řízení je třeba doplnit vyhodnocení podle písm. c) a f), hodnocení ekonomické výhodnosti a získat souhlasné vyjádření Agentury k projektu. Zadávací podmínky musí respektovat členění na dílčí plnění po komponentách; zda to vede k rozdělení zakázky na části, posoudí zadavatel podle zákona o zadávání veřejných zakázek.

**6. Varianty.** (a) Systém slouží výlučně k výkonu samostatné působnosti – projekt se Agentuře předkládá jen na vědomí (§ 5 odst. 2 písm. f) zákona), povinnosti podle § 7 vyhlášky však trvají. (b) Vyhodnocení ukáže vhodnou komponentu s otevřeným zdrojovým kódem jiného orgánu – její nevyužití je třeba zdůvodnit, povinnost použít ji však vyhláška nestanoví.

#### G. Protiargumenty a rizika

- *„Ověřovací koncept je zbytečný náklad.“* Neutralizace: vyhláška jej nevyžaduje vždy, ale ukládá jeho potřebu vyhodnotit; vyhodnocení je třeba doložit.
- *„Zadávání se řídí jen zákonem o zadávání veřejných zakázek.“* Neutralizace: vyhláška zadávací postupy nemění, ale stanoví řídicí povinnosti, které zadání předcházejí; jejich nesplnění může mít rozpočtové důsledky (§ 5c odst. 3 zákona).
- *Riziko:* hranice „změny“ systému, na kterou dopadá § 7, není číselně vymezena; u architektonických změn (§ 2 odst. 2 písm. f) zákona) je však dopad zřejmý.

#### H. Praktický závěr

Pořízení a změny vyžadují zajištění zdrojů, identifikaci požadavků, posouzení potřeby ověřovacího konceptu, řízení programů a projektů, řízení organizačních dopadů a vyhodnocení otevřených řešení eGovernmentu.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou zajištěny zdroje a identifikovány požadavky a podmínky?
- [ ] Bylo vyhodnoceno, zda je potřeba ověřovací koncept?
- [ ] Jde o určený informační systém vyžadující vyjádření Agentury?
- [ ] Bylo vyhodnoceno využití řešení s otevřeným zdrojovým kódem eGovernmentu?
- [ ] Je projekt s více komponentami rozdělen na dílčí plnění (§ 18 odst. 3)?
- [ ] Bylo provedeno hodnocení ekonomické výhodnosti před pořízením?

**Typicky rozhodné podklady:** investiční záměr, studie proveditelnosti, záznam o vyhodnocení otevřených řešení, vyjádření Agentury, zadávací dokumentace.

### § 8 — Provoz informačních systémů

> **§ 8 — Provoz informačních systémů**
>
> (1) Orgán veřejné správy v oblasti provozu informačních systémů
>
> - a) nastavuje systém řízení provozu informačních systémů,
>
> - b) sleduje klíčové parametry provozu informačních systémů,
>
> - c) zajišťuje správu zdrojů potřebných pro uspokojení servisních požadavků, řešení provozních incidentů a provoz informačních systémů,
>
> - d) zajišťuje řízení kontinuity provozu informačních systémů,
>
> - e) zajišťuje řízení bezpečnosti provozu informačních systémů a
>
> - f) vyhodnocuje možnost využití centrálních sdílených služeb poskytovaných jinými orgány veřejné správy.
>
> (2) Orgán veřejné správy na své internetové adrese užívá doménového jména třetí nebo nižší úrovně v doméně .gov.cz, je-li orgán veřejné správy státním orgánem. Doménu .gov.cz nemusí orgán veřejné správy, který je státním orgánem, užívat, zajistí-li následné přesměrování na internetovou adresu užívající doménu .gov.cz.

**Výklad:**

#### Řízení provozu (odst. 1)

Odstavec 1 stanoví šest povinností v oblasti provozu (§ 5 písm. c)). Orgán nastavuje systém řízení provozu (písm. a)), sleduje klíčové parametry provozu, například dostupnost, výkon a kapacitu (písm. b)), a zajišťuje správu zdrojů pro servisní požadavky, řešení provozních incidentů a provoz (písm. c)). Tyto povinnosti na úrovni systému konkretizuje technický správce ve fázi produkčního provozu (§ 19 odst. 2, například plánování a kontrola zdrojů, příjem hlášení provozních událostí, zálohování a testy obnovy).

Řízení kontinuity provozu (písm. d)) a bezpečnosti provozu (písm. e)) se překrývá s předpisy o kybernetické bezpečnosti. Orgán, který je povinnou osobou podle zákona upravujícího kybernetickou bezpečnost, plní požadavky především podle tohoto zákona; pro ostatní orgány stanoví minimální obsah bezpečnostní dokumentace § 12 odst. 5 vyhlášky. V místní konsolidaci zákona účinné od 1. listopadu 2026 navíc § 5b zákona ukládá správcům informačních systémů veřejné správy, kteří nejsou poskytovateli regulované služby podle zákona o kybernetické bezpečnosti, zavádět přiměřeně bezpečnostní opatření stanovená pro poskytovatele regulované služby v režimu nižších povinností. Vyhodnocení možnosti využít centrální sdílené služby jiných orgánů (písm. f), § 2 písm. e)) je povinností posoudit, nikoli povinností využít; povinné užití centrálních sdílených služeb pro vybrané účely stanoví § 26.

#### Doména .gov.cz (odst. 2)

Odstavec 2 ukládá orgánu veřejné správy, „je-li … státním orgánem“, užívat na své internetové adrese doménové jméno třetí nebo nižší úrovně v doméně .gov.cz (například „nazevuradu.gov.cz“). Povinnost se tedy netýká orgánů územních samosprávných celků ani státních právnických osob, které nejsou státními orgány. Věta druhá připouští, aby státní orgán doménu .gov.cz neužíval, „zajistí-li následné přesměrování na internetovou adresu užívající doménu .gov.cz“ – z textu plyne, že cílová adresa v doméně .gov.cz musí existovat a dosavadní adresa slouží jen jako vstupní bod, z něhož je uživatel přesměrován. Jde o opatření důvěryhodnosti, které má uživateli usnadnit rozpoznání státních služeb.

Rozsah pojmu „internetová adresa“ orgánu je výkladovou otázkou: text hovoří o „své internetové adrese“ v jednotném čísle, přechodné ustanovení § 31 odst. 4 však hovoří o „migraci pod jednotnou státní doménu .gov.cz některých svých dosavadních informačních systémů“, což svědčí pro výklad, že povinnost dopadá nejen na hlavní internetové stránky, ale i na internetové adresy informačních systémů orgánu. U stávajících systémů měla být povinnost splněna do 6 měsíců ode dne nabytí účinnosti vyhlášky (tj. od 1. července 2024); v důvodných a ojedinělých případech a v souladu se zásadou hospodárnosti mohl orgán požádat Agenturu o odklad termínu migrace u systémů, u nichž by migrace byla ekonomicky i technicky vysoce náročná (§ 31 odst. 4). Formu ani náležitosti rozhodnutí o odkladu vyhláška neupravuje.

Zmocnění pro odst. 2 je třeba hledat v obecném titulu „požadavky na řízení informačních systémů“ a „technické požadavky na informační systémy“ (§ 12 odst. 1 písm. b) zákona); zákon sám doménu .gov.cz v místní konsolidaci nezmiňuje. Zda konkrétní požadavek na doménové jméno ještě spadá do mezí tohoto zmocnění, je výkladovou otázkou; jeho úzká vazba na provoz a důvěryhodnost služeb informačních systémů svědčí pro závěr, že ano.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický ústřední správní úřad provozuje hlavní internetové stránky na doméně druhé úrovně (například „urad-x.cz“) a samostatný portál pro podávání hlášení na jiné doméně druhé úrovně. V roce 2025 zřídil adresu „urad-x.gov.cz“, ale stávající adresy ponechal v provozu bez přesměrování; o odklad u portálu nepožádal. Současně provozuje vlastní řešení přihlašování uživatelů, aniž by posoudil využití centrálních sdílených služeb.

**2. Právní otázka.** Splňuje úřad povinnosti podle § 8 odst. 1 písm. f) a odst. 2?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 8 odst. 1 písm. f) a odst. 2 vyhlášky.
- *Související ustanovení vyhlášky:* § 2 písm. e), § 26 písm. a), § 31 odst. 4.
- *Související ustanovení zákona:* § 1 odst. 1, § 4 odst. 2 písm. a) a § 5c zákona.

**4. Subsumpce.** Úřad je státním orgánem, povinnost podle odst. 2 se na něj vztahuje. Adresa v doméně .gov.cz existuje, ale dosavadní adresy na ni nepřesměrovávají; výjimka podle věty druhé tedy splněna není. Portál je stávajícím informačním systémem; šestiměsíční lhůta podle § 31 odst. 4 počítaná od 1. 7. 2024 uplynula, aniž by byl udělen odklad. Vlastní přihlašování bez vyhodnocení centrálních sdílených služeb porušuje odst. 1 písm. f) a zároveň naráží na povinné užití podle § 26 písm. a).

**5. Řešení.** Úřad by měl bezodkladně zavést přesměrování dosavadních adres na adresy v doméně .gov.cz, nebo dosavadní adresy nahradit, a převést portál pod doménu .gov.cz. Pro identifikaci a autentizaci uživatelů musí využít centrální sdílenou službu (§ 26 písm. a)). Při kontrole hrozí uložení opatření k nápravě (§ 5c zákona).

**6. Varianty.** (a) Orgánem je kraj – povinnost podle odst. 2 se na něj nevztahuje, protože nejde o státní orgán. (b) Úřad požádal o odklad včas a Agentura jej povolila – do odloženého termínu porušení nenastává; rozsah a termín odkladu je třeba doložit.

#### G. Protiargumenty a rizika

- *„Povinnost se týká jen hlavní internetové stránky.“* Neutralizace: § 31 odst. 4 hovoří o migraci „informačních systémů“ pod doménu .gov.cz, což podporuje širší výklad; jde však o výkladovou otázku.
- *„Zmocnění nezahrnuje doménová jména.“* Neutralizace: požadavek je technickým a provozním požadavkem na informační systém (§ 12 odst. 1 písm. b) zákona); riziko opačného výkladu nelze zcela vyloučit.
- *Riziko:* vyhláška neupravuje formu žádosti o odklad ani rozhodnutí o něm; doporučuje se písemná žádost s ekonomickým a technickým odůvodněním.

#### H. Praktický závěr

Orgán řídí provoz, sleduje jeho parametry, spravuje zdroje, kontinuitu a bezpečnost a posuzuje centrální sdílené služby. Státní orgány musí užívat doménu .gov.cz, nebo na ni přesměrovat.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je nastaven systém řízení provozu a sledovány klíčové parametry?
- [ ] Jsou řízeny kontinuita a bezpečnost provozu (zákon o kybernetické bezpečnosti, § 5b zákona, § 12 odst. 5 vyhlášky)?
- [ ] Bylo vyhodnoceno využití centrálních sdílených služeb?
- [ ] Je orgán státním orgánem? Pokud ano, užívá doménu .gov.cz, nebo zajišťuje přesměrování?
- [ ] Byla dodržena lhůta podle § 31 odst. 4 nebo udělen odklad?

**Typicky rozhodné podklady:** výpis domén a jejich konfigurace (přesměrování), žádost o odklad a odpověď Agentury, provozní řád, záznamy o sledování provozních parametrů.

### § 9 — Poskytování služeb informačních systémů

> **§ 9 — Poskytování služeb informačních systémů**
>
> (1) Orgán veřejné správy v oblasti poskytování služeb informačních systémů stanovuje závazné parametry služeb poskytovaných informačními systémy, vyhodnocuje jejich plnění a dává pokyny k nápravě.
>
> (2) Orgán veřejné správy zveřejňuje závazné parametry podle odstavce 1 a vyhodnocuje jejich plnění na základě informací získaných z činnosti podle odstavce 1 způsobem umožňujícím dálkový přístup.

**Výklad:**

§ 9 upravuje oblast poskytování služeb informačních systémů (§ 5 písm. d)). Službou informačního systému veřejné správy je činnost systému uspokojující dané požadavky oprávněné osoby, spojená s jeho funkcí (§ 2 odst. 1 písm. h) zákona).

**Závazné parametry, vyhodnocení a náprava (odst. 1).** Orgán stanovuje závazné parametry služeb (například provozní dobu, dostupnost, dobu odezvy, dobu řešení požadavků), vyhodnocuje jejich plnění a „dává pokyny k nápravě“. Parametry jsou součástí provozního řádu (§ 12 odst. 6 písm. a) a b)) a jejich stanovení na úrovni systému odpovídá požadavkům věcného správce na služby (§ 14 odst. 2, § 17 odst. 1 písm. a)); plnění vyhodnocuje věcný i technický správce ve fázi produkčního provozu (§ 19 odst. 1 písm. d), § 20 odst. 1 písm. a) a odst. 2 písm. a)). Pokyny k nápravě směřují uvnitř orgánu k technickému správci a jeho prostřednictvím k provozovateli (§ 19 odst. 2 písm. n)); vůči externímu dodavateli je lze vynutit jen v rozsahu smlouvy, a proto je vhodné závazné parametry promítnout do smluvních úrovní služeb.

**Zveřejnění (odst. 2).** Orgán zveřejňuje způsobem umožňujícím dálkový přístup jak závazné parametry, tak vyhodnocení jejich plnění. Uživatel tak může ověřit, jakou úroveň služby může očekávat a zda orgán sliby plní. Výluka ze zveřejnění, jakou obsahuje § 11 odst. 3, zde chybí; zveřejnění parametrů služeb bývá bezpečnostně méně citlivé než popis architektury, u podrobných údajů o zranitelnostech nebo incidentech však je třeba vážit ochranu podle zvláštních předpisů (výkladová otázka obdobná § 4 odst. 4).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický magistrát statutárního města provozuje elektronickou podatelnu a rezervační systém; provozní řád uvádí dostupnost „co nejvyšší“. Rezervační systém je opakovaně nedostupný v pondělních ranních hodinách. Na internetových stránkách nejsou zveřejněny žádné parametry služeb ani jejich vyhodnocení.

**2. Právní otázka.** Splnil magistrát povinnosti podle § 9?

**3. Použitelné právo.** § 9 odst. 1 a 2 vyhlášky; § 12 odst. 6 písm. a) a b), § 19 odst. 1 písm. d), § 20 vyhlášky; § 2 odst. 1 písm. h) a n) zákona.

**4. Subsumpce.** Formulace „co nejvyšší“ není závazným parametrem – neumožňuje vyhodnotit plnění. Vyhodnocení ani pokyny k nápravě nejsou doloženy; zveřejnění podle odst. 2 chybí.

**5. Řešení.** Magistrát by měl stanovit měřitelné parametry (například provozní dobu a cílovou dostupnost), promítnout je do provozního řádu a smlouvy s dodavatelem, pravidelně vyhodnocovat jejich plnění, vydat pokyny k odstranění pondělních výpadků a parametry i vyhodnocení zveřejnit.

**6. Varianty.** (a) Systém provozuje externí dodavatel bez smluvních úrovní služeb – pokyny k nápravě lze vynutit jen smluvně; vhodná je změna smlouvy. (b) Parametry jsou zveřejněny, ale vyhodnocení ne – odst. 2 splněn jen zčásti.

#### G. Protiargumenty a rizika

- *„Zveřejnění vyhodnocení poškodí pověst úřadu.“* Neutralizace: povinnost je výslovná a jejím účelem je transparentnost vůči uživatelům.
- *Riziko:* vyhláška nestanoví periodicitu vyhodnocení ani formát zveřejnění; přiměřenost je výkladovou otázkou.

#### H. Praktický závěr

Orgán stanovuje měřitelné závazné parametry služeb, vyhodnocuje jejich plnění, dává pokyny k nápravě a parametry i vyhodnocení zveřejňuje.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou parametry služeb měřitelné a obsažené v provozním řádu?
- [ ] Je plnění pravidelně vyhodnocováno a jsou vydávány pokyny k nápravě?
- [ ] Jsou parametry promítnuty do smluv s dodavateli?
- [ ] Jsou parametry i vyhodnocení zveřejněny dálkovým přístupem?

**Typicky rozhodné podklady:** provozní řád, smlouva o úrovni služeb, monitorovací záznamy dostupnosti, zprávy o vyhodnocení, snímky zveřejnění.

### § 10 — Útlum, konzervace a ukončení informačních systémů

> **§ 10 — Útlum, konzervace a ukončení informačních systémů**
>
> Orgán veřejné správy v oblasti útlumu, konzervace a ukončení informačních systémů vytváří a průběžně aktualizuje strategii ukončování provozu informačních systémů.

**Výklad:**

§ 10 upravuje poslední oblast řízení informatiky (§ 5 písm. e)) jedinou povinností: vytvářet a průběžně aktualizovat **strategii ukončování provozu informačních systémů**. Jde o dokument na úrovni orgánu, který stanoví obecné zásady útlumu, konzervace a ukončování všech systémů orgánu (například pravidla pro migraci dat, archivaci, smluvní zajištění součinnosti dodavatele při ukončení a likvidaci komponent). Je třeba jej odlišit od **plánu ukončení provozu** jednotlivého systému, který vytváří technický správce a schvaluje věcný správce již ve fázi plánování a přípravy (§ 17 odst. 1 písm. e) a odst. 2 písm. d)), kontroluje a upřesňuje se při zahajování provozu nástupnického systému (§ 18 odst. 4 písm. d)) a realizuje se ve fázi ukončení životního cyklu (§ 21). Strategie je obecným rámcem, z něhož plány jednotlivých systémů vycházejí.

Strategie souvisí s požadavky na datový výstup k dlouhodobému uchovávání (§ 17 odst. 1 písm. d), § 18 odst. 1 písm. b), § 19 odst. 2 písm. l)), s povinností provést při ukončení export dat s ověřením integrity, přednostně v otevřeném formátu (§ 21 odst. 2), a s nákladovou kategorií I přílohy (útlum, konzervace a ukončení řešení), která pro metodu celkových nákladů na vlastnictví vyčleňuje položky archivace, zakonzervování a útlum řešení, přípravu dat pro migraci z řešení při ukončení a likvidaci komponent řešení. Strategie ukončování tak zároveň slouží jako nástroj proti závislosti na dodavateli, k jejímuž snižování vyhláška směřuje i v § 29 odst. 2. Výraz „průběžně aktualizuje“ nestanoví pevný interval; aktualizace je namístě zejména při změně informační koncepce, pořízení nového systému nebo změně dodavatelského modelu.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický krajský úřad nahrazuje po patnácti letech systém pro vedení dopravní agendy. Původní dodavatel tvrdí, že data lze exportovat jen v jeho proprietárním formátu a za samostatnou úplatu; plán ukončení provozu ani strategie ukončování neexistují a smlouva součinnost při ukončení neupravuje.

**2. Právní otázka.** Jaké povinnosti úřad zanedbal a jak postupovat při ukončení?

**3. Použitelné právo.** § 10 vyhlášky; § 17 odst. 1 písm. e) a odst. 2 písm. d) a e), § 18 odst. 4 písm. d), § 21 odst. 1 a 2 vyhlášky; příloha (kategorie I); § 31 odst. 1 a 2 vyhlášky.

**4. Subsumpce.** Úřad nemá strategii ukončování (§ 10) ani plán ukončení systému (§ 17). Starý systém byl pořízen před účinností vyhlášky, povinnost vytvářet strategii ukončování však je povinností řízení informatiky trvající od 1. 7. 2024; přechodné ustanovení § 31 odst. 1 se týká struktury informační koncepce a provozní dokumentace, nikoli této povinnosti (výkladová otázka). Technický správce musí zajistit export dat v rozsahu údajů zpracovávaných ke dni ukončení, s ověřením integrity, přednostně v otevřeném formátu (§ 21 odst. 2).

**5. Řešení.** Úřad by měl neprodleně vytvořit strategii ukončování, k nahrazovanému systému zpracovat plán ukončení provozu a plán uchovávání dat a smluvně zajistit export (případně za úplatu, pokud smlouva součinnost nezakládá). Do smluv na nový systém je vhodné zahrnout povinnost exportu v otevřeném formátu a součinnost při ukončení.

**6. Varianty.** (a) Smlouva součinnost při ukončení zakládá – úřad ji vymáhá smluvně. (b) Systém přechází do útlumového režimu – věcný správce stanoví pravidla pro aktivaci, údržbu, přístup a využívání údajů (§ 21 odst. 3).

#### G. Protiargumenty a rizika

- *„Strategie ukončování je zbytečná, pokud se nic neukončuje.“* Neutralizace: povinnost je trvalá a „průběžná“, nezávislá na konkrétním ukončení.
- *Riziko:* vyhláška nestanoví obsah strategie; její minimální náplň je výkladovou otázkou a lze ji odvodit z navazujících § 17, 18 a 21.

#### H. Praktický závěr

Orgán musí mít a průběžně aktualizovat strategii ukončování provozu systémů jako rámec pro plány ukončení jednotlivých systémů.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje strategie ukončování provozu a je aktualizována?
- [ ] Mají jednotlivé systémy plán ukončení provozu a plán uchovávání dat?
- [ ] Zajišťují smlouvy export dat (přednostně v otevřeném formátu) a součinnost při ukončení?

**Typicky rozhodné podklady:** strategie ukončování, plány ukončení provozu, smlouvy s dodavateli, protokoly o exportu dat a ověření integrity.

**HLAVA III**

**PROVOZNÍ DOKUMENTACE**

### § 11 — Struktura provozní dokumentace

> **§ 11 — Struktura provozní dokumentace**
>
> (1) Provozní dokumentaci každé etapy životního cyklu informačního systému tvoří sady dokumentací
>
> - a) plánování vytvoření a rozvoje informačního systému,
>
> - b) zadání a smluv pro vytvoření a rozvoj informačního systému,
>
> - c) stavu informačního systému při uvedení do produkčního provozu po jeho vytvoření nebo rozvoji,
>
> - d) plánu a zajišťování provozu,
>
> - e) změn informačního systému a
>
> - f) hodnocení informačního systému, včetně hodnocení ekonomické výhodnosti.
>
> (2) Orgán veřejné správy může zpracovat jednu provozní dokumentaci pro více informačních systémů, a to za předpokladu, že postupy pro vytvoření, správu, provoz, užívání a rozvoj těchto informačních systémů jsou shodné, nebo v příslušné fázi životního cyklu společné. V takovém případě uvede do provozní dokumentace informaci o tom, pro které informační systémy je provozní dokumentace společná.
>
> (3) Orgán veřejné správy zveřejňuje sady dokumentací podle odstavce 1 způsobem umožňujícím dálkový přístup; to neplatí, jestliže zveřejnění vylučuje jiný právní předpis1) nebo úkon anebo právní jednání vyžadované nebo umožněné takovým právním předpisem.
>
> (4) Správce informačního systému zařadí dokumenty provozní dokumentace do typového spisu a jako identifikátor typového spisu použije přidělený identifikátor informačního systému. Typový spis se člení na součásti typového spisu, které jsou tvořeny sadami dokumentací podle odstavce 1. Součásti typového spisu jsou členěny na díly, do kterých jsou vkládány spisy provozní dokumentace za stanovené časové období; po uplynutí tohoto období se díly uzavírají. Je-li zpracována jedna provozní dokumentace pro více informačních systémů podle odstavce 2, zakládá se do typového spisu pouze jednou, ve spisech ostatních informačních systémů je uveden odkaz na typový spis, ve kterém je založena.

**Výklad:**

#### Zákonný rámec

Provozní dokumentací je dokumentace informačního systému veřejné správy, která popisuje jeho funkční a technické vlastnosti a blíže rozpracovává oprávnění a povinnosti jeho správce, provozovatele a uživatele (§ 2 odst. 1 písm. t) zákona). Orgány ji vytvářejí a vydávají k jednotlivým systémům „na základě vydané informační koncepce“, uplatňují ji v praxi a vyhodnocují její dodržování (§ 5a odst. 3 zákona). U určených informačních systémů ji předkládají Agentuře k posouzení před zahájením poskytování služby nebo na její žádost (§ 5 odst. 2 písm. c) zákona); Agentura podle ní posuzuje, zda systém splňuje požadavky (§ 4 odst. 2 písm. h) zákona). Za zpracování a aktuálnost odpovídá technický správce (§ 14 odst. 3 písm. b)), za úplnost a aktuálnost při převzetí ve fázi dokončení vytvoření nebo rozvoje rovněž technický správce (§ 18 odst. 6 písm. c)).

#### Sady dokumentací podle etap (odst. 1)

Provozní dokumentace se zpracovává pro každou etapu životního cyklu (§ 2 písm. m)) a tvoří ji šest sad: plánování vytvoření a rozvoje, zadání a smluv, stavu systému při uvedení do produkčního provozu, plánu a zajišťování provozu, změn a hodnocení systému včetně hodnocení ekonomické výhodnosti (§ 28 až 30). Odstavec 1 určuje časovou a procesní strukturu (sady podle činností v etapě), kdežto § 12 stanoví obsahové náležitosti; obě hlediska se v praxi kombinují – například smluvní a licenční dokumentace (§ 12 odst. 1 písm. h)) bude převážně v sadě zadání a smluv.

#### Společná provozní dokumentace (odst. 2)

Jednu provozní dokumentaci lze zpracovat pro více systémů, jsou-li postupy pro jejich vytvoření, správu, provoz, užívání a rozvoj „shodné, nebo v příslušné fázi životního cyklu společné“. Druhá alternativa umožňuje společnou dokumentaci jen pro určitou fázi (například společný provoz v jednom datovém centru). Orgán musí uvést, pro které systémy je dokumentace společná.

#### Zveřejnění a jeho výluky (odst. 3)

Sady dokumentací se zveřejňují způsobem umožňujícím dálkový přístup, ledaže zveřejnění vylučuje jiný právní předpis, nebo úkon anebo právní jednání vyžadované nebo umožněné takovým předpisem. Poznámka pod čarou č. 1 uvádí příkladmo zákon č. 181/2014 Sb., o kybernetické bezpečnosti a o změně souvisejících zákonů, zákon č. 106/1999 Sb., o svobodném přístupu k informacím, a zákon č. 412/2005 Sb., o ochraně utajovaných informací a o bezpečnostní způsobilosti. Zákon č. 181/2014 Sb. byl zrušen § 72 bodem 1 zákona č. 264/2025 Sb., o kybernetické bezpečnosti (místní konsolidace účinná od 1. listopadu 2025); odkaz je proto třeba číst ve vazbě na zákon č. 264/2025 Sb. Poznámka pod čarou není normativní a výčet je demonstrativní („Například“); rozhodující je text odst. 3, který na konkrétní číslo předpisu neodkazuje. Zákony č. 106/1999 Sb. a č. 412/2005 Sb. jsou v místní sbírce vedeny jako platné. Výluka se uplatní v rozsahu, v němž ji předpis vyžaduje – typicky u bezpečnostní dokumentace, popisu zranitelných rozhraní nebo obchodního tajemství dodavatele; zbytek sady se zveřejní.

#### Typový spis (odst. 4)

Dokumenty provozní dokumentace se zařazují do typového spisu ve smyslu předpisů o spisové službě (§ 12 odst. 2 písm. b) vyhlášky č. 259/2012 Sb., o podrobnostech výkonu spisové služby: vnitřní strukturu typového spisu tvoří součásti a díly podle časového období). Identifikátorem typového spisu je identifikátor přidělený systému – Agentura jej přiděluje při zápisu do rejstříku informačních systémů veřejné správy a soukromoprávních systémů pro využívání údajů (§ 52c odst. 3 zákona č. 111/2009 Sb., o základních registrech). Součástmi typového spisu jsou sady podle odst. 1; díly obsahují spisy za stanovené období a po jeho uplynutí se uzavírají. Společná dokumentace podle odst. 2 se zakládá jen jednou a ve spisech ostatních systémů se uvede odkaz.

#### Přechodné období

Provozní dokumentaci ve struktuře a s náležitostmi podle vyhlášky musí orgán zpracovat do 4 let ode dne nabytí účinnosti vyhlášky (1. července 2024); do té doby postačí struktura podle vyhlášky č. 529/2006 Sb. (§ 31 odst. 1 a 2).

#### F. Kazuistika

**1. Modelová situace.** Hypotetické ministerstvo spravuje tři agendové systémy, které běží na společné platformě a sdílejí stejný provozní model. Odbor informatiky chce zpracovat jedinou provozní dokumentaci, zveřejnit z ní jen titulní stranu s odůvodněním „bezpečnost“ a dokumenty ukládat do sdíleného síťového úložiště mimo elektronický systém spisové služby.

**2. Právní otázka.** Je postup v souladu s § 11 odst. 2 až 4?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 11 odst. 2, 3 a 4 vyhlášky; poznámka pod čarou č. 1.
- *Související předpisy:* § 72 bod 1 zákona č. 264/2025 Sb.; zákon č. 106/1999 Sb.; zákon č. 412/2005 Sb.; § 12 odst. 2 písm. b) vyhlášky č. 259/2012 Sb.; § 52c zákona č. 111/2009 Sb.
- *Související ustanovení zákona:* § 2 odst. 1 písm. t), § 5a odst. 3 zákona.

**4. Subsumpce.** Společná dokumentace je přípustná, jsou-li postupy shodné nebo v příslušné fázi společné; dokumentace musí uvést všechny tři systémy. Plošné nezveřejnění bez opory v konkrétním předpisu výluku podle odst. 3 nenaplňuje – výluka se uplatní jen v rozsahu, který vyžaduje například zákon o kybernetické bezpečnosti nebo ochrana utajovaných informací. Ukládání mimo typový spis odporuje odst. 4.

**5. Řešení.** Ministerstvo může zpracovat společnou dokumentaci s výslovným uvedením systémů, ale zveřejní sady dokumentací v rozsahu, který zvláštní předpisy nevylučují (například provozní řád, charakteristiku, smluvní dokumentaci bez obchodního tajemství), a citlivé části s odkazem na konkrétní předpis nezveřejní. Dokumenty založí do typového spisu s identifikátorem systému z rejstříku; společná dokumentace se založí jednou a u ostatních systémů se uvede odkaz.

**6. Varianty.** (a) Jeden ze systémů má odlišný provozní model – společná dokumentace je možná jen pro fáze, v nichž jsou postupy společné. (b) Část dokumentace obsahuje utajované informace – v tomto rozsahu se nezveřejní (zákon č. 412/2005 Sb.).

#### G. Protiargumenty a rizika

- *„Poznámka pod čarou odkazuje na zrušený zákon, výluka pro kybernetickou bezpečnost proto neplatí.“* Neutralizace: normativní text odst. 3 odkazuje obecně na „jiný právní předpis“; poznámka je jen příkladmá a zákon č. 181/2014 Sb. byl nahrazen zákonem č. 264/2025 Sb.
- *„Bezpečnost ospravedlňuje nezveřejnění všeho.“* Neutralizace: výluka je vázána na konkrétní předpis a uplatní se jen v nezbytném rozsahu.
- *Riziko:* vyhláška nestanoví délku období pro díly typového spisu; volba patří orgánu a musí být uvedena ve spisovém a skartačním plánu (výkladová otázka vztahu k předpisům o spisové službě).

#### H. Praktický závěr

Provozní dokumentace se zpracovává za každou etapu v šesti sadách, může být společná pro více systémů, zveřejňuje se s výlukami podle zvláštních předpisů a zakládá se do typového spisu s identifikátorem systému.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Obsahuje dokumentace všech šest sad za aktuální etapu?
- [ ] Je-li společná pro více systémů, jsou splněny podmínky odst. 2 a systémy uvedeny?
- [ ] Jsou sady zveřejněny a je u každé nezveřejněné části uveden konkrétní předpis?
- [ ] Je odkaz poznámky pod čarou na zákon č. 181/2014 Sb. čten ve vazbě na zákon č. 264/2025 Sb.?
- [ ] Je dokumentace v typovém spisu s identifikátorem systému z rejstříku, členěném na součásti a díly?

**Typicky rozhodné podklady:** provozní dokumentace, záznam v rejstříku informačních systémů, spisový a skartační plán, snímky zveřejnění, odůvodnění nezveřejnění.

### § 12 — Náležitosti provozní dokumentace

> **§ 12 — Náležitosti provozní dokumentace**
>
> (1) Provozní dokumentace obsahuje
>
> - a) charakteristiku informačního systému,
>
> - b) popis architektury informačního systému,
>
> - c) podrobný popis informačního systému,
>
> - d) bezpečnostní dokumentaci,
>
> - e) provozní řád,
>
> - f) postupy a procesy související s provozem informačního systému,
>
> - g) protokoly související s provozem informačního systému a
>
> - h) smluvní a licenční dokumentaci.
>
> (2) Charakteristika informačního systému obsahuje alespoň
>
> - a) odkaz na záznam v rejstříku informačních systémů veřejné správy a soukromoprávních systémů pro využívání údajů, v němž jsou údaje o informačním systému vedeny,
>
> - b) vlivy působící na informační systém a z nich plynoucí předpokládané změny a cíle informačního systému,
>
> - c) přehled dekomponování informačního systému na komponenty s uvedením vyhodnocené bezpečnostní úrovně informačního systému a jeho jednotlivých komponent a
>
> - d) přehled ukazatelů hodnocení ekonomické výhodnosti provozu a způsobu provozu informačního systému.
>
> (3) Popis architektury informačního systému obsahuje alespoň dokumentaci na úrovni podrobnosti metody architektury úřadu a metody architektury řešení.
>
> (4) Podrobný popis informačního systému obsahuje alespoň
>
> - a) požadavky kladené na informační systém při jeho vytvoření nebo rozvoji,
>
> - b) výčet komponent a sdílených prvků technologické a komunikační infrastruktury, které jsou nutné pro provoz informačního systému,
>
> - c) popis programových rozhraní,
>
> - d) popis připravovaných a realizovaných změn informačního systému,
>
> - e) výčet komponent informačního systému, jejich vzájemných vazeb a vazeb na jiné informační systémy,
>
> - f) přehled dostupných funkcí a poskytovaných služeb informačního systému,
>
> - g) přehled evidovaných údajů a jejich strukturu,
>
> - h) přehled zjištěných závad a provedených oprav informačního systému a
>
> - i) dobu plánované životnosti informačního systému.
>
> (5) Orgán veřejné správy, kterému nejsou uloženy povinnosti v oblasti kybernetické bezpečnosti podle zákona upravujícího kybernetickou bezpečnost, stanovuje v bezpečnostní dokumentaci alespoň postupy pro
>
> - a) hodnocení dopadů narušení dostupnosti, důvěrnosti a integrity informací v informačním systému,
>
> - b) způsob řešení a reakce na bezpečnostní události a bezpečnostní incidenty, sběr a vyhodnocování kybernetických bezpečnostních událostí a incidentů,
>
> - c) zajištění provozu informačních systémů a bezpečnosti informací v informačních systémech,
>
> - d) rozvoj bezpečnostního povědomí a způsob jeho kontroly,
>
> - e) zajištění bezpečnosti komunikační sítě a
>
> - f) zajištění řízení kontinuity činností.
>
> (6) Provozní řád obsahuje alespoň
>
> - a) provozní dobu informačního systému,
>
> - b) parametry poskytovaných služeb informačního systému,
>
> - c) informace o uživatelské podpoře,
>
> - d) pravidla pro odstávky informačního systému,
>
> - e) pravidla pro zamezení neúměrného provozního zatížení a nesprávného používání informačního systému nebo jeho služeb a
>
> - f) podmínky pro připojení ke službám informačního systému.

**Výklad:**

#### Osm složek provozní dokumentace (odst. 1)

Odstavec 1 vyjmenovává osm obligatorních složek: charakteristiku systému, popis architektury, podrobný popis, bezpečnostní dokumentaci, provozní řád, postupy a procesy související s provozem, protokoly související s provozem a smluvní a licenční dokumentaci. Odstavce 2 až 6 stanoví minimální obsah („alespoň“) pěti z nich; u postupů a procesů (písm. f)), protokolů (písm. g)) a smluvní a licenční dokumentace (písm. h)) vyhláška obsah nespecifikuje – lze je naplnit postupy podle § 6 písm. d) a § 19, akceptačními a testovacími protokoly podle § 18 odst. 4 a smlouvami a licencemi včetně podmínek užití zdrojového kódu. Tentýž výčet je rozhodný pro rozsah dokumentace předkládané při atestaci (§ 13).

#### Charakteristika systému (odst. 2)

Charakteristika obsahuje alespoň (a) odkaz na záznam v rejstříku informačních systémů veřejné správy a soukromoprávních systémů pro využívání údajů, který vede Agentura (§ 52c zákona č. 111/2009 Sb.); (b) vlivy působící na systém a z nich plynoucí předpokládané změny a cíle systému; (c) přehled dekomponování na komponenty (§ 22) s uvedením vyhodnocené bezpečnostní úrovně systému a jeho komponent a (d) přehled ukazatelů hodnocení ekonomické výhodnosti provozu a způsobu provozu (§ 28 odst. 1 písm. b)). Bezpečnostní úroveň je pojmem zákona (§ 2 odst. 2 písm. a) zákona) a vyjadřuje možné dopady kybernetického bezpečnostního incidentu; stanoví ji vyhláška Národního úřadu pro kybernetickou a informační bezpečnost vydaná podle § 12 odst. 2 písm. g) zákona – v místní sbírce vyhláška č. 411/2025 Sb., o bezpečnostních úrovních informačních systémů veřejné správy (místní konsolidace účinná od 1. listopadu 2025), podle níž je úroveň nízká, střední, vysoká nebo kritická. Zákonná definice bezpečnostní úrovně se váže k systémům, „k zajištění jehož provozu má být využíván cloud computing“; zda vyhodnocení bezpečnostní úrovně podle písm. c) vyžaduje vyhláška u všech systémů bez ohledu na cloud, je proto výkladovou otázkou – text písm. c) to výslovně požaduje a navazuje na § 28 odst. 2 a § 25.

#### Popis architektury (odst. 3)

Popis architektury obsahuje alespoň dokumentaci na úrovni podrobnosti metody architektury úřadu a metody architektury řešení (§ 2 písm. c) a d)). Jde o dvě roviny: zasazení systému do architektury orgánu a popis systému samotného. Tuto architekturu zpracovává technický správce ve fázi plánování a přípravy (§ 17 odst. 2 písm. b)).

#### Podrobný popis (odst. 4)

Podrobný popis obsahuje alespoň devět prvků: požadavky při vytvoření nebo rozvoji; výčet komponent a sdílených prvků technologické a komunikační infrastruktury nutných pro provoz; popis programových rozhraní; popis připravovaných a realizovaných změn; výčet komponent, jejich vzájemných vazeb a vazeb na jiné systémy; přehled funkcí a služeb; přehled evidovaných údajů a jejich strukturu; přehled zjištěných závad a provedených oprav a dobu plánované životnosti. Popis rozhraní a vazeb má význam pro výměnu dodavatele a pro vazby přes referenční rozhraní (§ 5 odst. 2 písm. d) zákona); přehled evidovaných údajů navazuje na strukturování dat (§ 23); doba plánované životnosti je vstupem pro strategii ukončování (§ 10) a pro metodu celkových nákladů na vlastnictví. Podrobný popis je „živou“ složkou: změny, závady a opravy se do něj průběžně doplňují.

#### Bezpečnostní dokumentace (odst. 5)

Odstavec 5 se vztahuje jen na orgán, „kterému nejsou uloženy povinnosti v oblasti kybernetické bezpečnosti podle zákona upravujícího kybernetickou bezpečnost“. Takový orgán stanoví v bezpečnostní dokumentaci alespoň postupy pro (a) hodnocení dopadů narušení dostupnosti, důvěrnosti a integrity informací, (b) řešení a reakci na bezpečnostní události a incidenty a sběr a vyhodnocování kybernetických bezpečnostních událostí a incidentů, (c) zajištění provozu a bezpečnosti informací, (d) rozvoj bezpečnostního povědomí a jeho kontrolu, (e) bezpečnost komunikační sítě a (f) řízení kontinuity činností. Zmocnění k těmto požadavkům obsahuje § 12 odst. 1 písm. b) zákona v dnešním znění (bezpečnostní požadavky pro orgány, které nejsou povinnými osobami podle zákona o kybernetické bezpečnosti, „podle § 5a odst. 2“).

Odkaz na „zákon upravující kybernetickou bezpečnost“ je formulován obecně, takže se po zrušení zákona č. 181/2014 Sb. vztahuje na zákon č. 264/2025 Sb. Orgán, který je povinnou osobou podle tohoto zákona, se řídí jeho požadavky a odst. 5 se na něj nevztahuje; obsah jeho bezpečnostní dokumentace podle odst. 1 písm. d) vyhláška nestanoví a vychází z požadavků zákona o kybernetické bezpečnosti. Pro orgány mimo jeho režim ukládá v místní konsolidaci zákona účinné od 1. listopadu 2026 § 5b zákona přiměřeně zavádět bezpečnostní opatření stanovená pro poskytovatele regulované služby v režimu nižších povinností. Vztah tohoto zákonného požadavku a minimálního výčtu v odst. 5 vyhláška neřeší; lze dovodit, že výčet v odst. 5 je minimem, které musí bezpečnostní dokumentace pokrýt, a opatření podle § 5b zákona v ní mají být rovněž promítnuta (výkladová otázka).

#### Provozní řád (odst. 6)

Provozní řád obsahuje alespoň provozní dobu, parametry poskytovaných služeb (které jsou závaznými parametry podle § 9), informace o uživatelské podpoře, pravidla pro odstávky, pravidla pro zamezení neúměrného provozního zatížení a nesprávného používání systému nebo jeho služeb a podmínky pro připojení ke službám systému. Provozní řád je složkou určenou především uživatelům a připojujícím se systémům, a proto bude zpravidla zveřejněn v plném rozsahu (§ 11 odst. 3). Pravidla proti nesprávnému používání tvoří podklad pro omezení nebo odpojení uživatele, který je porušuje.

#### Meze zmocnění

Zákon svěřuje prováděcímu předpisu „strukturu a náležitosti provozní dokumentace“ (§ 5a odst. 3 a § 12 odst. 1 písm. c) zákona). Požadavky odst. 1 až 4 a 6 jsou typickými náležitostmi dokumentace; odst. 5 již stanoví obsah bezpečnostních postupů a opírá se o samostatný titul § 12 odst. 1 písm. b) zákona.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností chce změnit dodavatele svého systému pro správu místních poplatků. Nový dodavatel požaduje podklady k převzetí. Ukáže se, že provozní dokumentace obsahuje jen uživatelskou příručku a smlouvu; chybí popis programových rozhraní, výčet komponent a vazeb, přehled evidovaných údajů, bezpečnostní úroveň komponent i doba plánované životnosti. Obec není povinnou osobou podle zákona o kybernetické bezpečnosti a bezpečnostní dokumentaci nemá.

**2. Právní otázka.** Jaké náležitosti provozní dokumentace chybí a jaký to má význam pro výměnu dodavatele?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 12 odst. 1 až 6 vyhlášky.
- *Související ustanovení vyhlášky:* § 11, § 14 odst. 3 písm. b), § 21, § 22, § 31 odst. 1 a 2.
- *Související předpisy:* § 5a odst. 3, § 5b a § 12 odst. 1 písm. b) a c) zákona; § 52c zákona č. 111/2009 Sb.; zákon č. 264/2025 Sb.; vyhláška č. 411/2025 Sb.

**4. Subsumpce.** Chybí charakteristika (odst. 2 – odkaz na rejstřík, dekompozice s bezpečnostní úrovní, ukazatele ekonomické výhodnosti), popis architektury (odst. 3), podstatná část podrobného popisu (odst. 4 písm. b), c), e), g) a i)), bezpečnostní dokumentace s postupy podle odst. 5 a provozní řád (odst. 6). Chybějící popis rozhraní, komponent a údajů přímo ztěžuje převzetí systému novým dodavatelem.

**5. Řešení.** Obec by měla dokumentaci doplnit, a pokud ji zpracovával dosavadní dodavatel, vymáhat smluvní součinnost. Bezpečnostní dokumentaci zpracuje alespoň v rozsahu odst. 5 a promítne do ní opatření podle § 5b zákona. Po přechodném období (§ 31 odst. 1) musí dokumentace plně odpovídat § 12; do té doby postačí náležitosti podle vyhlášky č. 529/2006 Sb., jejich splnění je však rovněž třeba ověřit.

**6. Varianty.** (a) Obec je povinnou osobou podle zákona o kybernetické bezpečnosti – odst. 5 se na ni nevztahuje, bezpečnostní dokumentace vychází z tohoto zákona. (b) Systém je provozován v cloud computingu – bezpečnostní úroveň je nezbytná i podle zákona (§ 2 odst. 2 písm. a) zákona).

#### G. Protiargumenty a rizika

- *„Uživatelská příručka a smlouva stačí.“* Neutralizace: odst. 1 vyžaduje osm složek a odst. 2 až 6 jejich minimální obsah („alespoň“).
- *„Bezpečnostní úroveň se stanoví jen pro cloud.“* Neutralizace: odst. 2 písm. c) ji v charakteristice vyžaduje bez omezení; vztah k zákonné definici je však výkladovou otázkou.
- *Riziko:* nejasný vztah odst. 5 a § 5b zákona; bezpečnější je pokrýt obojí.

#### H. Praktický závěr

Provozní dokumentace má osm složek; minimální obsah pěti z nich stanoví odst. 2 až 6. Úplná dokumentace je předpokladem atestace i nezávislosti na dodavateli.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Obsahuje dokumentace všech osm složek podle odst. 1?
- [ ] Obsahuje charakteristika odkaz na rejstřík, vlivy, dekompozici s bezpečnostní úrovní a ukazatele ekonomické výhodnosti?
- [ ] Je architektura popsána na úrovni architektury úřadu i řešení?
- [ ] Obsahuje podrobný popis všech devět prvků odst. 4 a je průběžně aktualizován?
- [ ] Je orgán povinnou osobou podle zákona o kybernetické bezpečnosti? Pokud ne, obsahuje bezpečnostní dokumentace postupy podle odst. 5?
- [ ] Obsahuje provozní řád všech šest prvků odst. 6?

**Typicky rozhodné podklady:** provozní dokumentace, záznam v rejstříku, dekompozice a vyhodnocení bezpečnostní úrovně, smlouvy a licence, protokoly o závadách a opravách.

### § 13 — Rozsah provozní dokumentace předkládané při atestaci

> **§ 13 — Rozsah provozní dokumentace předkládané při atestaci**
>
> Orgán veřejné správy při atestaci předkládá provozní dokumentaci v rozsahu náležitostí podle § 12 odst. 1 písm. a) až h).

**Výklad:**

#### Rozsah dokumentace při atestaci

§ 13 provádí § 5a odst. 4 větu druhou zákona („Rozsah provozní dokumentace předkládané při atestaci stanoví prováděcí právní předpis“) na základě zmocnění § 12 odst. 1 písm. c) zákona. Orgán předkládá provozní dokumentaci „v rozsahu náležitostí podle § 12 odst. 1 písm. a) až h)“, tedy všech osmi složek. Vyhláška tak nevolí zúžený rozsah; atestace se týká provozní dokumentace v plném složkovém rozsahu.

Atestace je stanovením shody dlouhodobého řízení informačních systémů s požadavky zákona a prováděcích předpisů (§ 2 odst. 1 písm. j) zákona); orgány si ji musí zajistit a splnění povinností podle § 5a odst. 2 a 3 zákona prokazují atestem (§ 5a odst. 4 věta první zákona). Povinnost se nevztahuje na provozní informační systémy podle § 1 odst. 4 písm. a) až d) zákona a na obce, které vykonávají přenesenou působnost pouze v základním rozsahu (§ 5a odst. 4 zákona). Atest se vydává nejvýše na 5 let a jeho platnost lze na žádost před uplynutím prodloužit o 2 roky, i opakovaně (§ 6d odst. 5 a 6 zákona).

#### Vazba na postupy atestačního střediska

Podle vyhlášky č. 530/2006 Sb. posuzuje atestační středisko vždy informační koncepci a provozní dokumentaci „v rozsahu stanoveném jiným právním předpisem“, kterým je podle poznámky pod čarou vyhláška č. 360/2023 Sb. (§ 3 odst. 2 vyhlášky č. 530/2006 Sb.). V průběhu zkoušky posuzuje mimo jiné úplnost provozní dokumentace, tj. zda „má stanovené náležitosti“, obsah a logickou konzistenci a kvalitu řízení systému (§ 4 písm. b) až d) téže vyhlášky). Neúplnost provozní dokumentace, kterou žadatel v průběhu posuzování neodstraní, vede k výsledku „nesplňuje“ (§ 6 odst. 4 písm. b) téže vyhlášky); nedostatky v obsahu a konzistenci nebo v kvalitě řízení mohou vést k výsledku „splňuje s výhradou“ (§ 6 odst. 3 téže vyhlášky).

§ 13 odkazuje jen na výčet složek v § 12 odst. 1. Zda atestační středisko posuzuje i minimální obsah složek podle § 12 odst. 2 až 6, je výkladovou otázkou; formulace § 4 písm. b) vyhlášky č. 530/2006 Sb. („stanovené náležitosti“) a skutečnost, že odst. 2 až 6 náležitosti jednotlivých složek konkretizují, svědčí pro závěr, že úplnost se posuzuje včetně minimálního obsahu. Výluky ze zveřejnění podle § 11 odst. 3 se na předložení atestačnímu středisku nevztahují – jde o předložení smluvnímu partnerovi pro účely posouzení, nikoli o zveřejnění; ochranu informací je třeba zajistit smluvně (atestační středisko uchovává protokol a předložené dokumenty nejméně 10 let, § 5 odst. 4 vyhlášky č. 530/2006 Sb.). Předložení utajovaných informací se řídí zvláštními předpisy.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj objedná atestaci dlouhodobého řízení. Atestačnímu středisku předloží informační koncepci a u každého systému jen charakteristiku, provozní řád a smlouvy; bezpečnostní dokumentaci odmítne předat s odkazem na § 11 odst. 3 a podrobný popis přislíbí dodat „po atestaci“.

**2. Právní otázka.** Je předložený rozsah dostatečný a jaký výsledek atestace hrozí?

**3. Použitelné právo.** § 13 a § 12 odst. 1 vyhlášky; § 5a odst. 4 a § 6d zákona; § 3 odst. 2, § 4 písm. b) a § 6 odst. 4 písm. b) vyhlášky č. 530/2006 Sb.

**4. Subsumpce.** § 13 vyžaduje všech osm složek podle § 12 odst. 1; chybí popis architektury, podrobný popis, bezpečnostní dokumentace, postupy a procesy a protokoly. Výluka podle § 11 odst. 3 se týká zveřejnění, nikoli předložení atestačnímu středisku.

**5. Řešení.** Pokud kraj chybějící složky v průběhu posuzování nedoplní, atestační středisko stanoví výsledek „nesplňuje“ a atest nevydá. Kraj by měl dokumentaci doplnit a citlivé části předat za smluvně sjednaných podmínek důvěrnosti.

**6. Varianty.** (a) Kraj předloží všech osm složek, ale provozní řád nemá pravidla pro odstávky – podle výkladu zastávaného výše jde o neúplnost (§ 12 odst. 6 písm. d)). (b) Malá obec s přenesenou působností jen v základním rozsahu – atestaci si zajišťovat nemusí, dokumentaci však vést musí.

#### G. Protiargumenty a rizika

- *„Bezpečnostní dokumentace je chráněna a nelze ji předat.“* Neutralizace: § 13 ji výslovně zahrnuje (§ 12 odst. 1 písm. d)); ochrana se zajistí smluvně, u utajovaných informací podle zvláštních předpisů.
- *„Atestuje se jen výčet složek, ne jejich obsah.“* Neutralizace: vyhláška č. 530/2006 Sb. posuzuje „stanovené náležitosti“; jde však o výkladovou otázku.
- *Riziko:* v přechodném období (§ 31 odst. 1 a 2) se náležitosti mohou řídit vyhláškou č. 529/2006 Sb.; atestační podmínky je třeba sladit se zvolenou strukturou.

#### H. Praktický závěr

Při atestaci se předkládá provozní dokumentace v rozsahu všech osmi složek podle § 12 odst. 1; neúplnost vede k výsledku „nesplňuje“.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Vztahuje se na orgán povinnost atestace (§ 5a odst. 4 zákona)?
- [ ] Je předložena provozní dokumentace všech osmi složek u každého atestovaného systému?
- [ ] Odpovídá obsah složek minimálním požadavkům § 12 odst. 2 až 6 (nebo v přechodném období vyhlášce č. 529/2006 Sb.)?
- [ ] Je sjednána důvěrnost předávaných citlivých dokumentů?
- [ ] Je hlídána platnost atestu (nejvýše 5 let, prodloužení o 2 roky)?

**Typicky rozhodné podklady:** smlouva o provedení atestace, atestační podmínky, protokol o provedené zkoušce, atest, předaná provozní dokumentace.
