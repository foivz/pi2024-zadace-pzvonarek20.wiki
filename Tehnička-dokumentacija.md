# Specifikacija korisničkih zahtjeva

## Uvod

### Svrha analize

Svrha “Software Requirements Specification” dokumenta je definirati i opisati korisničke zahtjeve koji su potrebni za razvoj samog sustava upravljanja gradskim prijevozom putnika. Dokument također ima za cilj definirati i opisati sve funkcionalne i nefunkcionalne zahtjeve korisnika, koji će se uveliko koristiti tijekom razvoja programskog rješenja, kako bi sam razvoj programskog rješenja bio što uspješniji. 

SRS dokument namijenjen je timu programskih inženjera koji će putem definiranih smjernica razvijati programsko rješenje, kao i svim drugim dionicima koji će upotrebljavati kreirano programsko rješenje. Drugi dionici koji bi trebali čitati i razumjeti SRS dokument su:

1. Korisnici sustava,
1. Menadžeri projekta,
1. Dionici tvrtke “Gradski autobusi Varaždin”.

### Opseg specifikacije

Sama problemska domena kojom se rješenje bavi opisuje digitalnu platformu koja bi zamijenila postojeći papirnati način vođenja poslovanja, koji se koristi za praćenje i vođenje evidencije vezane uz vozila, stranica, te samog voznog reda. Samo programsko rješenje namijenjeno je unapređenju poslovnih procesa tvrtke “Gradski autobusi Varaždin”, u obliku provođenja navedene digitalizacije. Samo programsko rješenje omogućit će zaposlenicima digitalizaciju poslovnih procesa.

Programsko rješenje upotrebljavat će se unutar navedene tvrtke “Gradski autobusi Varaždin” od strane zaposlenika tvrtke koji su zaduženi za provođenje definiranih poslovnih procesa kao što su : praćenje gradskog prijevoza, planiranje i upravljanje. Programsko rješenje također će se sastojati i od korisničkog sučelja koje će omogućiti korisnicima programskog rješenja pristup potrebnim informacijama, te definiranim uputstvima. 

Buduće programsko rješenje nazivat će se “e-Bus”. Naziv je odabran kako bi se naglasila provedena digitalizacija na temelju postojećih poslovnih procesa.

Programsko rješenje “e-Bus” je potpuno novo rješenje, koje će u velikoj većini zamijeniti papirnate sustave vođenja poslovanja, te definiranih poslovnih procesa.
Funkcionalnost programskog rješenja bit će podijeljena na dva dijela : funkcionalnosti vezane uz zaposlenike i funkcionalnosti koji su vezani uz korisnike programskog rješenja. Funkcionalnosti vezane uz zaposlenike su sljedeće : 

1. Ograničenje pristupa programskog rješenju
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

1. Povećanje učinkovitosti i točnosti provođenja poslovnih procesa,
1. Poboljšano iskustvo putnika,
1. Smanjenje vremena potrebnog za kupnju karata
1. Smanjenje vremena potrebnog za ukrcavanje putnika,
1. Bolje praćenje i upravljanje voznim linijama.

### Definicije, akrnomi i skraćenice

U ovome dijelu prikazane su definicije, akronimi i skraćenice koje se javljaju unutar SRS dokumenta. Uz njihov popis, također je moguće vidjeti i njihov značaj. Definicije, akronimi i skraćenice koje se javljaju unutar SRS dokumenta su sljedeći :

* e-Bus - naziv programskog rješenja za digitalizaciju poslovanja.
* API - programsko sučelje za aplikacije (application programming interface), koristi se za strukturirani prijenos podataka između softverskih aplikacija.
* GPS - globalni položajni sustav (Global Positioning System) je satelitski radio navigacijski sustav za određivanje položaja na Zemlji.
* QR Code - dvodimenzionalni kod (Quick Response), tip je matričnog bar-koda koji omogućava brzu čitljivost i pohranu velike količine podataka.
* Payment Gateway - sustav sigurne online autorizacije i naplate kreditnih i debitnih kartica.
* GDPR - opća uredba o zaštiti podataka (General Data Protection Regulation), regulira zaštitu podataka i privatnost osoba unutar Europske unije.
* Cyberattack - pokušaji izmjene svojstva računala na nedopušten način.
* fz_z01 - prikaz oznake za prvi funkcionalni zahtjev koji se odnosi na zaposlenike tvrtke.
* fz_k01 - prikaz oznake za prvi funkcionalni zahtjev koji se odnosi na korisnike programskog rješenja.
* Wireframe - prikaz skice zaslona programskog rješenja.
* MockFlow - aplikacije za izradu skice zaslona.

### Reference

Korišteni dokumenti, web stranice, standardi i druge specifikacije koji se koriste unutar SRS dokumenta, referencirani su definiranim stilom. Same reference moguće je vidjeti ispod: 

* International Business Machines [IBM] (bez dat.). What is an application programming interface (API)?. Preuzeto 15.03.2024. s https://www.ibm.com/topics/api

* MireoFleet [MF] (2024.). Sustav za GPS praćenje vozila i radnih strojeva. Preuzeto 13.03.2024. s https://www.mireofleet.com/

* Hayes, A. (2024). Quick Response (QR) Code: Definition and How QR Codes Work. Preuzeto 14.03.2024. s https://www.investopedia.com/terms/q/quick-response-qr-code.asp

* Hrvatski Telekom [HT] (2024.). Sigurna naplata karticama u vašoj e-trgovini. Preuzeto 15.03.2024. s https://www.hrvatskitelekom.hr/poslovni/ict/payway?gad_source=1&gclid=CjwKCAjw48-vBhBbEiwAzqrZVN8WWffYs70Wl5JLIeeImyLCBOxDcEpL5pf-UlEB05sUtwfeAI8e5BoCSxsQAvD_BwE

* Vlada Republike Hrvatske [VRH] (2024.). Opća uredba o zaštiti podataka (GDPR). Preuzeto 15.03.2024. s https://gov.hr/hr/sto-je-opca-uredba-o-zastiti-podataka-eng-general-data-protection-regulation-gdpr/1868?lang=hr

* MockFlow [MF] (2024.). Super easy wireframing tool. Preuzeto 15.03.2024. s https://mockflow.com/ 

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

Samim time, programsko rješenje “e-Bus” upotrebljavat će određene vanjske sustave kako bi se postigla željena funkcionalnost. Programsko rješenje “e-Bus” sastojat će se od sljedećih vanjskih sustava : 

1. Baza podataka,
1. Vanjski servisi i API-ji,
1. Hardver i komunikacijske tehnologije.

Programsko rješenje “e-Bus” koristit će relacijsku bazu podataka koja će se koristiti za pohranu informacija o voznom parku, stanicama, linijama i voznom redu. Za praćenje lokacije autobusa (ovisno o prijeđenoj stanici), te ažuriranje informacija o voznom redu (vrijeme čekanja), samo programsko rješenje koristit će vanjske servise i API-je (MireoFleet, Cloud Nadzor ili Raptor fleet). Navedeni servisi pružaju GPS sustav za praćenje lokacije autobusa u stvarnome vremenu, te povećanje efikasnosti samog voznog parka. Komunikacija između kupljene karte s čitačem karata (fizički uređaj) koji će se nalaziti na ulazu svakoga autobusa bit će omogućena putem QR code tehnologije. Također, prodaja samih karata putem kioska, uz gotovinsko plaćanje sadrži i kartično plaćanje. Kako bi se što efikasnije i sigurnije provelo kartično plaćanje, koristit će se određeni “payment gateway” sustavi kao što su : PayPal, CorvusPay ili WSpay.

Programsko rješenje “e-Bus” predstavlja novo programsko rješenje koje će se provesti kao zamjena za postojeći “papirnati” sustav provođenja poslovnih procesa tvrtke. Provođenje digitalne transformacije omogućit će unaprjeđenje postojećih poslovnih procesa, te pružati kvalitetniji oblik usluge putnicima. 

### Funkcije proizvoda

Programsko rješenje “e-Bus” treba obavljati glavne definirane funkcije. Funkcije koje su vezane uz samo provođenje poslovnih procesa, odnosno funkcije koje će upotrebljavati zaposlenici tvrtke putem korisničkog sučelja su sljedeće : 

1. Ograničavanje pristupa programskom rješenju
1. Definiranje i upravljanje vozilima i autobusnim stanicama,
1. Definiranje i upravljanje voznih linija i voznog reda,
1. Praćenje lokacije vozila,
1. Strukturirani ispis informacija,
1. Praćenje broja putnika u autobusu.

Glavne funkcije koje će upotrebljavati korisnici (putnici) programskog rješenja “e-Bus” su sljedeće : 

1. Prikaz autobusnih linija i voznog reda,
1. Praćenje, prikaz vremena do sljedećeg autobusa
1. Prikaz dodatnih informacija za putnike (fokus na umirovljenicima),
1. Sustav za kupovinu karata,
1. Funkcija za automatizirano očitavanje karata.

Funkcija ograničavanja pristupa programskom rješenju omogućuje provedbu procesa kontrole zaposlenika, kako bi se odredila prava pristupa resursima koje zaposlenici mogu koristiti unutar programskog rješenja.

Funkcija upravljanja vozilima i autobusnim stanicama omogućava definiranje i upravljanje svim vozilima koji su dio voznog parka tvrtke, kao i definiranje i administraciju autobusnih stanica putem digitalnog sučelja.

Funkcija definiranja voznih linija i voznog reda pruža alate da definiranje (određivanje) potrebnih voznih linija i utvrđivanje voznog reda za svaku definiranu voznu liniju, s mogućnošću fleksibilne prilagodbe ovisno o potrebama tvrtke. Funkcija također omogućuje i alate za ažuriranje (uređivanje) postojećih linija ili voznih redova.

Funkcija praćenja lokacije vozila omogućuje praćenje lokacije svakog autobusa voznog parka tvrtke u stvarnome vremenu. Samo praćenje bit će definirano na razini stanice, odnosno prikazat će se mjesto (stanica) na kojoj je autobus bio prethodno. 

Funkcija koja je vezana uz strukturirani ispis informacija pruža mogućnost generiranja izvještaja na temelju podataka i informacija poslovanja koji se koriste za potrebe sastanaka i provođenje “papirnate” administracije.

Funkcija za praćenje putnika u autobusu omogućuje praćenje putnika koji koriste uslugu prijevoza. Samo praćenje putnika koristi se u svrhu mogućeg poboljšanja usluge. 

Funkcija za prikaz autobusnih linija i voznih redova omogućuje, odnosno pruža jasan prikaz svih autobusnih linija i aktivnih voznih redova na autobusnim stanicama. Samim time olakšava se donošenje odluka od strane putnika.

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

Učestali korisnici, odnosno umirovljenici imaju različitu razinu obrazovanja (ovisi o prethodnom radnom mjestu pojedinaca). Iskustvo uporabe javnog prijevoza smatra se da je visoka (javni prijevoz koristi velik dio umirovljenika za prijevoz do državnih i javnih ustanova grada). Računalna pismenost umirovljenika varira, ali se očekuje vrlo slabo razumijevanje računalnih sustava, sve do osnovnih poznavanja korištenja aplikacija. Učestalost korištenja programskog rješenja je različito (od svakodnevnih putnika do povremenih korisnika). Korisnici, odnosno umirovljenici imat će pristup svim korisničkim funkcijama, koji će im pomoći prilikom donošenja odluka, te povećati njihovo zadovoljstvo prilikom korištenja javnog prijevoza. 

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

Održavanje kvalitete i ispravnosti prikazanih podataka također je jedan od bitnijih elemenata programskog rješenja "e-Bus". Podaci unutar programskog rješenja obuhvaćaju informacije o voznom redu, lokaciji autobusa i dostupnim linijama. 

Skalabilnost sustava također je važan element, zbog toga što je potrebno osigurati da sustav bude skalabilan ovisno o rastućem broju putnika. Samim time programsko rješenje mora biti sposoban nositi se s porastom putnika koji koriste uslugu prijevoza.

Samo programsko rješenje zahtjeva redovita ažuriranja kako bi se osigurala funkcionalnost, sigurnost podataka, te sukladnost s novim tehnologijama ili propisanim zakonskim regulativama.

## Funkcionalni zahtjevi

Funkcionalni zahtjevi potrebni su kako bi se definirale ključne funkcionalnosti programskog rješenja “e-Bus” koji se koristi za upravljanje gradskim prijevozom putnika. Funkcionalni zahtjevi za provedbu programskog rješenja su sljedeći : 

Identifikator| fz_z01
-|-
Zahtjev| Sustav će omogućiti pristup samo autentificiranim zaposlenicima.
Obrazloženje| Programsko rješenje "e-Bus" mora ograničiti pristup osjetljivim podacima sustava. Samo ovlašteni zaposlenici imaju mogućnost pristupa funkcionalnostima programskog rješenja, pomoću kojih se provode poslovni procesi. 
Način provjere| Upisom ispravnih korisničkih podataka, sustav treba potvrditi uspješnu autentifikaciju, te omogućiti korisniku daljnji radu programskog rješenja. 
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 1.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za provedbu autentifikacije korisnika. 

[![fz_z01](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/d57bc04f-808e-4c83-ab0b-b9c21368c51c)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/d57bc04f-808e-4c83-ab0b-b9c21368c51c)

Identifikator| fz_z02
-|-
Zahtjev| Sustav će omogućiti definiranje vozila voznog parka gradskog prijevoza.
Obrazloženje| Definirana funkcionalnost omogućuje digitalno upravljanje i praćenje vozila voznoga parka, čime se povećava efikasnost organizacije parka, te pravilno raspoređivanje vozila na linijama. Omogućuje se korisnicima unos potrebnih informacija vezanih uz vozni park, sa mogućnosti brisanja i mijenjanja istih putem definiranih polja za unos. Zaposlenici imaju uvid u popis svih vozila voznoga parka, sa njihovim dodatnim informacijama. 
Način provjere| Provesti provjeru funkcionalnosti unosa, pregleda, i uređivanja informacija o vozilima koji su dio voznoga parka putem korisničkog sučelja programskog rješenja (sustava).
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 2.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za provedbu definiranja vozila voznog parka.

[![fz_z02](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/41ee58a2-c1c3-422d-a7b2-6393567e0001)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/41ee58a2-c1c3-422d-a7b2-6393567e0001)

Identifikator| fz_z03
-|-
Zahtjev| Sustav će omogućiti definiranje autobusnih stanica gradskog prijevoza.
Obrazloženje| Određivanje lokacija autobusnih stanica putem programskog rješenja “e-Bus” omogućava bolje i jednostavnije praćenje lokacija, samu organizaciju, te njihovo označavanje. Samim time putnicima se olakšava pronalaženje potrebnih stanica, te pruža potrebne i točne informacije pomoću kojih bi jednostavnije donosili odluke. Zaposlenicima se dodjeljuje mogućnost unosa, modifikacije i brisanje podataka koji su vezani uz određivanje autobusnih stanica. Unutar korisničkog sučelja nalaze se minimalna polja za unos kako bi se smanjio mogućnost nastanka grešaka. Zaposlenicima se pruža mogućnost prikaza svih autobusnih stanica.
Način provjere| Provesti provjeru funkcionalnosti unosa, pregleda, i izmjene autobusnih stanica unutar sustava “e-Bus” od strane zaposlenika. 
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 3.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za definiranje autobusnih stanica.

[![fz_z03](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/474e6270-93af-4908-b18a-741679a04986)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/474e6270-93af-4908-b18a-741679a04986)

Identifikator| fz_z04
-|-
Zahtjev| Sustav će omogućiti određivanje voznih linija gradskog prijevoza. 
Obrazloženje| Određivanje voznih linija putem programskog rješenja “e-Bus” omogućava efikasno planiranje autobusnih ruta, čime se postiže i potrebna razina organizacije. Samim time osigurava se točnije vrijeme dolaska autobusa na stanice, čime se postiže efikasnije upravljanje putničkim prijevozom. Zaposlenicima se dodjeljuje mogućnost unosa, modifikacije i brisanje podataka koji su vezani uz određivanje voznih linija gradskih prijevoza. Unutar korisničkog sučelja nalaze se minimalna polja za unos kako bi se smanjio mogućnost nastanka grešaka. Zaposlenicima se pruža mogućnost prikaza svih linija gradskog prijevoza. 
Način provjere| Provesti provjeru funkcionalnosti unosa, pregleda, i izmjene podataka vezanih uz određivanje voznih linija.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 4.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za određivanje voznih linija gradskog prijevoza.

[![fz_z04](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/a8d8723d-3664-40a6-af39-30976844aa99)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/a8d8723d-3664-40a6-af39-30976844aa99)

Identifikator| fz_z05
-|-
Zahtjev| Sustav će omogućiti određivanje voznih redova gradskog prijevoza. 
Obrazloženje| Određivanje voznih redova putem programskog rješenja “e-Bus” omogućava efikasno planiranje voznih redova, definiranih autobusnih ruta, čime se postiže i potrebna razina organizacije. Samim time osigurava se točnije vrijeme dolaska autobusa na stanice, čime se postiže efikasnije upravljanje putničkim prijevozom. Zaposlenicima se dodjeljuje mogućnost unosa, modifikacije i brisanje podataka koji su vezani uz određivanje voznih redova. Zaposlenicima se pruža mogućnost prikaza svih autobusnih stanica.
Način provjere| Provesti provjeru funkcionalnosti unosa, pregleda, te izmjene podataka vezanih uz određivanje voznih linija i voznih redova.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 5.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za određivanje voznih redova gradskog prijevoza.

[![fz_z05](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/8aae0df7-f309-4569-9ca8-c2c78e8232cf)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/8aae0df7-f309-4569-9ca8-c2c78e8232cf)

Identifikator| fz_z06
-|-
Zahtjev| Sustav će omogućiti praćenje trenutne lokacije autobusa u realnom vremenu.
Obrazloženje| Određivanje trenutne lokacije autobusa uveliko pomaže zaposlenicima tvrtke praćenje i upravljanje vozilima koji su dio voznoga parka. Također sama funkcionalnost upotpunit će sigurnosne i logističke potrebe tvrtke. Zaposlenici putem korisničkog sučelja imaju mogućnost prikaza prijeđenih autobusnih stanica, sa trenutnom lokacijom (posljednjom stanicom) gdje je autobus pristao. 
Način provjere| Provesti provjeru preciznosti određivanja lokacije autobusa na karti pomoću korisničkog sučelja.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument)

* Na slici ispod (slika 6.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za praćenje trenutne lokacije vozila.

[![fz_z06](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/55c9d9c0-1462-4d14-a0c5-9df59660a236)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/55c9d9c0-1462-4d14-a0c5-9df59660a236)

Identifikator| fz_z07
-|-
Zahtjev| Sustav će omogućiti izradu strukturiranih izvještaja. 
Obrazloženje| Programskim rješenjem “e-Bus” potrebno je omogućiti strukturirani ispis informacija. Time se omogućuje jasno i sustavno prikazivanje informacija poslovnih procesa kako bi se olakšalo daljnje planiranje i upravljanje samim sustavom prijevoza. Sve prikupljene informacije pohranjuju se unutar relacijske baze podataka, kojima zaposlenici mogu pristupiti putem korisničkog sučelja. 
Način provjere| Potrebno je provesti provjeru funkcionalnosti generiranja strukturiranog zapisa informacija o definiranom voznom parku, autobusnim stanicama, linijama, te aktivnim voznim redovima.
Prioritet [1-5]| 2
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 7.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za izradu strukturiranih izvještaja.

[![fz_z07](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/a332f4a8-a771-47c8-a1cb-da80d0c629b2)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/a332f4a8-a771-47c8-a1cb-da80d0c629b2)

Identifikator| fz_z08
-|-
Zahtjev| Sustav će omogućiti praćenje trenutnog broja putnika u autobusu.
Obrazloženje| Programsko rješenje “e-Bus” treba omogućiti prikupljanje povratnih informacija u obliku broja putnika koji koriste uslugu prijevoza. Samim time potrebno je osigurati i način prilikom kojega se broj putnika smanjuje prilikom izlaska iz autobusa. Praćenjem broja putnika može se osigurati kontinuirano i efikasno poboljšanje pružane usluge, te osigurati potrebe korisnika. 
Način provjere| Provjeriti funkcionalnost, odnosno točnost prikaza korisnika (putnika) koji koriste usluge prijevoza. 
Prioritet [1-5]| 2
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 8.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za provedbu praćenja trenutnog broja putnika u autobusu.

[![fz_z08](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/6a656f68-c357-44b2-bf11-dd342b784b9d)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/6a656f68-c357-44b2-bf11-dd342b784b9d)

Identifikator| fz_k01
-|-
Zahtjev| Sustav će omogućiti jasan prikaz autobusnih linija gradskog prijevoza.
Obrazloženje| Točan i jasan prikaz autobusnih linija omogućuje korisnicima jasan uvid u potrebne informacije, čime se olakšavanja planiranje, te sam proces donošenja odluka od strane korisnika. Prikaz informacija mora biti što jednostavniji i jasniji, kako bi se smanjilo vrijeme kupnje karata od strane korisnika. Korisnici putem postavljenih kioska, mogu pristupiti korisničkom sučelju, unutar kojega postoje definirane mogućnosti. Jedna od mogućnosti je prikaz popisa aktivnih autobusnih linija, sa aktivnim voznim redom. Također se putem kioska prikazuje i posljednji autobus koji je prošao stanicom, te sljedeći koji će na stanicu pristići. 
Način provjere| Provjeriti funkcionalnost prikaza svih autobusnih linija putem korisničkog sučelja (kioska). Također je potrebno provjeriti točnost informacija, te jesu li ažurirane sukladno definiranim zahtjevima.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 9.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za prikaz autobusnih linija gradskog prijevoza.

[![fz_k01](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/694fedff-41bc-42ff-adbb-1f067f0ac276)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/694fedff-41bc-42ff-adbb-1f067f0ac276)

Identifikator| fz_k02
-|-
Zahtjev| Sustav će omogućiti jasan prikaz aktivnih voznih redova gradskog prijevoza.
Obrazloženje| Točan i jasan prikaz aktivnih voznih redova omogućuje korisnicima jasan uvid u informacije, čime se olakšavanja planiranje, te sam proces donošenja odluka od strane korisnika. Prikaz informacija mora biti što jednostavniji i jasniji, kako bi se smanjilo vrijeme kupnje karata od strane korisnika. Korisnici putem postavljenih kioska, mogu pristupiti korisničkom sučelju, unutar kojega postoje definirane mogućnosti. 
Način provjere| Provjeriti funkcionalnost prikaza aktivnih voznih redova putem korisničkog sučelja (kioska), te točnost prikazanih informacija.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 10.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za jasan prikaz aktivnih voznih redova.

[![fz_k02](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/c341ddd2-8f0d-4980-bec8-8fbb6ac2e5ea)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/c341ddd2-8f0d-4980-bec8-8fbb6ac2e5ea)

Identifikator| fz_k03
-|-
Zahtjev| Sustav će omogućiti prikaz vremena dolaska sljedećeg autobusa gradskog prijevoza.
Obrazloženje| Točan prikaz vremena koje je potrebno da sljedeći autobus dođe na definiranu stanicu pruža korisnicima jasan uvid u trenutnu situaciju, čime se pospješuje, te olakšava proces donošenja odluka od strane korisnika programskog rješenja. 
Način provjere| Potrebno je provjeriti funkcionalnost prikaza vremena do sljedećeg autobusa putem korisničkog sučelja. Samim time potrebno je provjeriti točnost, te preciznost određivanja vremena.
Prioritet [1-5]| 2
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument.

* Na slici ispod (slika 11.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za prikaz vremena dolaska sljedećeg autobusa.

[![fz_k03v1](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/59a02989-e964-42ab-94f1-edfaeb2c2fa2)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/59a02989-e964-42ab-94f1-edfaeb2c2fa2)

* Na sljedećoj slici (slika 12.) također je moguće vidjeti prikaz korisničkog sučelja za prikaz ukupnog vremena dolaska svih vozila.

[![fz_k03v2](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/efd050b7-d4a3-40ae-822a-84ff7a7772ca)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/efd050b7-d4a3-40ae-822a-84ff7a7772ca)

Identifikator| fz_k04
-|-
Zahtjev| Sustav će omogućiti prikaz dodatnih informacija za putnike, s fokusom na umirovljenike.
Obrazloženje| Samim fokusom na umirovljenike, stvara se potreba za posebnim pristupom prikaza dodatnog sadržaja. Zbog ograničenja prostora za prikaz potrebnih informacija (kioska), potrebno je odabrati, te oblikovati samo najvažnije informacije čime se pruža jasan pogled ovisno o potrebama korisnika.
Način provjere| Potrebno je provjeriti način prikaza svih informacija putem korisničkog sučelja. Također je potrebno provjeriti samu točnost navedenih informacija, te usklađenost s potrebama umirovljenika
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 13.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za prikaz dodatnih informacija, s fokusom na umirovljenike.

[![fz_k04](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/62637f6f-2974-40f4-b155-2f03d2c417e2)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/62637f6f-2974-40f4-b155-2f03d2c417e2)

Identifikator| fz_k05
-|-
Zahtjev| Sustav će omogućiti kupnju karata putem postavljenih kioska.
Obrazloženje| Sustav omogućava putnicima kupnju karata putem postavljenih kioska na autobusnim stanicama. Samim time se poboljšava iskustvo korisnika, ubrzao proces ukrcavanja, te smanjilo vrijeme čekanja. Potrebno je osigurati da kiosci imaju dovoljan kapacitet karata kako bi se osiguralo zadovoljstvo korisnika. Također je potrebno osigurati kvalitetnu hardversku potporu. Korisnici prilikom kupnje karata unose potrebne informacije unutar forme, te se na osnovu unesenih informacija (odredišta) određuje cijena. Kupljena karta se koristi tijekom ulaska u autobus. 
Način provjere| Potrebno je provjeriti funkcionalnost, odnosno mogućnost kupnje karata putem kioska. Samim time potrebno je provjeriti funkcionalnost sustava prilikom unosa potrebnih informacija od strane korisnika, te točnost prikaza informacija, zajedno sa definiranom cijenom ovisno o udaljenosti.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

* Na slici ispod (slika 14.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za provedbu kupnje karata.

[![fz_k05](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/b0a9d972-517e-4ba0-b760-570c91bcd860)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/b0a9d972-517e-4ba0-b760-570c91bcd860)

Identifikator| fz_k06
-|-
Zahtjev| Sustav treba omogućiti očitavanje kupljenih karata prilikom ulaska u autobus.
Obrazloženje| Provedbom funkcije za očitavanje kupljenih karata od strane korisnika prilikom ulaska u autobus putem postavljenog čitača koji se nalazi na ulazu ima za cilj unaprijediti proces kontrole kupljenih karata, te osigurati veću točnost prilikom izračuna evidencije putnika. Ovom funkcijom omogućuje se brz i praktičniji način ulaska korisnika u autobus.
Način provjere| Potrebno je provjeriti funkcionalnost čitača koji je zadužen za očitavanje kupljenih karata. Samim time potrebno je provjeriti ispravnost, točnost rada samog sustava, te da li sustav prati definirano ograničenje.
Prioritet [1-5]| 1
Izvor/porijeklo| Zadani (definirani) zahtjevi od strane korisnika (dokument).

### Dinamika realizacija zahtjeva

Unutar prve inicijalne verzije softvera, realizirat će se svi navedeni korisnički zahtjevi kako bi se osigurala potpuna funkcionalnost sustava, te poboljšala kvaliteta pružene usluge prijevoza putnika. Zbog ograničenih resursa, te moguće složenosti implementacije određenih sustava, neki zahtjevi mogu biti ostavljeni za buduće verzije programskog rješenja. Neki od zahtjeva koji mogu biti za buduće verzije su: 

1. Sustav povratnih poruka,
1. Mobilna aplikacija.

Kako bi se kontinuirano pružilo poboljšanje usluge, potrebno je implementirati sustav povratnih poruka u budućim verzijama sustava s pomoću kojega će se prikupljati povratne informacije korisnika. 

Razvojem mobilne aplikacije omogućilo bi putnicima praćenje voznih redova, te kupnju karata u stvarnome vremenu. Samim time, sustav bi omogućio praćenje lokacije autobusa putem aplikacije, te bi postojala mogućnost slanja obavijesti korisnicima.

## Nefunkcionalni zahtjevi

### Izgled softvera

Kako bi se osigurala jednostavnost i potpunost prikaza informacija, potrebno je definirati zahtjeve za izgled programskog rješenja. Uzimajući u obzir sve prikupljene zahtjeve, dizajn programskog rješenja treba biti usmjeren na pružanje jednostavnog i prilagođenog korisničkog sučelja. Korisničko sučelje uveliko utječe na efikasnost, te razumijevanje prikazanih informacija korisnicima tijekom korištenja samog programskog rješenja “e-Bus”. Zahtjevi za izgled programskog rješenja dijele se na: 

1. Korisničko sučelje,
1. Brendiranje,
1. Vizualni stil,
1. Prilagođenje starijim korisnicima,
1. Jasnoća informacija.

Samo programsko rješenje “e-Bus” sastojat će se od korisničkog sučelja koji omogućuje jednostavno kretanje kroz različite funkcije kao što su: prikaz autobusnih linija, aktivnih voznih redova, te kupnju karata. Kako bi se olakšala svakodnevna upotreba programskog rješenja “e-Bus” od strane različitih korisnika, samo sučelje  treba biti što jednostavnije za korištenje. 

Programsko rješenje “e-Bus” treba biti definirano i prikazano u skladu s brendiranjem tvrtke “Gradski autobusi Varaždin”. To uključuje korištenje službenih boja tvrtke, samog logotipa, te drugih elemenata.
Kako bi se postigla ozbiljnost aplikacije, ali isto tako sama jednostavnost, koristit će se formalan i korporativan stil u dizajnu. To uključuje korištenje brendiranih boja tvrtke, jednostavne ikone koje će se koristiti u samome sučelju za prikaz informacija ili kretanje kroz dijelove programskog rješenje, te čiste linije čime se postiže jednostavan i profesionalan izgled. 

Budući da su umirovljenici jedan od najčešćih korisnika usluge prijevoza autobusom, potrebno je definirati korisničko sučelje koje će biti prilagođeno potrebama umirovljenika. Sami elementi korisničkog sučelja za umirovljenike obuhvaća: veći font, jasne definirane upute i jednostavne ikone kako bi se na što efikasniji način olakšalo korištenje korisničkog sučelja programskog rješenja “e-Bus”. 

S obzirom na velik broj raznolikih korisnika koji koriste usluge gradskog prijevoza autobusima, potrebno je osigurati da sve potrebne informacije budu jasno predstavljene i dostupne korisnicima. Time su definirane jasne oznake autobusnih linija, voznih redova, vremena dolaska/odlaska autobusa. Samim time olakšava se proces donošenja odluka od strane korisnika.

### Upotrebljivost softvera

Postoje određeni zahtjevi koji su vezani uz lakoću učenja i korištenja programskog rješenja upravljanja gradskim prijevozom putnika “e-Bus”. Zahtjevi vezano uz lakoću učenja su: 

1. Jednostavnost korisničkog sučelja,
1. Brzina unosa podataka,
1. Smanjenje pogrešaka,
1. Lakoća navigacije,
1. Prilagodba za osobe s poteškoćama.

Korisničko sučelje programskog rješenja “e-Bus” treba biti jednostavno za korištenje kako bi se olakšalo korištenje samog sustava od strane korisnika. Korisničko sučelje, također treba biti jednostavno i za zaposlenike tvrtke koji će ga uveliko koristiti za unos, promjenu ili uređivanje novih informacija. 

Korisničko sučelje bi trebao omogućiti brz unos podataka, posebice za zaposlenike koji će putem korisničkog sučelja unositi, odnosno definirati autobuse, linije i vozne redove. Korisničko sučelje putem kojega korisnici upravljaju sa samim sustavom (npr. kupnja karte) također mora omogućiti brz unos podataka. Samim time, upotrebljavaju se obrasci s minimalnim brojem polja za unos informacija.

Korisničko sučelje programskog rješenja “e-Bus” mora biti definirano tako da se na što efikasniji način smanji mogućnost unosa pogrešnih informacija. Također treba biti definirano tako da se smanji mogućnost pogrešnog rukovanja funkcionalnosti programskog rješenja. Potrebno je uključiti jasne upute za korisnike programskog rješenja, kao i zaposlenike koji će ga koristiti za provedbu poslovnih procesa.

Korisničko sučelje treba omogućiti jednostavnu navigaciju i korištenje različitih dijelova programskog rješenja “e-Bus”. Jednostavna navigacija posebno je  važna za korisnike koji će učestalo koristiti javni prijevoz, te trebaju brz pristup informacijama.

Korisničko sučelje programskog rješenja potrebno je prilagoditi starijim osobama i osobama s poteškoćama. Sama prilagodba vrši se u obliku prilagodbe fonta i uporaba zvučnih obavijesti kako bi se olakšalo korištenje korisničkog sučelja, odnosno samog sustava.

### Performanse softvera

Postoje određeni zahtjevi koji su vezani uz performanse programskog rješenja “e-Bus” koji je namijenjen upravljanju gradskim prijevozom putnika. Korištenjem ovih zahtjeva osigurava se visoka performansa sustava. Zahtjevi vezani uz performanse programskog rješenja su : 

1. Brzina procesiranja,
1. Brz odaziv,
1. Preciznost rezultata,
1. Skalabilnost,
1. Dostupnost sustava.

Programsko rješenje “e-Bus” treba biti što efikasnije optimiziran kako bi se svi podaci što brže procesuirali. Brzina procesiranja osigurava povećanu efikasnost u upravljanju gradskim prijevozom. 

Korisnicima treba biti omogućen brz odaziv sustava prilikom pristupa potrebnih informacija. Programsko rješenje treba biti definirano tako da ima minimalno kašnjenje prilikom prikaza informacija kako bi korisnici što efikasnije mogli pristupiti potrebnim podacima. 

Sustav u svakome trenutku treba pružiti točne informacije o voznim linijama i voznim redovima kako bi se što efikasnije smanjila mogućnost pogrešaka, te osigurala pouzdanost sustava.

Programsko rješenje “e-Bus” treba biti skalabilan, odnosno treba se moći prilagoditi rastućim brojem korisnika, te potrebama tvrtke. Uključuje mogućnost dodavanja novih voznih linija, vozila ili autobusnih stanica bez negativnog utjecaja na performanse sustava.

Korisnici u svakome trenutku trebaju moći pristupiti programskom rješenju “e-Bus” putem kioska, kako bi dobili pristup svim informacijama o gradskom prijevozu. Samim time osigurava se minimalno vrijeme nedostupnosti sustava (npr. zbog održavanja), te brzo obnovu rada u slučaju prekida.

### Izvođenje softvera i okruženje

Postoje određeni zahtjevi koji su vezani uz izvođenje softvera u određenom okruženju. Integracijom navedenih zahtjeva prilikom dizajna programskog rješenja osigurava se da sustav upravljanja gradskim prijevozom može pouzdano i učinkovito funkcionirati unutar različitih okruženja. Zahtjevi vezani uz izvođenje softvera i okruženja su: 

1. Fizičko okruženje,
1. Kompatibilnost s operacijskim sustavom,
1. Podrška za različite uređaje,
1. Redovito održavanje i nadogradnja. 

Prilikom implementacije programskog rješenja “e-Bus”, potrebno je osigurati rad sustava u različitim fizičkim okruženjima na autobusnim stanicama. Samo programsko rješenje treba biti otporno na vanjske utjecaje, kako se ne bi smanjila efikasnost samog sustava, te održala pouzdanost i stabilnost u radu. 

Zbog uporabe različitih verzija operacijskih sustava, samo programsko rješenje treba biti kompatibilno s operacijskim sustavima koji se koristi na računalima ili uređajima, gdje će se izvoditi, odnosno koristiti samo programsko rješenje. Kompatibilnost programskog rješenja s operacijskim sustavom osigurava efikasno izvođenje poslovnih procesa bez određenih ograničenja, ili mogućih nastalih problema. 

Samo programsko rješenje “e-Bus” potrebno je prilagoditi tako da se omogućuje izvođenje na različitim uređajima koji se koriste unutar tvrtke. Samim time potrebno je osigurati da programsko rješenje bude kompatibilno s stolnim i prijenosnim računalima. 

Redovitim održavanjem i provođenjem nadogradnji osiguravalo bi se poboljšanje performansi, sa ispravama grešaka, te dodavanja novih značajki kako bi se samo programsko rješenje “e-Bus” prilagodilo novim zahtjevima korisnika. Programsko rješenje “e-Bus” treba biti dizajnirano tako da omogućuje jednostavno održavanje i nadogradnju kako bi se osigurala dugoročna efikasnost i pouzdanost sustava.

### Sigurnost i privatnost

Implementacijom sigurnosnih zahtjeva osigurava se visoka razina zaštite osobnih i poslovnih podataka tvrtke. Postoje određeni zahtjevi koji su vezani uz provedbu sigurnosti, te održavanje privatnosti samih podataka. Neki od zahtjeva koji su vezani uz održavanje sigurnosti i privatnosti podataka su: 

1. Zaštita osobnih podataka korisnika,
1. Siguran prijenos podataka,
1. Zaštita od napada,
1. Ažuriranje sustava i određivanje pristupa,
1. Obuka korisnika.

Svi osobni podaci korisnika koji se upotrebljavaju tijekom uporabe programskog rješenja, trebaju biti zaštićeni od moguće zlouporabe. Samim time, potrebno je upotrebljavati određene tehnike enkripcije podataka koje će se primjenjivati prilikom prijenosa i pohrane samih podataka. Samo programsko rješenje treba biti usklađeno s propisanim pravnim okvirima koji reguliraju zaštitu osobnih podataka, kao što je GDPR. Propisani zakoni obuhvaćaju poštivanje podataka korisnika, njihov ispravak i brisanje, te obavještavanje o mogućim povredama sigurnosti.

Podaci koji se koriste tijekom provođenja poslovnih procesa putem programskog rješenja “e-Bus” trebaju biti zaštićeni od neovlaštenog pristupa i njihove promjene. S pomoću određenih sigurnosnih protokola komunikacije (HTTPS), moguće je osigurati visoku razinu zaštite, odnosno enkripcije podataka prilikom prijenosa između dijelova sustava.

Potrebno je osigurati da programsko rješenje “e-Bus” bude otporan na različite vrste “Cyber” napada, kako bi se osigurala pouzdanost, te stabilnost samoga sustava. Uporabom sigurnosnih protokola. te provođenjem redovitih ažuriranja može se postići određena razina otpornosti. 

Kako bi se postigla veća stabilnost sustava, potrebno je osigurati ovlaštenja s pomoću kojih će samo ovlaštene osobe imati mogućnost pristupa određenim dijelovima sustava, ili podacima koji se nalaze unutar njega. Kako bi se uklonile ranjivosti programskog rješenja, te osigurala stabilnost samoga sustava, potrebno je provesti redovita ažuriranja. 

Tijekom implementacije programskog rješenja “e-Bus”, koji dovodi digitalizaciju poslovnih procesa koji se izvode na “papiru”, potrebno je provesti odgovarajuću obuku zaposlenika. Zaposlenici koji upotrebljavaju programsko rješenje “e-Bus” trebaju biti educirani o sigurnosnim praksama, te postupcima korištenja samoga sustava, čime bi se smanjio rizik nastanka pogrešaka ili neodgovornih postupanja koji mogu rezultirati nastankom sigurnosnih incidenata.

### Ostalo

Implementacijom ostalih nefunkcionalnih zahtjeva osigurava se pouzdano, te korisnički orijentirano programsko rješenje koje odgovara potrebama putnika. Nefunkcionalni zahtjevi koji nisu navedeni unutar SRS dokumenta su sljedeći: 

1. Prilagodljivost programskog rješenja,
1. Održivost programskog rješenja,
1. Lokalizacija sustava. 

Programsko rješenje “e-Bus” treba biti maksimalno prilagodljivo, kako bi se osiguralo da se sam sustav može bez drastičnih preinaka prilagoditi novim zakonskim ili korisničkim zahtjevima.

Kako bi se smanjili troškovi održavanja programskog rješenja, te podržao dugoročan razvoj samoga sustava, potrebno je da sustav bude održiv. To uključuje korištenje energetski učinkovite opreme, tehnologije, te različite oblike implementacijskih praksi. 

Samo korisničko sučelje programskog rješenja treba podržavati više različitih jezika i valuta. Time se sustav prilagođava različitim korisnicima koji dolaze iz različitih regija.

## Skice zaslona

Uzimajući u obzir sve prikupljene zahtjeve, dizajn programskog rješenja treba biti usmjeren na pružanje jednostavnog i prilagođenog korisničkog sučelja. Korisničko sučelje uveliko utječe na efikasnost, te razumijevanje prikazanih informacija korisnicima tijekom korištenja samog programskog rješenja “e-Bus”, te samim time potrebno je definirati određene smjernice koje će se koristiti tijekom same izrade korisničkog sučelja programskog rješenja. Na sljedećim slikama ispod, moguće je vidjeti određene primjere, odnosno prikaze skica zaslona (wireframe) kako bi se na vizualan način predočilo koje funkcionalnosti programsko rješenje mora sadržavati. 

* Na slici ispod (slika 1.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za provedbu autentifikacije korisnika.

![fz_z01](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/5bebda06-f354-46de-ab76-de490ccf2279)

* Na slici ispod (slika 2.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za provedbu definiranja vozila voznog parka.

![fz_z02](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/41732f61-c2a0-4c49-bd7b-bf0963664e2a)

* Na slici ispod (slika 3.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za definiranje autobusnih stanica.

![fz_z03](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/c859185d-5d90-44c7-910d-b87613ba8ac0)

* Na slici ispod (slika 4.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za određivanje voznih linija gradskog prijevoza.

![fz_z04](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/1557e6ea-e1f0-4d2a-8690-b5b06e26dc81)

* Na slici ispod (slika 5.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za određivanje voznih redova gradskog prijevoza.

![fz_z05](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/4210d29b-7816-4b31-8850-02d6d66d598e)

* Na slici ispod (slika 6.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za praćenje trenutne lokacije vozila.

![fz_z06](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/d96dfdab-86ea-4a2e-81d2-a7666ef4fca3)

* Na slici ispod (slika 7.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za izradu strukturiranih izvještaja.

![fz_z07](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/efb5b6e8-2e53-45c3-8a92-94e6fefa476e)

* Na slici ispod (slika 8.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane zaposlenika za provedbu praćenja trenutnog broja putnika u autobusu.

![fz_z08](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/14b8b146-289a-43ca-ac98-70ac9db583ad)

* Na slici ispod (slika 9.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za prikaz autobusnih linija gradskog prijevoza.

![fz_k01](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/da367b4c-e6cf-4dee-ac50-273d10f35d5b)

* Na slici ispod (slika 10.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za jasan prikaz aktivnih voznih redova.

![fz_k02](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/107d21b6-430f-4836-8dbe-064bfeac27ae)

* Na slici ispod (slika 11.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za prikaz vremena dolaska sljedećeg autobusa.

![fz_k03v1](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/44adf867-1944-4eda-ad46-2881fc298111)

* Na sljedećoj slici (slika 12.) također je moguće vidjeti prikaz korisničkog sučelja za prikaz ukupnog vremena dolaska svih vozila.

![fz_k03v2](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/ae8c6575-3e03-4a81-ab47-23f6f0985f8b)

* Na slici ispod (slika 13.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za prikaz dodatnih informacija, s fokusom na umirovljenike.

![fz_k04](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/fc6a84b0-70a7-447b-939b-a570d8280428)

* Na slici ispod (slika 14.) moguće je vidjeti prikaz, odnosno skicu korisničkog sučelja koji će biti korišten od strane korisnika (putnika) za provedbu kupnje karata.

![fz_k05](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/60cabbd7-ee11-4a7f-a6c1-e3078ca544b8)


