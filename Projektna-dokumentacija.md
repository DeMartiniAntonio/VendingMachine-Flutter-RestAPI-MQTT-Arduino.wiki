# 1. Detaljna specifikacija projekta

## 1.1 Arhitektura sustava
[![image](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/10c64204-23be-419e-a2c3-2cc753c8c1d2)](https://github.com/DeMartiniAntonio/AIRprojekt/assets/138670593/10c64204-23be-419e-a2c3-2cc753c8c1d2)

Slika prikazuje arhitekturu sustava koji omogućuje korisnicima da putem mobilne aplikacije skeniraju QR kod za proizvod. Nakon skeniranja, aplikacija se povezuje na API koji se nalazi u cloudu. API služi kao posrednik između mobilne aplikacije i ostalih dijelova sustava.

Kada mobilna aplikacija uspostavi vezu s API-jem, šalje zahtjev za podacima o proizvodu. API pristupa bazi podataka kako bi dobio potrebne informacije, poput cijene proizvoda. Nakon što API dobije podatke o proizvodu, šalje ih natrag u mobilnu aplikaciju.

Kada korisnik odabere da želi izvršiti plaćanje, mobilna aplikacija koristi integraciju s Revolutom za procesiranje plaćanja. Mobilna aplikacija šalje odgovarajući zahtjev prema Revolut API-ju s podacima o plaćanju. Revolut API provjerava valjanost podataka i izvršava plaćanje s korisnikovog računa. Nakon što je plaćanje uspješno provedeno, MQTT protokol šalje signal Arduino mikrokontroleru. Mikrokontroler je povezan s fizičkim uređajem u našem slučaju LED lampicom koja simbolizira izvršenu transakciju. Kada Arduino mikrokontroler primi signal putem MQTT-a, aktivira se LED lampica kako bi vizualno prikazao da je transakcija uspješno izvršena.

Osim mobilne aplikacije, postoji i web aplikacija namijenjena administratorima sustava. Web aplikacija ima korisničko sučelje (UI) koje omogućuje administratorima pregled i upravljanje uređajima, kao i pregled transakcija i statistike transakcija. Web aplikacija komunicira s API-jem kako bi dobila potrebne podatke iz baze podataka. Kroz API, web aplikacija šalje zahtjeve prema bazi podataka i dobiva odgovore s relevantnim informacijama. Na temelju tih podataka, web aplikacija generira odgovarajući prikaz na korisničkom sučelju za administratore.
## 1.2 Funkcionalnost aplikacije

**Mobilna aplikacija**

1. Registracija
* Korisnik pri registraciji upisuje ime, prezime, email te lozinku koju upisuje dva puta kako bi se     potvrdio unos i izbjegao slučajno krivi unos

2. Login
* Korisnik se prijavljuje s korisničkim imenom i lozinkom
* Moguća je prijava s Google računom ili Facebook računom

3. Skeniranje QR koda
* Korisnik pristaje dati aplikaciji pristup kameri
* Izvršava se skeniranje QR koda

4. Plaćanje
* Korisnik odabire način plaćanja
* Postoje tri vrste plaćanja: Revolut, Stripe i Braintree plaćanje
* Sve tri vrste plaćanja modularno su integrirane u aplikaciju, što uveliko olakšava dodavanje novog modula tj. novog načina plaćanja.   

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
## 2.2 API
## 2.3 Mobilna aplikacija
## 2.4 Revolut
## 2.5 MQTT
## 2.6 Arduino
