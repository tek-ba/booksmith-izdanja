# Booksmith: izdanja za Windows

Ovdje se objavljuju instaleri **Booksmitha**, knjigovodstvenog programa za Windows. Izvorni kod programa nije u ovom
repozitoriju; ovdje su samo gotova izdanja (Setup.exe i njegov zbir).

**[Preuzmi zadnje izdanje](https://github.com/tek-ba/booksmith-izdanja/releases/latest)**

## Šta je Booksmith

Booksmith je knjigovodstveni program za više firmi u Federaciji BiH, napravljen za knjigovođe:

- glavna knjiga, nalozi za knjiženje i kontni plan po firmi
- KUF i KIF, izlazne fakture (izdata faktura se ne mijenja: storno pa nova)
- robno knjigovodstvo, blagajna, osnovna sredstva
- plate po propisima FBiH, platne liste
- partneri, otvorene stavke i IOS
- zaključak poslovne godine i početno stanje
- štampa (PDF) i izvoz u Excel sa svakog ekrana
- uloge (vlasnik, knjigovođa, operater, samo čitanje); svaka firma vidi samo svoje podatke, a lične podatke radnika
  vide samo vlasnik i knjigovođa
- interfejs na bosanskom, engleskom i njemačkom; dokumenti koji idu van firme štampaju se na bosanskom

Podaci su na vašem računaru (glavni računar u firmi), ne na internetu. Ostali računari u lokalnoj mreži se spajaju
na glavni.

## Šta je u izdanju

Svako izdanje ima dvije datoteke:

| Datoteka | Šta je |
|---|---|
| `Booksmith-Setup-<verzija>.exe` | instaler (oko 70 MB): program, alat za održavanje, AI konektor i baza podataka PostgreSQL. Za instalaciju ne treba internet ni ništa drugo instalirati. |
| `Booksmith-Setup-<verzija>.exe.sha256` | SHA-256 zbir instalera, za provjeru da je preuzeta datoteka ispravna |

Izdanja pravi automatska gradnja: prije objave se na čistom Windowsu pokreću svi testovi, proba tiha instalacija,
pokretanje programa, nadogradnja i uklanjanje.

## Instalacija

Treba Windows 10 ili 11 (64-bitni). Instaler je na engleskom; program je na bosanskom, engleskom i njemačkom.

### Glavni računar (prvo)

To je računar na kojem su podaci svih firmi. Treba biti upaljen dok ostali rade.

1. Preuzmite `Booksmith-Setup-<verzija>.exe` iz [zadnjeg izdanja](https://github.com/tek-ba/booksmith-izdanja/releases/latest)
   i pokrenite ga. Windows traži dozvolu administratora.
2. Izaberite **Main computer**.
3. Instalacija postavlja program i bazu (Windows servis `BooksmithBaza`, port 5433), otvara taj port u vatrozidu samo
   za lokalnu mrežu i zakazuje kopiju podataka svaku noć u 22:00.
4. Na kraju ispisuje **ime računara** i **kod veze**. Trebaju za ostale računare; uvijek su u
   Start → Booksmith → Connection code.
5. Pri prvom pokretanju program pita za vaš nalog i prvu firmu. Tu su i **Isprobaj s demo firmom** i
   **Vrati podatke iz kopije** (datoteka `.dump`).

### Ostali računari

Pokrenite isti instaler, izaberite **Additional computer** i upišite ime glavnog računara i kod veze (ako ih preskočite,
program ih pita pri prvom pokretanju).

Ne spaja se? Provjerite da je glavni računar upaljen i da je na njemu mreža označena kao **privatna**
(Postavke Windowsa → Mreža i internet): vatrozid propušta bazu samo na privatnoj i domenskoj mreži.

### Tiha instalacija (za administratore)

```
Booksmith-Setup-<verzija>.exe /S                                            glavni računar
Booksmith-Setup-<verzija>.exe /S /DODATNI /RACUNAR=ime /KOD=XXXX-XXXX-XXXX  dodatni računar
```

## Ažuriranje

**Iz programa:** Booksmith jednom dnevno provjerava ovaj repozitorij i javi kad je dostupna nova verzija. Instalira se u
**Postavke → Program → Instaliraj novu verziju**: program preuzme instaler, provjeri mu SHA-256 zbir, zatvori se, tiho
instalira novu verziju i sam se ponovo otvori. Windows traži dozvolu administratora. Ako se zbir ne slaže, instalacija se
ne pokreće.

**Ručno:** preuzmite novi instaler i pokrenite ga preko postojeće instalacije.

U oba slučaja:

- prvo ažurirajte **glavni računar**, zatim ostale
- podaci, korisnici, lozinke i kod veze ostaju
- kad nova verzija mijenja bazu, instalacija prije toga sama napravi kopiju (`prije-nadogradnje-….dump` u
  `C:\ProgramData\Booksmith\kopije`)

## Provjera preuzetog instalera

U PowerShellu, u folderu gdje je instaler:

```powershell
(Get-FileHash .\Booksmith-Setup-1.1.0.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\Booksmith-Setup-1.1.0.exe.sha256
```

Prvi red mora biti isti kao broj na početku drugog.

## Kopije i uklanjanje

- Kopija podataka se pravi svaku noć u 22:00 u `C:\ProgramData\Booksmith\kopije` (čuva se zadnjih 30). Ručna kopija i
  vraćanje su u programu: Postavke → Kopija podataka. Folder s kopijama povremeno prepišite na drugi disk ili USB.
- Uklanjanje: Postavke Windowsa → Aplikacije → Booksmith → Deinstaliraj. Program, servis baze i zakazana kopija se
  uklanjaju, a **podaci i kopije ostaju** u `C:\ProgramData\Booksmith`; nova instalacija ih nastavlja koristiti.

## Privatnost

U ovaj repozitorij nikad ne idu podaci firmi ni osoba: ni baze, ni kopije, ni snimci ekrana sa stvarnim podacima.
Program se ovdje javlja samo da pročita koja je zadnja verzija; ne šalje nikakve podatke.

## Za održavaoce

Izdanje se ne pravi ručno. U izvornom repozitoriju se pokrene gradnja s verzijom (Actions → Windows → Run workflow,
ili oznaka `vX.Y.Z` na grani `main`), koja ovdje objavi izdanje `vX.Y.Z` s datotekama `Booksmith-Setup-X.Y.Z.exe`
i `Booksmith-Setup-X.Y.Z.exe.sha256` (treba tajna `IZDANJA_TOKEN` s pravom pisanja u ovaj repozitorij). Dok gradnja
i probe na Windowsu traju, izdanje je nacrt; postaje **Latest** tek kad sve prođe. Postupak je u `docs/IZDANJA.md`
izvornog repozitorija.

Program uzima samo izdanje označeno kao **Latest**, i to ako:

- nije nacrt (draft) ni probno izdanje (pre-release)
- oznaka je oblika `v1.2.3` i veća od verzije koja je instalirana
- ima obje datoteke tačno s ovim imenima, i zbir se slaže s instalerom

Zato izdanje koje ne treba stići korisnicima označite kao pre-release, a pogrešno izdanje obrišite (program tada uzima
prethodno). Datoteke izdanja se ne mijenjaju naknadno: za ispravku ide nova verzija.
