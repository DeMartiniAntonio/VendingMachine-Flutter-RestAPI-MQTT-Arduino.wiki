# 1. Detaljna specifikacija projekta

## 1.1 Arhitektura sustava
[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/10c64204-23be-419e-a2c3-2cc753c8c1d2)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/10c64204-23be-419e-a2c3-2cc753c8c1d2)

Slika prikazuje arhitekturu sustava. Mobilna aplikacija omogućuje korisnicima da putem mobilne aplikacije skeniraju QR kod na aparatu za prodaju. Komunikacija aplikacije s bazom i MQTT-om pomoću API upita. API upitima aplikacija izvršava funkciju registracije korisnika, prijave korisnika, identificiranje aparata za prodaju na kojoj je korisnik skenirao kod u svrhu kupovine na tom aparatu, dohvaćanje cijene proizvoda te nakon uspješnog plaćanja, šalje se signal za izbacivanje proizvoda korisniku.

Kada korisnik odabere da želi izvršiti plaćanje, mobilna aplikacija koristi integraciju s Revolutom za procesiranje plaćanja. Mobilna aplikacija šalje odgovarajući zahtjev prema Revolut API-ju s podacima o plaćanju. Revolut API provjerava valjanost podataka i izvršava plaćanje s korisnikovog računa. Nakon što je plaćanje uspješno provedeno, MQTT protokol šalje signal Arduino mikrokontroleru. Mikrokontroler je povezan s fizičkim uređajem u našem slučaju LED lampicom koja simbolizira izvršenu transakciju. Kada Arduino mikrokontroler primi signal putem MQTT-a, aktivira se LED lampica kako bi vizualno prikazao da je transakcija uspješno izvršena.

Osim mobilne aplikacije, postoji i web aplikacija namijenjena administratorima sustava. Web aplikacija ima korisničko sučelje (UI) koje omogućuje administratorima pregled i upravljanje uređajima, kao i pregled transakcija i statistike transakcija. Web aplikacija komunicira s API-jem kako bi dobila potrebne podatke iz baze podataka. Kroz API, web aplikacija šalje zahtjeve prema bazi podataka i dobiva odgovore s relevantnim informacijama. Na temelju tih podataka, web aplikacija generira odgovarajući prikaz na korisničkom sučelju za administratore.

## 1.2 Funkcionalnost aplikacije

**Mobilna aplikacija**

1. Registracija
  * Korisnik pri registraciji upisuje ime, prezime, email te lozinku koju upisuje dva puta kako bi se potvrdio unos i izbjegao slučajno krivi unos

2. Login
* Korisnik se prijavljuje s korisničkim imenom i lozinkom

3. Skeniranje QR koda
* Korisnik pristaje dati aplikaciji pristup kameri
* Izvršava se skeniranje QR koda

4. Plaćanje
* Korisnik odabire način plaćanja
* Plačanje se izvršava putem Revoluta
* Sve tri vrste plaćanja modularno su integrirane u aplikaciju, što uvelike olakšava dodavanje novog modula tj. novog načina plaćanja.   

**UI**
1. Prijava
*  Korisnik se prijavljuje s korisničkim imenom i lozinkom
*  Korisnik mora biti Administrator kako bi mogao pristupiti aplikaciji

2. Početna stranica
* Korisnik ima pregled uređaja na Google mapi
* Uređaji su označeni crvenom bojom te svojim ID-jem
* Ovisno o tome je li uređaj aktivan ili ne, oznaka će biti tamnija, odnosno svjetlija

3. Uređaji
*  Korisnik ima pregled uređaja
* Aktivni uređaji se mogu deaktivirati, a ne aktivni aktivirati
* Moguće je urediti podatke o uređajima
* Korisnik može dodati nove uređaje i izbrisati postojeće

4. Transakcije
* Pregled podataka o transakcijama
* Filtriranje tablice 

5. Statistika
* Grafikon koji prikazuje kretanje transakcija po danima
* Kalendar u kojem su dani s transakcijama istaknuti bojom

6. Profil
* Pregled i upravljanje korisničkim podacima

## 1.3 ERA model
[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/f45eb7ce-394b-4b37-b6b0-80c2445beae6)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/f45eb7ce-394b-4b37-b6b0-80c2445beae6)

U našem ERA model nalazi se 5 entiteta: Roles, Users, Events, Devices, Login. Tablica Users koja se sastoji od atributa User_ID, First_name, Last_name, Email, Password i vanjskog ključa od tablice Roles zbog toga što User može imati više uloga, ovom slučaju to su admin i korisnik . Tablica Login služi nam prilikom registracije unutar aplikacije. Tablica Devices sastoji se od atributa: Device_ID, Lat, Long, Stock, Price i Active. Ovi atributi služe nam kako bi mogli odrediti točnu poziciju automata, njihove zalihe, cijenu proizvoda i procjeniti da li je automat trenutno aktivan. Neke od tih atributa koristimo kod prikaza na karti, i uvida u stanje uređaja. Tablica Events sastoji se od atributa:Event_ID, Date_time i vanjskih ključeva User_id i Device_id na istoimene tablice. Kasnije nam također služi kako bi pohranili moguće Evente na aplikaciji tj. transakcije korisnika. Kada je User nešto kupio, u koje vrijeme, koji je to User i i sa kojeg automata.

# 2. Korištene tehnologije
## 2.1 UI
**Login**

Početni ekran za prijavu u aplikaciju. Unosi se korisničko ime i lozinka te klikom na gumb “Sign In” korisnik ulazi u aplikaciju. Postoji mogućnost prijave putem facebook računa i putem google računa.

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/0b8d45f0-6e25-4af4-90ea-8714b06652b4)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/0b8d45f0-6e25-4af4-90ea-8714b06652b4)

**Dashboard**

Početni ekran nakon prijave u aplikaciju. Kartica “Dashboard” prikazuje mapu na kojoj korisnik može vidjeti sve lokacije na kojima se uređaji nalaze.

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/9702346f-db82-4d2d-a647-48a16d9f9596)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/9702346f-db82-4d2d-a647-48a16d9f9596)

**Devices**

Klikom na karticu “Devices” otvara se prozor koji sadrži popis svih uređaja. Svaki uređaj ima svoju karticu na kojoj se nalazi gumb “Zaustavi” koja omogućava korisniku da u svakom trenutku zaustavi rad odabranog uređaja. Također za svaki uređaj posebno piše koliko dugo vremena je u uporabi. Uz to na stranici se nalaze dva gumba - “Dodaj proizvod” koji omogućuje korisniku da doda novi uređaj i unese sve podatke za njega i gumb “Uredi uređaj” koji omogućuje korisniku da izvrši promjene podataka na uređaju kao npr. lokacija i sl..

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/727653de-bc13-41ef-92bd-34034eb835a6)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/727653de-bc13-41ef-92bd-34034eb835a6)

**Events**

Kartica “Events” prikazuje sve uređaje te omogućuje pretragu uređaja u search baru. Prilikom klika na jedan od uređaja sa desne strane otvara se popis nedavnih transakcija na odabranom uređaju te se za svaku transakciju mogu pregledati detalji plaćanja.

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/6eb52b5b-a7c4-4198-a6fd-a15025d25d55)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/6eb52b5b-a7c4-4198-a6fd-a15025d25d55)

**Statistics**

Klikom na karticu “Statistics” otvara se prozor gdje će se ispisivati statistika vezana uz podatke koje ćemo dobivati od uređaja kao npr. najčešće vrijeme korištenja uređaja…

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/e1048e20-d6ab-46f4-b4d7-0841534cb30d)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/e1048e20-d6ab-46f4-b4d7-0841534cb30d)

## 2.2 API

Primarna svrha aplikacijskog programskog sučelja je ponuda usluge međusobne komunikacije drugim dijelovima softwarea, u našem slučaju je to interakcija baze podataka, aplikacije, korisničkog sučelja i MQTTa. Prikaz međusobne komunikacije vidljiv je i na slici koja slijedi.

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/8aacee49-d1b2-401d-a726-38633a7928f3)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/8aacee49-d1b2-401d-a726-38633a7928f3)

Implementacija će biti u C#/ .NET okruženju koristeći standardne HTTP metode, mogući odgovori zahtjeva prikazani su u tablici koja slijedi u kojoj je kratko naznačeno i za što se koristi pojedina HTTP metoda.

HTTP metoda | CRUD | Uspješan odgovor | Neuspješan odgovor
----------- | ---- | -----------------| ------------------
POST | Kreirati | 200 (OK) | 404 (Bad Request)
GET | Čitati | 200 (OK) | 404 (Bad Request), 404 (Not Found)
PUT | Ažurirati | 200 (OK) | 404 (Not Found)
DELETE | Obrisati | 200 (OK) | 404 (Bad Request), 404 (Not Found)

Baza podataka sastoji se od pet tablica. Tablica 2 sadrži popis tablica u bazi podataka te njihov odnos s implementiranim radnjama nad njima.  Znak kvačice ( :heavy_check_mark: ) označava da je radnja implementirana nad tom tablicom dok negaciju te tvrdnje predstavlja oznaka ( :heavy_multiplication_x: ).

Nakon tablice slijedi konkretan opis korištenja HTTP zahtjeva u aplikaciji popraćen primjerima.

Naziv tablice | Get all | Get one | Update | Delete | Add
------------- | ------- | ------- | ------ | ------ | ---
Roles | ( :heavy_check_mark: )  |  ( :heavy_check_mark: ) |  ( :heavy_multiplication_x: ) |  ( :heavy_check_mark: ) |  ( :heavy_check_mark: )
Login |  ( :heavy_check_mark: ) | ( :heavy_check_mark: )  |  ( :heavy_multiplication_x: ) |  ( :heavy_check_mark: ) |  ( :heavy_check_mark: )
Devices | ( :heavy_check_mark: )  | ( :heavy_check_mark: )  | ( :heavy_check_mark: )  | ( :heavy_check_mark: )  |  ( :heavy_check_mark: )
Users |  ( :heavy_check_mark: ) |  ( :heavy_check_mark: ) |  ( :heavy_check_mark: ) | ( :heavy_check_mark: ) |  ( :heavy_check_mark: )
Events | ( :heavy_check_mark: )  | ( :heavy_check_mark: )  |  ( :heavy_check_mark: ) |  ( :heavy_check_mark: ) | ( :heavy_check_mark: ) 

1. HttpGet
HttpGet zahtjev šalje se prilikom dohvaćanja podataka iz baze, u konkretnom slučaju to se odnosi na:
* dohvaćanje svih podataka iz pojedine tablice  
* dohvaćanje jednog određenog podatka definiranog po ID-u
* osiguravanje jedinstvene email adrese prilikom registracije
* dohvaćanje korisnika prilikom logina
1.1.  Dohvaćanje svih zapisa tablice u bazi podataka
Prilikom slanja ovoga zahtjeva metodom GetAll potrebno je poslati ključnu riječ kojom se definira iz koje tablice se žele dohvatiti podatci.

Moguće ključne riječi:
* users
* devices
* events
* roles
* login

Zahtjev nije osjetljiv na velika i mala slova no ako se upiše neka druga riječ zahtjev vraća 404 “Bad Request“ odgovor.

Primjer zahtjeva za dohvaćanje svih zapisa iz tablice Devices:
https://air2218.mobilisis.hr/api/api/VendingMachine/GetAll?ObjectsType=devices

1.2. Dohvaćanje određenog podatka iz tablice

Slanje ovoga zahtjeva podrazumijeva slanje ID-a kojim će se identificirati zapis koji je potrebno dohvatiti te ključnu riječ kojoj se definira tablica u bazi podataka iz koje se dohvaća zapis, implementirano je u metodi GetOne.

Moguće ključne riječi:
* user
* device
* event
* role
* login

Zahtjev nije osjetljiv na velika i mala slova no ako se upiše neka druga riječ zahtjev vraća 404 “Bad Request“ odgovor. U slučaju kada se u tablici ne nalazi zapis sa zahtijevanim ID-om zahtjev vraća 404 “Not Found“.

Primjer zahtjeva za dohvaćanje prvog zapisa iz tablice Devices: 
https://air2218.mobilisis.hr/api/api/VendingMachine/GetOne?id=1&ObjectType=device

1.3. Osiguravanje jedinstvene mail adrese prilikom registracije

Koristeći metodu UniqueEmail šalje se email adresa kojoj se korisnik pokušava registrirati. Ako korisnik s tom adresom postoji u bazi podataka odgovor je 404 “Bad Request“ i pronađeni korisnik. U slučaju da ne postoji takav korisnik odgovor je 200 “OK“.

Primjer zahtjeva za provjeru mail adrese [primjer@primjer.hr](mailto:primjer@primjer.hr):
https://air2218.mobilisis.hr/api/api/VendingMachine/UniqueEmail?email=primjer%40primjer.hr

1.4. Dohvaćanje korisnika prilikom logina

Ovim zahtjevom šalje se mail adresa i lozinka kojom se korisnik želi prijaviti, a naziv metode je LoginRequest. Ako u bazi ne postoji korisnik koji ima identične podatke vraća s odgovor  404 “Not Found“, inače je odgovor 200 “OK“ i pronađeni korisnik.

Primjer zahtjeva s emailom [primjer@primjer.hr](mailto:primjer@primjer.hr) i lozinkom primjer :
https://air2218.mobilisis.hr/api/VendingMachine/LoginRequest?email=primjer%40primjer.hr&password=primjer

2. HttpPost
Ovaj zahtjev šalje se u slučaju dodavanja zapisa u bazu podataka. Moguće je poslati pet različitih vrsta post zahtjeva, za svaku tablicu po jedan (AddDevice, AddUser, AddRole, AddLogin, AddEvent). 

Prilikom slanja zahtjeva za dodavanje u tablicu Roles šalje se samo string description dok se kod dodavanja u tablicu Login šalje user_id tipa Integer i date_time tipa DateTime. Kod slanja zahtjeva za dodavanje u ostalim tablicama koristi se određena request body shema koja odgovara tipu podatka tablice u koju se dodaje.

* Shema za tablicu Devices
{
  "lat": 0,
  "long": 0,
  "stock": 0,
  "price": 0,
  "active": true
}

* Shema za tablicu Users
{
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "password": "string",
  "role_id": 0
}

* Shema za tablicu Events
{
  "user_id": 0,
  "device_id": 0,
  "date_time": "2023-03-06T10:54:50.537Z"
}

Primjer zahtjeva za dodavanje novog zapisa u tablicu Devices:
zahtjev: https://air2218.mobilisis.hr/api/api/VendingMachine/AddDevice

body:
 {
  "lat": 46.31,
  "long": 16.36,
  "stock": 78,
  "price": 1.10,
  "active": true
}

headres:
 KEY: Content-Type 
 VALUE: application/json

3. HttpPut

Http zahtjev Put šalje se prilikom ažuriranja podatka u bazi, a moguć je za tri tablice, Devices, Users i Events (UpdateDevice, UpdateUser i UpdateEvent). Zahtjev za ažuriranje zapisa sastoji se od ID-a kojim se identificira zapisa za ažuriranje te request body sheme koja je specifična za svaku tablicu:

* Shema za tablicu Devices
{
  "lat": 0,
  "long": 0,
  "stock": 0,
  "price": 0,
  "active": true
}

Shema za tablicu Users
{
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "password": "string",
  "role_id": 0
}

Primjer zahtjeva za ažuriranje zapisa kojemu je ID jednak 15 u tablici Devices:
zahtjev: https://air2218.mobilisis.hr/api/api/VendingMachine/UpdateDevice?id=15

body:
{
    "lat": 46.31,
    "long": 16.36,
    "stock": 78,
    "price": 2.10,
    "active": false
}

headres:
 KEY: Content-Type 
 VALUE: application/json

* Shema za tablicu Events
{
  "user_id": 0,
  "device_id": 0,
  "date_time": "2023-03-06T10:54:50.537Z"
}


4. HttpDelete

Kao što i sama riječ kaže, ova metoda omogućava brisanje zapisa iz baze. Za uspješno brisanje potrebno je poslati ID zapisa i ključnu riječ kojom će se odrediti iz koje tablice je potrebno obrisati zapis.

Moguće ključne riječi:
* user
* device
* event
* role
* login

Zahtjev nije osjetljiv na velika i mala slova no ako se upiše neka druga riječ zahtjev vraća 404 “Bad Request“ odgovor. U slučaju kada se u tablici nalazi zapis sa zahtijevanim ID-om zahtjev vraća 200 “OK“ i obrisani objekt. Ukoliko se zapis sa zadanom identifikacijom ne nalazi u odabranoj tablici odgovor je 404 “Not Found“.

Primjer zahtjeva za brisanje zapisa u tablici Devices kojemu je ID jednak 15:
https://air2218.mobilisis.hr/api/api/VendingMachine?id=15&ForDelete=device

## 2.3 Mobilna aplikacija

* Login funkcionalnost u mobilnoj aplikaciji služi korisniku da se prijavi u aplikaciju kako bi mogao nastaviti sa kupovinom željenog proizvoda. Prilikom prijave, trebaju biti uneseni validni podatci. Ukoliko korisnik ne postoji u bazi aplikacija ispisuje grešku.

[![login](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/919274d8-2a12-43ca-adc0-2536460e8413)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/919274d8-2a12-43ca-adc0-2536460e8413)

* Korisnik koji prvi put pokreće aplikaciju se treba registrirati. Prilikom registracije korisnik treba unijeti dobre podatke. Ukoliko je loš format maila, polje lozinke i ponovljene lozinke nisu identične ili u bazi postoji korisnik sa istim mailom, aplikacija izbacuje grešku i korisniku nudi priliku da upiše ispravne podatke.

[![registracija](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/b95ac5f2-e516-428b-9b1a-5d2884da5845)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/b95ac5f2-e516-428b-9b1a-5d2884da5845)

* Nakon uspješne prijave korisnik se može odjaviti sa aplikacije ili može skenirati QR kod na uređaju kod kojeg se nalazi i želi kupiti proizvod.

[![q](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/ac7843a4-16f9-4bf6-8b93-cca9531e315f)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/ac7843a4-16f9-4bf6-8b93-cca9531e315f)

* Nakon uspješnog skeniranja QR koda i identificiranja uređaja, aplikacija nudi korisniku opciju plaćanja. Implementirano je Revolut plaćanje gdje se poziva API za poziv order-a u kojem se šalju sve potrebne informacije te se za rensponse dobije linka na kojem se plaćanje izvršava. Korisnikovom uplatom se dobije Revolut API odgovor o uspješnom plaćanju nakon kojeg se šalje MQTT signal za izbacivanjem proizvoda iz aparata.  
 
[![payment](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/f748c45f-af97-4ff9-9fb9-5d8c656d5a93)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/f748c45f-af97-4ff9-9fb9-5d8c656d5a93)

[![payment2](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/db17cc38-1f42-4bb5-a519-3cf1681ac43b)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/db17cc38-1f42-4bb5-a519-3cf1681ac43b)

* Dodan je i template za drugu opciju za kartično plaćanje koje se može dovršiti ovisno o željenoj potrebi.

[![payment3](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/2712320d-3cea-4812-96ad-bcd91053ebc9)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/2712320d-3cea-4812-96ad-bcd91053ebc9)

[![payment4](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/7d6cc0e1-e2f3-48e6-9c12-627d899ac463)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/7d6cc0e1-e2f3-48e6-9c12-627d899ac463)


## 2.4 MQTT

MQTT je otvoreni protokol za razmjenu poruka koji mrežnim klijentima s ograničenim resursima pruža jednostavan način za distribuciju telemetrijskih informacija u okruženjima niske propusnosti. MQTT je stvoren kao protokol s malim opterećenjem kako bi se prilagodio propusnosti i CPU ograničenjima, Dizajniran za rad u ugrađenom okruženju gdje može pružiti pouzdan i učinkovit put za komunikaciju. MQTT je dobar izbor za bežične mreže koje imaju različite razine kašnjenja zbog povremenih ograničenja propusnosti ili nepouzdanih veza. Protokol ima primjenu u industrijama od automobilske preko energetske do telekomunikacija.

MQTT sesija podijeljena je u četiri faze: connection, authentication, communication and terminator. Klijent počinje stvaranjem veze Transmission Control Protocol/Internet Protocol ( TCP/IP ) s brokerom korištenjem standardnog porta ili prilagođenog porta definiranog od strane brokerovih operatera. Prilikom stvaranja veze, važno je prepoznati da bi poslužitelj mogao nastaviti staru sesiju ako mu je dostavljen ponovno korišten identitet klijenta. Osnovni koncepti MQTT-a su:

* Publis/subscribe – jedan uređaj dijeli poruke (messages) s drugim uređajima (publis). Uređaji koji žele prihvatiti poruke prvog uređaja se pretplaćuju (subscribe) na prvi uređaj te tako drugi uređaj prima poruku od prvog uređaja.

* Messages – podatci ili komande koje se dijele među uređajima.

* Topics – indikator nadolazećih poruka prema kojem se određuje u kojem smjeru uređaj želi dijeliti (publis) poruke (messages). Razine teme se odvajaju sa znakom /.

* Broker – broker je odgovoran za dohvaćanje svih poruka. Filtriranje dohvaćenih poruka i dijeljenje poruka na pretplaćene uređaje.

U projektu se koristi MQTT za komunikaciju između aplikacije i vending machine. Nakon izvršene transakcije, MQTT će poslati poruku željenom uređaju (ESP8266) koji je proizvod kupljen u toj transakciji.  
 
## 2.5 Arduino
Arduino je open-source platforma za izradu raznih elektroničkih projekata. Arduino se sastoji od mikrokontrolera (fizička programibilna pločica) i IDE, programersko okruženje u obliku računalnog softvera koji kompilirani programski kod šalje mikrokontroleru. Mikrokontroler se sastoji od mnogo elemenata koji čine Arduino multifunkcionalnim sklopovljem. Arduino kontroler se može napajati preko računala putem USB-a te ovisno o verzijama mikrokontrolera izvori mogu biti baterija ili drugi izvori koji daju napon manji od 20 volti. Kontroler s vanjskim svijetom komunicira putem pinova. Na pinove se mogu spojiti razni senzori, gumbi, LED diode, elektromotori, display, zvučnici i tako dalje. Pinovi se dijele na uzemljenje (GND), pinovi većeg napona (5V i 3.3V), analogni (idealni za senzore) i digitalni (idealni za elemente koji imaju vrijednosti 0 ili 1, recimo LED dioda radi ili ne radi). Glavni element mikrokontrolera je integrirani krug koji predstavlja mozak same pločice koji definira mogućnosti samog mikrokontrolera.   

Za realizaciju projekta koristimo Arduino ESP8266. Za razliku od drugih Arduino mikrokontrolera, ESP8266 sadrži WiFi adapter za komunikaciju. Primanjem naredbe od MQTT-a, mikrokontroler očitava koji od svojih outputa treba aktivirati kako bi se dobio željeni artikl. U skladu sa trenutnim mogućnostima je dogovoreno kako će se prikazivanje izvršene transakcije prikazivati pomoću LED dioda.

[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/43de78df-f260-4792-9e4c-c47ecf8ab6cf)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/43de78df-f260-4792-9e4c-c47ecf8ab6cf)

Na shemi je prikazan ESP8266 te kako je spojen sa diodama. Kada kontroler primi potreban signal od MQTT-a, pali se potrebna LED dioda na jednu sekundu kako bi signalizirala da je transakcija uspješno obavljena.