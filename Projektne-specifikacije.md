## 1. Namen projekta

Namen tega projekta je narediti nov programski jezik, s pomočjo katerega lahko na dober način opišemo uporabnikove lokacije in koliko denarja je tam porabil. Za več podrobnosti glej [wiki](https://github.com/KaputProject/spletno/wiki/Projektne-specifikacije).

#### 1.1 Ciljne skupine uporabnikov:

- Razvijalci aplikacije za spremljanje osebnih financ uporabnika
- Posredno osebe, ki imajo na eni izmed podprtih bank odprt račun

#### 1.2 Najpogostejši problemi uporabnikov

- Težave pri preglednem prikazu uporabnikovih lokacij na zemljevidu 
- Nefleksibilnost pri prikazu oblike in barve lokacij
- Prenasičenost zemljevida
- Časovno potratno oziroma kompleksno pisanje lokacij

## 2. Opis rešitve

Naša rešitev je **programski jezik**, ki omogoča:

- Prikaz lokacij na zemljevidu, z uporabo različnih barv in oblik
  - To polepša prikaz lokacij
- Enostavna sintaksa za pisanje lokacij
  - Olajša njihovo pisanje in omogoča hitro dodajanje novih lokacij
- Možnost risanja ostalih elementov, kot so ceste in stavbe
  - S tam lahko narišemo celoten zemljevid tako kot želimo, kar zmanjša prenasičenost zemljevida
- Pregledno prikaže koliko je uporabnik na lokaciji porabil

## 3. Funkcionalne zahteve projekta

### 3.1 Ključne funkcionalnosti

#### 3.1.1 Spreminjanje kode v primerne tokene (Tokenizer)
- Uporabnik lahko vnese kodo v našem programskem jeziku, ki jo aplikacija pretvori v ustrezne tokene.

#### 3.1.2 Spreminjanje tokenov v sintaktično drevo (Parser)
- Tokene, pri katerih je bila uspešno prepoznana sintaksa, aplikacija pretvori v sintaktično drevo, ki ga nato uporabi za prikaz lokacij na zemljevidu.
- Če je bila sintaksa napačna, aplikacija prikaže napako in uporabniku omogoči popravilo kode.

#### 3.1.3 Pretvorba sintaktičnega drevesa v GeoJson
- Sintaktično drevo se pretvori v GeoJson format, ki ga aplikacija uporabi za prikaz lokacij na zemljevidu.
- GeoJson vsebuje vse potrebne informacije o lokacijah, kot so koordinate, barva in vsi elementi, s katerimi je narisana.
- Prav tako se lahko narišejo dodatni elementi, kot so ceste in stavbe, ki niso nujno povezani z lokacijami.

#### 3.1.4 Risanje različnih elementov na zemljevidu
- Uporabnik lahko na zemljevid nariše različne elemente, kot so ceste, stavbe in lokacije.
- To lahko naredi z uporabo osnovnih oblik kot na primer `circle`, `box`, `point`, `line` in `bend`.

### 3.2 Sistemske zahteve

#### 3.2.1 Strojna oprema
- Minimalno: 2 jedrni CPU, 4 GB RAM
- Priporočeno: 4 jedrni CPU, 16 GB RAM

#### 3.2.2 Programska oprema
Za razvijalce predlagamo uporabo IntelliJ IDEA, saj dobro podpira `Kotlin`, ki ga uporablja naša aplikacija. Poleg tega potrebuje:
- [JDK 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html)
- Dostop do [GeoJson](https://geojson.io/), za testiranje izpisa
