# Specifikacija softverskih zahtjeva za EasyParts
Kolegij: Programsko inženjerstvo

Akademska godina: 2024/2025

Autor: Matko Kanižaj

Datum: 21.3.2025.

## 1. UVOD
### 1.1. Svrha
Ovaj dokument definira specifikaciju softverskih zahtjeva za aplikaciju koja je namijenjena vlasniku i zaposlenicima tehnološke trgovine za jednostavnije navigiranje računalnih komponenti te kao pomoć kupcima pri odabiru kompatibilnih dijelova za njihovo računalo. Specifikacija zahtjeva je izrađena na temelju korisničkih zahtjeva dostavljenih od strane vlasnika IT trgovine. Ciljana skupina specifikacije zahtjeva su projekt menadžeri, dizajneri i programeri koji trebaju implementirati softversko rješenje, te testeri koji će provjeriti da rješenje ispunjava željene uvijete. Osim kao podloga za daljnji razvoj softverskog rješenja, ovaj dokument ima i svrhu ugovora između naručitelja (vlasnika IT trgovine) i izvođača, pa ciljana skupina čitatelja uključuje i naručitelja. Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications. 
### 1.2. Opseg
Tijekom rada u IT trgovini jedan od zadataka zaposlenika te trgovine je pomaganje kupcima da si odaberu pravilne komponente računala koje će pasati njihovom trenutnom računalu ili novom računalu kojega slažu. Obzirom na to da je svako računalo drugačije i ima drugačije dijelove taj proces zaposlenicima zna oduzimati značajni dio vremena. Osim toga postoji mogućnost da neinformirani kupac kupi dio koji mu ne paše uz računalo te zbog toga dolazi do većeg nego potrebnog broja reklamacija koje također radnici moraju procesirati. Naravno tu postoji i šansa da dođe do ljudske pogreške u kojoj radnik preporuči kupcu dio, ali se kasnije ispostavi da ta komponenta ipak nije kompatibilna sa računalom kupca. Osim nezadovoljstava kupca i trgovina također pati jer bude dobila lošiju reputaciju. S obzirom na ove probleme predlaže se softversko rješenje pod nazivom EasyParts. Ovaj softver je novo rješenje koje bi bilo uklopljeno na kioske. Softver je trenutno namijenjen isključivo za upotrebu u trgovini te bi na njemu mogli raditi i zaposlenici i kupci. Zaposlenicima bi bilo omogućeno unošenje i brisanje novih i starih komponenti. Osim toga zaposlenici bi imali mogućnost kreiranja preddefiniranih konfiguracija koje bi kupci mogli pregledati, usporediti sa svojima, te urediti po njihovoj želji. Osim uređivanja već napravljenih konfiguracija kupac bi imao mogućnost napraviti sam svoje računalo od nule. U tom procesu će mu aplikacija interaktivno pomagati, provjere i upozorenja kod nekompatibilnosti dijelova, usporedba dijelova i njihovih cijena te na kraju izrada izvještaja o konfiguracijama i analizu statističkih podataka. Nakon izrade odabira dijelova računala kupac ima mogućnost te dijelove podijeliti dalje bilo to prodavaču koji će još jednom provjeriti dijelove te asistirati kupcu u njegovoj kupnji. Kupac će također imati mogućnost proslijediti si tu konfiguraciju sebi ili poznaniku na email. 
### 1.3. Definicije, akronimi i skraćenice
Kiosk računalo - Samostojeći terminal s aplikacijom dostupnom korisnicima u trgovini
Kompatibilnost - Mogućnost međusobnog funkcioniranja različitih računalnih komponenti
Konfiguracija - Skup odabranih računalnih komponenti koje čine cjeloviti sustav
Unaprijed definirane konfiguracije - Gotovi setovi računalnih komponenti koje zaposlenici kreiraju za brži odabir
Izvještaj - Dokument s detaljima o kreiranim konfiguracijama ili analizom prodaje

### 1.4. Reference
IEEE 830-1998 - Recommended Practice for Software Requirements Specifications.
### 1.5. Struktura dokumenata
U dugom poglavlju se opisuje interakcija kupca sa EasyParts te su navedene interakcije sa drugim sustavima i softverskim rješenjima. Zatim se opisuje koje su funkcijske značajke softvera te se analizira vrsta korisnika softvera. U trećem poglavlju se detaljno opisuju svi funkcijski zahtjevi softverskog rješenja te su zatim navedeni koji zahtjevi će biti realizirani u prvoj verziji, a koji u kasnijoj. Nakon toga slijede ne funkcijski zahtjevi i na kraju se nalaze skice važnih sučelja.
## 2. OPĆENITI OPIS 
### 2.1. Perspektiva proizvoda
EasyParts je samostalno softversko rješenje koje omogućuje zaposlenicima upravljanje katalogom računalnih komponenti, a kupcima interaktivno kreiranje konfiguracija. Ovaj softver će zamijeniti prijašnju interakciju između kupca i zaposlenika. Sustav komunicira s internom bazom podataka i omogućava pregled i ispis konfiguracija. Softversko rješenje sadrži aplikaciju koja će se nalaziti isključivo na kiosk računalima koja su locirana u poslovnici. Sa drugim sustavima koji nisu sastavni dio EasyParts, izravna interakcija nije predviđena. Nema potrebe korištenja hardverskih ili komunikacijskih tehnologija. 
### 2.2. Funkcije proizvoda
Klijenti koju budu koristili EasyParts mogu očekivati iduće mogućnosti:
* Kreiranje konfiguracija od strane zaposlenika
* 	Unos novih komponenti
* 	Brisanje starih komponenti
* 	Odabir ili uređenje tih konfiguracija za klijenta
* 	Pomoć pri odabiranju dijelova za računalo (upozorenje u slučaju nekompatibilnosti)
* 	Mogućnost usporedbe različitih dijelova
* 	Dijeljenje završene konfiguracije putem emaila

### 2.3. Karakteristike korisnika
Korisnici za koje je ovaj softver namijenjen su zaposlenici i kupci IT trgovine. Zaposlenici će EasyParts koristiti u svrhe lakše komunikacije sa kupcima te kao alat za izradu konfiguracija te unos i brisanje komponenata. Svi zaposlenici imaju značajnu razinu računalne pismenosti i visoko tehničko znanje, ali će iskustvo među zaposlenicima varirati. Idući korisnik će biti kupac trgovine čija će znanja o računalima i računalne pismenosti jako varirati. Biti će kupaca koji možda znaju više od radnika, ali će isto tako biti kupaca koji se uopće ne razumiju u računala.  Od svakog zaposlenika će se tražiti prijava u aplikaciju kako bi se mogla voditi evidencija o promjenama u bazi podataka te promjenama konfiguracije. Za kupce prijava neće biti potrebna
### 2.4. Ograničenja
Pošto EasyParts koristi preddefiniranu bazu komponenata potrebno je onemogućiti kupcima da uređuju tu bazu te će zato biti potrebno osigurati da samo ovlaštene osobe, točnije zaposlenici, mogu uređivati navedenu bazu i uz to uređivati i unaprijed konfigurirana računala. Aplikacija je namijenjena za korištenje na Windows 10 i 11 računalima. Nadalje nije uočeno potrebu za postojanjem dodatnih ograničenja pošto se ne radi o kritičnoj domeni. Karakteristike današnjih računala su dovoljne za pokretanja EasyParts. 
### 2.5. Pretpostavke i ovisnostiž
### 2.6. Ostalo
## 3. FUNKCIONALNI ZAHTJEVI
### 3.1. Dinamika realizacije zahtjeva
## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
### 4.2. Upotrebljivost softvera
### 4.3. Perforamanse softvera
### 4.4. Izvođenje softvera i okruženje
### 4.5. Sigurnosti i privatnost
### 4.6. Ostalo