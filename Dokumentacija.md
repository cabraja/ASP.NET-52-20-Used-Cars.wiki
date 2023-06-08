Ideja projekta je sajt za prodaju polovnih automobila putem oglasa, slično sajtu Polovni automobili ili Moj Auto. Registrovani korisnici mogu postavljlati svoje oglase i pratiti tuđe. Osim toga, administratori imaju mogućnost pregledanja audit logova i svih informacija o korisnicima.

# Baza podataka
Baza podataka je napravljena korišćenjem Code-first pristupa u Entity Framework-u.

![Screenshot_1](https://github.com/cabraja/ASP.NET-52-20-Used-Cars/assets/75589219/c4a3fcec-07c4-4969-a098-73975b0d3dc2)

# Funkcionalnosti
U sistemu postoje 3 različite uloge korisnika (Anonimni korisnik, registrovani korisnik i admin). Unutar zagrada će biti napomenuto koje uloge imaju pravo da pristupe funkcionalnosti.

* **Registracija** (Anonimni)
Anonimni korisnici se mogu registrovati. Podaci se validiraju i u slučaju greške, korisniku se vraća tačna informacija o polju koje nije prošlo validaciju.
