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



