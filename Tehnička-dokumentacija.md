# Specifikacija korisničkih zahtjeva

## Uvod

### Svrha analize

Svrha “Software Requirements Specification” dokumenta je definirati i opisati korisničke zahtjeve koji su potrebni za razvoj samog sustava upravljanja gradskim prijevozom putnika. Dokument također ima za cilj definirati i opisati sve funkcionalne i nefunkcionalne zahtjeve korisnika, koji će se uveliko koristiti tijekom razvoja programskog rješenja, kako bi sam razvoj programskog rješenja bio što uspješniji. 

SRS dokument namijenjen je timu programskih inženjera koji će putem definiranih smjernica razvijati programsko rješenje, kao i svim drugim dionicima koji će upotrebljavati kreirano programsko rješenje. Drugi dionici koji bi trebali čitati i razumjeti SRS dokument su:

1. Korisnici sustava,
1. Menadžeri projekta,
1. Dionici tvrtke “Gradski autobusi Varaždin”.

### Opseg specifikacije

Sama problemska domena kojom se rješenje bavi opisuje digitalnu platformu (programsko rješenje) koja bi zamijenila postojeće papirnate sustave unutar poslovanja, koji se koristi za praćenje i vođenje evidencije vezane uz vozila, stranica, te samog voznog reda. Samo programsko rješenje namijenjeno je unapređenju poslovnih procesa tvrtke “Gradski autobusi Varaždin”, u obliku provođenja navedene digitalizacije. Samo programsko rješenje omogućit će zaposlenicima digitalizaciju poslovnih procesa.

Programsko rješenje upotrebljavat će se unutar navedene tvrtke “Gradski autobusi Varaždin” od strane zaposlenika tvrtke koji su zaduženi za provođenje definiranih poslovnih procesa kao što su : praćenje gradskog prijevoza, planiranje i upravljanje. Programsko rješenje također će se sastojati i od korisničkog sučelja koje će omogućiti korisnicima programskog rješenja pristup potrebnim informacijama, te definiranim uputstvima. 

Buduće programsko rješenje nazivat će se “e-Bus”. Naziv je odabran kako bi se naglasila provedena digitalizacija na temelju postojećih poslovnih procesa.

Programsko rješenje “e-Bus” je potpuno novo rješenje, koje će u velikoj većini zamijeniti papirnate sustave vođenja poslovanja, te definiranih poslovnih procesa.
Funkcionalnost programskog rješenja bit će podijeljena na dva dijela : funkcionalnosti vezane uz zaposlenike i funkcionalnosti koji su vezani uz korisnike programskog rješenja. Funkcionalnosti vezane uz zaposlenike su sljedeće : 

1. Definirane i uređivanje voznog parka,
1. Definiranje i uređivanje autobusnih stanica,
1. Definirane i uređivanje voznih linija,
1. Definiranje i uređivanje voznih redova,
1. Prikaz trenutne pozicije vozila (na razini stanice),
1. Strukturirani ispis potrebnih informacija,
1. Praćenje broja putnika u autobusu.

Funkcionalnosti vezane uz korisnike programskog rješenja “e-Bus” su sljedeće : 

1. Jasniji prikaz voznih linija,
1. Praćenje, odnosno prikaz vremena do dolaska sljedećeg autobusa,
1. Prikaz dodatnih / detaljnijih informacija vezanih uz linije (fokus na umirovljenicima),
1. Mogućnost kupnje karte putem kioska na autobusnoj stanici, 
1. Automatizirano očitavanje karata prilikom ulaska u bus.

Programsko rješenje “e-Bus” neće omogućiti izvršavanje sljedećih aktivnosti : 

1. Praćenje demografije putnika.

Provedbom navedenog programskog rješenja očekujemo da će programsko rješenje donijeti sljedeće:

1. Povećanje učinkovitosti i točnosti poslovnih procesa,
1. Poboljšano iskustvo putnika,
1. Smanjenje vremena potrebnog za kupnju karata
1. Smanjenje vremena potrebnog za ukrcavanje putnika,
1. Bolje praćenje i upravljanje voznim linijama.

### Definicije, akrnomi i skraćenice

U ovome dijelu prikazane su definicije, akronimi i skraćenice koje se javljaju unutar SRS dokumenta. Uz njihov popis, također je moguće vidjeti i njihov značaj. Definicije, akronimi i skraćenice koje se javljaju unutar SRS dokumenta su sljedeći :

* e-Bus - naziv programskog rješenja za digitalizaciju poslovanja,
* API - programsko sučelje za aplikacije (application programming interface), koristi se za strukturirani prijenos podataka između softverskih aplikacija,
* GPS - globalni položajni sustav (Global Positioning System) je satelitski radio navigacijski sustav za određivanje položaja na Zemlji,
* QR Code - dvodimenzionalni kod (Quick Response), tip je matričnog bar-koda koji omogućava brzu čitljivost i pohranu velike količine podataka,
* Payment gateway - sustav sigurne online autorizacije i naplate kreditnih i debitnih kartica,
* GDPR - opća uredba o zaštiti podataka (General Data Protection Regulation), regulira zaštitu podataka i privatnost osoba unutar Europske unije,
* Cyber napadi - pokušaji izmjene svojstva računala na nedopušten način,
* fz_z01 - prikaz oznake za prvi funkcionalni zahtjev koji se odnosi na zaposlenike tvrtke,
* fz_k01 - prikaz oznake za prvi funkcionalni zahtjev koji se odnosi na korisnike programskog rješenja.

### Reference

/

### Struktura dokumenta

Ostatak SRS dokumenta definira i detaljnije opisuje programsko rješenje “e-Bus”  koji je namijenjen za provedbu digitalizacije poslovanja postojeće tvrtke “Gradski autobusi Varaždin”. Sam SRS dokument također sadrži općeniti opis programskog rješenja koji se sastoji od sljedećih elemenata : 

1. Perspektiva proizvoda,
1. Funkcije proizvoda,
1. Karakteristike korisnika,
1. Ograničenja,
1. Pretpostavke i ovisnost,
1. Ostalo.

SRS dokument također sadrži i opis funkcionalnih zahtjeva, gdje se sam opis funkcionalnih zahtjeva sastoji se od sljedećih elemenata : 

1. Definiranje funkcionalnih zahtjeva programskog rješenja,
1. Opis dinamike realizacije zahtjeva.

Uz funkcionalne zahtjeve, SRS dokument također sadrži i opise nefunkcionalnih zahtjeva. Opis nefunkcionalnih zahtjeva sastoji se od sljedećih elemenata : 

1. Izgled softvera (programskog rješenja),
1. Upotrebljivost softvera,
1. Performanse softvera,
1. Izvođenje softvera i okruženja,
1. Sigurnost i privatnost.

SRS dokument također će se sastojati od skica zaslona kako bi se što efikasnije vizualizirale značajke interakcije između krajnjeg korisnika i softverskog rješenja kroz skice zaslona.

## Općeniti opis

### Perspektiva proizvoda

Programsko rješenje “e-Bus” predstavlja se kao vrlo važan dio digitalne transformacije poslovanja tvrtke “Gradski autobusi Varaždin”. Programsko rješenje “e-Bus” bit će definiran kao neovisan, zaseban sustav. Iako će programsko rješenje “e-Bus” biti neovisan sustav, on će biti integriran s postojećim sustavima tvrtke, odnosno postojećom bazom podataka unutar koje se nalaze informacije vezane uz vozni park, te autobusnim linijama. Također, samo programsko rješenje “e-Bus” koristit će vanjske servise i API-je koji će biti zaduženi za praćenje lokacije autobusa, te ažuriranje potrebnih informacija o voznom redu korisnicima. Provedbom neovisnog programskog rješenja , omogućit će se jednostavnije, te efikasnije održavanje i nadogradnja navedenog sustava (programskog rješenja “e-Bus”).

Programsko rješenje “e-Bus” ključan je element provedbe digitalizacije postojećih poslovnih procesa, koji se većinski temelje na “papirnatom” načinu provođenja poslovnih procesa. Programsko rješenje “e-Bus” omogućit će svojim zaposlenicima definiranje i upravljanje voznim parkom tvrtke, stanicama, linijama, te samim voznim redom tako da će se novo programsko rješenje integrirati s postojećim “papirnatim” načinom poslovanja. Ovim načinom integracije, programsko rješenje “e-Bus” omogućit će povećanje učinkovitosti i efikasnosti poslovanja tvrtke. 

Samim time, programsko rješenje “e-Bus” upotrebljavat će određene vanjske sustave kako bi se postigla željena funkcionalnost samog sustava. Programsko rješenje “e-Bus” sastojat će se od sljedećih vanjskih sustava : 

Baza podataka,
Vanjski servisi i API-ji,
Hardver i komunikacijske tehnologije.

Programsko rješenje “e-Bus” koristit će relacijsku bazu podataka koja će se koristiti za pohranu informacija o voznom parku, stanicama, linijama i voznom redu. Za praćenje lokacije autobusa (ovisno o prijeđenoj stanici), te ažuriranje informacija o voznom redu (vrijeme čekanja), samo programsko rješenje koristit će vanjske servise i API-je (MireoFleet, Cloud Nadzor ili Raptor fleet). Navedeni servisi pružaju GPS sustav za praćenje lokacije autobusa u stvarnome vremenu, te povećanje efikasnosti samog voznog parka. Komunikacija između kupljene karte s čitačem karata (fizički uređaj) koji će se nalaziti na ulazu svakoga autobusa bit će omogućena putem QR code tehnologije. Također, prodaja samih karata putem kioska, uz gotovinsko plaćanje sadrži i kartično plaćanje. Kako bi se što efikasnije i sigurnije provelo kartično plaćanje, koristit će se određeni “payment gateway” sustavi kao što su : PayPal, CorvusPay ili WSpay.

Programsko rješenje “e-Bus” predstavlja novo programsko rješenje koje će se provesti kao zamjena za postojeći “papirnati” sustav provođenja poslovnih procesa tvrtke. Provođenje digitalne transformacije omogućit će unaprjeđenje postojećih poslovnih procesa, te pružati kvalitetniji oblik usluge putnicima. 

### Funkcije proizvoda

Programsko rješenje “e-Bus” treba obavljati određene glavne funkcije. Funkcije koje su vezane uz samo poslovanje, odnosno funkcije koje će upotrebljavati zaposlenici tvrtke su sljedeće : 

1. Upravljanje vozilima i autobusnim stanicama,
1. Definiranje voznih linija i voznog reda,
1. Praćenje lokacije vozila,
1. Strukturirani ispis informacija,
1. Praćenje broja putnika u autobusu.

Glavne funkcije koje će upotrebljavati korisnici programskog rješenja “e-Bus” su sljedeće : 

1. Prikaz autobusnih linija i voznog reda,
1. Praćenje, prikaz vremena do sljedećeg autobusa
1. Prikaz dodatnih informacija za putnike (fokus na umirovljenicima),
1. Sustav za kupovinu karata,
1. Funkcija za očitavanje karata.

Funkcija upravljanja vozilima i autobusnim stanicama omogućava definiranje i upravljanje svim vozilima koji su dio voznog parka tvrtke, kao i definiranje i administraciju autobusnih stanica putem digitalnog sučelja.

Funkcija definiranja voznih linija i voznog reda pruža alate da definiranje (određivanje) potrebnih voznih linija i utvrđivanje voznog reda za svaku definiranu voznu liniju, s mogućnošću fleksibilne prilagodbe ovisno o potrebama tvrtke. Funkcija također omogućuje i alate za ažuriranje (uređivanje) postojećih linija ili voznih redova.

Funkcija praćenja lokacije vozila omogućuje praćenje lokacije svakog autobusa voznog parka tvrtke u stvarnome vremenu. Samo praćenje bit će definirano na razini stanice, odnosno prikazat će se mjesto (stanica) na kojoj je autobus bio prethodno. Također će se prikazati u koje vrijeme je autobus otišao sa stanice. 

Funkcija koja je vezana uz strukturirani ispis informacija pruža mogućnost generiranja izvještaja na temelju podataka i informacija poslovanja koji se koriste za potrebe sastanaka i provođenje “papirnate” administracije.

Funkcija za praćenje putnika u autobusu omogućuje praćenje putnika koji koriste uslugu prijevoza. Samo praćenje putnika koristi se u svrhu mogućeg poboljšanja usluge. 

Funkcija za prikaz autobusnih linija i voznog reda omogućuje, odnosno pruža jasan prikaz svih autobusnih linija i aktivnih voznih redova na autobusnim stanicama. Samim time olakšava se donošenje odluka od strane putnika.

Funkcija za praćenje, odnosno prikaz vremena do sljedećeg autobusa omogućuje korisnicima jasan uvid koliko dugo je potrebno čekati kako bi došao sljedeći autobus. Samim time korisnicima se pruža bitna informacija, s pomoću koje mogu jednostavnije donositi odluke.

Funkcija za prikaz informacija putnicima omogućuje, odnosno pruža svojim korisnicima informacije o dostupnim autobusnim linijama, presjedanjima, te procjenu vremena putovanja, sa vremenom kada bi autobus trebao stići na određenu stanicu. Sama funkcija posebno bi bila prilagođena umirovljenicima. 

Funkcija za kupovina karata omogućuje putnicima kupovinu karata putem kioska na autobusnim stanicama. Tijekom kupnje karata, korisnici mogu odabrati, odnosno unijeti informacije potrebne za validaciju same karte.

Funkcija za očitavanje karata omogućuje putnicima da svoju kupljenu kartu očitaju s pomoću postavljenog čitača karata na ulazu u autobus radi ubrzanja procesa ukrcavanja.

### Karakteristike korisnika

Programsko rješenje “e-Bus” će imati različite grupe korisnika. Grupe korisnika razlikuju se ovisno o samim karakteristikama korisnika, te njihovim potrebama. Glavne grupe korisnika programskog rješenja uključuju:

1. Radno aktivni i ostali korisnici,
1. Korisnici u sustavu obrazovanja,
1. Umirovljenici,
1. Administratori sustava.

Radno aktivni i ostali korisnici prijevoza imaju različitu razinu obrazovanja, ovisno o radnome mjestu. Iskustvo uporabe javnog prijevoza smatra se da je visoka (javnim prijevozom putuje poveći dio radno aktivnih korisnika). Sama računalna pismenost radno aktivnih i ostalih korisnika ovisi o potrebama posla, ali se očekuje osnovno poznavanje korištenja određene vrste informacijske tehnologije. Učestalost korištenja programskog rješenja je različito (od svakodnevnih korisnika, do povremenih korisnika). Radno aktivni i ostali korisnici imat će pristup svim korisničkim funkcijama, koji će im pomoći prilikom donošenja odluka, te povećati njihovo zadovoljstvo prilikom korištenja javnog prijevoza. 

Korisnici u sustavu obrazovanja imaju različitu razinu obrazovanja (od osnovnoškolaca do polaznika fakultetskih ustanova). Iskustvo uporabe javnog prijevoza smatra se da je vrlo visoka (javni prijevoz koristi velik dio korisnika u sustavu obrazovanja, kojima je javni prijevoz jedan od bitnijih načina putovanja do obrazovnih ustanova). Računalna pismenost korisnika u sustavu obrazovanja varira, ali se očekuje osnovno poznavanje korištenja aplikacija na pametnim telefonima ili računalima (osnovnoškolci), sve do naprednog razumijevanja računalnih sustava. Učestalost korištenja programskog rješenja je različito (od svakodnevnih putnika do povremenih korisnika). Korisnici u sustavu obrazovanja imat će pristup svim korisničkim funkcijama, koji će im pomoći prilikom donošenja odluka, te povećati njihovo zadovoljstvo prilikom korištenja javnog prijevoza. 

Učestali korisnici, odnosno umirovljenici imaju različitu razinu obrazovanja (ovisi o prethodnom radnom mjestu pojedinaca). Iskustvo uporabe javnog prijevoza smatra se da je visoka (javni prijevoz koristi velik dio umirovljenika za prijevoz do državnih i javnih ustanova u sustavu grada). Računalna pismenost umirovljenika varira, ali se očekuje vrlo slabo razumijevanje računalnih sustava, sve do osnovnih poznavanja korištenja aplikacija. Učestalost korištenja programskog rješenja je različito (od svakodnevnih putnika do povremenih korisnika). Korisnici, odnosno umirovljenici imat će pristup svim korisničkim funkcijama, koji će im pomoći prilikom donošenja odluka, te povećati njihovo zadovoljstvo prilikom korištenja javnog prijevoza. 

Administratori sustava obično imaju višu razinu obrazovanja (tehničko ili informatičko obrazovanje). Iskustvo uporabe javnog prijevoza također može varirati ovisno o pojedinim korisnicima. Računalna pismenost administratora sustava je visoka, obuhvaća napredno razumijevanje računalnih sustava i aplikacija. Učestalost korištenja programskog rješenja je redovita (provođenje administracije i održavanje sustava). Administratori sustava imat će pristup administratorskim ovlastima za konfiguraciju i upravljanje sustavom. 

Razlike u karakteristikama korisnika ovise o njihovim ulogama, te potrebama za korištenje programskog rješenja “e-Bus”. Ova raznolikost omogućava prilagodbu sučelja i funkcionalnosti kako bi se osiguralo korisničko prihvatljivo iskustvo za sve putnike.

### Ograničenja

Prilikom razvoja programskog rješenja “e-Bus” za upravljanje gradskim prijevozom putnika, postoje određena zakonska i druga ograničenja koje je potrebno uzeti u obzir. Ograničenja koja je potrebno uzeti u obzir su sljedeća : 

1. Zakonski propisi i regulative,
1. Hardverska ograničenja,
1. Prilagodba postojećem sustavu,
1. Sigurnost programskog rješenja,
1. Zahtjevi za pouzdanošću programskog rješenja.

Zakonski propisi i regulative definiranu su kako bi se osigurala usklađenost s zakonskim propisima o zaštiti podataka (GDPR). Samu usklađenost potrebno je provesti prilikom prikupljanja, obrade i pohrane podataka o putnicima i njihovim putovanjima. Također je potrebno poštovati sigurnosne politike i regulative prilikom prikazivanja informacija o voznom redu i lokacijama autobusa. 

Tijekom implementacija određenog sustava (API-a) za praćenje lokacije autobusa, potrebno je uzeti u obzir određeno ograničenje hardvera kao što je baterijski vijek trajanja korištenog uređaja, te memorijske i procesorske snage samog uređaja. Isto tako navedena ograničenja također je potrebno uzeti u obzir prilikom implementacije uređaja za očitavanje karata koji se nalaze na ulazu u autobus. Kioski koji će se nalazi na autobusnoj stanici trebaju biti dizajnirani s obzirom na tehničke specifikacije, te mogućnosti koje određeno područje pruža za provedbu samog programskog rješenja “e-Bus”. 

Tijekom implementacije programskog rješenja “e-Bus”, potrebno je uskladiti novo digitalno rješenje s postojećim sustavom gradskog prijevoza, odnosno “papirnatim” načinom poslovanja, kako bi se osigurala kompatibilnost i integracija podataka. 

Budući da programsko rješenje upravlja privatnim informacijama poput lokacija autobusa, te podataka o samim putnicima, potrebno je osigurati određeni (visoki) stupanj sigurnosti kako bi se spriječilo curenje podataka i neovlašteni pristup istima. 

Kako bi zahtjevi za pouzdanošću programskog rješenja bili uspješni, potrebno je primijeniti određene prakse, standarde i alate za modeliranje, programiranje i testiranje programskog rješenja. Samim time osigurava se stabilnosti i pouzdanost sustava. Također je potrebno osigurati da sustav može podnijeti visoka opterećenja tijekom razdoblja visokog prometa putnika. 

### Pretpostavke i ovisnost

Prilikom razvoja programskog rješenja “e-Bus” koji će se koristiti za upravljanje gradskim prijevozom putnika, pojavljuju se određene pretpostavke, te definirana pitanja koja uveliko mogu utjecati na zahtjeve koji su navedeni u ovome SRS dokumentu. Pretpostavke i pitanja koja se pojavljuju su sljedeća : 

1. Promjena zakonske regulative,
1. Pružanje tehničke podrške,
1. Dostupnost podataka o lokaciji,
1. Prihvaćanje programskog rješenja od strane zaposlenika,
1. Prihvaćanje programskog rješenja od strane korisnika,
1. Evidencija putnika,
1. Integracija s postojećim sustavom. 

Svaka zakonska i propisna regulativa koja se koristi u reguliranju područja gradskog prijevoza, te uporabu privatnim (osobnim) informacijama sklona je promjenama. Potrebno je osigurati suradnju s regulatornim tijelima kako bi se osiguralo da programsko rješenje ostane u skladu s propisanim zakonskim i propisanim regulativama. 

Samo programsko rješenje ovisi o stabilnosti hardverskih i softverskih platformi koji uključuju elektroenergetsku infrastrukturu, optičku infrastrukturu, te infrastrukturu ostalih pružatelja usluga. Potrebno je osigurati kontinuiranu podršku navedenih sustava (infrastruktura) kako bi se osigurala nesmetana funkcionalnost programskog rješenja “e-Bus”.

Programsko rješenje “e-Bus” uveliko ovisi u pouzdanosti GPS tehnologije (upotrebljenog API-a) za praćenje vozila, kako bi se osigurala točnost prilikom određivanja lokacije vozila u stvarnome vremenu. Problemi ili promjene koje su vezano uz upotrebu GPS sustava mogu utjecati na preciznost prikaza lokacije. 

Pretpostavlja se da će zaposlenici tvrtke biti spremni prihvatiti novo programsko rješenje. koje uvodi digitalizaciju trenutačnih poslovnih procesa koji se vode na “papiru”. Potrebno je zaposlenicima pružiti odgovarajuću obuku i podršku kako bi se olakšao prijelaz na novo programsko rješenje.

Potrebno je uzeti u obzir uspješnost prihvaćanja novog programskog rješenja od strane korisnika, posebice starijih poput umirovljenika. Potrebno je definirati jednostavno sučelje koje će biti prilagođeno svim (tako i starijim korisnicima), te pružiti potrebnu podršku kako bi se olakšalo korištenje samoga sustava.  

Jedno od glavnih pitanja je na koji način je najučinkovitije evidentirani izlazak putnika iz autobusa, nakon što je putnik prethodno učitao kartu prilikom ulaska. Potrebno je razmotriti različite tehnološke pristupe, te pronaći optimalno rješenje za preciznu evidenciju putnika, bez ometanja samih putnika prilikom putovanja. 

Samo programsko rješenje “e-Bus” uveliko ovisi o uspješnoj integraciji s postojećim “papirnatim” načinom vođenja poslovanja, kako bi se kasnije osigurala jednostavna i glatka razmjena podataka između različitih komponenata i korisnika sustava.

### Ostalo

Uzimajući u obzir korisničke zahtjeve koji su vezani uz programsko rješenje “e-Bus” za upravljanje gradskim prijevozom putnika, postoji i određeni dodatni aspekti na koje je potrebno obratiti pažnju. Neki od tih zahtjeva su : 

1. Održavanje korisničke podrške,
1. Održavanje kvalitete podataka,
1. Skalabilnost sustava,
1. Sigurnost podataka,
1. Redovito ažuriranje sustava.

Održavanje korisničke podrške vrlo je bitan element samog programskog rješenja, kako bi se svim korisnicima pružala pomoć u slučaju poteškoća s korištenjem programskog rješenja “e-Bus”. Održavanje korisničke podrške također obuhvaća i pitanja korisnika vezana uz uslugu prijevoza.

Održavanje kvalitete podataka također je jedan od bitnijih elemenata kako bi se osigurala visoka kvaliteta podatka koji su navedeni unutar sustava, odnosno programskog rješenja. Podaci unutar programskog rješenja obuhvaćaju informacije o voznom redu, lokaciji autobusa i dostupnim linijama. 

Skalabilnost sustava također je važan element, zbog toga što je potrebno osigurati da sustav bude skalabilan ovisno o rastućem broju putnika. Samim time programsko rješenje mora biti sposoban nositi se s porastom putnika koji koriste uslugu prijevoza.

Samo programsko rješenje zahtjeva redovita ažuriranja kako bi se osigurala funkcionalnost, sigurnost podataka, te sukladnost s novim tehnologijama ili propisanim zakonskim regulativama.