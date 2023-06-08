Ideja projekta je sajt za prodaju polovnih automobila putem oglasa, slično sajtu Polovni automobili ili Moj Auto. Registrovani korisnici mogu postavljlati svoje oglase i pratiti tuđe. Osim toga, administratori imaju mogućnost pregledanja audit logova i svih informacija o korisnicima.

# Baza podataka
Baza podataka je napravljena korišćenjem Code-first pristupa u Entity Framework-u.

![Screenshot_1](https://github.com/cabraja/ASP.NET-52-20-Used-Cars/assets/75589219/c4a3fcec-07c4-4969-a098-73975b0d3dc2)

# Funkcionalnosti
U sistemu postoje 3 različite uloge korisnika (Anonimni korisnik, registrovani korisnik i admin). Unutar zagrada će biti napomenuto koje uloge imaju pravo da pristupe funkcionalnosti.

* **Registracija** (Anonimni)
Anonimni korisnici se mogu registrovati. Podaci se validiraju i u slučaju greške, korisniku se vraća tačna informacija o polju koje nije prošlo validaciju.

* **Logovanje** (Anonimni)
Za logovanje su potrebni email adresa i lozinka. Ukoliko su kredencijali ispravni, korisniku će biti vraćen novi JWT token za dalji pristup funkionalnostima.

* **Dohvatanje automobila** (Anonimni, Registrovani, Admin)
Omogućeno je dohvatanje paginiranih automobila. Moguće je promeniti broj automobila po stranici i izabrati stranicu koja će se prikazati. Takođe, moguće je uneti parametar za pretragu auta po nazivu modela, varijante ili marke.

* **Dohvatanje jednog automobila** (Registrovani, Admin)
Za razliku od osnovnih informacija koje se dobijaju dohvatanjem svih automobila, moguće je dohvatiti detaljne informacije o jednom automobilu, kao i informacije o korisniku koji ga prodaje. Ova funkcionalnost nije dozvoljena neautorizovanim korisnicima radi zaštite informacija o prodavcu.

* **Kreiranje novog automobila** (Registrovani, Admin)
Dodavanje novog automobila se detaljno validira na serveru. Sve informacije o automobilu i njegove specifikacije se moraju uneti, osim fotografija, koje su opcione.

* **Izmena automobila** (Registrovani, Admin)
Automobile mogu izmeniti samo admini i vlasnici automobila koji se menja. Takođe, na serveru se vrši detaljna validacija unetih podataka.

* **Brisanje automobila** (Registrovani, Admin)
Automobile takođe mogu brisati samo admini i vlasnici automobila koji se briše.

* **Praćenje auta** (Registrovani, Admin)
Ulogovani korisnici mogu pratiti automobile radi lakšeg nalaženja istih u budućnosti. Takođe, ukoliko žele mogu i prestati da prate oglas.

* **Dohvatanje marki autmobila** (Registrovani, Admin)
Omogućeno je dohvatanje naziva marki radi prikazivanja na korisničkom interfejsu.

* **Kreiranje marki autmobila** (Admin)
Za admine je omogućeno dodavanje novih marki automobila.

* **Brisanje korisnika** (Admin)
Za admine je omogućeno brisanje korisnika i baze. Oglasi korisnika će u tom slučaju biti kaskadno obrisani.

* **Dohvatanje svih specifikacija** (Registrovani, Admin)
Moguće je dohvatanje svih informacija o specifikacijama i njihovim mogućim vrednostima.