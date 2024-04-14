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
