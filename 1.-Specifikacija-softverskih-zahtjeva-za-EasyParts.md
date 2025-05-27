Specifikacija softverskih zahtjeva za EasyParts

**Kolegij:** Programsko inženjerstvo

**Akademska godina:** 2024/2025

**Autor:** Matko Kanižaj

**Datum:** 21.3.2025.

# 1. Uvod

## 1.1. Svrha

Ovaj dokument definira specifikaciju softverskih zahtjeva za aplikaciju koja je namijenjena vlasniku i zaposlenicima tehnološke trgovine za jednostavnije navigiranje računalnih komponenti te kao pomoć kupcima pri odabiru kompatibilnih dijelova za njihovo računalo. Specifikacija zahtjeva je izrađena na temelju korisničkih zahtjeva dostavljenih od strane vlasnika IT trgovine. Ciljana skupina specifikacije zahtjeva su projekt menadžeri, dizajneri i programeri koji trebaju implementirati softversko rješenje, te testeri koji će provjeriti da rješenje ispunjava željene uvijete. Osim kao podloga za daljnji razvoj softverskog rješenja, ovaj dokument ima i svrhu ugovora između naručitelja (vlasnika IT trgovine) i izvođača, pa ciljana skupina čitatelja uključuje i naručitelja. Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.

## 1.2. Opseg

Tijekom rada u IT trgovini jedan od zadataka zaposlenika te trgovine je pomaganje kupcima da si odaberu pravilne komponente računala koje će pasati njihovom trenutnom računalu ili novom računalu kojega slažu. Obzirom na to da je svako računalo drugačije i ima drugačije dijelove taj proces zaposlenicima zna oduzimati značajni dio vremena. Osim toga postoji mogućnost da neinformirani kupac kupi dio koji mu ne paše uz računalo te zbog toga dolazi do većeg nego potrebnog broja reklamacija koje također radnici moraju procesirati. Naravno tu postoji i šansa da dođe do ljudske pogreške u kojoj radnik preporuči kupcu dio, ali se kasnije ispostavi da ta komponenta ipak nije kompatibilna sa računalom kupca. Osim nezadovoljstava kupca i trgovina također pati jer bude dobila lošiju reputaciju. S obzirom na ove probleme predlaže se softversko rješenje pod nazivom EasyParts. Ovaj softver je novo rješenje koje bi bilo uklopljeno na kioske. Softver je trenutno namijenjen isključivo za upotrebu u trgovini te bi na njemu mogli raditi i zaposlenici i kupci. Zaposlenicima bi bilo omogućeno unošenje i brisanje novih i starih komponenti. Osim toga zaposlenici bi imali mogućnost kreiranja preddefiniranih konfiguracija koje bi kupci mogli pregledati, usporediti sa svojima, te urediti po njihovoj želji. Osim uređivanja već napravljenih konfiguracija kupac bi imao mogućnost napraviti sam svoje računalo od nule. U tom procesu će mu aplikacija interaktivno pomagati, provjere i upozorenja kod nekompatibilnosti dijelova, usporedba dijelova i njihovih cijena te na kraju izrada izvještaja o konfiguracijama i analizu statističkih podataka. Nakon izrade odabira dijelova računala kupac ima mogućnost te dijelove podijeliti dalje bilo to prodavaču koji će još jednom provjeriti dijelove te asistirati kupcu u njegovoj kupnji. Kupac će također imati mogućnost proslijediti si tu konfiguraciju sebi ili poznaniku na email.

## 1.3. Definicije, akronimi i skraćenice

Kiosk računalo - Samostojeći terminal s aplikacijom dostupnom korisnicima u trgovini

Kompatibilnost - Mogućnost međusobnog funkcioniranja različitih računalnih komponenti

Konfiguracija - Skup odabranih računalnih komponenti koje čine cjeloviti sustav

Unaprijed definirane konfiguracije - Gotovi setovi računalnih komponenti koje zaposlenici kreiraju za brži odabir

Izvještaj - Dokument s detaljima o kreiranim konfiguracijama ili analizom prodaje

## 1.4. Reference

IEEE 830-1998 - Recommended Practice for Software Requirements Specifications.

## 1.5. Struktura dokumenta

U dugom poglavlju se opisuje interakcija kupca sa EasyParts te su navedene interakcije sa drugim sustavima i softverskim rješenjima. Zatim se opisuje

_U poglavlju 2 Evaluation Manager stavljamo u kontekst i opisujemo interakciju s korisnicima ali i drugim sustavima, softverskim rješenjima, hardverom, i komunikacijskim tehnologijama. Zatim, na sažet način opisujemo osnovne funkcije koje će Evaluation Manager izvršavati, karakteristike korisnika koji će koristiti softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja. U poglavlju 3 definiramo funkcionalne zahtjeve za Evaluation Manager na onoj razini detalja koja je dovoljna dizajnerima i programerima da započnu sa osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve. U poglavlju 4 definiramo nefunkcionalne zahtjeve za Evaluation Manager koje dizajneri i programeri trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa. U poglavlju 5 vizualiziramo način interakcije korisnika s Evaluation Manager-om na način da skiciramo grafičko korisničko sučelje_

# 2. Općeniti opis

## 2.1. Perspektiva proizvoda

EasyParts je samostalno softversko rješenje koje omogućuje zaposlenicima upravljanje katalogom računalnih komponenti, a kupcima interaktivno kreiranje konfiguracija. Ovaj softver će zamijeniti prijašnju interakciju između kupca i zaposlenika. Sustav komunicira s internom bazom podataka i omogućava pregled i ispis konfiguracija. Softversko rješenje sadrži aplikaciju koja će se nalaziti isključivo na kiosk računalima koja su locirana u poslovnici. Sa drugim sustavima koji nisu sastavni dio EasyParts, izravna interakcija nije predviđena. Nema potrebe korištenja hardverskih ili komunikacijskih tehnologija.

## 2.2. Funkcije proizvoda

Klijenti koju budu koristili EasyParts mogu očekivati iduće mogućnosti:

- Kreiranje konfiguracija od strane zaposlenika
- Unos novih komponenti
- Brisanje starih komponenti
- Odabir ili uređenje tih konfiguracija za klijenta
- Pomoć pri odabiranju dijelova za računalo (upozorenje u slučaju nekompatibilnosti)
- Mogućnost usporedbe različitih dijelova
- Dijeljenje završene konfiguracije putem emaila

## 2.3. Karakteristike korisnika

Korisnici za koje je ovaj softver namijenjen su zaposlenici i kupci IT trgovine. Zaposlenici će EasyParts koristiti u svrhe lakše komunikacije sa kupcima te kao alat za izradu konfiguracija te unos i brisanje komponenata. Svi zaposlenici imaju značajnu razinu računalne pismenosti i visoko tehničko znanje, ali će iskustvo među zaposlenicima varirati. Idući korisnik će biti kupac trgovine čija će znanja o računalima i računalne pismenosti jako varirati. Biti će kupaca koji možda znaju više od radnika, ali će isto tako biti kupaca koji se uopće ne razumiju u računala. Od svakog zaposlenika će se tražiti prijava u aplikaciju kako bi se mogla voditi evidencija o promjenama u bazi podataka te promjenama konfiguracije. Za kupce prijava neće biti potrebna.

## 2.4. Ograničenja

Pošto EasyParts koristi preddefiniranu bazu komponenata potrebno je onemogućiti kupcima da uređuju tu bazu te će zato biti potrebno osigurati da samo ovlaštene osobe, točnije zaposlenici, mogu uređivati navedenu bazu i uz to uređivati i unaprijed konfigurirana računala. Aplikacija je namijenjena za korištenje na Windows 10 i 11 računalima. Nadalje nije uočeno potrebu za postojanjem dodatnih ograničenja pošto se ne radi o kritičnoj domeni. Karakteristike današnjih računala su dovoljne za pokretanja EasyParts.

## 2.5. Pretpostavke i ovisnosti

Ažuriranje podataka o novim komponentama ovisi o zaposlenicima. Nadalje provjera kompatibilnosti je ovisi o točno definiranim specifikacijama komponenta.

## 2.6. Ostalo

Nema potrebe za elaboracijom dodatnih aspekata.

# 3. FUNKCIONALNI ZAHTJEVI

| **Identifikator** | FZ-1 |
| --- | --- |
| **Zahtjev** | Sustav će zaposlenicima omogućiti rad nad bazom komponenata. |
| **Obrazloženje** | Potreban je ograničiti pristup ovim promjenama da ih samo ovlaštene osobe (zaposlenici) mogu uređivati pošto se radi o informacijama koje moraju biti točne. |
| **Način provjere** | Ukoliko se unesu točni podatci za prijavu to će rezultirati u omogućenju daljnjeg radna u sustavu. U slučaju netočne prijave autentifikacija treba biti neuspješna i neće biti moguće raditi izmjene na sustavu. |
| **Prioritet \[1-5\]** | 1   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-2 |
| --- | --- |
| **Zahtjev** | Za svaku posebnu komponentu sustav će omogućiti unos njenog naziva, vrste, proizvođača, cijenu i specifikacije za tu komponentu. |
| **Obrazloženje** | Svi ovi elementi su potrebni kupcu kako bi bio informiran o tome što kupuje i za koju cijenu te da ne mora individualno pretraživati svaku komponentu na internetu. |
| **Način provjere** | Opis komponente mora biti vidljiv u EasyParts nakon unosa |
| **Prioritet \[1-5\]** | 2   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-3 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti uvoz podataka o komponentama iz datoteke koja sadrži komponente koje trgovina prodaje. |
| **Obrazloženje** | Za početak rada je potrebno unijeti sve komponente kojima trgovina raspolaže. |
| **Način provjere** | Nakon uvoza podataka o komponentama svi podatci moraju biti vidljivi u EasyParts. |
| **Prioritet \[1-5\]** | 1   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-4 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti usporedbu komponenti koje kupac odabere. |
| **Obrazloženje** | Ukoliko kupac nije siguran koja mu komponenta bolje paše i koja se više isplati, ima mogućnost usporediti više njih i pronaći njemu najbolju. |
| **Način provjere** | Uzmemo različite komponente i unutar sustava mora biti vidljiva usporedba komponenata. |
| **Prioritet \[1-5\]** | 4   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-5 |
| --- | --- |
| **Zahtjev** | Sustav će zaposlenicima omogućiti kreiranje preddefiniranih konfiguracija. |
| **Obrazloženje** | Funkcionalnost je potrebna kupcima koji nisu dovoljno iskusni u slaganju vlastitog računala, a ona im pruža opciju da ne moraju krenuti iz nule već imaju mogućnost eventualno malo izmijeniti tu konfiguraciju. |
| **Način provjere** | Unutar sustava jasno mora biti vidljiva opcija za odabir preddefiniranih konfiguracija te nakon odabira opcije postoji mogućnost preuređenja ili kupnje. |
| **Prioritet \[1-5\]** | 3   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-6 |
| --- | --- |
| **Zahtjev** | Sustav će kupcu omogućiti dijeljenje konfiguracije zaposlenicima ili na privatni email. |
| **Obrazloženje** | Nakon slaganja konfiguracije ukoliko kupac ima želju kupiti to računalo mora imati mogućnost poslati konfiguraciju zaposleniku koji će ju još jednom pregledati i prodati je kupcu. Ukoliko si kupac želi samo spremiti konfiguraciju da ju doma pregleda ili podijeli s prijateljima imati će mogućnosti poslati si ju. |
| **Način provjere** | Kada završimo sa nekom konfiguracijom treba postojati opcija za dijeljenje te konfiguracije. |
| **Prioritet \[1-5\]** | 2   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-7 |
| --- | --- |
| **Zahtjev** | Sustav će obavijestiti kupca ukoliko neka komponenta nije kompatibilna. |
| **Obrazloženje** | Ukoliko kupac odabere neku komponentu koja ne paše njegovoj specifikaciji koju radi kupac o tome mora biti obavješten na jasan način. |
| **Način provjere** | Odabrati nekompatibilne dijelove i provjeriti dolazi li poruka upozorenja |
| **Prioritet \[1-5\]** | 1   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-8 |
| --- | --- |
| **Zahtjev** | Sustav će kupcu omogućiti pregled završene konfiguracije te ispisati izvještaj koji će prikazati sve specifikacije napravljenog računala. |
| **Obrazloženje** | Kupac treba imati opciju vidjeti svojstva tog računala kao što su jačina procesora, RAM, VRAM, količina memorije, cijena i sl. |
| **Način provjere** | Nakon izrađene konfiguracije treba postojati mogućnost za prikaz izvještaja o računalu koji ima sve podatke o tom računalu. |
| **Prioritet \[1-5\]** | 4   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

| **Identifikator** | FZ-9 |
| --- | --- |
| **Zahtjev** | Sustav će omogućiti ispis svih dijelova u skladištu |
| **Obrazloženje** | Zaposlenicima treba postojati mogućnosti da filtriraju i ispisu sve komponente radi lakšeg praćenja njihovog stanja. |
| **Način provjere** | Nakon unosa podataka u bazu isprobati ispis određene vrste komponente. |
| **Prioritet \[1-5\]** | 2   |
| **Izvor/Porijeklo** | Softver za odabir računalnih komponenata i sastavljanje računala u trgovini informatičke opreme |

## 3.1. Dinamika realizacije zahtjeva

U prvoj verziji softvera biti će realizirani zahtjevi sa najvećim prioritetom:

FZ-1 - Sustav će zaposlenicima omogućiti rad nad bazom komponenata

FZ-2 - Za svaku posebnu komponentu sustav će omogućiti unos njenog naziva, vrste, proizvođača, cijenu i specifikacije za tu komponentu

FZ-3 - Sustav će omogućiti uvoz podataka o komponentama iz datoteke koja sadrži komponente koje trgovina prodaje

FZ-6 - Sustav će kupcu omogućiti dijeljenje konfiguracije zaposlenicima ili na privatni email

FZ-7 - Sustav će obavijestiti kupca ukoliko neka komponenta nije kompatibilna

FZ-9 - Sustav će omogućiti ispis svih dijelova u skladištu

U kasnijim verzijama biti će realizirane:

FZ-4 – Sustav će omogućiti usporedbu komponenti koje kupac odabere

FZ-5 – Sustav će zaposlenicima omogućiti kreiranje preddefiniranih konfiguracija.

FZ-8 - Sustav će kupcu omogućiti pregled završene konfiguracije te ispisati izvještaj koji će prikazati sve specifikacije napravljenog računala

# 4. NEFUNKCIONALNI ZAHTJEVI

## 4.1. Izgled softvera

NFZ-1 – Sustav će biti prilagođen za rad na kiosk računalu

NFZ-2 – Sustav će pratiti formalan stil izgleda grafičkog sučelja

## 4.2. Upotrebljivost softvera

Nema zahtijeva za upotrjebljivost softvera.

## 4.3. Performanse softvera

NFZ-3 – Sustav će istovremeno moći koristiti 10 korisnika

NFZ-4 – Sustav će biti dostupan 24 sata na dan, svaki dan u godini

## 4.4. Izvođenje softvera i okruženje

NFZ-5 – Sustav treba raditi na računalima koja koriste Windows 10 ili novije operacijske sustave

## 4.5. Sigurnost i privatnost

Nema zahtijeva vezano uz sigurnost i privatnost.

## 4.6. Ostalo

Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

## 5. SKICE ZASLONA

![Skica zaslona za prijavu zaposlenika u sustav](https://github.com/user-attachments/assets/7090a1d0-d2e3-452e-840a-d46f9a84e7ee)

![Skica zaslona za upozorenje nekompatibilnosti](https://github.com/user-attachments/assets/714e9387-a4b7-4309-b436-eda2fd6435e4)

![Skica zaslona za unos i uređivanje komponenti](https://github.com/user-attachments/assets/8b085512-b5a6-4715-a8ef-9ce977cd136a)
