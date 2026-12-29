# Komentář k vyhlášce č. 360/2023 Sb., o dlouhodobém řízení informačních systémů veřejné správy

> **Znění účinné od 1. července 2024** (dokument e-Sbírky `SB-2023-00360_2024-07-01`). Komentář je zpracován **výhradně z lokálních materiálů**; nevyužívá živé komerční právní databáze.
>
> **Metodická poznámka:** Vyhláška č. 360/2023 Sb. nabyla účinnosti dnem 1. července 2024 (§ 33) a je citována podle místní konsolidace v původním znění; místní sbírka neuvádí konec účinnosti a novela v ní nalezena nebyla, pozdější změny proto komentář nemůže ani tvrdit, ani vyloučit. Prováděný zákon č. 365/2000 Sb., o informačních systémech veřejné správy a o změně některých dalších zákonů (dále „**zákon**“), je ověřován podle místní konsolidace účinné od 1. listopadu 2026; k němu existuje sesterský komentář `Komentar-ZISVS-365-2000`, k zákonu č. 264/2025 Sb., o kybernetické bezpečnosti, komentář `Komentar-ZKB-264-2025` a k navazující vyhlášce č. 505/2025 Sb., o některých požadavcích pro zápis do katalogu cloud computingu, komentář `Komentar-KatCloud-505-2025`. Místní zdroje neobsahují k vyhlášce žádnou rozhodovací praxi soudů ani správních orgánů — komentář proto neobsahuje judikaturu ani spisové značky a výklad vychází z textu vyhlášky, zmocňovacích a prováděných ustanovení zákona, systematiky a obecných výkladových zásad. Metodické pokyny Digitální a informační agentury, otevřená formální norma pro rozhraní katalogů otevřených dat ani technické normy nejsou v místních zdrojích k dispozici; komentář jejich obsah nerozvádí.

---

## Co tento předpis je

Vyhláška č. 360/2023 Sb., o dlouhodobém řízení informačních systémů veřejné správy (dále „**vyhláška**“), je **prováděcím právním předpisem** jiného správního úřadu ve smyslu čl. 79 odst. 3 Ústavy. Vydala ji **Digitální a informační agentura** (dále „**Agentura**“), která je podle § 2 bodu 17 zákona č. 2/1969 Sb. jedním z dalších ústředních orgánů státní správy, a to podle § 12 odst. 1 písm. a) až c) zákona ve znění zákona č. 261/2021 Sb. a zákona č. 471/2022 Sb., k provedení § 5 odst. 2 písm. j) a k), § 5a odst. 2 až 4 a § 6o odst. 4 zákona. Jde tedy o předpis vydaný jen na základě a v mezích zákona: vyhláška konkretizuje povinnosti, které zákon orgánům veřejné správy již ukládá — vytvářet, vydávat a vyhodnocovat informační koncepci, vytvářet a vydávat provozní dokumentaci, hodnotit ekonomickou výhodnost provozu a způsobu provozu a zajistit si atestaci —, nové povinnosti nad rámec zákona však zakládat nemůže. Soud je podle čl. 95 odst. 1 Ústavy oprávněn posoudit její soulad se zákonem a ustanovení, které by meze zmocnění překročilo, by při přezkumu například opatření Agentury nepoužil.

Vyhláška je **základním provozním a řídicím standardem** informačních systémů veřejné správy. Určuje, jak má orgán veřejné správy svou informatiku strategicky plánovat, organizovat, pořizovat, provozovat, vyhodnocovat a ukončovat, jak má dokumentovat jednotlivé systémy, jak je rozkládat na komponenty a prostředí, jak strukturovat a sdílet data, jaké technické požadavky musí systémy splňovat a jak se hodnotí ekonomická výhodnost jejich provozu. Adresátem je „orgán veřejné správy“ ve smyslu § 1 odst. 1 zákona, tj. státní orgány, orgány územních samosprávných celků a státní právnické osoby; působnost vyhlášky se kryje s působností zákona, takže se neuplatní na systémy vyňaté podle § 1 odst. 2 a 3 zákona ani na provozní informační systémy s výjimkou systémů vyjmenovaných v § 1 odst. 4 zákona. Některé povinnosti vyhláška adresuje vnitřním rolím orgánu (věcný a technický správce, správce informačního systému); navenek však odpovídá vždy orgán jako správce informačního systému.

## Zmocnění a vztah k prováděnému zákonu

Každé písmeno § 1 vyhlášky odpovídá jednomu titulu zmocnění v § 12 odst. 1 zákona a konkrétnímu prováděnému ustanovení zákona:

| § 1 vyhlášky | Prováděné ustanovení zákona | Zmocnění (§ 12 odst. 1 zákona) | Provedení ve vyhlášce |
|---|---|---|---|
| písm. a) — informační koncepce | § 5a odst. 2 | písm. b) | § 3 a 4 |
| písm. b) — řízení informačních systémů a dekomponování | § 5a odst. 2 | písm. b) | § 5 až 10, § 14 až 21, § 22 |
| písm. c) — technické požadavky | § 5a odst. 2 | písm. b) | § 24 až 27 |
| písm. d) — strukturování dat | § 5a odst. 2 | písm. b) | § 23 |
| písm. e) — hodnocení ekonomické výhodnosti | § 5 odst. 2 písm. j) a k), § 6o odst. 4 | písm. a) | § 28 až 30, příloha |
| písm. f) — provozní dokumentace a její rozsah při atestaci | § 5a odst. 3 a 4 | písm. c) | § 11 až 13 |

Zmocnění podle § 12 odst. 1 písm. b) zákona zahrnuje v místní konsolidaci účinné od 1. listopadu 2026 také bezpečnostní požadavky pro orgány, které nejsou povinnými osobami podle zákona o kybernetické bezpečnosti; § 1 vyhlášky tento okruh výslovně neuvádí, věcně jej však provádí § 12 odst. 5 (minimální obsah bezpečnostní dokumentace). Postupy atestačních středisek (§ 12 odst. 1 písm. d) zákona) upravuje samostatná **vyhláška č. 530/2006 Sb.**, o postupech atestačních středisek při posuzování dlouhodobého řízení informačních systémů veřejné správy, která na vyhlášku č. 360/2023 Sb. odkazuje. Všechna využitá zmocnění v místní konsolidaci zákona dosud platí.

Komentář u jednotlivých ustanovení sleduje **meze zmocnění**. Výkladově nejcitlivější jsou povinnost „využít“ výhodnější variantu cloud computingu (§ 30 věta druhá), která není postupem hodnocení, ale hmotněprávním pravidlem volby způsobu provozu; investiční záměr požadovaný u každého systému i mimo rámec rozpočtových pravidel (§ 16 odst. 1 písm. b)); povinnost státních orgánů užívat doménu .gov.cz (§ 8 odst. 2), kterou zákon sám nezmiňuje; a technické požadavky bez přechodného období (§ 25 až 27), které dopadají i na systémy provozované před 1. červencem 2024.

## Nahrazení vyhlášky č. 529/2006 Sb. a přechodný režim

Vyhláška nahrazuje **vyhlášku č. 529/2006 Sb.**, o požadavcích na strukturu a obsah informační koncepce a provozní dokumentace a o požadavcích na řízení bezpečnosti a kvality informačních systémů veřejné správy (vyhláška o dlouhodobém řízení informačních systémů veřejné správy), která se podle § 32 zrušuje ke dni nabytí účinnosti 1. července 2024. Zrušená vyhláška, vydaná ještě Ministerstvem informatiky, upravovala strukturu a obsah informační koncepce a provozní dokumentace, role správce systému a bezpečnostního správce systému a rozsah dokumentace předkládané při atestaci. Nová úprava tytéž okruhy upravuje jinak a v rozšířeném rozsahu — přidává řízení informatiky, životní cyklus s rolemi věcného a technického správce, dekomponování, strukturování dat, technické požadavky a hodnocení ekonomické výhodnosti; požadavky na řízení bezpečnosti nově plynou především ze zákona o kybernetické bezpečnosti, z § 5b zákona a z § 12 odst. 5 vyhlášky.

Přechodná ustanovení (§ 31) stanoví tři lhůty počítané ode dne nabytí účinnosti: **4 roky** pro zpracování informační koncepce a provozní dokumentace ve struktuře a s náležitostmi podle nové vyhlášky, přičemž do té doby se postupuje podle vyhlášky č. 529/2006 Sb. ve znění účinném přede dnem nabytí účinnosti nové vyhlášky (odst. 1 a 2); **1 rok** pro zpřístupnění údajů v otevřeném a strojově čitelném formátu podle § 24 odst. 1 (odst. 3); **6 měsíců** pro doménu .gov.cz u stávajících systémů s možností požádat Agenturu o odklad v důvodných a ojedinělých případech (odst. 4). Ostatní povinnosti — zejména určení věcného a technického správce (§ 14), dekomponování (§ 22) a technické požadavky (§ 25 až 27) — přechodné období nemají a dopadají i na stávající systémy ode dne účinnosti; jde o nepravou retroaktivitu, která upravuje řízení a provoz systémů do budoucna.

## Systematika vyhlášky

Vyhláška má **33 paragrafů** ve třech částech a **jednu přílohu**:

- **část první — úvodní ustanovení** (§ 1 předmět úpravy, § 2 vymezení pojmů);
- **část druhá — dlouhodobé řízení informačních systémů** v osmi hlavách: hlava I informační koncepce orgánu veřejné správy (§ 3 a 4), hlava II řízení informatiky (§ 5 až 10), hlava III provozní dokumentace (§ 11 až 13), hlava IV řízení životního cyklu informačního systému (§ 14 až 21), hlava V dekomponování (§ 22), hlava VI strukturování dat (§ 23), hlava VII technické požadavky (§ 24 až 27) a hlava VIII hodnocení ekonomické výhodnosti (§ 28 až 30);
- **část třetí — přechodná, zrušovací a závěrečná ustanovení** (§ 31 až 33);
- **příloha** — popis metody celkových nákladů na vlastnictví informačního systému.

Hlavy I až III upravují řízení na úrovni **orgánu veřejné správy jako celku**, hlava IV přenáší povinnosti na úroveň **jednotlivého informačního systému** a rozděluje je mezi věcného a technického správce. Obě roviny se doplňují: plán řízení informatiky v informační koncepci popisuje stav a cílový stav ve všech oblastech řízení informatiky, provozní dokumentace jednotlivých systémů dokládá, jak se řízení projevuje u konkrétního systému.

## Klíčové instituty

- **Informační koncepce orgánu veřejné správy (§ 3 a 4)** — strategický dokument podle § 5a odst. 2 zákona tvořený třemi povinnými částmi: plánem rozvoje informačních systémů (stávající a cílový stav architektury orgánu), plánem řízení informatiky a dokumentací o správě koncepce se změnovými listy. Vydává se na 5 let, při nesouladu se skutečným stavem se do 6 měsíců uvádí do souladu změnovým listem nebo novou koncepcí, zveřejňuje se dálkovým přístupem a vyhodnocuje alespoň jednou za 2 roky; vydání i aktualizaci orgán předkládá Agentuře do 3 měsíců (§ 5a odst. 2 zákona).
- **Řízení informatiky (§ 5 až 10)** — pět oblastí (strategie, plánování a organizace; pořizování a změny; provozování; poskytování služeb; útlum, konzervace a ukončování), v každé s minimálními povinnostmi orgánu: určení útvaru pověřeného řízením informatiky, vyhodnocování využitelnosti otevřeného zdrojového kódu eGovernmentu a centrálních sdílených služeb, stanovení a zveřejnění závazných parametrů služeb a strategie ukončování provozu. Státní orgány užívají doménové jméno v doméně **.gov.cz** (§ 8 odst. 2).
- **Provozní dokumentace (§ 11 až 13)** — šest sad dokumentací pro každou etapu životního cyklu, osm obligatorních složek (charakteristika, popis architektury, podrobný popis, bezpečnostní dokumentace, provozní řád, postupy a procesy, protokoly, smluvní a licenční dokumentace), zveřejnění s výlukami podle jiných předpisů, zařazení do typového spisu s identifikátorem systému a předložení všech osmi složek při atestaci.
- **Věcný a technický správce (§ 14)** — dvě vnitřní role, které orgán určuje pro každý informační systém. Věcný správce stanovuje požadavky na služby a odpovídá za jejich poskytování, technický správce zajišťuje návrh a realizaci systému v souladu s těmito požadavky, s právními předpisy, s informační koncepcí orgánu a provozní dokumentací a odpovídá za zpracování a aktuálnost provozní dokumentace. Zákon tyto role nezná; vyhláška jimi jen vnitřně rozděluje odpovědnost orgánu jako správce.
- **Životní cyklus (§ 15 až 21)** — šest fází (strategické plánování, plánování a příprava, realizace, produkční provoz, vyhodnocení, ukončení) opakujících se v každé etapě. Mezi nejvýraznější povinnosti patří investiční záměr a u určeného informačního systému souhlasné vyjádření Agentury, studie proveditelnosti, plán ukončení provozu schvalovaný již při přípravě, zveřejnění zdrojového kódu vytvořeného během projektu, dělení projektu s více komponentami na dílčí plnění s možností projekt ukončit, testy při zkušebním provozu, pravidelné testy obnovy do nového prostředí a export dat při ukončení s ověřením integrity, přednostně v otevřeném formátu.
- **Dekomponování (§ 22)** — tři nezávislá a vzájemně se kombinující dělení (funkční, technologické, provozní) na všech vrstvách architektury, obdobně i u sdílené infrastruktury; každé prostředí musí být jednoznačně identifikováno a údaje v produkčním prostředí nelze změnit prostřednictvím neprodukčního prostředí.
- **Strukturování dat (§ 23)** — klasifikace údajů podle původu, způsobu sdílení a obsahu, oddělení identifikačních údajů fyzických osob od evidenčních a struktura dat umožňující naplnit požadavky ochrany osobních údajů.
- **Technické požadavky (§ 24 až 27)** — zpřístupnění údajů v otevřeném a strojově čitelném formátu, sdílení mimo referenční rozhraní přes veřejně dostupné specifikace, rozlišení prostředí různých bezpečnostních úrovní a oddělení produkčních údajů, povinné užití centrálních sdílených služeb pro identifikaci a autentizaci, autorizaci externích uživatelů a publikování služeb v portálu veřejné správy, připravenost na cloud computing a sdílenou infrastrukturu, rovnocenný přístup přes IPv4 a IPv6 a integrita služeb překladu jmen.
- **Hodnocení ekonomické výhodnosti (§ 28 až 30 a příloha)** — dvě složky (pravidelná hodnocení metodou celkových nákladů na vlastnictví a ukazatele hospodárnosti, efektivnosti a účelnosti s cílovými hodnotami), srovnání provozu ve správě majetku orgánu s jinými způsoby provozu ve vyžadovaných bezpečnostních úrovních, zohlednění vlastních personálních kapacit ke snížení závislosti na dodavatelích, následné vyhodnocení po zahájení poskytování služeb a předběžné posouzení s využitím nabídek z katalogu cloud computingu s povinností využít výhodnější cloudovou variantu vybranou s odbornou péčí. Příloha člení náklady do 11 kategorií (A až I, X a Z) s 53 komponentami.

## Vazby na jiné předpisy

- **Zákon č. 365/2000 Sb.** — zmocnění (§ 12 odst. 1 písm. a) až c)), informační koncepce, provozní dokumentace a atestace (§ 5a), povinnosti orgánů včetně hodnocení ekonomické výhodnosti a postupů u určených informačních systémů (§ 5 odst. 2), kontrola a opatření k nápravě (§ 4 odst. 2, § 5c), bezpečnostní opatření správců mimo režim zákona o kybernetické bezpečnosti (§ 5b), cloud computing a jeho katalog (§ 6i a násl.).
- **Vyhláška č. 530/2006 Sb.** — postupy atestačních středisek; posuzuje úplnost, aktuálnost, obsah a logickou konzistenci informační koncepce a provozní dokumentace podle vyhlášky č. 360/2023 Sb.
- **Zákon č. 264/2025 Sb., o kybernetické bezpečnosti** — jeho § 72 bodem 1 byl zrušen dřívější zákon č. 181/2014 Sb., na nějž odkazuje poznámka pod čarou č. 1 k § 11 odst. 3; prováděcí **vyhlášky č. 409/2025 Sb.** a **č. 410/2025 Sb.** (bezpečnostní opatření v režimu vyšších a nižších povinností). **Vyhláška č. 411/2025 Sb.** stanoví bezpečnostní úrovně nízká, střední, vysoká a kritická, které vyhláška užívá v § 12, 17, 25 a 28; **vyhláška č. 505/2025 Sb.** upravuje požadavky pro zápis do katalogu cloud computingu, z něhož vychází § 30.
- **Zákon č. 111/2009 Sb., o základních registrech** — rejstřík informačních systémů veřejné správy a identifikátor systému (§ 52c), základní registry a agendy (§ 23 vyhlášky); **zákon č. 12/2020 Sb., o právu na digitální služby** — katalog služeb a portál veřejné správy (§ 26 písm. c)); **zákon č. 250/2017 Sb., o elektronické identifikaci** — národní bod pro identifikaci a autentizaci (§ 26 písm. a)).
- **Zákon č. 106/1999 Sb., o svobodném přístupu k informacím** — výkladové vodítko pro otevřený a strojově čitelný formát a otevřenou formální normu (§ 3a), otevřená data a národní katalog otevřených dat; směrnice (EU) 2019/1024 o otevřených datech. **Nařízení (EU) 2016/679** a **zákon č. 110/2019 Sb.** — pseudonymizace a ochrana údajů od návrhu (§ 23 a 25).
- **Zákon č. 499/2004 Sb., o archivnictví a spisové službě** (§ 3a — datový výstup k dlouhodobému uchovávání) a **vyhláška č. 259/2012 Sb.** (typový spis); **zákon č. 134/2016 Sb., o zadávání veřejných zakázek** (dělení zakázky, náklady životního cyklu) a **zákon č. 218/2000 Sb., rozpočtová pravidla** (investiční záměr), které vyhláška nemění.

## Doslovné znění § 1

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

## Struktura komentáře

Vyhláška má **33 paragrafů** (§ 1 až § 33) a **jednu přílohu**. Komentář je členěn do tří kapitol:

| Kapitola | Předmět | Rozsah |
|---|---|---|
| [01](01-informacni-koncepce-rizeni-provozni-dokumentace.md) | **Úvodní ustanovení a řízení na úrovni orgánu** — předmět úpravy a pojmy, informační koncepce orgánu veřejné správy, oblasti řízení informatiky včetně domény .gov.cz, struktura a náležitosti provozní dokumentace a její rozsah při atestaci | § 1–13 |
| [02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md) | **Řízení na úrovni jednotlivého systému a závěrečná ustanovení** — věcný a technický správce, fáze životního cyklu, dekomponování, strukturování dat, technické požadavky, hodnocení ekonomické výhodnosti a předběžné posouzení cloud computingu, přechodná, zrušovací a závěrečná ustanovení | § 14–33 |
| [03](03-priloha.md) | **Metoda celkových nákladů na vlastnictví** — nákladové kategorie a komponenty, software jako služba, výkladové problémy citovaného znění tabulky, poznámka pod čarou č. 1 | příloha |

Doprovodné soubory: [ZASADY.md](ZASADY.md) (právní zásady doložené doslovnými citacemi z kapitol) a [PRAVNI-MODALITY.md](PRAVNI-MODALITY.md) (mapa příkazů, zákazů, dovolení, zmocnění, oprávnění, povinností a domněnek, fikcí a účinkových konstrukcí).

## Poznámka k metodě

- U každého paragrafu a u přílohy je v citačním bloku uvedeno **úplné doslovné znění** (bez elips), pod ním oddíl `**Výklad:**` členěný podle odstavců a písmen, včetně vazby na zmocnění a prováděné ustanovení zákona, a dále oddíly F. Kazuistika (modelová, hypotetická situace), G. Protiargumenty a rizika a H. Praktický závěr s kontrolním checklistem.
- Tabulka přílohy je v místním znění slita do souvislého textu bez oddělovačů řádků a sloupců; výklad přiřazuje komponenty ke kategoriím podle jejich označení a zjevné nepřesnosti citovaného znění (nespárované závorky u komponent E2 a E3, spojení „uživatelův projektu“ u C10, téměř shodné komponenty E4 a E8) označuje jako místa k ověření v úředním znění. Stejně jsou označeny drobné terminologické odchylky v paragrafovém znění (například „produktivního provozu“ v § 2 písm. m) či „infomačních“ v § 17 odst. 2 písm. a)).
- Výkladové otázky, které text vyhlášky neřeší jednoznačně (počátek šestiměsíční lhůty podle § 4 odst. 2, zveřejnění bezpečnostně citlivých částí informační koncepce, rozsah pojmu „internetová adresa“ v § 8 odst. 2, vztah § 20 k fázi vyhodnocení životního cyklu, meze zmocnění u § 30 věty druhé, počítání lhůt podle § 31), jsou výslovně označeny a doplněny obezřetným doporučeným postupem.
- Komentář neobsahuje judikaturu ani spisové značky; obsah metodických pokynů Agentury, otevřené formální normy pro rozhraní katalogů otevřených dat a technických norem nerozvádí.

---

> **Upozornění:** Komentář slouží odbornému a vzdělávacímu účelu. Vychází ze znění účinného od 1. 7. 2024; pozdější změny nemusí být zohledněny. Nejde o právní službu ani závazné právní stanovisko.
