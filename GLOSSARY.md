# Pojmovnik investicionih, tržišnih i finansijskih termina

Ovaj dokument objašnjava stručne pojmove koji su pomenuti tokom definisanja projekta. Namenjen je kao referenca za razumevanje terminologije, a ne kao mesto za projektne odluke. **Sve odluke o tome šta aplikacija implementira, šta ne implementira i zašto, nalaze se u `README.md`.**

Objašnjenja su namerno praktična i usmerena na dugoročnu simulaciju investiranja, a ne na profesionalno trgovanje.

---

## 1. Instrumenti i učesnici na tržištu

### Instrument (investment instrument) – investicioni instrument

Finansijski proizvod koji investitor kupuje ili poseduje. U ovom projektu to su ETF, Gold ETC i Ethereum. Instrument je ono što se prati u portfoliju.

### ETF (Exchange-Traded Fund) – fond kojim se trguje na berzi

Investicioni fond čijim se jedinicama trguje na berzi slično kao akcijama. ETF može, na primer, da prati indeks S&P 500 i da kroz jednu investiciju pruži izloženost velikom broju kompanija.

### ETC (Exchange-Traded Commodity) – berzanski proizvod vezan za robu

Berzanski proizvod koji omogućava izloženost robi, na primer zlatu. ETC nije isto što i običan akcijski ETF: njegova pravna, izdavačka i kolateralna struktura zavisi od konkretnog proizvoda.

### Ethereum (ETH)

Kripto-imovina i izvorna valuta Ethereum mreže. ETH se kupuje i prodaje na kripto-berzama u različitim tržišnim parovima, na primer ETH/EUR ili ETH/USDT.

### Izdavalac (issuer)

Kompanija ili druga pravna struktura koja izdaje ili je odgovorna za određeni finansijski proizvod. BlackRock/iShares, Vanguard i Invesco su primeri izdavalaca investicionih proizvoda.

### Broker – posrednik

Kompanija koja klijentu omogućava pristup tržištu i posreduje u kupovini i prodaji finansijskih instrumenata. Broker nije isto što i berza. XTB je primer brokera.

### Berza (exchange) – organizovano tržište

Organizovano tržište na kojem se kupuju i prodaju finansijski instrumenti. Xetra je primer elektronskog berzanskog tržišta. Berza nije broker: berza organizuje tržište, a broker investitoru omogućava pristup tom tržištu.

### Deutsche Börse

Nemačka berzanska grupacija koja upravlja različitim tržišnim infrastrukturama, uključujući Xetra. U kontekstu projekta važna je kao operator tržišta i mogući izvor ili posrednik u pristupu podacima o trgovanju na Xetri.

### Xetra

Elektronsko tržište kojim upravlja Deutsche Börse. Na Xetri se trguje akcijama, ETF-ovima i drugim finansijskim instrumentima. Xetra je tržište/berza, a ne broker.

### XTB

Primer brokerske kompanije. XTB nije berza. Njegova ponuda instrumenata, dostupni listing-i i naknade zavise od tržišta, proizvoda i uslova računa.

### Binance

Kripto-platforma koja, između ostalog, upravlja centralizovanom kripto-berzom. Na njoj se trguje kripto-parovima kao što su ETH/EUR ili ETH/USDT. Binance u ovom pojmovniku služi kao primer kripto-tržišta i izvora tržišnih podataka.

### Portfolio (portfolio) – investicioni portfelj

Skup investicionih pozicija koje se posmatraju zajedno. Portfolio u simulaciji sadrži evidenciju kupljenih količina, uplata, vrednosti i eventualnog novčanog ostatka.

### Virtuelni portfolio (virtual portfolio)

Evidencija zamišljenih ulaganja i posedovanih količina. Ne predstavlja stvarni novac niti stvarno vlasništvo nad instrumentima.

---

## 2. Identifikacija instrumenta i tržišni listing

### ISIN (International Securities Identification Number)

Međunarodni identifikacioni broj hartije od vrednosti. Koristi se za prepoznavanje konkretnog finansijskog instrumenta i pouzdaniji je identifikator od samog tickera.

### Ticker – berzanska oznaka

Kratka oznaka pod kojom se instrument prikazuje na određenoj berzi. Isti instrument može imati različite tickere na različitim berzama.

### Listing – berzanski listing

Konkretno uvrštenje instrumenta na određenoj berzi. Isti ETF može biti izlistan na više berzi, a pojedinačni listing-i mogu imati različite tickere i valute trgovanja.

### Valuta trgovanja (trading currency / listing currency)

Valuta u kojoj se cena instrumenta prikazuje i u kojoj se obavlja trgovanje na konkretnom listing-u. To nije nužno isto što i valuta u kojoj investitor meri svoj ukupni portfolio.

### Tržišni par (trading pair)

Par valuta ili kripto-imovina koji pokazuje šta se kupuje i čime se plaća, na primer ETH/EUR ili ETH/USDT. Kod kripto-imovine izbor para određuje u kojoj valuti je izražena tržišna cena.

### Osnovna valuta portfolija (base currency)

Valuta u kojoj aplikacija prikazuje ukupne uloge, vrednosti i rezultate portfolija. Ako je osnovna valuta EUR, vrednosti instrumenata izražene u USD moraju se preračunati u EUR.

---

## 3. Cena instrumenta i tržišni podaci

### Tržišna cena (market price)

Cena po kojoj se instrument u određenom trenutku ili periodu kupuje i prodaje na tržištu. Može se razlikovati od NAV vrednosti fonda.

### Closing price – zaključna cena

Završna tržišna cena instrumenta za određeni trgovački dan, prema pravilima konkretne berze ili izvora podataka. Koristi se kao dnevna referentna cena; nije nužno cena po kojoj bi svaki pojedinačni nalog mogao biti izvršen.

### NAV (Net Asset Value) – neto vrednost imovine

Vrednost imovine fonda umanjena za njegove obaveze, obračunata po jedinici fonda. NAV je obračunska vrednost fonda i ne mora biti jednaka berzanskoj tržišnoj ceni ETF-a.

### Bid price – kupovna ponuda

Najviša cena koju je kupac trenutno spreman da plati za instrument. Iz perspektive investitora koji prodaje, to je približna cena po kojoj može da proda.

### Ask price – prodajna ponuda

Najniža cena po kojoj je prodavac trenutno spreman da proda instrument. Iz perspektive investitora koji kupuje, to je približna cena koju mora da plati.

### Bid/Ask

Dve strane tržišne ponude: Bid je kupovna ponuda, a Ask prodajna ponuda. One pokazuju da kupovna i prodajna cena u istom trenutku ne moraju biti jednake.

### Spread – razlika između Bid i Ask cene

Razlika između Ask i Bid cene. Kada investitor kupuje po Ask ceni, a odmah zatim prodaje po Bid ceni, spread predstavlja neposredan trošak ulaska i izlaska iz pozicije. Spread nije isto što i brokerska provizija.

### OHLCV

Skraćenica za Open, High, Low, Close, Volume: početna cena, najviša cena, najniža cena, završna cena i obim trgovanja u određenom periodu. Dnevni OHLCV zapis sadrži ove podatke za jedan dan.

### Obim trgovanja (volume)

Količina instrumenta kojom se trgovalo tokom određenog perioda. Veći obim često ukazuje na aktivnije tržište, ali sam po sebi ne garantuje usko rasprostranjen Bid/Ask ili lako izvršenje svakog naloga.

### Istorijski tržišni podaci (historical market data)

Podaci o ranijim tržišnim cenama i drugim karakteristikama trgovanja, organizovani po datumima ili vremenskim intervalima.

### Izvor cene (price source / data source)

Berza, izdavalac ili dobavljač podataka od kojeg aplikacija preuzima određenu cenu. Važno je evidentirati izvor, datum/vreme podatka i instrument/listing na koji se cena odnosi.

### Vreme preuzimanja (retrieval timestamp)

Datum i vreme kada je aplikacija preuzela podatak. To nije nužno isto što i datum/vreme na koje se sama tržišna cena odnosi.

### Kvalitet podatka (data quality)

Opis pouzdanosti i potpunosti podatka, na primer da li je dobijen direktno od berze, od izdavaoca ili od posrednog dobavljača, da li je ažuran i da li nedostaju vrednosti.

### Kalendar trgovanja (trading calendar)

Kalendar koji određuje kada je konkretna berza otvorena za trgovanje, uključujući vikende i praznike. Različite berze mogu imati različite neradne dane.

### Datum vrednovanja (valuation date)

Datum na koji se uzima odgovarajuća cena i valutni kurs radi obračuna vrednosti portfolija.

---

## 4. Valute i valutna konverzija

### Valuta (currency)

Novčana jedinica, na primer EUR ili USD. U simulaciji je važno razlikovati valutu mesečnog budžeta, valutu trgovanja instrumentom i osnovnu valutu portfolija.

### Devizni kurs / valutni kurs (FX rate / exchange rate)

Odnos vrednosti dve valute, na primer koliko USD vredi jedan EUR. Kurs se menja tokom vremena.

### FX (Foreign Exchange) – razmena valuta

Pretvaranje novca iz jedne valute u drugu, na primer EUR u USD, kako bi se kupio instrument čija je cena izražena u USD.

### Valutna konverzija (FX conversion)

Preračunavanje iznosa iz jedne valute u drugu primenom odgovarajućeg kursa. Za portfolio koji se vodi u EUR, kupovina instrumenta u USD zahteva konverziju budžeta u USD, a vrednost pozicije se pri kasnijem prikazu ponovo preračunava u EUR.

### Valutna izloženost / valutni efekat (currency exposure / FX effect)

Uticaj promene deviznog kursa na vrednost investicije izraženu u osnovnoj valuti portfolija. Instrument može porasti u USD, a da njegov rast izražen u EUR bude manji ili veći zbog promene kursa EUR/USD.

### Naknada za valutnu konverziju (FX conversion fee)

Dodatni trošak koji broker ili pružalac usluge može naplatiti pri pretvaranju jedne valute u drugu. Može biti procenat, fiksna naknada ili marža uključena u primenjeni kurs.

---

## 5. Kupovina, količine i transakcioni troškovi

### Virtuelna kupovina (simulated / virtual purchase)

Evidentiranje zamišljene kupovine instrumenta u simulaciji. Aplikacija beleži iznos namenjen kupovini, cenu, valutu, kurs, eventualne troškove i dobijenu količinu.

### Frakcione jedinice (fractional units)

Delovi jedne jedinice instrumenta. Omogućavaju da se investira, na primer, 30 € čak i kada jedna cela jedinica ETF-a košta 100 €. Količina može biti decimalna, na primer 0,3 jedinice.

### Minimalna vrednost naloga (minimum order value)

Najmanji novčani iznos za koji platforma dozvoljava slanje naloga. Kod kripto-platformi može postojati minimalna vrednost naloga čak i kada je moguće kupiti veoma mali deo kriptovalute.

### Preciznost količine (quantity precision / step size)

Najmanji dozvoljeni korak ili broj decimalnih mesta količine koju je moguće kupiti ili prodati na konkretnoj platformi. Ovo može ograničiti koliko sitno se frakciona količina može zadati.

### Naknade i troškovi

Tabela prikazuje značenje troškova i gde se mogu pojaviti. „Moguće“ znači da trošak zavisi od konkretnog proizvoda, tržišta, brokera ili usluge; ne znači da ga svaka platforma naplaćuje.

| Trošak | Značenje | ETF/ETC | Ethereum |
|---|---|---|---|
| **Trading commission** | Provizija brokera ili platforme za kupovinu ili prodaju. Može biti fiksna, procentualna ili kombinovana. | Moguće | Moguće |
| **Bid/Ask spread** | Razlika između kupovne (Ask) i prodajne (Bid) ponude; predstavlja tržišni trošak ulaska i izlaska iz pozicije. | Da, zavisi od tržišta | Da, zavisi od tržišta i para |
| **FX conversion fee** | Trošak pretvaranja jedne valute u drugu; može biti procenat, fiksna naknada ili marža u kursu. | Moguće | Moguće |
| **Slippage** | Razlika između očekivane i stvarne cene po kojoj je nalog izvršen. | Moguće | Moguće |
| **Custody fee** | Naknada za čuvanje ili administriranje imovine/računa. | Moguće | Zavisi od vrste čuvanja/usluge |
| **Management fee / TER** | Tekući trošak samog investicionog proizvoda/fonda, koji se odražava u njegovoj vrednosti; nije isto što i brokerska provizija. | Da, prema dokumentaciji proizvoda | Nema direktan ekvivalent |
| **Withdrawal fee** | Naknada platforme za povlačenje novca ili prenos imovine. | Zavisi od platforme i načina prenosa | Moguće |
| **Network fee / gas fee** | Naknada blockchain mreži za obradu transakcije, npr. slanje ETH-a. Nije isto što i provizija kripto-berze. | Nije primenljivo | Moguće pri blockchain transakciji |

**Važna razlika:** brokerske i platformske naknade nastaju zbog usluge kupovine, prodaje, konverzije ili čuvanja. Troškovi proizvoda, kao što su TER ili trošak Gold ETC-a, pripadaju samom investicionom proizvodu i obično se odražavaju u njegovoj vrednosti. Ako ih tržišna cena ili NAV već odražavaju, ne treba ih ponovo oduzimati u obračunu.

## 6. DCA, dividende i ponašanje investicionih proizvoda

### DCA (Dollar-Cost Averaging) – redovno ulaganje fiksnog iznosa

Strategija ulaganja unapred određenog iznosa u redovnim vremenskim intervalima, na primer svakog meseca, bez obzira na trenutnu cenu instrumenta. Kada je cena niža, isti iznos kupuje veću količinu; kada je viša, kupuje manju.

### Alokacija (allocation)

Raspodela ukupnog investicionog budžeta između instrumenata, izražena fiksnim iznosima ili procentima.

### Dividenda (dividend)

Deo dobiti kompanije koji kompanija može isplatiti svojim akcionarima. ETF koji poseduje akcije može primati dividende od tih kompanija. Način na koji ETF postupa sa primljenim dividendama zavisi od njegove klase.

### Akumulirajući ETF (Accumulating ETF / Acc)

ETF koji primljene dividende zadržava i reinvestira unutar fonda. Investitor ih ne prima kao zasebnu novčanu isplatu; njihov efekat je već sadržan u vrednosti fonda.

### Distribuirajući ETF (Distributing ETF / Dist)

ETF koji dividende isplaćuje investitorima u novcu umesto da ih zadržava unutar fonda.

### Reinvestiranje dividendi (dividend reinvestment)

Ponovna kupovina jedinica ili druge imovine novcem dobijenim od dividendi. Kod akumulirajućeg ETF-a reinvestiranje obavlja fond unutar svoje strukture; kod distribuirajućeg ETF-a investitor može sam odlučiti šta će uraditi sa primljenim novcem.

### Raspoloživ novac (cash balance)

Novac koji je u simulaciji uplaćen, ali još nije iskorišćen za kupovinu, ili novac primljen kroz isplatu/dividendu i koji nije ponovo investiran.

### Gold ETC i količina zlata po jedinici

Kod nekih fizički pokrivenih Gold ETC proizvoda svaka jedinica predstavlja pravo ili ekonomsku izloženost određenoj količini zlata. Ta količina po jedinici može se vremenom smanjivati zbog troškova proizvoda. Konkretna pravila treba proveriti u dokumentaciji svakog ETC-a.

### Rebalansiranje (rebalancing)

Promena odnosa između postojećih pozicija kako bi se portfolio vratio na ciljnu raspodelu. Rebalansiranje može zahtevati dodatne kupovine i/ili prodaje; nije isto što i redovna mesečna DCA kupovina.

---

## 7. Vrednost portfolija i pokazatelji prinosa

| Grupa | Pojam | Značenje |
|---|---|---|
| **Ulozi i pozicije** | **Invested Capital** | Ukupan novčani iznos uplaćen ili namenjen investiranju tokom posmatranog perioda. Treba jasno definisati da li se naknade vode odvojeno ili se odbijaju od iznosa namenjenog kupovini. |
| **Ulozi i pozicije** | **Holdings** | Ukupna količina određenog instrumenta koju portfolio trenutno poseduje prema evidenciji simuliranih kupovina i eventualnih prodaja. |
| **Ulozi i pozicije** | **Cash Balance** | Novac koji je ostao neinvestiran ili je primljen kroz isplatu/dividendu i još nije ponovo uložen. |
| **Vrednost** | **Market Value** | Trenutna tržišna vrednost posedovane količine, izračunata prema odgovarajućoj tržišnoj ceni i preračunata u osnovnu valutu portfolija. |
| **Finansijski rezultat** | **P&L (Profit and Loss)** | Opšti naziv za dobitak ili gubitak u odnosu na odgovarajuću osnovu obračuna. |
| **Finansijski rezultat** | **Unrealized P&L** | Trenutni dobitak ili gubitak na pozicijama koje još nisu prodate. Menja se sa tržišnom cenom i valutnim kursom. |
| **Finansijski rezultat** | **Realized P&L** | Dobitak ili gubitak nastao prodajom instrumenta. Odnosi se na prodati deo pozicije. |
| **Prinos** | **Total Return** | Ukupan rezultat investicije tokom posmatranog perioda, uz uvažavanje promene vrednosti i relevantnih isplata i troškova. Efekat reinvestiranih dividendi kod akumulirajućeg ETF-a već je sadržan u vrednosti fonda i ne dodaje se ponovo. |
| **Prinos** | **ROI (Return on Investment)** | Procentualni dobitak ili gubitak u odnosu na uloženi novac. Običan ROI sam po sebi ne uzima precizno u obzir koliko dugo je svaki pojedinačni iznos bio investiran. |
| **Prinos** | **XIRR** | Godišnja stopa prinosa koja uzima u obzir tačne datume i iznose uplata i isplata. Korisna je kada se ulaže više puta, u različitim iznosima i datumima. |
| **Prinos** | **TWR (Time-Weighted Return)** | Prinos koji uklanja uticaj trenutka i veličine uplata i isplata, kako bi se merila performansa same investicije ili strategije kroz vreme. |
| **Rizik** | **Drawdown** | Pad vrednosti portfolija ili instrumenta u odnosu na raniji maksimum. |
| **Rizik** | **Maximum Drawdown** | Najveći pad od prethodno dostignutog maksimuma do narednog minimuma u izabranom periodu. Pokazuje najveći istorijski pad, a ne prognozu budućeg gubitka. |

## 8. Režimi simulacije i metodologija

### Finansijska simulacija (financial / investment simulation)

Model koji virtuelno prati ulaganje novca u finansijske instrumente kroz vreme, koristeći istorijske ili nove tržišne podatke i unapred definisana pravila. U tipičnoj simulaciji dugoročnog investiranja obuhvata:

- evidenciju početnog i periodičnih uplata;
- raspodelu budžeta između izabranih instrumenata;
- izbor tržišne cene i datuma virtuelne kupovine;
- obračun kupljenih količina, uključujući frakcione jedinice;
- valutnu konverziju kada se valuta ulaganja razlikuje od valute instrumenta ili portfolija;
- evidentiranje relevantnih naknada i neinvestiranog novčanog ostatka;
- akumuliranje kupljenih količina i izračunavanje njihove tržišne vrednosti;
- prikaz uloženog kapitala, profita/gubitka i prinosa kroz vreme.

Finansijska simulacija ne mora da oponaša svaku tehničku fazu brokerskog izvršenja naloga. Njena svrha je da dosledno proceni kako bi se određena investiciona strategija ponašala prema izabranim pravilima i dostupnim tržišnim podacima.

### Broker execution simulator – simulator brokerskog izvršavanja

Napredniji tip simulacije koji pokušava da oponaša način na koji broker ili berza prihvata, prosleđuje i izvršava naloge. Pored osnovnih obračuna portfolija može obuhvatati:

- Bid/Ask ponude i spread u trenutku slanja naloga;
- vrstu naloga i uslove njegovog izvršenja;
- slippage, odnosno odstupanje očekivane i ostvarene cene;
- raspoloživu likvidnost i dubinu knjige naloga;
- delimično izvršenje naloga ili neizvršenje naloga;
- market impact kod većih naloga;
- brokerske i berzanske naknade povezane sa konkretnim izvršenjem.

Ovakav simulator zahteva detaljnije, često intradnevne tržišne podatke i precizna pravila konkretne brokerske platforme. Zato je znatno složeniji od finansijske simulacije dugoročnog investiranja.

### Historical Backtesting – istorijsko testiranje

Simulacija strategije na istorijskim podacima, kao da su virtuelne kupovine bile obavljane u prošlosti prema unapred definisanim pravilima.

### Live Virtual Investing – kontinuirana virtuelna simulacija

Režim u kojem aplikacija od izabranog početnog datuma nastavlja da evidentira virtuelne mesečne uplate i kupovine, a vrednost pozicija ažurira novim tržišnim podacima.

### Dnevna cena (daily price)

Tržišni podatak koji predstavlja cenu instrumenta za određeni trgovački dan. U dnevnoj simulaciji koristi se jedan dnevni podatak, umesto podataka iz svakog minuta ili svake pojedinačne transakcije.

### Real-time tržišni podaci (real-time market data)

Podaci o tržištu koji se isporučuju gotovo istovremeno sa dešavanjem na tržištu. Njihovo korišćenje može zahtevati posebnu licencu ili plaćeni pristup. Razlikuju se od dnevnih istorijskih cena.

---

## 9. Kratko poređenje pojmova koji se često mešaju

### Instrument, ISIN, listing, ticker, berza i broker

- **Instrument** je proizvod koji se prati ili kupuje, na primer određeni ETF.
- **ISIN** je međunarodni identifikator tog instrumenta.
- **Listing** je njegovo konkretno uvrštenje na određenoj berzi.
- **Ticker** je oznaka pod kojom se taj listing prikazuje na berzi.
- **Berza** organizuje tržište na kojem se trguje.
- **Broker** omogućava investitoru pristup tržištu i posreduje u transakciji.

### NAV, closing cena i Bid/Ask

- **NAV** je obračunska neto vrednost imovine fonda po jedinici.
- **Closing cena** je završna tržišna cena instrumenta za određeni trgovački dan.
- **Bid** je kupovna ponuda, a **Ask** prodajna ponuda.
- Ovi podaci nisu međusobno zamenljivi i ne predstavljaju isti način vrednovanja.

### Valuta trgovanja, osnovna valuta i valutni efekat

- **Valuta trgovanja** je valuta konkretnog listing-a ili tržišnog para.
- **Osnovna valuta portfolija** je valuta u kojoj aplikacija prikazuje ukupne vrednosti i rezultate.
- **Valutni efekat** je uticaj promene kursa između tih valuta na rezultat izražen u osnovnoj valuti.

### Spread, provizija i valutna naknada

- **Spread** je razlika između Ask i Bid cene.
- **Provizija** je naknada koju broker naplaćuje za transakciju.
- **FX naknada** je trošak konverzije jedne valute u drugu.
- To su različite vrste troškova i ne treba ih poistovećivati.

### ROI, XIRR i TWR

- **ROI** poredi dobitak/gubitak sa uloženim iznosom, ali sam po sebi ne opisuje koliko dugo je novac bio investiran.
- **XIRR** uzima u obzir iznose i tačne datume novčanih tokova.
- **TWR** uklanja uticaj uplata i isplata kako bi se merila performansa same investicije kroz vreme.
