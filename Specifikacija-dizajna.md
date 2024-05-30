# Specifikacija dizajna programskog proizvoda e-Bus

## Opis slučajeva korištenja

Tijekom izrade dijagrama slučajeva korištenja koriste se svi funkcionalni zahtjevi koji su vezani uz programsko rješenje „e-Bus“ koje će se upotrebljavati od strane zaposlenika. Funkcionalni zahtjevi koji su definirani unutar poglavlja „Specifikacija softverskih zahtjeva“ : 

1. Sustav će omogućiti pristup samo autentificiranim zaposlenicima [fz_z01],
1. Sustav će omogućiti definiranje vozila voznog parka gradskog prijevoza [fz_z02],
1. Sustav će omogućiti definiranje autobusnih stanica gradskog prijevoza [fz_z03],
1. Sustav će omogućiti određivanje voznih linija gradskog prijevoza [fz_z04],
1. Sustav će omogućiti određivanje voznih redova gradskog prijevoza [fz_z05],
1. Sustav će omogućiti praćenje trenutne lokacije autobusa u realnom vremenu [fz_z06],
1. Sustav će omogućiti izradu strukturiranih izvještaja [fz_z07],
1. Sustav će omogućiti praćenje trenutnog broja putnika u autobusu [fz_z08].

Funkcija ograničavanja pristupa programskom rješenju omogućuje provedbu procesa kontrole zaposlenika, kako bi se odredila prava pristupa resursima koje zaposlenici mogu koristiti unutar programskog rješenja. Funkcija upravljanja vozilima i autobusnim stanicama omogućava definiranje i upravljanje svim vozilima koji su dio voznog parka tvrtke, kao i definiranje i administraciju autobusnih stanica putem digitalnog sučelja. Funkcija definiranja voznih linija i voznog reda pruža alate da definiranje (određivanje) potrebnih voznih linija i utvrđivanje voznog reda za svaku definiranu voznu liniju, s mogućnošću fleksibilne prilagodbe ovisno o potrebama tvrtke. Funkcija također omogućuje i alate za ažuriranje (uređivanje) postojećih linija ili voznih redova. Funkcija praćenja lokacije vozila omogućuje praćenje lokacije svakog autobusa voznog parka tvrtke u stvarnome vremenu. Samo praćenje bit će definirano na razini stanice, odnosno prikazat će se mjesto (stanica) na kojoj je autobus bio prethodno. Funkcija koja je vezana uz strukturirani ispis informacija pruža mogućnost generiranja izvještaja na temelju podataka i informacija poslovanja koji se koriste za potrebe sastanaka i provođenje “papirnate” administracije. Funkcija za praćenje putnika u autobusu omogućuje praćenje putnika koji koriste uslugu prijevoza. Samo praćenje putnika koristi se u svrhu mogućeg poboljšanja usluge.

Unutar specifikacija navedeno je da će sudionici programskog rješenja „e-Bus“ biti zaposlenici same poslovne organizacije. S obzirom na to da će svi zaposlenici koristiti softver na isti način i imati istu razinu prava, potrebno je definirati samo jednu ulogu „Zaposlenici“. Između samog definiranog sudionika, i slučaja korištenja koriste se ispravne veze (asocijacije : <<uključi>> ili <<proširi>>). Između „Zaposlenika“ i svih drugih slučajeva korištenja definirane su međusobne asocijacije, dok se između slučajeva korištenja „Definiranje autobusnih stanica gradskog prijevoza [fz_z03]“ , „Definiranje voznih linija gradskog prijevoza [fz_z04]“ i „Definiranje voznih redova gradskog prijevoza [fz_z05]“ crta veza „<<uključi>>“ koja označava da navedeni slučajevi korištenja međusobno uključuju. Dijagram slučajeva korištenja moguće je vidjeti na slici ispod (slika 1.).

[![Dijagram slučajeva korištenja](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/74417734-484d-4775-b265-55fc13b2b708)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/74417734-484d-4775-b265-55fc13b2b708)

Kako bi se osiguralo da dijagram slučajeva korištenja bude jasan, potrebno je odabrati kratke i jasne nazive slučajeva korištenja, te je iste potrebno jasno opisati. Svi navedeni slučajevi korištenja koji su prikazani unutar dijagrama slučajeva korištenja opisani su u tabličnom obliku s pomoću predloška "Cockburnovih smjernica", s pomoću kojih je strukturiran pristup opisu slučajeva korištenja. Opisi slučajeva korištenja su sljedeći : 

Naziv| Opis| 
-|-
Naziv| Prijavljivanje u sustav.
Kratki opis| Prije korištenja aplikacije, od svakog se zaposelnika traži prijava i aplikaciju kako bi se ograničio pristup samome sustavu. 
Sudionici| Zaposlenik.
Okidači| Zaposlenik traži pristup aplikaciji.
Preduvjet| Zaposlenik posjeduje korisničke podatke.
Stanje sustava nakon uspješnog izvršavanja| Zaposlenik je prijavljen unutar aplikacije.
Iznimke| Ne postoji zaposlenik s upisanim korisničkim podacima. 
Stanje sustava nakon pojave iznimke| Zaposlenik nije prijavljen u aplikaciji. 
Standardni proces|(1)	Zaposlenik unosi korisničke podatke, (2)	Zaposlenik traži pristup aplikaciji, (3)	Sustav dohvaća unesene podatke,  (4)	Sustav provjerava ispravnost unesenih korisničkih podataka, (5)	Sustav šalje poruku o uspješnosti prijave, (6)	Zaposlenik pristupa mogućnostima aplikacije
Alternativni proces| (1-4) Kao i standardni proces, (5') Aplikacija šalje poruku o grešci (6') Zaposlenik prima poruku o grešci

Naziv| Opis| 
-|-
Naziv| Definiranje vozila voznog parka gradskog prijevoza.
Kratki opis| Zaposlenici pomoću forme za unos novih vozila voznog parka, unose potrebne podatke o novim vozilima.
Sudionici| Zaposlenik.
Okidači| Zaposlenik pristupa formi za unos novih vozila.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Evidentirana su i pohranjena nova vozila voznog parka.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za unos novih vozila voznog parka, (2) Sustav prikazuje elemente forme za unos novih vozila, (3) Zaposlenik unosi podatke unutar elemente forme, (4) Sustav prikazuje unesene podatke, (5) Zaposlenik traži pohranu unesenih podataka novih vozila, (6) Sustav utvrđuje da li je zaposlenik unio sve potrebne podatke, (7) Sustav pohranjuje podatke novih vozila,(8) Sustav osvježava formu za unos podataka novih vozila, (9) Zaposlenik traži uvid o svim vozilima voznog parka, (10) Sustav prikazuje sva postojeća vozila voznog parka, (11) Zaposlenik traži izlaz iz forme za unos novih vozila, (12) Sustav zatvara formu za unos novih vozila.
Alternativni proces| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke o novim vozilima, (4-12) Kao i standardni proces.**B** (1-6) Kao i standardni proces, (7') Zaposlenik odustaje od spremanja promjena (8'-13') Sustav zatvara formu za unos novih vozila bez spremanja promjena. **C** (1-5) Kao i standardni proces, (6') Sustav utvrđuje da zaposlenik nije popunio sve elemente forme, (7') Sustav prikazuje poruku pogreške, (6-12) Kao i standardni proces (pod uvjetom pravilnog unosa svih podataka).

Naziv| Opis| 
-|-
Naziv| Definiranje autobusnih stanica gradskog prijevoza.
Kratki opis| Zaposlenici pomoću forme za unos novih autobusnih stanica gradskog prijevoza, unose potrebne podatke o novim stanicama.
Sudionici| Zaposlenik.
Okidači| Zaposlenik pristupa formi za unos autobusnih stanica.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Evidentirane su i pohranjene nove autobusne stanice gradskog prijevoza, odnosno njihovi potrebni podaci.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za unos novih autobusnih stanica, (2) Sustav prikazuje elemente forme za unos novih autobusnih stanica, (3) Zaposlenik unosi podatke unutar elemente forme, (4) Sustav prikazuje unesene podatke, (5) Zaposlenik traži pohranu unesenih podataka novih autobusnih stanica, (6) Sustav utvrđuje da li je zaposlenik unio sve potrebne podatke, (7) Sustav pohranjuje podatke novih autobusnih stanica, (8) Sustav osvježava formu za unos podataka novih vozila, (9) Zaposlenik traži uvid o pregledu svih lokacija definiranih autobusnih stanica, (10) Sustav prikazuje sve postojeće lokacije autobusnih stanica, (11) Zaposlenik traži izlaz iz forme za unos novih autobusnih stanica, (12) Sustav zatvara formu za unos novih autobusnih stanica.
Alternativni proces| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke o novim autobusnim stanicama, (4-12) Kao i standardni proces. **B** (1-6) Kao i standardni proces, (7') Zaposlenik odustaje od spremanja promjena (8'-12') Sustav zatvara formu za unos novih vozila bez spremanja promjena.**C** (1-5) Kao i standardni proces, (6') Sustav utvrđuje da zaposlenik nije popunio sve elemente forme, (7') Sustav prikazuje poruku pogreške, (6-12) Kao i standardni proces (pod uvjetom pravilnog unosa svih podataka).

Naziv| Opis| 
-|-
Naziv| Definiranje voznih linija gradskog prijevoza.
Kratki opis| Zaposlenici pomoću forme za unos novih gradskih linija prijevoza , unose potrebne podatke, odnosno definiraju nove vozne linije gradskog prijevoza.
Sudionici| Zaposlenik.
Okidači| Zaposlenik pristupa formi za unos, odnosno definiranje novih autobusnih linija.
Preduvjet| (1) Zaposlenik je prijavljen unutar aplikacije, (2) Definirane su potrebne autobusne stanice gradskog prijevoza.
Stanje sustava nakon uspješnog izvršavanja| Evidentirane su i pohranjene (definirane) nove linije gradskog prijevoza, odnosno njihovi potrebni podaci.
Iznimke| Prethodno nisu definirane autobusne stanice gradskog prijevoza.
Stanje sustava nakon pojave iznimke| Vozne linije gradskog prijevoza nije moguće definirati.
Standardni proces| (1) Zaposlenik pristupa formi za unos novih voznih linija gradskog prijevoza, (2) Sustav prikazuje elemente forme za unos novih linija gradskog prijevoza, (3) Zaposlenik unosi podatke unutar elemente forme, (4) Sustav prikazuje unesene podatke, (5) Zaposlenik odabire prethodno definirane autobusne stanice (6) Sustav prikazuje autobusne stanice kojima se definira vozna linija gradskog prijevoza (7) Zaposlenik traži pohranu unesenih podataka novih voznih linija gradskih prijevoza, (8) Sustav utvrđuje da li je zaposlenik unio sve potrebne podatke, (9) Sustav pohranjuje podatke novih voznih linija gradskog prijevoza, (10) Sustav osvježava formu za unos podataka novih vozila, (11) Zaposlenik traži uvid o pregledu svih definiranih voznih linija gradskog prijevoza, (12) Sustav prikazuje sve postojeće vozne linije gradskog prijevoza, (13) Zaposlenik traži izlaz iz forme za unos novih autobusnih stanica, (14) Sustav zatvara formu za unos novih voznih linija gradskog prijevoza.
Alternativni način| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke o novim autobusnim stanicama, (4-14) Kao i standardni proces. **B** (1-5) Kao i standardni proces, (7') Zaposlenik odustaje od spremanja promjena (8'-14') Sustav zatvara formu za unos novih vozila bez spremanja promjena. **C** (1-7) Kao i standardni proces, (8') Sustav utvrđuje da zaposlenik nije popunio sve elemente forme, (9') Sustav prikazuje poruku pogreške, (8-14) Kao i standardni proces (pod uvjetom pravilnog unosa svih podataka).

Naziv| Opis| 
-|-
Naziv| Definiranje voznih redova gradskog prijevoza.
Kratki opis| Zaposlenici pomoću forme za unos voznih redova gradskog prijevoza, unose potrebne podatke, odnosno definiraju nove vozne redove gradskog prijevoza.
Sudionici| Zaposlenik.
Okidači| Zaposlenik pristupa formi za unos, odnosno definiranje novih voznih redova.
Preduvjet| (1) Zaposlenik je prijavljen unutar aplikacije, (2) Definirana su potrebna vozila voznog parka, (3) Definirane su potrebne vozne linije gradskog prijevoza.
Stanje sustava nakon uspješnog izvršavanja| Evidentirani su i pohranjeni (definirani) novi vozni redovi gradskog prijevoza, odnosno njihovi potrebni podaci.
Iznimke| (1) Prethodno nisu definirana vozila voznog parka, (2) Prethodno nisu definirane vozne linije gradskog prijevoza.
Stanje sustava nakon pojave iznimke| Vozne redove gradskog prijevoza nije moguće definirati.
Standardni proces| (1) Zaposlenik pristupa formi za unos novih voznih redova gradskog prijevoza, (2) Sustav prikazuje elemente forme za unos novih voznih redova gradskog prijevoza, (3) Zaposlenik unosi podatke unutar elemente forme, (4) Sustav prikazuje unesene podatke, (5) Zaposlenik odabire prethodno definirane vozne linije (6) Sustav prikazuje odabrane vozne linije kojima se definira vozni red gradskog prijevoza (7) Zaposlenik odabire prethodno definirani vozni park (8) Sustav prikazuje odabrani definirani vozni park kojim se definira vozni red gradskog prijevoza (9) Zaposlenik traži pohranu unesenih podataka novih voznih linija gradskih prijevoza, (10) Sustav utvrđuje da li je zaposlenik unio sve potrebne podatke, (11) Sustav pohranjuje podatke novih voznih linija gradskog prijevoza, (12) Sustav osvježava formu za unos podataka novih vozila, (13) Zaposlenik traži uvid o pregledu svih definiranih voznih redova gradskog prijevoza, (14) Sustav prikazuje sve postojeće vozne redove gradskog prijevoza, (15) Zaposlenik traži izlaz iz forme za unos novih autobusnih stanica, (16) Sustav zatvara formu za unos novih voznih linija gradskog prijevoza.
Alternativni način| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke o novim autobusnim stanicama, (4-14) Kao i standardni proces. **B** (1-8) Kao i standardni proces, (9') Zaposlenik odustaje od spremanja promjena (10'-16') Sustav zatvara formu za unos novih vozila bez spremanja promjena. **C** (1-9) Kao i standardni proces, (10') Sustav utvrđuje da zaposlenik nije popunio sve elemente forme, (11') Sustav prikazuje poruku pogreške, (10-16) Kao i standardni proces (pod uvjetom pravilnog unosa svih podataka).

Naziv| Opis| 
-|-
Naziv| Praćenje broja putnika gradskog prijevoza.
Kratki opis| Zaposlenicima se omogućuje prikaz broja putnika pomoću forme za praćenje broja putnika unutar autobusa gradskog prijevoza.
Sudionici| Zaposlenici.
Okidači| Zaposlenik pristupa formi za unos i pregled.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Prikazani su podaci o broju putnika koji su koristili uslugu gradskog prijevoza u određenom vremenu.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za pregled broja putnika gradskog prijevoza, (2) Sustav prikazuje elemente forme za praćenje broja putnika gradskog prijevoza (3) Zaposlenik unosi podatke unutar elemenata forme, (4) Sustav prikazuje unesene podatke (5) Zaposlenik traži ispis podataka o broju putnika (6) Sustav utvrđuje je li zaposlenik unio sve potrebne podatke, (7) Sustav prikazuje podatke o broju putnika, ovisno o unesenim podacima forme (8) Sustav osvježava formu za provjeru sljedećeg broja putnika (9) Zaposlenik traži uvid o pregledu ukupnog broja putnika gradskog prijevoza (10) Sustav prikazuje ukupan broj putnika koji su koristiit gradski prijevoz, te njihove podatke, (11) Zaposlenik traži izlaz iz forme za pregled broja putnika gradskog prijevoza (12) Sustav zatvara formu za pregled ukupnog broja putnika
Alternativni način| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke forme pregleda broja putnika, (4-12) Kao i standardni proces. **B** (1-8) Kao i standardni proces, (9') Zaposlenik odustaje od pretrage broja putnika (10'-12') Sustav zatvara formu za pregled broja putnika bez spremanja promjena

Naziv| Opis| 
-|-
Naziv| Praćenje trenutne lokacije autobusa u realnom vremenu.
Kratki opis| Zaposlenicima se omogućuje praćenje lokacije autobusa u realnom vremenu pomoću definirane forme.
Sudionici| Zaposlenici.
Okidači| Zaposlenik pristupa formi za unos i pregled.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Prikazana je trenutna lokacija autobusa u realnom vremenu sa preciznošću posljednje prijeđene stanice.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za pregled trenutne lokacije autobusa (2) Sustav prikazuje elemente forme za praćenje trenutne lokacije autobusa (3) Zaposlenik unosi podatke unutar elemenata forme, (4) Sustav prikazuje unesene podatke (5) Zaposlenik traži ispis podataka o trenutnoj lokaciji autobusa (6) Sustav utvrđuje je li zaposlenik unio sve potrebne podatke, (7) Sustav prikazuje podatke o trenutnoj lokaciji autobusa, ovisno o unesenim podacima forme (8) Sustav osvježava formu za provjeru sljedeće lokacije autobusa (9) Zaposlenik traži uvid o pregledu svih lokacija gdje se nalaze autobusi gradskog prijevoza (10) Sustav prikazuje sve trenutne lokacije autobusa, te njihove podatke, (11) Zaposlenik traži izlaz iz forme za pregled trenutne lokacije autobusa, (12) Sustav zatvara formu za pregled trenutne lokacije autobusa.
Alternativni način| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke forme praćenja lokacije autobusa, (4-12) Kao i standardni proces. **B** (1-8) Kao i standardni proces, (9') Zaposlenik odustaje od uvida o trenutnoj lokaciji autobusa (10'-12') Sustav zatvara formu za pregled trenutne lokacije autobusa bez spremanja promjena.

Naziv| Opis| 
-|-
Naziv| Izrada i ispis strukturiranih izvještaja.
Kratki opis| Zaposlenicima se omogućuje izrada strukturiranih izvještaja pomoću forme, te njih ispis na papir.
Sudionici| Zaposlenici.
Okidači| Zaposlenik pristupa formi za izradu i ispis strukturiranih izvještaja.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Izrađuju se i prikazuju svi strukturirani izvještaji koji sadrže informacije poslovanja, te se omogućuje njihov ispis na papir.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za izradu i ispis strukturiranih izvještaja (2) Sustav prikazuje elemente forme za izradu i ispis strukturiranih izvještaja (3) Zaposlenik odabire element poslovanja za koji želi izraditi izvještaj (4) Sustav na temelju odabira izrađuje strukturirani izvještaj (5) Zaposlenik dobije uvid u strukturirani izvještaj (5) Zaposlenik odabire mogućnost ispisa na papir (6) Sustav priprema strukturirani izvještaj za ispis na papir (7) Sustav ispisuje strukturirani izvještaj na papir (8) Zaposlenik traži izlaz iz forme za izradu i ispis strukturiranih izvještaja (9) Sustav zatvara formu za izradu i ispis strukturiranih izvještaja
Alternativni način| (1-2) Kao i standardni proces, (3') Zaposlenik odustaje od uvida u strukturirani izvještaj (4'-9') Sustav zatvara formu za pregled trenutne lokacije autobusa bez spremanja promjena.

## Specifikacija slučaja korištenja "Definiranje vozila voznog parka gradskog prijevoza [UC1]".

### Detaljna specifikacija UC1

Slučaj korištenja "Definiranje vozila voznog parka gradskog prijevoza" omogućuje digitalno upravljanje i praćenje vozila voznoga parka, čime se povećava efikasnost organizacije parka, te pravilno raspoređivanje vozila na linijama. Omogućuje se korisnicima unos potrebnih informacija vezanih uz vozni park, sa mogućnosti brisanja i mijenjanja istih putem definiranih polja za unos. Zaposlenici imaju uvid u popis svih vozila voznoga parka, sa njihovim dodatnim informacijama. Detaljna specifikacija slučaja korištenja "Definiranje vozila voznog parka gradskog prijevoza" je sljedeća : 

Naziv| Opis| 
-|-
Naziv| Definiranje vozila voznog parka gradskog prijevoza.
Kratki opis| Zaposlenici pomoću forme za unos novih vozila voznog parka, unose potrebne podatke o novim vozilima.
Sudionici| Zaposlenik.
Okidači| Zaposlenik pristupa formi za unos novih vozila.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Evidentirana su i pohranjena nova vozila voznog parka.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za unos novih vozila voznog parka, (2) Sustav prikazuje elemente forme za unos novih vozila, (3) Zaposlenik unosi podatke unutar elemente forme, (4) Sustav prikazuje unesene podatke, (5) Zaposlenik traži pohranu unesenih podataka novih vozila, (6) Sustav utvrđuje da li je zaposlenik unio sve potrebne podatke, (7) Sustav pohranjuje podatke novih vozila,(8) Sustav osvježava formu za unos podataka novih vozila, (9) Zaposlenik traži uvid o svim vozilima voznog parka, (10) Sustav prikazuje sva postojeća vozila voznog parka, (11) Zaposlenik traži izlaz iz forme za unos novih vozila, (12) Sustav zatvara formu za unos novih vozila.
Alternativni proces| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke o novim vozilima, (4-12) Kao i standardni proces.**B** (1-6) Kao i standardni proces, (7') Zaposlenik odustaje od spremanja promjena (8'-13') Sustav zatvara formu za unos novih vozila bez spremanja promjena. **C** (1-5) Kao i standardni proces, (6') Sustav utvrđuje da zaposlenik nije popunio sve elemente forme, (7') Sustav prikazuje poruku pogreške, (6-12) Kao i standardni proces (pod uvjetom pravilnog unosa svih podataka).

### Skice ekrana uključenih u UC1

Na sljedećim slikama, moguće je vidjeti skice ekrana, odnosno prikaz samog grafičkog sučelja programskog rješenja e-Bus. Pomoću ovog grafičkog sučelja, zaposlenici bi izvršavali potrebne poslovne procese. 

Na slici ispod (slika 2.) moguće je vidjeti prikaz grafičkog sučelja, odnosno forme za unos novih podataka (vrste vozila) gradskog prijevoza. Zaposlenici organizacije unutar elemenata forme unose potrebne podatke, te klikom na gumb "Pohrani", sami podaci se pohranjuju unutar baze podataka. Klikom na gumb "Izbriši", brišu se navedeni podaci.

[![Prikaz primjera forme novi2](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/4749ee73-96aa-4bd2-b338-29a292f31d7f)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/4749ee73-96aa-4bd2-b338-29a292f31d7f)

Prilikom pritiska na gumb "Pregled svih vozila", otvara se novi prikaz unutar kojega je moguće vidjeti sva vozila koja su definirana od strane zaposlenika, te koja su dio gradskog prijevoza. Samim time se omogućuje zaposleniku uvid u broj unesenih vozila gradskoga prijevoza. Prikaz grafičkog sučelja za prikaz broja vozila gradskog prijevoza moguće je vidjeti na slici ispod (slika 3.).

[![Prikaz primjera forme novi](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/0a8ed35b-0a1b-4c9f-a80b-f92cfbc733e7)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/0a8ed35b-0a1b-4c9f-a80b-f92cfbc733e7)

### Dijagram slijeda UC1

Unutar dijagrama slijeda za slučaj korištenja "Definiranje vozila voznog parka gradskog prijevoza", sudionik se prikazuje s pomoću objekta Zaposlenik, a sustav s pomoću objekta VozniParkForm, Repozatorij voznog parka, te sloj za pristup bazi. Forma za unos vozila voznog parka predstavlja sučelje između zaposlenika i sustava, te joj dodjeljujemo stereotip sustava. Repozitorij nastavnika promatra se kao kontrolni element koji upravlja tijekom iteracije i koordinacije drugih objekata koji su uključeni u slučaj korištenja, te mu je dodijeljen stereotip kontrole. Sloj za pristup bazi podataka promatra se kao element koji je odgovoran za komunikaciju s bazom, te joj je dodijeljen stereotip granice, budući da predstavlja granicu prema drugom vanjskom sustavu (bazi podataka). 

Komunikacija između objekata se odvija na sljedeći način : zaposlenik unosi potrebne podatke o vozilu unutar forme za definiranje novog voznog parka, te klikom na gumb „Pohrani“ traži pohranu unesenih podataka unutar baze. Repozitorij voznog parka prima unesene podatke kao ulazne parametre metode "PohraniVozila". Sloj za pristup bazi podataka zatim uspostavlja vezu prema bazi podataka, te mu prosljeđuje podatke. Nakon prosljeđivanja podataka, sloj za pristup bazi podataka vraća poruku o uspješnosti prosljeđivanja podataka repozitoriju voznog parka. Nakon prosljeđivanje poruke o uspješnosti,  sloj za pristup baze podataka zatvara vezu s bazom. Naposljetku se Zaposleniku na Formi za unos vozila voznog parka ispisuje poruka o uspješnosti pohrane, te se osvježava forma za ponovan unos. Dijagram slijeda za slučaj korištenja "Definiranje vozila voznog parka gradskog prijevoza" moguće je vidjeti na slici ispod (slika 4.).

[![Dijagram slijeda novi](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/1fdc0fac-ce49-4c13-adb4-2840d315ed2f)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/1fdc0fac-ce49-4c13-adb4-2840d315ed2f)

### Dijagram aktivnosti UC1

Proces za slučaj korištenja definiranje vozila voznog parka sastoji se od sljedećih aktivnosti : 

* Zaposlenik traži prikaz forme za unos potrebnih podataka vozila,
* Sustav prikazuje, odnosno generira potrebnu formu,
* Sustav omogućuje unos podataka od strane zaposlenika unutar elemente forme,
* Sustav omogućuje pohranu unesenih podataka,
* Sustav utvrđuje jesu li svi elementi forme ispravno ispunjeni,
* Sustav utvrđuje ispravnost tablice vozila,
* Sustav omogućuje pohranu podataka, te ispisuje poruku o uspješnosti pohrane
* Sustav osvježuje formu za unos

U konkretan slučaj korištenja uključena su dva sudionika : zaposlenik i sustav e-Bus. Okidač slučaja korištenja je zaposlenik, te je početni čvor postavljen u njegovu domenu odgovornosti. Klikom na gumb za ulazak u formu unutar izbornika, zaposlenik traži prikaz elemenata forme. Navedene akcije definirane su odabirom grafičkog elementa Activity, te se između njih nalaze kontrolne veze (Control Flow).  Zatim je odabran grafički element Action, te se u domenu odgovornosti sustava dodaje aktivnost unutar koje se opisuju koraci koji se poduzimaju kako bi se ispitala ispravnost unesenih podataka unutar elemenata forme. 

Aktivnost provjeriti unos podataka započinje otvaranjem forme za unos novog vozila voznoga parka. Prilikom otvaranja forme, prikazuju se svi njegovi elementi, te se omogućuje unos podataka unutar njih od strane zaposlenika. Nakon unosa podataka od strane zaposlenika, pritiskom na gumb „Pohrani“ započinje provjera unesenih podataka prije same pohrane unutar baze podataka. Sustav provjerava jesu li svi elementi forme u potpunosti popunjeni. Ako određen element forme nije popunjen, tada se aktivnost provjere završava, te se zahtijeva od strane zaposlenika da popuni prazni element. Ako su svi elementi polja popunjeni, tada se detaljnije provjerava ispravnost podataka, odnosno provjerava se ispravnost unesene tablice vozila. Ako su tablice vozila ispravno unesene, odnosno ne postoje postojeće tablice unutar baze podataka, tada se uneseni podaci pohranjuju. Ako unesene tablice nisu isprave, odnosno postoji duplikat unutar baze podataka, tada se prekida aktivnost provjere, te se traži od korisnika modifikaciju unesenih podataka. Na samome posljetku, ako je pohrana uspješno obavljena, tada se osvježava forma za unos podataka i u potpunosti završava aktivnost. Dijagram aktivnosti za slučaj korištenja "Definiranje vozila voznog parka gradskog prijevoza" moguće je vidjeti na slici ispod (slika 5.).

[![Dijagram aktivnosti na srednjoj razini apstrakcije - unos vozila voznog parka](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/180f9d6c-aa66-4147-b1b7-b6b5151b1f66)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/180f9d6c-aa66-4147-b1b7-b6b5151b1f66)

### Dijagram klasa UC1

Dijagram klase je određena vrsta strukturnog dijagrama koji se primjenjuje u modeliranju orijentiranim na objekte koji omogućuju prikaz statičke strukture sustava.  Na samome dijagramu klase za slučaj korištenja „Definiranje vozila voznog parka gradskog prijevoza“ moguće je vidjeti pet različitih klasa : "Osoba", "Zaposlenik", "VozniParkForma", "RepozitorijVoznogParka", i "Vozila". Svaka klasa unutar dijagrama ima definirane, odnosno dodjeljene atribute i metode, dok strelice između klasa označavaju njihove odnose. 

Klasa "Osoba sastoji se od ukupno tri različita atributa : "Id", "Ime", i "Prezime", te definirane metode "ToString()" koja se koristi za vraćanje tekstualne reprezentacije objekata.

Klasa zaposlenik ima dva atributa : „Korime“ i „Lozinka“, te definirane metode „DodajVozilo()“, „ObrišiVozilo()“, „PregledSvihVozila()“ i "PretražiVozilo()". Metoda „DodajVozilo()“ omogućava pohranu novog vozila voznog parka gradskog prijevoza od strane zaposlenika, metoda „ObrišiVozilo()“ omogućava brisanje unesenih vozila od strane zaposlenika, te metoda „PregledSvihVozila()“ omogućava prikaz liste svih unesenih vozila od strane zaposlenika. Metoda "PretražiVozilo()" omogućuje pretraživanje vozila pomoću definiranog parametra unesenog od strane korisnika.

Klasa „FrmDodajVozilo predstavlja formu za upravljanje voznim parkom. Sastoji se od većeg broja atributa koji definiraju prikaz same forme za unos podataka od strane korisnika. Navedene atribute moguće je vidjeti na slici ispod (slika 6.). Klasa "VozniParkForm" se sastoji do 2 glavne metode : "Load()" i "btnSave()". 

Klasa "RepozitorijVozila" je klasa repozitorija koja se sastoji od 4 metode : "GetVozila()" koja omogućuje dohvaćanje liste potrebnih vozila za prikaz unutar forme FrmVozniPark. Metoda "GetVozilo()" omogućuje dohvaćanje vozila po definiranom ID-u samog vozila. Metoda "GetPretrazenaVozila" koristi se za dohvaćanje vozila ovisno o unesenom parametru tijekom pretrage. Metoda "CreateObject()" koristi se za stvaranje potrebnih objekata.

SlojZaPristupBazi je klasa koja se sastoji od svije metode :  „SpojiSeNaBazu()“ (omogućuje uspostavljanje veze s bazom podataka) i „zatvoriVezu()“ (zatvaranje veze s bazom podataka).

Klasa „Vozila“ sastoji se od ukupno 6 različitih atributa koji se koriste za praćenje informacija novih vozila koji se dodaje od strane zaposlenika. Atributi klase „Vozila“ su sljedeći :  „idVozila“, „ModelVozila“, „VrstaVozila“, „TablicaVozila“ , „NamjenaVozila“ i „DetaljneInformacije“.

Vidljivost atributa i metoda označeni su simbolom (+) čime se označava da su metode i atributi javno vidljivi. Samim time nasljeđivanje između klasa prikazana je s pomoću strelica s praznim trokutastim vrhom, čime se definira da jedna klasa nasljeđuje atribute i metode druge klase. Veze između klasa prikazuju se s pomoću strelica, te opisuju kako su klase povezane jedna s drugom. Na primjer, klasa „VozniParkForma“ može biti povezana s klasom „RepozitorijVoznogParka“ kako bi pristupio svim potrebnim podacima o vozilima. Asocijacije između različitih klasa prikazane su s pomoću linija koje povezuju same klase. Definirane linije prikazuju da objekt jedne klase ima određenu vrstu veze s objektom druge klase. Agregacija i kompozicija posebna su vrsta asocijacije koje pokazuju odnos između definiranih klasa. Agregacija je prikazana s pomoću praznog dijamanta, dok je kompozicija prikazana s punim dijamantom. Dijagram klase za slučaj korištenja "Definiranje vozila voznog parka gradskog prijevoza" moguće je vidjeti na slici ispod (slika 6.).

[![Dijagram klasa novi2](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/af901597-224b-425e-ab4f-dca55287d7a5)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/af901597-224b-425e-ab4f-dca55287d7a5)

## Specifikacija slučaja korištenja "Praćenje broja putnika gradskog prijevoza [UC2]"

### Detaljna specifikacija UC2

Funkcija za praćenje putnika u autobusu omogućuje praćenje putnika koji koriste uslugu prijevoza. Samo praćenje putnika koristi se u svrhu mogućeg poboljšanja usluge. Programsko rješenje “e-Bus” treba omogućiti prikupljanje povratnih informacija u obliku broja putnika koji koriste uslugu prijevoza. Samim time potrebno je osigurati i način prilikom kojega se broj putnika smanjuje prilikom izlaska iz autobusa. Praćenjem broja putnika može se osigurati kontinuirano i efikasno poboljšanje pružane usluge, te osigurati potrebe korisnika. Detaljna specifikacija slučaja korištenja "Praćenje broja putnika gradskog prijevoza" je sljedeća :

Naziv| Opis| 
-|-
Naziv| Praćenje broja putnika gradskog prijevoza.
Kratki opis| Zaposlenicima se omogućuje prikaz broja putnika pomoću forme za praćenje broja putnika unutar autobusa gradskog prijevoza.
Sudionici| Zaposlenici.
Okidači| Zaposlenik pristupa formi za unos i pregled.
Preduvjet| Zaposlenik je prijavljen unutar aplikacije.
Stanje sustava nakon uspješnog izvršavanja| Prikazani su podaci o broju putnika koji su koristili uslugu gradskog prijevoza u određenom vremenu.
Iznimke| Nije primjenjivo.
Stanje sustava nakon pojave iznimke| Nije primjenjivo.
Standardni proces| (1) Zaposlenik pristupa formi za pregled broja putnika gradskog prijevoza, (2) Sustav prikazuje elemente forme za praćenje broja putnika gradskog prijevoza (3) Zaposlenik unosi podatke unutar elemenata forme, (4) Sustav prikazuje unesene podatke (5) Zaposlenik traži ispis podataka o broju putnika (6) Sustav utvrđuje je li zaposlenik unio sve potrebne podatke, (7) Sustav prikazuje podatke o broju putnika, ovisno o unesenim podacima forme (8) Sustav osvježava formu za provjeru sljedećeg broja putnika (9) Zaposlenik traži uvid o pregledu ukupnog broja putnika gradskog prijevoza (10) Sustav prikazuje ukupan broj putnika koji su koristiit gradski prijevoz, te njihove podatke, (11) Zaposlenik traži izlaz iz forme za pregled broja putnika gradskog prijevoza (12) Sustav zatvara formu za pregled ukupnog broja putnika
Alternativni način| **A** (1-2) Kao i standardni proces, (3') Zaposlenik mijenja ili briše podatke forme pregleda broja putnika, (4-12) Kao i standardni proces. **B** (1-8) Kao i standardni proces, (9') Zaposlenik odustaje od pretrage broja putnika (10'-12') Sustav zatvara formu za pregled broja putnika bez spremanja promjena

### Skice ekrana uključenih u UC2

Na sljedećim slikama, moguće je vidjeti skice ekrana, odnosno prikaz samog grafičkog sučelja programskog rješenja e-Bus. Pomoću ovog grafičkog sučelja, zaposlenici bi izvršavali potrebne poslovne procese. 

Grafičko sučelje za praćenje broja putnika omogućuje od strane zaposlenika unos potrebnih informacija unutar definirane forme, gdje se na temelju unesenih informacija dobije prikaz broja putnika. Zaposlenici unutar forme odabiru voznu liniju, vozni red, te vozilo, te klikom na gumb "Potvrdi", zaposlenici dobivaju prikaz broja putnika. Klikom na gumb "Ispis", zaposlenici dobiju mogućnost ispisa broja putnika, odnosno strukturiranog izvještaja koji sadrži potrebne informacije. Prikaz grafičkog sučelja, odnosno prikaz ekrana moguće je vidjeti na slici ispod (slika 7.). 

[![Pregled broja putnika fz ](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/d9f35cb9-a5c7-45cf-b43b-ffb4ac33eb98)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/d9f35cb9-a5c7-45cf-b43b-ffb4ac33eb98)

Ukoliko korisnik pritisne na gumb "Pregled ukupnog broja putnika", tada se pojavljuje grafičko sučelje unutar kojega se kreira strukturirani izvještaj, unutar kojega je moguće vidjeti sve potrebne informacije, zajedno sa brojem putnika. Sam prikaz strukturiranog izvještaja, moguće je vidjeti na slici ispod (slika 8.).

[![Pregled ukupnog broja putnika fz ](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/b2c1bd5f-fe41-47ba-8441-953d4db8c810)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/b2c1bd5f-fe41-47ba-8441-953d4db8c810)

### Dijagram slijeda UC2

Unutar dijagrama slijeda za slučaj korištenja "Praćenje broja putnika gradskog prijevoza", sudionik se prikazuje s pomoću objekta Zaposlenik, a sustav s pomoću objekta BrojPutnikaForm, RepozatorijBrojaPutnika, te sloj za pristup bazi. Forma za pregled broja putnika predstavlja sučelje između zaposlenika i sustava, te joj dodjeljujemo stereotip sustava. Repozitorij broja putnika promatra se kao kontrolni element koji upravlja tijekom iteracije i koordinacije drugih objekata koji su uključeni u slučaj korištenja, te mu je dodijeljen stereotip kontrole. Sloj za pristup bazi podataka promatra se kao element koji je odgovoran za komunikaciju s bazom, te joj je dodijeljen stereotip granice, budući da predstavlja granicu prema drugom vanjskom sustavu (bazi podataka). 

Komunikacija između objekata se odvija na sljedeći način : zaposlenik unosi potrebne podatke unutar definirane forme, te klikom na gumb „Potvrdi“ traži pretragu i prikaz izvještaja o broju putnika ovisno o unesenim podacima forme. Repozitorij broja putnika dohvaća unesene podatke kao ulazne parametre metode DohvatiPodatke. Sloj za pristup bazi podataka zatim uspostavlja vezu prema bazi podataka, te dohvaća podatke vezane uz broj putnika. Repozitorij broja putnika prihvaća dohvaćene podatke, te se kreira novi objekt Broj Putnika. Nakon dohvate podataka, sloj za pristup baze podataka zatvara vezu prema bazi podataka. Zatim se iz kreiranog objekta Broj Putnika prosljeđuju dohvaćeni podaci metodom prosljeđivanja. Naposljetku se zaposleniku na formi za prikaz broja putnika prikazuje izvještaj s rezultatima broja putnika ovisno o unesenim ulaznim parametrima. Dijagram slijeda za slučaj korištenja "Praćenje broja putnika gradskog prijevoza" moguće je vidjeti na slici ispod (slika 9.).

[![Dijagram slijeda na razini dizajna za praćenje broja putnika](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/5f7c4f0a-2a84-46c1-bfa6-c897130d95ec)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/5f7c4f0a-2a84-46c1-bfa6-c897130d95ec)

### Dijagram aktivnosti UC2

Proces za slučaj korištenja definiranje vozila voznog parka sastoji se od sljedećih aktivnosti : 

* Zaposlenik traži prikaz forme za unos potrebnih podataka za prikaz broja putnika,
* Sustav prikazuje, odnosno generira potrebnu formu,
* Sustav omogućuje unos podataka od strane zaposlenika unutar elemente forme,
* Sustav omogućuje potvrdu unesenih podataka,
* Sustav utvrđuje jesu li svi elementi forme ispravno ispunjeni,
* Sustav omogućuje dohvaćanje podataka o broju putnika, ovisno o unesenim podacima unutar elemenata forme,
* Sustav izrađuje strukturirani izvještaj, unutar kojega su prikazani podaci o broju putnika.

U konkretan slučaj korištenja uključena su dva sudionika : zaposlenik i sustav e-Bus. Okidač slučaja korištenja je zaposlenik, te je početni čvor postavljen u njegovu domenu odgovornosti. Klikom na gumb za ulazak u formu unutar izbornika, zaposlenik traži prikaz elemenata forme. Navedene akcije definirane su odabirom grafičkog elementa Activity, te se između njih nalaze kontrolne veze (Control Flow).  Zatim je odabran grafički element Action, te se u domenu odgovornosti sustava dodaje aktivnost unutar koje se opisuju koraci koji se poduzimaju kako bi se ispitala ispravnost unesenih podataka unutar elemenata forme. 

Aktivnost dohvatiti popis broja putnika započinje otvaranjem forme za prikaz broja putnika koji koriste uslugu gradskog prijevoza. Prilikom otvaranja forme, prikazuju se svi njegovi elementi, te se omogućuje unos podataka unutar njih od strane zaposlenika. Nakon unosa podataka od strane zaposlenika, pritiskom na gumb „Potvrdi“ započinje provjera unesenih podataka, odnosno jesu li popunjeni svi elementi forme prije dohvaćanja samih podataka (broja putnika). Ako određen element forme nije popunjen, tada se aktivnost provjere završava, te se zahtijeva od strane zaposlenika da popuni prazni element forme. Ako su svi elementi forme popunjeni, tada se iz repozitorija dohvaća popis broja putnika ako postoje za unesene podatke (elemente forme). Ako za unesene podatke, nema navedenog broja putnika, tada se aktivnost dohvaćanja završava. Ako za navedene elemente forme postoji broj putnika gradskog prijevoza, tada se popis broja putnika dohvaća i pohranjuje unutar strukturiranog izvještaja za prikaz. Nakon pohrane dohvaćenih podataka (trenutnog broja putnika) unutar forme, tada se prikazuje strukturirani izvještaj zaposleniku. Na samome posljetku, Zaposlenik provjerava dobiveni strukturirani izvještaj. Dijagram slijeda za slučaj korištenja "Praćenje broja putnika gradskog prijevoza" moguće je vidjeti na slici ispod (slika 10.).

[![Dijagram aktivnosti na srednjoj razini apstrakcije za praćenje broja putnika](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/710c4056-4c64-454f-9f85-cbe011036fb1)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/710c4056-4c64-454f-9f85-cbe011036fb1)

### Dijagram klasa UC2

Dijagram klase je određena vrsta strukturnog dijagrama koji se primjenjuje u modeliranju orijentiranim na objekte koji omogućuju prikaz statičke strukture sustava. Na samome dijagramu klase za slučaj korištenja „Praćenje broja putnika u gradskom prijevozu“ moguće je vidjeti pet različitih klasa: Zaposlenik, BrojPutnikaForma, RepozitorijBrojaPutnika, SlojZaPristupBazi i Broj putnika. Svaka klasa unutar dijagrama ima definirane, odnosno dodijeljene atribute i metode, dok strelice između klasa označavaju njihove odnose.

Klasa "Osoba sastoji se od ukupno tri različita atributa : "id", "ime", i "prezime", te definirane metode "ToString()" koja se koristi za vraćanje tekstualne reprezentacije objekata.

Klasa Zaposlenik ima dva atributa: „korime“ i „lozinka“, te definirane metode „PretraziBrojPutnika()“, „IspisIzvještaja()“ i „PregledUkupnogBrojaPutnika()“. Metoda „PretraziBrojPutnika()“ omogućava pretraživanje broja putnika od strane zaposlenika, metoda „IspisIzvještaja()“ omogućava ispis izvještaja o broju putnika gradskog prijevoza, te metoda „PregledUkupnogBrojaPutnika()“ omogućava prikaz ukupnog broja putnika gradskog prijevoza.

Klasa “BrojPutnikaForma” predstavlja formu za upravljanje informacijama o broju putnika. Sastoji se od 3 definiranih atributa za unos (služe za unos potrebnih podataka, kako bi se prikazao broj putnika ovisno o ulaznim podacima), te 3 atributa koji su vezani uz gumbove : “btnPretrazi” (gumb za pretraživanje), “btnIspisi” (gumb za ispis), “btnPregledUkupnogBrojaPutnik” (gumb za pregled ukupnoga broja) i “btnSearchNumberOfPassengers” (gumb za pretraživanje po broju). Također se sastoji do 4 metode: "Load()", “btnSearch()”, “btnPrint()” i “btnSearchNumberOfPassengers”.

Klasa "RepozitorijBrojaPutnika" sastoji se od tri metode : „PretraziBrojPutnika()“ (metoda koja omogućuje pretraživanje broja putnika), „IspisiDetalje()“ (metoda koja omogućuje ispis detalja o broju putnika) i „PregledUkupnogBrojaPutnika()“ (metoda koja omogućava pregled ukupnog broja putnika).

SlojZaPristupBazi je klasa koja se sastoji od dvije metode : „SpojiSeNaBazu()“ (omogućuje uspostavljanje veze s bazom podataka) i „zatvoriVezu()“ (zatvaranje veze s bazom podataka).

Klasa „Broj putnika“ sastoji se od ukupno 6 različitih atributa koji se koriste za praćenje informacija o broju putnika koji se dodaje od strane zaposlenika. Atributi klase „Broj putnika“ su sljedeći : „idIzvještaja“, „voznaLinija“, „vozniRed“, „vozilaVoznogReda“ , i „brojPutnika“.

Vidljivost atributa i metoda označeni su simbolom (+) čime se označava da su metode i atributi javno vidljivi. Samim time nasljeđivanje između klasa prikazana je s pomoću strelica s praznim trokutastim vrhom, čime se definira da jedna klasa nasljeđuje atribute i metode druge klase. Veze između klasa prikazuju se s pomoću strelica, te opisuju kako su klase povezane jedna s drugom. Na primjer, klasa „BrojPutnikaForma“ može biti povezana s klasom „RepozitorijBrojaPutnika“ kako bi pristupio svim potrebnim podacima o broju putnika. Asocijacije između različitih klasa prikazane su s pomoću linija koje povezuju same klase. Definirane linije prikazuju da objekt jedne klase ima određenu vrstu veze s objektom druge klase. Agregacija i kompozicija posebna su vrsta asocijacije koje pokazuju odnos između definiranih klasa. Agregacija je prikazana s pomoću praznog dijamanta, dok je kompozicija prikazana s punim dijamantom. Dijagram klase za slučaj korištenja “Praćenje broja putnika u gradskom prijevozu” moguće je vidjeti na slici ispod (slika 11.).

[![Dijagram klase za praćenje broja putnikav2](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/45355c37-bd59-4687-b241-35234120abbe)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/45355c37-bd59-4687-b241-35234120abbe)

## Kompletan dijagram klasa

Na temelju definiranih dijagrama klasa, kreiran je kompletan dijagram klasa na kojemu je moguće vidjeti sve definirane klase, zajedno sa njihovim atributima i metodama. Kompletan dijagram klasa sastoji se od sljedećih klasa: 

1. Dijagram klase za slučaj korištenja "Definiranje vozila voznog parka gradskog prijevoza",
1. Dijagram slijeda za slučaj korištenja "Praćenje broja putnika gradskog prijevoza".

Navedene klase prethodno su opisane unutar sekcija : dijagram klasa UC1 i dijagram klasa UC2. Kompletan dijagram klasa moguće je vidjeti na slici ispod (slika 12.).

[![Kompletan dijagram klasa novi](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/14bee2fa-8ec4-47bd-9f7f-926c74f1ce21)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/14bee2fa-8ec4-47bd-9f7f-926c74f1ce21)

## Kompletan model podataka (ERA dijagram)

Sam ERA model prikazuje dio sustava programskog rješenja e-Bus. Prikazani ERA model sastoji se od ukupno 9 tablica (entiteta) koji su opisani definiranim atributima. Samim time, tablica „Zaposlenici“ sastoji se od sljedećih atributa : Id_zaposlenika, ime_zaposlenika, prezime_zaposlenika, korime i lozinka. Tablica „Vozila“ koristi se za praćenje i definiranje novih vozila voznog parka, te se sastoji od sljedećih atributa : Id_vozila, model_vozila, tablica_vozila, namjena_vozila i detaljne_informacije. Tablica "Vrste_vozila" koristi se za definiranje raznih vrsta dozila, te se sastoji od sljedećih atributa : Id_vrste_vozila, naziv_vrste_vozila i opis_vrste_vozila. Tablica „Vozni_red“ koristi se za praćenje i definiranje voznih redova, na temelju kojih se prati broj putnika gradskog prijevoza. Sama tablica sastoji se od sljedećih atributa : ID_voznog_reda, naziv_voznog_reda i ucestalost_prolaza. 

Tablica „Broj putnika“ omogućava zapis, te prikaz broja putnika ovisno o definiranim parametrima. Sama tablica sastoji se od sljedećih atributa : ID_popisa, naziv_popisa, broj_putnika i datum_pregleda. Tablice „Vozna_linija“, „Stanica“ i „Vrsta_stanice“ popratne su tablice, odnosno one su definirane iz potrebe korištenja testnih podataka, kako bi se ostali (odabrani dijelovi Use Case dijagrama) mogli provesti. Samim time, tablica „Vozna linija“ koristi se za praćenje i definiranje voznih linija od strane zaposlenika, i sastoji se od sljedećih atributa :  : ID_vozne_linije, naziv_vozne_linije, adresa_polazista i adresa_odredista. Tablica "Linija_stanica" koristi se kao slabi entitet prilikom povezivanja entiteta vezom više-više. Samim time tablica se sastoji od primarnih ključeva tablica, te dodatnog atributa redoslijed. Tablica „Stanica“ koristi se za definiranje i praćenje broja potrebnih stanica, te se samim time sastoji od sljedećih tributa : ID_stanice, adresa_stanice, mjesto_stanice, naziv_stanice i oznaka_stanice. Tablica „Vrsta_stanice“ koristi se za praćenje i definiranje vrsta stanica, te se sastoji od sljedećih atributa : ID_vrste_stanice, naziv_vrste i opis_vrste. Kompletan ERA model programskog rješenja "e-Bus" moguće je vidjeti na slici ispod (slika 13.).

[![ERA novi](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/8c9dddbd-2e04-4ecc-9317-2c9c3e6bd2f1)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/8c9dddbd-2e04-4ecc-9317-2c9c3e6bd2f1)

Prevođenjem kreiranog ERA modela, dobivena je relacijska shema koja je definirana programsko rješenje e-Bus. Primarni ključevi prikazani su podebljanim slovima, dok su vanjski ključevi prikazani s pomoću kosog teksta. Relacijska shema na temelju definiranog EVA modela je sljedeća : 

* Zaposlenici (**Id_zaposlenika**, ime_zaposlenika, prezime_zaposlenika, korime, lozinka),
* Vozila (**ID_vozila**, model_vozila, tablica_vozila, namjena_vozila, detaljne_informacije, _Id_zaposlenika__, _Id_vrste_vozila_),
* Vrste vozila (**Id_vrste_vozila**, naziv_vrste_vozila, opis_vrste_vozila),
* Vozni red (**ID_voznog_reda**, naziv_voznog_reda, učestalost_prolaza, _ID_vozne_linije, ID_vozila_),
* Broj putnika (**ID_popisa**, naziv_popisa, datum_pregleda, broj_putnika, _ID_voznog_reda_),
* Vozna linija (**ID_vozne_linije**, naziv_vozne_linije, adresa_polazista, adresa_odredista, redoslijed),
* Linija stanica (**ID_vozne_linije**, **ID_stanice**, redoslijed),
* Stanica (**ID_stanice**, adresa_stanice, mjesto_stanice, naziv_stanice, oznaka_stanice, _ID_vrste_stanice_),
* Vrsta stanice (**ID_vrste_stanice**, naziv_vrste_stanice, opis_stanice).

Za implementaciju funkcionalnosti unosa novog vozila, ERA model je sljedeći : 

[![ERA novi2](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/ff0833c4-0f67-45dc-8000-e7f8bd3a1d59)](https://github.com/foivz/pi2024-zadace-pzvonarek20/assets/162346923/ff0833c4-0f67-45dc-8000-e7f8bd3a1d59)

Samim time, relacijska shema navedenog ERA modela je sljedeća : 

* Zaposlenici (**Id_zaposlenika**, ime_zaposlenika, prezime_zaposlenika, korime, lozinka),
* Vozila (**ID_vozila**, model_vozila, tablica_vozila, namjena_vozila, detaljne_informacije, _Id_zaposlenika__, _Id_vrste_vozila_),
* Vrste vozila (**Id_vrste_vozila**, naziv_vrste_vozila, opis_vrste_vozila),