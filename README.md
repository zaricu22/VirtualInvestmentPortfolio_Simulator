# Virtual Investment Portfolio Simulator

## 1. Svrha projekta

Cilj projekta je razvoj **modularne i proširive aplikacije za virtuelnu simulaciju dugoročnog investiranja**. Korisnik treba da može da sastavi sopstvene simulacione portfolije od podržanih finansijskih instrumenata, prati redovne virtuelne uplate i poredi kako bi se njihova vrednost razvijala kroz vreme. ETF-ovi, Gold ETC-ovi i Ethereum koji su pomenuti u dosadašnjem razgovoru služe kao ilustrativni početni primeri, a ne kao zatvoren ili trajno fiksiran katalog.

Aplikacija nije brokerska platforma i ne služi za izvršavanje stvarnih naloga. Njena svrha je da na osnovu istorijskih tržišnih podataka simulira redovne virtuelne kupovine, evidentira akumulirane količine i prikazuje kako se vrednost virtuelnog portfolija menjala tokom vremena.

Osnovna ideja je jednostavna:

1. Odredi se mesečni virtuelni budžet.
2. Budžet se rasporedi na izabrane instrumente.
3. Na definisani datum simulira se kupovina po dnevnoj tržišnoj ceni.
4. Evidentiraju se ulog, cena, valuta, kurs i kupljena količina.
5. Vremenom se sabiraju kupljene količine i prati njihova tržišna vrednost.
6. Prikazuju se ukupno uloženi novac, trenutna vrednost i ostvareni virtuelni profit ili gubitak.

Aplikacija treba da podrži dva načina simulacije:

- **Historical Backtesting** – simulacija koja počinje od izabranog datuma u prošlosti i ponavlja virtuelne mesečne kupovine do poslednjeg dostupnog dana za koji postoje podaci.
- **Live Virtual Investing** – simulacija koja počinje od izabranog početnog datuma i nastavlja da evidentira virtuelne mesečne kupovine tokom vremena, uz redovno ažuriranje tržišnih podataka.

Oba režima koriste ista finansijska pravila. Razlikuje se samo period u kojem se simulacija izvršava.

---

## 2. Osnovni principi i granice projekta

### 2.1. Šta aplikacija jeste

- Samostalna aplikacija za virtuelno dugoročno investiranje.
- Alat za sastavljanje i poređenje različitih simulacionih scenarija od podržanih instrumenata; početni primeri nisu ograničenje sistema.
- Sistem koji koristi istorijske dnevne cene, a ne intraday ili tick podatke.
- Sistem koji simulira redovne mesečne virtuelne kupovine.
- Sistem koji čuva istoriju simuliranih transakcija i podatke na osnovu kojih je svaka transakcija obračunata.
- Sistem čiji finansijski obračun nije vezan za jednog brokera, berzu, izvor tržišnih podataka ili unapred određeni skup instrumenata.
- Sistem sa modularnim granicama i unapred definisanim tačkama proširenja, tako da se novi instrumenti i izvori mogu dodavati bez prepravljanja osnovnog finansijskog obračuna, kada postoje odgovarajući podaci i podržana pravila.

### 2.2. Šta aplikacija nije

U prvoj verziji aplikacija **neće** biti:

- brokerska platforma;
- platforma za stvarnu kupovinu ili prodaju finansijskih instrumenata;
- alat za povezivanje i upravljanje stvarnim brokerskim računima;
- alat za aktivno ili visokofrekventno trgovanje;
- simulator koji pokušava da reprodukuje svaki detalj brokerskog izvršavanja naloga;
- sistem koji zahteva real-time cene, order book ili podatke o svakoj pojedinačnoj transakciji na tržištu.

Nije cilj da se kopiraju XTB, Binance ili njihovi korisnički interfejsi. Te platforme mogu poslužiti kao primeri načina na koji se određeni pojmovi i troškovi pojavljuju u stvarnom investiranju, ali aplikacija ostaje nezavisna od njih.

### 2.3. Osnovni princip jednostavnosti

Prioritet je ispravan i razumljiv obračun dugoročnog investiranja. Neće se dodavati funkcionalnosti samo zato što postoje na brokerskim platformama. Svaka funkcionalnost mora da doprinese osnovnom cilju: praćenju virtuelnih mesečnih ulaganja i njihove vrednosti kroz vreme.

### 2.4. Finansijska simulacija naspram brokerske simulacije

Projekat je **simulator finansijskog investiranja na osnovu dnevnih tržišnih cena**, a ne simulator kompletnog brokerskog izvršavanja naloga. Ova razlika određuje granice prve verzije.

**Finansijska simulacija** odgovara na pitanje: *Kako bi se razvijala vrednost ulaganja kada bih svakog meseca, prema unapred utvrđenim pravilima, ulagao određeni iznos u izabrane instrumente?* Za to su potrebni datumi i iznosi virtuelnih uplata, dnevne tržišne cene, valutni kursevi, kupljene količine i obračun vrednosti portfolija.

**Broker execution simulator** pokušava da odgovori na drugo pitanje: *Po kojoj ceni i pod kojim tržišnim i brokerskim uslovima bi konkretan nalog zaista bio izvršen?* To zahteva dodatne podatke i modelovanje ponude/potražnje, Bid/Ask cena, spread-a, slippage-a, likvidnosti, order book-a, pravila brokera i načina izvršavanja naloga. To nije cilj prve verzije.

Zato činjenica da aplikacija koristi closing cenu, konvertuje valute i obračunava virtuelne količine **ne znači** da reprodukuje stvarnu kupovinu kod XTB-a, Binance-a ili drugog brokera. Rezultat predstavlja doslednu dugoročnu simulaciju, a ne obećanje identičnog brokerskog rezultata.


### 2.5. Poređenje sa postojećim alatima i razlog za razvoj zasebne aplikacije

Pre odluke o razvoju zasebne aplikacije razmotrena su tri postojeća rešenja: **TradingView Paper Trading**, **Portfolio Performance** i **Investopedia Stock Simulator**. Njihova namena i skup funkcionalnosti nisu isti, pa ih ne treba posmatrati kao međusobno zamenljive proizvode.

Svrha ovog poređenja nije da se tvrdi da je nova aplikacija generalno bolja od postojećih alata. Naprotiv, postojeći alati su razvijeni i imaju funkcionalnosti koje naša prva verzija namerno neće imati. Potrebno je utvrditi da li neki od njih već dovoljno dobro pokriva baš naš definisani način rada i, ako ne, šta opravdava razvoj zasebne aplikacije.

#### 2.5.1. Postojeći alati

| Alat | Za šta je prvenstveno namenjen | Šta već dobro pruža | Odnos prema našem cilju |
|---|---|---|---|
| **TradingView – Paper Trading** | Vežbanje kupovine i prodaje virtuelnim novcem u tržišnim uslovima i analiza tržišta kroz grafikone i alate za trgovanje. | Podržava širok spektar klasa imovine, simulirane naloge, upravljanje pozicijama, grafikone i analitičke alate. Dokumentacija navodi različite vrste naloga, Depth of Market, više paper naloga i podešavanja kao što su saldo, valuta, leverage i provizije. | Veoma dobar za učenje trgovanja, testiranje naloga i analizu tržišta. Naš projekat nije usmeren na vežbanje naloga, već na unapred definisane mesečne virtuelne kupovine i dugoročno poređenje dva konkretna DCA scenarija. |
| **Portfolio Performance** | Evidencija i analiza investicionog portfolija, njegovih transakcija, troškova i performansi. | Podržava evidenciju kupovina, prodaja, dividendi, poreza i naknada; štedne planove; istorijske cene iz više izvora; različite prikaze performansi, uključujući IRR i vremenski ponderisane prinose; valutne račune i rebalansiranje. | Ovo je najbliža postojeća alternativa našem cilju i može pokriti veliki deo opštih potreba za praćenjem portfolija. Zasebna aplikacija ima smisla samo ako želimo unapred definisan, jednostavniji i automatizovan tok za naša dva hipotetička scenarija, sa istim pravilima kupovine, izvorima i načinom poređenja. Pre razvoja treba imati u vidu da Portfolio Performance možda već zadovoljava potrebe ako se prihvati ručno podešavanje portfolija i njegov postojeći način rada. |
| **Investopedia Stock Simulator** | Edukativno vežbanje trgovanja virtuelnim novcem, uz praćenje pozicija i, u zavisnosti od simulatora, takmičenja ili igara. | Nudi virtuelni novac, simulirane kupovine i prodaje, praćenje portfolija i istorije trgovanja; dokumentacija opisuje Stock i Crypto simulatore, istraživačke alate i igre/takmičenja. | Dobar je za upoznavanje sa mehanikom trgovanja i vežbanje odluka. Naš cilj nije takmičenje, učenje order tipova ili aktivno trgovanje, već dugoročna simulacija redovnih uplata, sa fokusom na izabrane ETF/ETC instrumente i Ethereum. Dostupnost baš naših evropskih UCITS listinga i željenog načina mesečnog poređenja treba proveriti pre nego što se pretpostavi da ih simulator podržava. |

#### 2.5.2. Zašto razmatramo zasebnu aplikaciju

Razlog za razvoj zasebne aplikacije nije potreba da ponovi sve funkcije postojećih alata. Potreban je kontrolisan sistem za dugoročne virtuelne investicione scenarije, uz mogućnost da se skup instrumenata menja i proširuje.

1. **Konfigurabilni portfoliji i scenariji.** Korisnik treba da može da definiše više portfolija, mesečne budžete i raspodelu ulaganja. Dva portfolija sa jednakim ulogom i različitim ETF/ETC izborima predstavljaju početni primer poređenja, a ne ograničenje na tačno dva portfolija.
2. **Poređenje instrumenata pod jednakim pravilima.** Historical Backtesting treba da omogući eksperimentisanje sa bilo kojim instrumentom koji je registrovan, podržan i ima dovoljno kvalitetne istorijske podatke. Tako je moguće proveriti kako bi se rezultat promenio izborom drugog ETF-a, ETC-a ili druge podržane klase imovine.
3. **Dva režima koja koriste ista finansijska pravila.** Historical Backtesting koristi istorijske podatke za simulaciju u prošlosti; Live Virtual Investing nastavlja virtuelno investiranje od tekućeg trenutka. Oba koriste isti Financial Engine.
4. **Modularnost od početka.** Instrument, listing, berza, izvor tržišnih podataka i broker predstavljaju odvojene pojmove. Novi instrument može se dodati kroz katalog i postojeći konektor kada su podaci i pravila podržani; novi izvor ili berza mogu zahtevati novi adapter. Osnovni Financial Engine ne treba menjati samo zato što se promenio dobavljač podataka.
5. **Jednostavna dugoročna logika.** Koriste se dnevne closing cene, virtuelne mesečne kupovine i frakcione jedinice. Korisnik bira mesečni budžet, način alokacije i osnovnu valutu za svaki portfolio; te postavke nisu globalno fiksirane na jednu vrednost. Ne uvode se real-time trgovanje, order book ili složeno brokersko izvršavanje.
6. **Kontrolisano poreklo podataka.** Za svaku korišćenu cenu evidentira se kom instrumentu/listingu pripada, datum tržišnog podatka, izvor, vreme preuzimanja, valuta i status kvaliteta.
7. **Nezavisnost od brokera.** Aplikacija ne zahteva povezivanje XTB, Binance ili drugog brokerskog računa. Brokerski profili troškova mogu se razmatrati kao buduća konfiguracija, ali nisu uslov za osnovnu simulaciju.

Ove tačke predstavljaju specifičnu vrednost koju želimo da izgradimo. One ne znače da postojeći alati ne mogu da se podese za slične zadatke; to treba proceniti praktičnim testiranjem.

#### 2.5.3. U čemu će naša aplikacija biti drugačija – i u čemu neće biti bolja

| Oblast | Naša aplikacija – planirana prva verzija | Postojeći alati – relativna prednost |
|---|---|---|
| Konfigurabilni DCA scenariji | Osnovna funkcionalnost je definisanje više scenarija sa različitim instrumentima, budžetima i alokacijama; početna dva scenarija su samo primer konfiguracije. | Portfolio Performance pruža fleksibilno upravljanje portfolijima, transakcijama i štednim planovima, pa se sličan model možda može ručno podesiti. |
| Historical Backtesting mesečnih uplata | Jedan od glavnih režima rada, sa pravilima prilagođenim ovom projektu. | TradingView ima Bar Replay i strategijske izveštaje za istorijsko testiranje trgovačkih ideja; to je drugačiji tip backtest-a i nije isto što i naš planirani DCA tok. |
| Live Virtual Investing | Mesečne virtuelne kupovine uz dnevno ažuriranje vrednosti. | TradingView i Investopedia nude paper-trading okruženja za simulirane naloge u tržišnim uslovima; ona su pogodnija za učenje i vežbanje trgovanja. |
| Evidencija stvarnih transakcija, poreza, dividendi i naknada | Samo ono što je potrebno za početni virtuelni model; bez sinhronizacije stvarnog računa. | Portfolio Performance ima šire funkcije evidencije stvarnog portfolija, troškova, poreza, dividendi i uvoza podataka o transakcijama. |
| Grafikoni i tehnička analiza | Fokus na vrednosti portfolija, uplaćenom iznosu, profitu/gubitku i poređenju scenarija. | TradingView je znatno razvijeniji za napredne grafikone, indikatore, charting i analizu tržišta. |
| Vežbanje naloga i brokerskog izvršavanja | Nije cilj prve verzije. | TradingView Paper Trading i Investopedia Simulator su prikladniji za vežbanje kupovine/prodaje i različitih tipova naloga. |
| Fleksibilnost i širina funkcija | Namerno ograničena na finansijsku simulaciju, ali sa proširivim katalogom i zamenljivim konektorima. | Portfolio Performance i TradingView su zreliji, širi alati sa mnogo dodatnih mogućnosti koje naš projekat neće pokušavati da kopira. |
| Dodavanje instrumenata i izvora | Planirane su standardizovane tačke proširenja; novi instrumenti se dodaju kroz postojeći ili novi adapter, u zavisnosti od podrške. | Postojeći alati imaju sopstvene modele podrške i izvora; nisu nužno prilagodljivi našim pravilima i načinu dodavanja integracija. |

**Zaključak poređenja:** naša aplikacija ne treba da bude zamena za TradingView u analizi tržišta, za Investopedia u edukativnom trgovanju ili za Portfolio Performance u opštem upravljanju portfoliom. Njena namena je da pruži jednostavan i dosledan način za praćenje konfigurisanih dugoročnih virtuelnih DCA scenarija sastavljenih od podržanih instrumenata.

#### 2.5.4. Kada zasebna aplikacija ne bi bila opravdana

Ako Portfolio Performance, nakon praktičnog podešavanja, može da prikaže željene portfolije i scenarije, periodične uloge, odgovarajuće instrumente i jasno poređenje rezultata, tada zasebna aplikacija možda nije neophodna samo radi dobijanja istih rezultata. U tom slučaju postojeći alat može biti ekonomičnije i brže rešenje.

Razvoj zasebne aplikacije opravdan je ako su nam važni:

- potpuno kontrolisan i pojednostavljen korisnički tok za definisane scenarije;
- isti skup pravila za Historical Backtesting i Live Virtual Investing;
- namensko poređenje alternativnih ETF/ETC proizvoda bez ručnog prilagođavanja opšteg portfolio alata;
- nezavisna kontrola nad izvorima, istorijom i kvalitetom tržišnih podataka;
- mogućnost da se aplikacija kasnije proširuje po sopstvenim pravilima, bez zavisnosti od funkcionalnosti jednog postojećeg proizvoda.

Ovo je opravdanje za razvoj, a ne tvrdnja da će prva verzija biti funkcionalno bogatija ili pouzdanija od zrelih postojećih alata. Prednost koju ciljamo jeste **usklađenost sa konkretnim slučajem upotrebe**, a ne širina funkcionalnosti.

#### 2.5.5. Izvori korišćeni za poređenje

Poređenje je zasnovano na javno dostupnim opisima funkcija koje su proverene **25. decembra 2026.** Funkcionalnosti, dostupnost i uslovi korišćenja mogu se promeniti, pa ih treba ponovo proveriti pre donošenja konačne odluke o razvoju.

- [TradingView – Paper Trading: main functionality](https://www.tradingview.com/support/solutions/43000516466-paper-trading-main-functionality/)
- [TradingView – Demo features](https://www.tradingview.com/support/solutions/43000754966-demo-features-on-tradingview/)
- [Portfolio Performance – Getting started](https://help.portfolio-performance.info/en/getting-started/)
- [Portfolio Performance – zvanični sajt i pregled funkcija](https://www.portfolio-performance.info/en/)
- [Investopedia – How to Use the Investopedia Simulator](https://www.investopedia.com/how-to-use-the-investopedia-simulator-5221184)

---


### 2.6. Modularnost i proširivost od početka

Modularnost i mogućnost naknadne izmene sistema predstavljaju **osnovni princip projekta od prve verzije**, a ne dodatnu funkcionalnost koja se odlaže za kasnije.

To znači:

- katalog instrumenata nije hardkodovan kao fiksnih pet proizvoda;
- instrument, listing/berza, izvor tržišnih podataka i broker vode se kao odvojeni pojmovi;
- Market Data Module koristi standardizovane granice za različite izvore tržišnih cena, valutnih kurseva i berzanskih kalendara;
- Financial Engine radi nad standardizovanim podacima i ne zavisi od naziva instrumenta, konkretnog data vendora, berze ili brokera;
- Historical Backtesting omogućava testiranje bilo kog instrumenta koji je registrovan, podržan i ima odgovarajuće istorijske podatke;
- Live Virtual Investing omogućava izmene budućih ulaganja, ali čuva istoriju ranijih kupovina i ne menja prošlost;
- dodavanje novog instrumenta preko već podržanog izvora i postojećih pravila treba da bude pre svega pitanje registracije i konfiguracije, a ne izmene osnovnog engine-a;
- novi izvor, berza ili tržišna platforma može zahtevati novi konektor/adapter; nova klasa imovine može zahtevati i dodatna finansijska pravila.

U prvoj verziji treba napraviti **potrebne pristupne tačke i ugovore za proširenje**, ali implementirati samo konektore koji su stvarno potrebni za početne primere. Ne treba praviti unapred prazan konektor za svaku moguću platformu niti univerzalni plugin marketplace. Automatsko AI pronalaženje i povezivanje novih izvora ostaje moguća buduća funkcionalnost.

Proširivost ne znači da će baš svaki instrument moći da se doda bez dodatnog rada. Instrument je podržan tek kada su provereni identitet, relevantan listing ili tržišni par, dostupnost i dozvola za korišćenje podataka, kvalitet istorijskih cena i finansijska pravila koja su potrebna za njegovu klasu imovine.

## 3. Simulacioni scenariji, portfoliji i mesečni budžeti

Aplikacija ne treba da bude ograničena na tačno dva portfolija, pet instrumenata ili jednu raspodelu budžeta. Korisnik treba da može da kreira više nezavisnih simulacionih portfolija/scenarija, bira podržane instrumente i definiše budžet i alokaciju za svaki scenario.

### 3.1. Ilustrativni početni primer

Za lakše objašnjenje osnovne ideje, dosadašnji razgovor koristio je dva paralelna scenarija. Oni predstavljaju **primer početne konfiguracije**, a ne fiksno pravilo aplikacije:

| Klasa / primer instrumenta | Scenario A | Scenario B |
|---|---:|---:|
| S&P 500 ETF | iShares Core S&P 500 – 70 € | Vanguard S&P 500 – 70 € |
| Gold ETC | iShares Physical Gold – 20 € | Invesco Physical Gold – 20 € |
| Ethereum | 10 € | 10 € |
| **Ukupno mesečno po scenariju** | **100 €** | **100 €** |

Ovaj primer pokazuje kako se mogu porediti alternativni proizvodi pod jednakim uslovima. Dva scenarija zajedno prikazuju 200 € virtuelnih mesečnih uplata, ali to nije stvarna namera da se investira 200 €. Korisnik može definisati drugačiji broj scenarija, druge instrumente i drugačije budžete.

### 3.2. Poređenje alternativnih instrumenata

Korisnik može u Historical Backtesting-u napraviti dodatni scenario i zameniti jedan ili više instrumenata drugim podržanim instrumentima. Na primer, može porediti više S&P 500 ETF-ova, različite Gold ETC-ove ili drugu podržanu klasu imovine.

Poređenje je smisleno kada su jasno usklađeni period, mesečni budžet, datumi kupovine i pravila obračuna. Portfoliji mogu imati različite osnovne valute, ali za direktno poređenje novčanih vrednosti rezultati moraju biti prikazani u istoj izabranoj valuti poređenja ili preračunati u zajedničku valutu. Ako instrument nema istorijske podatke za ceo traženi period, aplikacija mora prikazati ograničenje perioda ili nedostajuću pokrivenost; ne sme izmišljati ranije cene.

### 3.3. Konfiguracija budžeta i alokacije

Za svaki portfolio/scenario treba omogućiti definisanje:

- ukupnog mesečnog budžeta;
- iznosa ili procenta koji se dodeljuje svakom izabranom instrumentu;
- različite raspodele za različite scenarije;
- promene budućih uplata i alokacije od izabranog datuma;
- neinvestiranog novčanog ostatka, ako nastane;
- osnovne valute portfolija, koja određuje valutu mesečnog budžeta, alokacija i prikaza rezultata.

Mesečni budžet i raspodela su **korisnički podesive postavke**, a ne unapred zadate vrednosti. Korisnik treba da može da izabere ukupan iznos za svaki portfolio i da ga raspodeli po instrumentima kao fiksne iznose ili procente. Iznosi, procenti i sastav portfolija mogu se menjati od izabranog datuma, uz očuvanje prethodnih kupovina.

Primer 100 € mesečno sa raspodelom 70 €/20 €/10 € je ilustracija, ne obavezna vrednost. Zbir alokacija mora biti proverljiv u odnosu na budžet, a eventualni ostatak mora biti vidljiv.

### 3.4. Promene strategije i očuvanje istorije

U **Historical Backtesting-u** korisnik može praviti nove hipotetičke scenarije i slobodno testirati različite podržane instrumente, alokacije i datume početka. Svaki eksperiment treba da bude odvojen od postojećih scenarija.

U **Live Virtual Investing-u** promene instrumenata ili alokacije primenjuju se samo na buduće virtuelne kupovine. Ranije kupovine, akumulirane količine i istorijski rezultati ostaju sačuvani. Ako se u budućnosti uvede prodaja i prelazak iz jednog instrumenta u drugi, to mora biti posebna evidentirana transakcija; u prvoj verziji ne treba tiho menjati identitet instrumenta na postojećim pozicijama.

Automatsko rebalansiranje postojećih pozicija nije deo osnovnog mesečnog DCA procesa. Njegova pravila, naročito ako uključuje prodaju, zahtevaju posebnu odluku.

## 4. Katalog instrumenata i tržišnih listinga

Aplikacija treba da poseduje **proširiv katalog instrumenata**, a ne zatvoren spisak od unapred pet proizvoda. Korisnik bira instrumente iz kataloga koji su registrovani i za koje postoje podržani izvori podataka i pravila finansijskog obračuna.

### 4.1. Ilustrativni instrumenti iz dosadašnjeg razgovora

Sledeći instrumenti korišćeni su kao primeri pri definisanju potreba i početne demonstracije. Oni nisu ograničenje budućeg sistema niti jedini instrumenti koje aplikacija treba da podrži:

| Instrument – ilustrativni primer | Tip | Identifikator |
|---|---|---|
| iShares Core S&P 500 UCITS ETF | ETF | ISIN: IE00B5BMR087 |
| Vanguard S&P 500 UCITS ETF | ETF | ISIN: IE00BFMXXD54 |
| iShares Physical Gold ETC | ETC | ISIN: IE00B4ND3602 |
| Invesco Physical Gold ETC | ETC | ISIN: IE00B579F325 |
| Ethereum | Kripto-imovina | ETH |

Identifikatore i karakteristike treba proveriti na zvaničnim izvorima pre korišćenja. Novi instrument može se dodati kada su njegov identitet, tržišni listing ili tržišni par, odgovarajući izvor podataka i potrebna pravila obračuna poznati i validirani.

### 4.2. Instrument nije isto što i berzanski listing

ETF ili ETC je sam instrument. Isti instrument može biti izlistan na više berzi. Pojedinačni listing može imati:

- berzu na kojoj se njime trguje;
- ticker odnosno berzansku oznaku;
- valutu trgovanja;
- sopstvenu istoriju dnevnih tržišnih cena.

ISIN se koristi kao primarni identifikator ETF/ETC instrumenta. Ticker sam po sebi nije dovoljan jer se može razlikovati između berzi. Za simulaciju se bira konkretan listing kao referenca za cenu; drugi listing istog instrumenta može se dodati kao zasebna tržišna opcija.

Za kripto-imovinu treba evidentirati identitet imovine, tržišni par (na primer ETH/EUR ili ETH/USDT), berzu ili izvor koji obezbeđuje cenu i valutu kotacije.

### 4.3. Instrument, listing, izvor podataka i broker su odvojeni pojmovi

- **Instrument** je finansijski proizvod ili imovina koju simulacija prati.
- **Listing / tržišni par** određuje gde se instrumentom trguje, pod kojom oznakom i u kojoj valuti.
- **Berza ili tržišna platforma** je mesto na kojem se trguje.
- **Market data provider** je izvor koji aplikaciji dostavlja tržišne podatke; ne mora nužno biti sama berza.
- **Broker** je posrednik preko kojeg bi investitor obavljao stvarnu kupovinu ili prodaju.

Promena izvora tržišnih podataka ne sme menjati identitet instrumenta ili finansijska pravila. Promena brokera nije potrebna da bi se dodao novi instrument ili listing. Broker-specific profili troškova mogu se razmatrati odvojeno u budućnosti.

## 5. Pravila za tržišne podatke

### 5.1. Dnevna učestalost

Aplikacija koristi **dnevne podatke**. Nije potrebno pratiti promene po minutu ili sekundi i nije potreban real-time prikaz.

Za dnevni pregled koristi se poslednji dostupan i validan dnevni podatak. Nije neophodno uključiti nedovršene podatke tekućeg dana; prihvatljivo je da prikaz bude ažuriran zaključno sa prethodnim dostupnim trgovačkim danom.

### 5.2. Glavna cena: dnevna closing cena

Za simulaciju kupovine i praćenje tržišne vrednosti koristi se dnevna closing cena izabranog berzanskog listinga.

Razlog izbora:

- odgovara dugoročnom investicionom horizontu;
- dostupnija je i jednostavnija za istorijsko poređenje od intraday podataka;
- ne zahteva simulaciju pojedinačnog izvršavanja naloga;
- odgovara cilju praćenja vrednosti portfolija, a ne kratkoročnog trgovanja.

Closing cena je referentna dnevna tržišna cena, a ne garancija da bi stvarni broker izvršio kupovinu upravo po toj ceni.

### 5.3. NAV – samo kontrolni podatak

NAV (Net Asset Value) predstavlja neto vrednost imovine fonda po jedinici, izračunatu prema pravilima fonda. NAV nije isto što i berzanska cena po kojoj se ETF kupuje ili prodaje.

U projektu se NAV može koristiti za proveru i poređenje sa podacima izdavača. Ne koristi se kao glavna cena za simulaciju kupovine ako je dostupna odgovarajuća tržišna closing cena.

### 5.4. Bid/Ask i spread

Bid i Ask su kupovna i prodajna ponuda na tržištu. Njihova razlika predstavlja spread.

U prvoj verziji:

- ne preuzimamo istorijski Bid/Ask kao obavezne podatke;
- ne simuliramo spread;
- ne pokušavamo da modelujemo cenu stvarnog izvršenja naloga;
- koristimo dnevnu closing cenu.

Razlog: aplikacija prati dugoročno investiranje i akumulaciju imovine, a ne kratkoročno trgovanje ili zaradu na malim promenama kupovne i prodajne cene.

### 5.5. Predloženi izvori podataka

Imena navedena u tabeli su **primeri i kandidati za proveru**, a ne konačno izabrani ili obavezni integracioni partneri. Arhitektura mora omogućiti da se izvor zameni drugim odgovarajućim izvorom bez promene finansijske logike. Izvori su odvojeni prema vrsti informacije koju daju:

| Podatak | Predloženi izvor | Namena |
|---|---|---|
| Identitet, ISIN, klasa, osnovni podaci o ETF/ETC | Zvanični sajt izdavača: BlackRock/iShares, Vanguard, Invesco | Provera identiteta i karakteristika instrumenta |
| NAV i dokumentacija fonda/ETC-a | Zvanični sajt izdavača | Kontrolno poređenje i provera karakteristika |
| Dnevna tržišna closing cena ETF/ETC listinga | Odgovarajuća berza ili ovlašćeni dobavljač tržišnih podataka | Glavni ulaz za kupovinu i vrednovanje |
| Ethereum tržišna cena | Binance javni tržišni podaci ili drugi odgovarajući tržišni izvor | Dnevna istorija ETH para |
| Referentni valutni kurs | Evropska centralna banka (ECB) ili drugi odgovarajući FX izvor | Preračunavanje u osnovnu valutu koju je korisnik izabrao za konkretan portfolio; ECB je kandidat za valutne parove koje pokriva |

Deutsche Börse/Xetra je jedan od kandidata za izvor istorijskih cena ako izabrani listing odgovara instrumentu. Pristup istorijskim podacima, uslovi korišćenja, dostupnost API-ja i eventualne licence moraju se proveriti pre implementacije. Činjenica da berza ili data vendor objavljuje podatke ne znači automatski da je svako automatsko preuzimanje besplatno ili dozvoljeno.

XTB se ne koristi kao izvor podataka niti kao obavezna integracija. Njegov ranije dostupan xAPI nije osnova na koju se projekat može osloniti. Binance može biti izvor javnih tržišnih podataka za Ethereum, ali ne i za ETF/ETC podatke.

### 5.6. Evidencija porekla i kvaliteta podataka

Sistem za tržišne podatke mora jasno evidentirati:

- instrument i listing na koji se podatak odnosi;
- datum tržišnog podatka;
- vreme preuzimanja podatka;
- vrednost i valutu cene;
- izvor podatka;
- tip podatka (na primer closing cena ili NAV);
- status/kvalitet podatka, odnosno da li je podatak potvrđen, nepotpun, zastareo ili nedostaje.

Cilj je da se za svaki rezultat može utvrditi na kojim podacima je zasnovan. Nedostajući ili zastareli podaci ne smeju se neprimetno predstavljati kao novi i pouzdani podaci.

Tačna pravila za ocenjivanje kvaliteta, ponovni pokušaj preuzimanja i postupanje kada dnevna cena nedostaje biće definisana tokom projektovanja modula za tržišne podatke.

---

## 6. Pravila kupovine i obračuna

### 6.1. Mesečna virtuelna kupovina

Za svaki portfolio korisnik sam bira mesečni budžet, osnovnu valutu i način raspodele budžeta između izabranih instrumenata. Budžet je izražen u osnovnoj valuti tog portfolija. Budžet, valuta i alokacija nisu unapred zadati na nivou aplikacije: korisnik ih može menjati i odrediti od kog datuma promena važi. Za svaki instrument se na planirani datum simulira kupovina odgovarajuće količine po dnevnoj closing ceni.

Za svaku virtuelnu kupovinu potrebno je sačuvati najmanje:

- portfolio i instrument;
- planirani datum kupovine;
- stvarni datum korišćen u simulaciji;
- iznos namenjen kupovini;
- tržišnu cenu i valutu te cene;
- korišćeni valutni kurs, kada je potreban;
- eventualno primenjene troškove, ako budu uključeni u konačni model;
- kupljenu količinu;
- izvor i datum preuzimanja korišćenih tržišnih podataka.

### 6.2. Neradni dani i praznici

ETF/ETC berze ne rade svakog kalendarskog dana. Ako planirani datum kupovine padne na vikend ili praznik kada konkretna berza ne radi, kupovina se pomera na **prvi naredni trgovački dan** na toj berzi.

Ethereum tržište radi 24/7, pa se na njega ne primenjuje kalendar berzanskih praznika. Tačno vreme mesečne ETH kupovine još treba definisati.

Tačan dan u mesecu za redovnu kupovinu takođe još nije konačno zaključan. Zaključeno je pravilo pomeranja na prvi sledeći trgovački dan kada izabrana berza ne radi.

### 6.3. Frakcione jedinice

Simulacija podržava kupovinu frakcionih količina za sve instrumente. Nije potrebno da virtuelni budžet bude dovoljan za kupovinu cele jedinice ETF-a ili ETC-a.

Ovo je namerna odluka radi čistog poređenja: isti mesečni ulog treba da bude investiran pod istim uslovima u svakom scenariju.

Aplikacija u osnovnoj verziji ne pokušava da reprodukuje ograničenja frakcionih investicija određenog brokera, minimalne veličine naloga ili preciznost koju broker dozvoljava. Takva ograničenja pripadaju budućem brokerskom profilu, a ne osnovnoj finansijskoj simulaciji.

### 6.4. Osnovna valuta i valutna konverzija

Svaki portfolio/scenario ima sopstvenu **osnovnu valutu koju bira korisnik**. Valuta nije unapred fiksirana na nivou aplikacije i ne mora biti ista za sve portfolije. Korisnik bira iz skupa valuta za koje aplikacija može da obezbedi odgovarajuće i dovoljno pouzdane FX podatke. Izabrana osnovna valuta određuje valutu mesečnog budžeta, alokacija i prikaza rezultata. EUR je jedan od mogućih izbora i korišćen je kao primer u dosadašnjim objašnjenjima, ali nije obavezna sistemska postavka.

Ako je izabrani listing izražen u valuti različitoj od osnovne valute portfolija, cena i vrednost pozicije moraju se preračunati u valutu tog portfolija:

- pri kupovini se koristi odgovarajući kurs za datum kupovine;
- pri kasnijem vrednovanju koristi se kurs za datum vrednovanja.

Time se rezultat investicije prikazuje u valuti koju je korisnik izabrao za portfolio, uz uvažavanje promene valutnog kursa između datuma kupovine i datuma vrednovanja.

ECB referentni kurs je jedan od kandidata za neutralni preračun, ali nije univerzalno rešenje za sve moguće valutne parove. Ako ECB ne pokriva potreban par ili izabranu osnovnu valutu, biće potreban odgovarajući FX izvor ili preračun preko zajedničke valute. ECB kurs nije nužno kurs koji bi broker ponudio klijentu i ne uključuje brokersku maržu ili naknadu za konverziju.

Korisnik treba da može da izabere osnovnu valutu prilikom podešavanja portfolija i da je kasnije promeni. Tačno ponašanje pri promeni valute nakon što portfolio već ima istorijske transakcije mora se definisati tako da se sačuvaju originalne valute cena, transakcije i korišćeni istorijski FX podaci; promena postavke ne sme neprimetno prepisivati istoriju.

Važno je razlikovati valutu konkretnog berzanskog listinga od valute u kojoj su izražene osnovne imovine fonda. ETF koji se kupuje u EUR i dalje može imati izloženost prema USD ako poseduje američke akcije. Zato se valuta listinga ne sme poistovećivati sa ukupnom valutnom izloženošću instrumenta.

### 6.5. Naknade i troškovi

U razgovoru su razmatrane sledeće vrste troškova:

- brokerska provizija za kupovinu/prodaju;
- naknada ili marža za valutnu konverziju;
- spread;
- slippage;
- godišnji trošak fonda/ETC-a (TER ili srodni pokazatelj);
- custody ili drugi troškovi čuvanja;
- kripto mrežne i withdrawal naknade.

Za prvu verziju važe sledeće granice:

1. Ne biramo brokera i ne preuzimamo automatski njegov cenovnik.
2. Ne simuliramo spread ni slippage.
3. Ne simuliramo stvarne naloge, likvidnost, order book ili market impact.
4. ECB kurs služi za neutralan valutni preračun; ne predstavlja brokerski kurs i ne uključuje brokersku FX naknadu.
5. Troškovi fonda koji su već odraženi u NAV-u/tržišnoj vrednosti ne smeju se drugi put oduzimati.
6. Konačna odluka o tome da li će se u prvoj verziji uključiti generička transakciona provizija i/ili generička naknada za FX konverziju još nije zaključena. Dok se to ne definiše, rezultati ne smeju biti predstavljeni kao identični neto prinosu kod konkretnog brokera.

Ako se naknade kasnije uvedu, moraju biti jasno označene kao pretpostavke simulacije, a ne kao stvarne naknade XTB-a, Binance-a ili drugog brokera bez odgovarajuće zvanične potvrde.

---

## 7. Posebnost kripto-imovine

Kripto-imovina, kao što je Ethereum u ilustrativnim primerima, trguje se 24/7, a cena može da se razlikuje između berzi i tržišnih parova. Zato se za svaki podržani kripto-instrument mora izabrati dosledan izvor i tržišni par (na primer ETH/EUR ili ETH/USDT), uz definisanu valutu kotacije i eventualni preračun u osnovnu valutu konkretnog portfolija.

Ova razlika utiče na izbor tržišnog kalendara i trenutka mesečne kupovine: za kripto-imovinu ne primenjuju se automatski neradni dani i praznici tradicionalnih berzi. Ovaj poseban tretman treba eksplicitno podržati u simulaciji.

## 8. Dividende i reinvestiranje

Dividenda je isplata dela dobiti kompanije akcionarima. ETF koji poseduje akcije može primati dividende od tih kompanija.

Postoje dve osnovne vrste ETF klasa:

- **Accumulating (Acc):** fond zadržava i reinvestira dividende unutar fonda; investitor ih ne prima kao zaseban novčani priliv.
- **Distributing (Dist):** fond isplaćuje dividende investitoru; simulacija mora evidentirati isplatu i definisati da li se novac čuva kao raspoloživa gotovina ili reinvestira.

Ilustrativni S&P 500 ETF-ovi iz dosadašnjeg razgovora su akumulirajuće klase, pa za taj početni primer nije potreban zaseban novčani obračun dividendi. To nije univerzalna pretpostavka za sve buduće instrumente.

Za druge klase imovine, kao što su Gold ETC ili kripto-imovina iz početnih primera, ne pretpostavlja se klasična isplata dividende kao kod akcionarskog ETF-a. Prilikom dodavanja novog instrumenta proverava se njegova dokumentacija i tretman prihoda.

Zaseban sistem za distribuirajuće dividende nije deo početne verzije, ali katalog i granice sistema ne smeju biti projektovani tako da takvo proširenje kasnije bude nemoguće.

## 9. Rezultati i pokazatelji u aplikaciji

### 9.1. Osnovni prikazi koji su potrebni

Za svaki instrument i za svaki portfolio aplikacija treba da prikaže:

- ukupno virtuelno uplaćen novac;
- ukupnu akumuliranu količinu instrumenta;
- poslednju dostupnu tržišnu vrednost;
- trenutnu vrednost pozicije u osnovnoj valuti izabranog portfolija;
- apsolutni profit ili gubitak;
- procentualni rezultat u odnosu na uplaćeni novac;
- istorijski grafikon uloženog novca naspram vrednosti portfolija;
- mesečne promene vrednosti i poređenje instrumenata.

Potrebno je moći posmatrati rezultate na nivou pojedinačnog instrumenta i celog portfolija.

### 9.2. Pokazatelji za prvu verziju

- **Invested Capital** – ukupni iznos virtuelnih uplata.
- **Current Market Value** – trenutna tržišna vrednost akumuliranih jedinica.
- **Unrealized P&L** – trenutni virtuelni profit/gubitak pozicija koje nisu prodate.
- **ROI** – procentualni profit/gubitak u odnosu na uloženi novac.
- **Total Return** – ukupan rezultat portfolija prema pravilima obračuna.

### 9.3. Pokazatelji koji nisu prioritet prve verzije

Sledeći pokazatelji su razmatrani, ali nisu potrebni za osnovni cilj:

- **Realized P&L** – nije potreban dok simulacija ne podržava prodaju pozicija.
- **XIRR** – koristan za godišnji prinos koji uzima u obzir datume i iznose uplata, ali može biti dodat kasnije.
- **TWR** – koristan za analizu performansi nezavisno od uplata/isplata, ali nije neophodan za početni dashboard.
- **Maximum Drawdown** – koristan pokazatelj najvećeg pada od prethodnog maksimuma, ali nije deo minimalnog obračuna.

Prvo treba proveriti ispravnost osnovnog obračuna uloženog novca, količina, tržišne vrednosti i profita/gubitka. Napredniji pokazatelji ne treba da zamene ili zakomplikuju te osnovne proračune.

---

## 10. Tri zasebne logičke celine sistema

Aplikacija je na poslovno-logičkom nivou podeljena na **tri celine**. Ovo je podela odgovornosti, a ne opis konkretnih tehnologija, klasa, API-ja ili baze podataka. Modularnost mora biti prisutna od prve verzije: svaka celina ima jasnu odgovornost i komunicira sa drugim celinama preko definisanih granica.

### 10.1. Market Data Module – tržišni podaci

**Svrha:** da pronađe, preuzme, proveri, standardizuje i sačuva podatke potrebne za simulaciju. Ovaj modul obezbeđuje pouzdane ulazne podatke, ali ne odlučuje koliko virtuelnog novca treba uložiti niti računa konačni profit portfolija.

Obuhvata:

- **Instrument Registry / katalog instrumenata:** evidenciju podržanih instrumenata, identifikatora i njihovih relevantnih karakteristika; katalog nije fiksiran na pet primera;
- razdvajanje identiteta instrumenta od listinga, berze/tržišne platforme, tržišnog para i data providera;
- standardizovane pristupne tačke za izvore istorijskih tržišnih cena, FX kurseva i kalendara trgovanja;
- konektore/adapterske implementacije za konkretne izvore koji su potrebni u prvoj verziji;
- preuzimanje dnevnih closing cena i, kada je dostupno, NAV podataka za kontrolno poređenje;
- čuvanje datuma tržišnog podatka, vremena preuzimanja, izvora, valute, vrste podatka i kvaliteta/statusa;
- proveru istorijske pokrivenosti, nedostajućih, zastarelih ili nepotvrđenih podataka;
- mogućnost dodavanja novog instrumenta preko postojećeg konektora kada su format podataka i finansijska pravila već podržani;
- mogućnost dodavanja novog izvora ili berze kroz novi adapter, bez promene poslovne logike Financial Engine-a.

**Ne obuhvata:** automatsko pronalaženje i aktiviranje bilo kog izvora uz pomoć AI-ja, generički plugin marketplace, brokersko povezivanje, slanje naloga, real-time/tick podatke, order book niti procenu market impact-a. Prva verzija treba da obezbedi potrebne ugovore za proširenje, a ne prazne konektore za sve moguće servise.

### 10.2. Financial Engine – finansijski obračun

**Svrha:** da primeni usvojena pravila investiranja na standardizovane podatke koje obezbeđuje Market Data Module i izračuna virtuelne transakcije, stanje portfolija i rezultate. Ovo je centralna poslovno-logička celina aplikacije.

Obuhvata:

- obračun mesečne raspodele budžeta za svaki konfigurisan portfolio/scenario;
- primenu pravila mesečne kupovine i pomeranja datuma kada tržište ne radi;
- preračun iz korisnički izabrane osnovne valute portfolija u valutu kotacije i vrednovanje nazad u izabranu osnovnu valutu;
- obračun kupljene frakcione količine;
- evidentiranje virtuelne kupovine i ulaznih vrednosti korišćenih u obračunu;
- sabiranje kupljenih količina kroz vreme;
- obračun vrednosti pojedinačnih pozicija i celog portfolija;
- osnovne pokazatelje uloženog novca, trenutne vrednosti i profita/gubitka;
- primenu samo onih troškova koji budu izričito definisani kao deo neutralnog simulacionog modela.

Financial Engine mora raditi nad standardizovanim podacima, bez hardkodovanih naziva početnih instrumenata, berzi, izvora podataka ili brokera. Dodavanje instrumenta koji koristi već podržanu finansijsku logiku ne treba da zahteva promenu engine-a. Ako nova klasa uvodi drugačiji tip prihoda, korporativnih događaja ili obračuna, potrebno je eksplicitno proširiti i testirati odgovarajuću finansijsku logiku.

**Ne obuhvata:** stvarno izvršavanje naloga kod brokera, reprodukciju brokerskog spread-a ili slippage-a, likvidnost, market impact, automatsku prodaju i složeno trgovanje. U prvoj verziji koristi se dnevna closing cena i frakcione jedinice.

### 10.3. Simulation & Dashboard – režimi simulacije i prikaz rezultata

**Svrha:** da omogući kreiranje, pokretanje i praćenje simulacionih scenarija i da korisniku jasno prikaže kako bi se virtuelna ulaganja razvijala kroz vreme. Ova celina koristi Market Data i Financial Engine, ali ne implementira sopstvena, drugačija finansijska pravila.

Obuhvata:

- kreiranje i čuvanje više nezavisnih portfolija/scenarija sa različitim podržanim instrumentima, budžetima i alokacijama;
- **Historical Backtesting:** izbor početnog datuma i testiranje bilo kog instrumenta koji je registrovan, podržan i ima odgovarajuće istorijske podatke; korisnik može praviti nove hipotetičke scenarije bez menjanja postojećih;
- jasno označavanje ograničenja istorijskog perioda kada instrument nema podatke od traženog početnog datuma;
- **Live Virtual Investing:** nastavak virtuelnih mesečnih kupovina i ažuriranje vrednosti tokom vremena;
- promenu izbora instrumenata i alokacije u Live Virtual Investing-u samo za buduće kupovine, uz očuvanje ranijih kupovina i pozicija;
- pregled rezultata na nivou instrumenta, portfolija i poređenja više scenarija;
- prikaz ukupnih uplata, akumuliranih količina, trenutne vrednosti, profita/gubitka i procentualnog rezultata;
- grafikone vrednosti portfolija u odnosu na uloženi novac, istorijskog kretanja i mesečnih promena.

**Ne obuhvata:** stvarni trading interfejs, slanje naloga, praćenje tržišta iz sekunde u sekundu niti funkcije namenjene aktivnom trgovanju. Dashboard prikazuje rezultat simulacije; on ne menja niti zaobilazi pravila Financial Engine-a.

### 10.4. Granice između celina

- **Market Data Module** odgovara na pitanje: *Koji tržišni podatak imamo, za koji instrument, listing i datum, iz kog izvora i kog je kvaliteta?*
- **Financial Engine** odgovara na pitanje: *Šta se, prema pravilima simulacije, kupilo i koliko sada vredi?*
- **Simulation & Dashboard** odgovara na pitanje: *Koji scenario se izvršava i kako korisnik vidi i poredi njegove rezultate?*

Promena izvora tržišnih podataka ne treba da menja finansijska pravila. Dodavanje novog instrumenta koji koristi postojeća pravila ne treba da zahteva promenu osnovnog engine-a. Promena prikaza ne sme da menja rezultat obračuna. Ako novi instrument zahteva drugačiju finansijsku obradu, to mora biti eksplicitno modelovano, a ne skriveno u konektoru.

## 11. Finansijski engine kao centralni modul

Finansijski obračun treba da bude jasno izdvojen u zaseban, centralni modul – **Financial Engine**.

Njegova odgovornost je da primeni definisana pravila simulacije na standardizovane tržišne podatke. Ne treba da zavisi od toga da li je cena preuzeta sa Xetra-e, drugog data vendora ili Binance-a.

Logičke celine finansijskog engine-a:

1. **Allocation Calculator** – određuje koliko novca pripada svakom instrumentu u konkretnom portfoliju i mesecu.
2. **Purchase/Transaction Calculator** – obračunava virtuelnu kupovinu, valutni preračun i kupljenu količinu prema usvojenim pravilima.
3. **Holdings/Portfolio Calculator** – sabira akumulirane količine i računa trenutnu vrednost pozicija i portfolija.
4. **Performance Calculator** – računa osnovni profit/gubitak i procentualni rezultat.

Market Data modul obezbeđuje podatke; Financial Engine obračunava; Simulation/Dashboard prikazuje rezultate. Ova podela treba da ostane jasna i kada se kasnije dodaju novi instrumenti ili izvori podataka.

---

## 12. Opseg prve verzije – šta se implementira, šta se izostavlja i zašto

Ovo poglavlje predstavlja glavnu listu odluka o opsegu projekta. Statusi imaju sledeće značenje:

- **Uključeno u prvu verziju** – deo je dogovorenog osnovnog proizvoda.
- **Namerno izostavljeno iz prve verzije** – razmotreno je, ali se sada ne implementira jer nije potrebno za cilj dugoročne finansijske simulacije ili bi nepotrebno proširilo projekat.
- **Moguće za buduću verziju** – može se dodati kasnije, kada postoji konkretna potreba i kada se definišu pravila.
- **Još nije odlučeno** – razgovarano je o tome, ali nije doneta konačna odluka; ne sme se tretirati kao već usvojena funkcionalnost.

### 12.1. Uključeno u prvu verziju

| Funkcionalnost | Odluka i razlog |
|---|---|
| Kreiranje više simulacionih portfolija/scenarija | Uključeno. Broj scenarija i njihov sastav ne smeju biti ograničeni na tačno dva primera. To omogućava poređenje različitih investicionih kombinacija. |
| Konfiguracija mesečnog budžeta i alokacije | Uključeno. Svaki scenario može imati sopstveni ukupni budžet i iznose/procente po instrumentu. Primer 100 € sa raspodelom 70 €/20 €/10 € služi kao ilustracija, ne kao fiksna vrednost. |
| Proširiv katalog instrumenata | Uključeno kao osnovna mogućnost. Pet ranije pomenutih ETF/ETC/crypto primera predstavljaju demonstracioni skup; katalog ne sme biti hardkodovan niti zatvoren. |
| Razdvajanje instrumenta, listinga, berze, izvora podataka i brokera | Uključeno kao poslovno-arhitektonski princip. Ti pojmovi imaju različite uloge i moraju se moći menjati nezavisno. |
| Standardizovane tačke proširenja za market-data, FX i kalendarske izvore | Uključeno. Omogućavaju zamenu ili dodavanje potrebnog konektora bez menjanja Financial Engine-a. U prvoj verziji implementiraju se samo konkretni konektori koji su potrebni za izabrane demonstracione instrumente. |
| Registracija novog instrumenta uz postojeći konektor i podržana pravila | Uključeno. Ako novi instrument koristi već podržan format podataka i postojeću finansijsku logiku, treba ga dodati kroz katalog/konfiguraciju i validaciju, bez hardkodovanja u engine-u. |
| Historical Backtesting nad bilo kojim registrovanim i podržanim instrumentom | Uključeno. Omogućava testiranje novih hipotetičkih kombinacija i instrumenata pod uslovom da postoje odgovarajući istorijski podaci i potrebna pravila obračuna. |
| Live Virtual Investing | Uključeno. Omogućava nastavak virtuelnih kupovina i ažuriranje vrednosti portfolija tokom vremena, bez stvarnih naloga. |
| Promena budućih ulaganja u Live režimu | Uključeno kao logičko pravilo. Promena instrumenta ili alokacije važi od unapred izabranog budućeg datuma; ranije virtuelne kupovine i istorijski rezultati ostaju neizmenjeni. |
| Dnevne closing cene | Uključeno kao osnovna tržišna cena. Dnevna učestalost je dovoljna za dugoročno investiranje i jednostavnija je i dostupnija od intraday/tick podataka. |
| Podaci zaključno sa poslednjim dostupnim prethodnim trgovačkim danom | Uključeno. Nije potrebno prikazivati nedovršene podatke tekućeg dana niti pratiti promene iz minuta u minut. |
| Frakcione jedinice za podržane instrumente | Uključeno u neutralnoj simulaciji. Omogućavaju da se isti virtuelni iznos uloži proporcionalno bez ograničenja kupovine cele jedinice kod konkretnog brokera. |
| Izbor osnovne valute po portfoliju i valutna konverzija | Uključeno. Korisnik bira valutu svakog portfolija; sistem nije fiksiran na EUR. Cene i vrednosti se preračunavaju kada se valuta listinga razlikuje od izabrane osnovne valute. |
| Pravilo za neradne dane | Uključeno za instrumente vezane za tradicionalnu berzu: kupovina se pomera na prvi naredni trgovački dan na relevantnoj berzi. Za 24/7 tržišta važi posebno definisan referentni trenutak. |
| Evidencija virtuelnih kupovina i porekla podataka | Uključeno. Čuvanje datuma, instrumenta/listinga, uloga, cene, valute, kursa, količine, izvora i statusa podatka omogućava proverljiv obračun. |
| Osnovni pokazatelji portfolija i grafikoni | Uključeno. Prikazuju uloženi novac, akumulirane količine, trenutnu vrednost, profit/gubitak, procentualni rezultat i kretanje kroz vreme. |
| Nezavisnost Financial Engine-a od konkretnog izvora i brokera | Uključeno. Promena konektora ili dodavanje instrumenta koji koristi postojeća pravila ne treba da menja osnovni finansijski obračun. |

### 12.2. Namerno izostavljeno iz prve verzije

Sledeće funkcionalnosti nisu zaboravljene. Razmotrene su i namerno se ne uključuju u početni opseg, iz navedenih razloga.

| Funkcionalnost | Zašto je izostavljena iz prve verzije |
|---|---|
| Automatsko AI pronalaženje i povezivanje bilo kog instrumenta/izvora/brokera | U prvoj verziji postoje standardizovane tačke proširenja i ručno/konfiguraciono dodavanje podržanih integracija. Automatsko otkrivanje zahteva proveru identiteta, API-ja, licenci, kvaliteta i bezbednosti; prerano bi značajno proširilo scope. |
| Generički plugin marketplace za sve moguće servise | Nije potreban za početni proizvod. Potrebni su jasni interfejsi i adapteri za realno korišćene izvore, ne univerzalni sistem za proizvoljne dodatke. |
| Neograničena podrška za svaki instrument ili klasu imovine bez provere | Različite klase mogu imati posebne novčane tokove i pravila obračuna. Instrument bez pouzdanih podataka ili podržane finansijske logike ne može se korektno simulirati samo dodavanjem naziva u katalog. |
| Stvarne kupovine i prodaje | Aplikacija je alat za virtuelno praćenje investiranja, a ne platforma za raspolaganje stvarnim novcem. Stvarno trgovanje uvodi brokerske integracije, bezbednost naloga i dodatne odgovornosti koje nisu potrebne za cilj projekta. |
| Povezivanje brokerskih računa i automatsko slanje naloga | Nije potrebno za simulaciju zasnovanu na javnim tržišnim podacima. Takođe bi aplikaciju vezalo za podržane brokere, njihove API-je, dozvole i promene uslova. |
| Kopiranje XTB ili Binance platforme | Cilj nije pravljenje još jednog brokerskog interfejsa. Te platforme su samo primeri stvarnog tržišnog i brokerskog okruženja. |
| Real-time, intraday i tick podaci | Dugoročna simulacija ne zahteva praćenje promena po sekundi ili minutu. Takvi podaci povećavaju cenu, složenost, zahteve za licenciranje i obradu, bez odgovarajuće koristi za osnovni cilj. |
| Order book i istorija pojedinačnih tržišnih naloga | Prikazuju dubinu tržišta i pojedinačne ponude/naloge; potrebni su za modelovanje izvršavanja naloga, a ne za osnovni obračun dugoročnih mesečnih ulaganja. |
| Bid/Ask kao obavezni istorijski podaci | Za prvu verziju koristi se dnevna closing cena. Istorijski Bid/Ask bi bio potreban za preciznije modelovanje kupovne/prodajne ponude, ali ne doprinosi dovoljno jednostavnoj dugoročnoj simulaciji da bi opravdao dodatnu zavisnost od podataka. |
| Spread simulacija | Spread je razlika između Bid i Ask cene i utiče na cenu stvarne kupovine/prodaje. Namerno se izostavlja jer prva verzija ne simulira brokersko izvršavanje niti kratkoročno trgovanje; koristi se dnevna closing cena kao dosledna referenca. |
| Slippage simulacija | Slippage je razlika između očekivane i ostvarene cene izvršenja naloga. Bez modelovanja stvarnih naloga, njihove veličine i tržišnih uslova ne bi se mogao pouzdano izračunati. Nije potreban za osnovni model. |
| Likvidnost i market impact | Procena uticaja veličine naloga na tržišnu cenu zahteva podatke o likvidnosti i tržišnoj dubini. To je deo simulatora brokerskog izvršavanja, a ne dugoročne DCA simulacije. |
| Precizna reprodukcija brokerskog izvršavanja | Svaki broker može imati drugačija pravila, vrste naloga, cene izvršenja i ograničenja. Reprodukovanje toga bi znatno proširilo projekat i učinilo ga zavisnim od konkretnog brokera. |
| Brokerski specifične provizije i FX marže kao podrazumevano pravilo | U prvoj verziji ne pretpostavljamo da korisnik koristi XTB, Binance ili nekog drugog brokera. Njihove naknade se razlikuju i mogu se menjati. Nećemo izmišljati niti automatski primenjivati tuđi cenovnik. |
| Ograničenja brokera za frakcione jedinice | Simulacija namerno dozvoljava frakcione količine za sve instrumente radi jednakog poređenja. Ograničenja minimalne kupovine i preciznosti pojedinačnog brokera nisu deo neutralnog modela. |
| Prodaja pozicija i realizacija dobiti | Početni cilj je redovno dodavanje novca i praćenje akumulirane vrednosti, ne aktivno trgovanje ili upravljanje izlaznim strategijama. Bez prodaje nisu potrebni ni Realized P&L ni složenija evidencija prodajnih transakcija. |
| Distribuirajuće ETF klase i zasebna evidencija isplaćenih dividendi | Izabrani S&P 500 ETF-ovi su akumulirajuće klase, pa se dividende reinvestiraju unutar fonda. Gold ETC i Ethereum u ovom modelu nemaju klasičnu dividendu. Zato sistem novčanih isplata dividendi nije potreban za odabrani početni skup. |
| Poseban obračun dividendi za akumulirajuće ETF-ove | Efekat dividendi već se odražava u vrednosti akumulirajućeg fonda. Ponovno dodavanje dividendi kao gotovine dovelo bi do dvostrukog računanja. |
| Automatsko rebalansiranje i prodaja radi vraćanja ciljnih procenata | Nije deo jednostavnog mesečnog ulaganja u fiksne iznose. Rebalansiranje može zahtevati prodaju postojećih pozicija, troškove i dodatna pravila, što prevazilazi početni DCA cilj. |
| Napredni pokazatelji XIRR, TWR i Maximum Drawdown kao obavezni deo | Korisni su za dublju analizu, ali nisu neophodni da bi se ispravno prikazali uloženi novac, trenutna vrednost i osnovni profit/gubitak. Dodaju dodatnu metodologiju koju prvo ne moramo uvoditi. |

### 12.3. Kandidati za buduće verzije

Ovo nisu obećane funkcionalnosti niti deo prve verzije. To su razmotrene mogućnosti koje imaju smisla tek kada osnovna simulacija bude stabilna ili kada se pojavi konkretna potreba.

| Moguće proširenje | Zašto bi moglo biti korisno i šta zahteva |
|---|---|
| Dodatni market-data konektori i berze | Omogućili bi izbor novih tržišta i izvora podataka. Osnovne extension points postoje od prve verzije; implementira se novi adapter kada se pojavi konkretan podržan izvor i provere se licence i kvalitet. |
| Dodatne klase instrumenata sa novim finansijskim pravilima | Omogućile bi širenje na instrumente koji zahtevaju drugačiji tretman prihoda ili događaja. Potrebno je eksplicitno proširiti i testirati Financial Engine, a ne samo dodati izvor cene. |
| AI Smart Integrator | Potencijalno bi pomagao u pronalaženju instrumenta, listinga i data providera i predlagao konfiguraciju konektora. Ovo je buduća funkcionalnost; integracije moraju biti validirane i odobrene pre aktiviranja. |
| Konfigurabilni profil brokerskih naknada | Omogućio bi približavanje rezultata konkretnom brokeru, na primer XTB-u ili drugoj platformi. Zahteva izbor brokera, proveru zvaničnog cenovnika, datuma važenja i pravila za provizije/FX. I dalje ne bi značio potpuno simuliranje brokerskog izvršavanja. |
| Jednostavne generičke transakcione i FX naknade | Omogućile bi prikaz rezultata nakon zadatih pretpostavljenih troškova, bez vezivanja za konkretnog brokera. Prvo treba odlučiti da li su potrebne već u prvoj verziji i koje vrednosti se koriste. |
| Različiti iznosi za isti instrument u upoređivanim scenarijima | Omogućili bi testiranje različitih strategija. Početni ilustrativni primer koristi iste iznose radi lakšeg poređenja, ali konfiguracija ne treba da bude ograničena na identične alokacije. |
| Napredne automatizovane promene alokacije | Korisnik u osnovnoj logici može menjati buduću alokaciju, ali automatizovane promene po složenim rasporedima ili uslovima predstavljaju dodatno proširenje. Uvek moraju važiti samo unapred i ne smeju retroaktivno menjati istorijske kupovine. |
| Rebalansiranje portfolija | Korisno za održavanje ciljnih procenata, ali zahteva definiciju kada se radi, da li uključuje prodaju i kako se tretiraju troškovi. |
| Podrška za distribuirajuće ETF-ove i dividende | Potrebna kada se dodaju instrumenti koji isplaćuju dividende. Mora se definisati da li se dividenda čuva kao gotovina ili reinvestira, kao i kako se tretiraju datumi i eventualni porezi. |
| Virtuelna prodaja i Realized P&L | Omogućila bi testiranje strategija izlaska iz investicije. Zahteva evidenciju prodajnih transakcija, količina, prodajnih cena i troškova. |
| XIRR, TWR i Maximum Drawdown | Omogućili bi detaljniju analizu prinosa i rizika. Dodati kada osnovni obračuni budu provereni i kada bude jasna potreba za naprednijim poređenjem. |
| Podrška za nove klase ili instrumente sa drugačijom finansijskom semantikom | Proširila bi univerzum imovine, ali može zahtevati nova pravila za prihode, korporativne događaje ili obračun. Samo dodavanje instrumenta koji koristi postojeći konektor i postojeća pravila nije buduće proširenje – to treba da bude podržano kroz katalog već u prvoj verziji. |
| Precizniji model tržišnog izvršavanja | Mogao bi uključiti Bid/Ask, spread i slippage, ali bi predstavljao poseban napredniji režim simulacije sa većim zahtevima za podatke. Ne treba ga mešati sa osnovnim finansijskim engine-om. |

### 12.4. Stavke koje nisu odbačene, već još nisu odlučene

Ove tačke su važne jer utiču na tačnost rezultata, ali tokom dosadašnjeg definisanja projekta nije doneta konačna odluka:

- konkretna berza, ticker i valuta listinga za svaki ETF/ETC;
- konkretan Ethereum tržišni par i izvor cene;
- tačan kalendarski dan mesečne kupovine;
- fiksno vreme mesečne ETH kupovine;
- da li će prva verzija imati jednostavnu generičku proviziju i/ili FX naknadu;
- postupak kada nedostaje cena ili valutni kurs;
- početni datum backtest-a i način prikaza ako istorija svih instrumenata ne počinje istog dana;
- detaljna pravila verzionisanja promena budžeta, alokacije i osnovne valute nakon što portfolio već ima transakcije; korisnik mora moći da menja postavke, ali treba precizirati kako se promene vremenski primenjuju i kako se čuva istorija;
- uslovi licence i dozvoljena upotreba podataka iz izabranih izvora.

Pored navedenog, tokom tehničkog dizajna treba potvrditi granice konektora, kriterijume da instrument postane „podržan“ i način evidentiranja kompatibilnosti instrumenta sa postojećim pravilima Financial Engine-a. Ove stavke treba rešiti pre implementacije odgovarajućeg dela. Do tada ne treba pretpostavljati konkretne vrednosti ili predstavljati ih kao konačne zahteve.

### 12.5. Sažetak granice prve verzije

Prva verzija treba da bude **modularna finansijska simulacija dugoročnog investiranja sa dnevnim tržišnim podacima**. Ona treba da ima proširiv katalog instrumenata i standardizovane granice za konektore, ali samo ograničen broj konkretnih integracija koje su potrebne za početni demonstracioni skup. Ona računa virtuelne mesečne kupovine, količine, valutni efekat i vrednost portfolija kroz vreme. Ona ne pokušava da odgovori po kojoj bi tačno ceni broker izvršio konkretan nalog.

Jednostavno pravilo za procenu svakog novog zahteva:

- Ako je potreban da bismo izračunali koliko bi mesečno uložen novac kupio jedinica i koliko bi te jedinice danas vredele, može pripadati osnovnoj finansijskoj simulaciji.
- Ako zahteva reprodukciju stvarnog brokerskog naloga, Bid/Ask, order book-a, likvidnosti, slippage-a, market impact-a ili specifičnih pravila izvršenja brokera, pripada naprednom broker execution simulatoru i nije deo prve verzije.
- Ako je koristan za detaljniju analizu, ali nije neophodan za osnovni rezultat, razmatra se za buduću verziju.
- Ako je potreban da bi sistem mogao da promeni ili doda instrument/izvor bez menjanja osnovnog obračuna, to pripada modularnim granicama prve verzije. Automatsko AI otkrivanje i aktiviranje integracija ostaje buduće proširenje.

---

## 13. Otvorene odluke pre implementacije

Sledeće stavke još nisu konačno zaključene. Ne treba ih predstavljati kao već donete odluke:

1. **Konkretna berza/listing za svaki ETF i ETC:** izabrati berzu, ticker i valutu na kojoj će se preuzimati dnevna closing cena.
2. **Ethereum tržišni par i izvor:** izabrati ETH/EUR ili ETH/USDT (ili drugi par) i potvrditi izvor istorijskih dnevnih podataka.
3. **Tačan mesečni datum kupovine:** pravilo za neradne dane je definisano, ali konkretan dan u mesecu nije.
4. **Vreme ETH kupovine:** kripto tržište radi 24/7, pa treba odrediti konzistentan referentni trenutak za mesečnu kupovinu.
5. **Provizije i FX naknade:** odlučiti da li se u prvoj verziji koriste generičke pretpostavke ili se osnovni prinos prikazuje bez brokerskih transakcionih troškova.
6. **Pravilo za nedostajuću dnevnu cenu ili kurs:** definisati da li se simulacija za taj instrument odlaže, preskače ili koristi poslednji validan podatak. Ne sme se neprimetno koristiti zastarela cena.
7. **Početni datum Historical Backtesting simulacije:** odabrati datum koji je podržan kvalitetnim istorijskim podacima za sve instrumente ili jasno prikazati različit početak istorije po instrumentu.
8. **Početna konfiguracija scenarija:** potvrditi da li demonstracioni primeri ostaju na 100 € mesečno i raspodeli 70 €/20 €/10 € ili će se promeniti. Ova odluka ne ograničava broj ni sastav portfolija koje sistem može da podrži.
9. **Rebalansiranje:** definisati da li se odnosi samo na raspodelu novih uplata ili i na prodaju/kupovinu postojećih pozicija. Druga mogućnost nije deo osnovnog DCA obračuna.
10. **Licenca i dozvoljena upotreba podataka:** proveriti uslove preuzimanja, čuvanja i prikazivanja istorijskih tržišnih podataka svakog izabranog izvora.

---

## 14. Važna pravila za tumačenje rezultata

- Rezultat je rezultat virtuelne simulacije, a ne garancija budućeg prinosa.
- Closing cena nije garantovana cena stvarnog brokerskog izvršenja.
- Simulacija sa frakcionim jedinicama ne reprodukuje nužno ograničenja konkretnog brokera.
- ECB referentni kurs nije nužno kurs koji bi broker primenio.
- Ako se ne obračunavaju brokerske provizije ili FX naknade, rezultat mora biti označen kao rezultat pre tih troškova.
- TER i slični troškovi koji su već odraženi u vrednosti instrumenta ne smeju se dvostruko odbijati.
- Poređenje je smisleno samo ako su jasno navedeni isti datumi, budžeti, pravila kupovine, valuta prikaza i izvori podataka.

---

## 15. Povezana dokumentacija

- [`GLOSSARY.md`](GLOSSARY.md) – pojmovnik stručnih investicionih, tržišnih i finansijskih termina koji se pojavljuju u projektu.

Ovaj README je glavni dokument za poslovni kontekst, ciljeve, usvojena pravila, granice prve verzije, razmatrane i odložene mogućnosti i otvorene odluke. Tehnička arhitektura, implementacioni detalji i konkretni API ugovori mogu se dokumentovati odvojeno kada dođe vreme za njih.
