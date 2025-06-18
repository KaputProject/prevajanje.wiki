## Dokumentacija programske opreme:

### 1. Tokenizer

Tokenizer spremeni kodo našega jezika v uporabne tokene, ki so nato uporabljeni v evaluatorju.

**Način implementacije:**
- Tokenizer deluje tako, da pregleda vhodno kodo znak po znak, in prepozna različne vrste tokenov.
- Glede na zaporedje simbolov določi kateri token je bil prepoznan.
- Prav tako lahko poišče ključne besede, ki definirajo določene konstrukte.

**Uporaba (pred in po spreminjanju v tokene):**
```plaintext
let "znesek" = 100.00
location "Mercator" shop 150.00 {
    point((45.123, 14.456))
}
```

```plaintext
0 Token(type=LET, text=let, line=1, column=1)
1 Token(type=STRING, text=znesek, line=1, column=5)
2 Token(type=ASSIGN, text==, line=1, column=14)
3 Token(type=REAL, text=100.00, line=1, column=16)
4 Token(type=LOCATION, text=location, line=2, column=1)
5 Token(type=STRING, text=Mercator, line=2, column=10)
6 Token(type=TYPE, text=shop, line=2, column=21)
7 Token(type=REAL, text=150.00, line=2, column=26)
8 Token(type=LBRACE, text={, line=2, column=33)
9 Token(type=POINT, text=point, line=3, column=5)
10 Token(type=LPAREN, text=(, line=3, column=10)
11 Token(type=LPAREN, text=(, line=3, column=11)
12 Token(type=REAL, text=45.123, line=3, column=12)
13 Token(type=COMMA, text=,, line=3, column=18)
14 Token(type=REAL, text=14.456, line=3, column=20)
15 Token(type=RPAREN, text=), line=3, column=26)
16 Token(type=RPAREN, text=), line=3, column=27)
17 Token(type=RBRACE, text=}, line=4, column=1)
18 Token(type=EOF, text=, line=4, column=2)
```

### 2. Evaluator

Evaluator sprejme tokene, ki jih je ustvaril tokenizer, in jih pretvori v abstraktno sintaktično drevo lokacij, ki so nato pretvorjene v GeoJSON format.

**Način implementacije:**
- Evaluator analizira tokene in gradi drevo, ki predstavlja zaporedje lokacij, stavb, cest in ostalih elementov.
- Na koncu se drevo pretvori v GeoJSON format, ki ga lahko uporabimo za prikaz na zemljevidu.
- Evaluator deluje tako, da se sprehaja čez definirane funkcije in jemlje tokene po vrsti od začetka do konca. Če pride do napake se izvajanje zaključi in vrne napaka.

**Uporaba:**
```plaintext
{
   "type": "FeatureCollection",
   "features": [
        {
            "type": "Feature",
            "properties": {
                "name": "Maribor",
                "type": "CITY"
            },
            "geometry": {
                "type": "Point",
                "coordinates": [
                    1, 
                    2 
                ]
            }
        },
        {
            "type": "Feature",
            "properties": {
                "name": "Gosposvetska",
                "type": "ROAD"
            },
            "geometry": {
                "type": "LineString",
                "coordinates":    [
                    [1.0, 2.0],
                    [1.0, 4.0],
                    [3.0, 4.0],
                    [3.0, 2.0],
                    [1.0, 2.0],
                    [1.0, 2.0],
                    [1.0, 4.0],
                    [3.0, 4.0],
                    [3.0, 2.0],
                    [1.0, 2.0]
                ]
            }
        }
   ]
}
```


## Dokumentacija lastnosti jezika:

### 1. Lokacije (`location`)

Omogoča strukturirano predstavitev kraja izvajanja transakcij. Uporablja se za prikaz lokacij na zemljevidu, kjer je uporabnik porabil denar.

**Način implementacije:**

* Lokacija je definirana z blokom `location "ime" TYPE AMOUNT { COMMANDS }`
* Lahko vsebuje ukaze za vizualizacijo (točka, poligon)
* Barva vizualizacije je odvisna od `TYPE`

**Uporaba:**

```plaintext
location "Mercator" market 150.00 {
    ...
}
```

---

### 2. Izrazi in izračuni

Omogočajo računanje z uporabo osnovnih matematičnih operacij.

**Način implementacije:**

* Podpira: bitwise, additive, multiplicative, unary, primary izraze
* Lahko vključujejo gnezdene izraze z uporabo oklepajev

**Uporaba:**

```plaintext
let x = (5 + 3) * 2
```

---

### 3. Izpis v konzolo

Omogoča izpis trenutnih vrednosti spremenljivk ali izrazov za potrebe testiranja in odpravljanja napak.

**Način implementacije:**

* Ukaz `console (Bitwise)` izpiše vrednost v konzolo

**Uporaba:**

```plaintext
console (x + 10)
```

---

### 4. Spremenljivke

Za shranjevanje in ponovno uporabljanje vrednosti ter njihova manipulacija.

**Način implementacije:**

* Definicija s ključno besedo `let`
* Desna stran mora biti veljaven izraz (`Bitwise`)

**Uporaba:**

```plaintext
let "hmm" = 20 + 30
```

---

### 5. If - else stavek

Izvajanje različnih delov kode glede na pogoj.

**Način implementacije:**

* Sintaksa z `if (pogoj) {}` in izbirno `else {}`
* Pogoji podpirajo primerjalne izraze (`Condition`)

**Uporaba:**

```plaintext
if (x > 5) {
    console x
} else {
    print 0
}
```

---

### 6. Primerjalni izrazi

Za preverjanje pogojev v if stavkih.

**Način implementacije:**

* Uporabljeni operatorji: `==`, `!=`, `<`, `>`
* Primerja `Bitwise` izraz na levi in desni strani

**Uporaba:**

```plaintext
if (znesek == 100) {
    ...
}
```

---

### 7. For zanka

Za večkratno izvajanje iste kode.

**Način implementacije:**

* Sintaksa: `for (let i = x to y) { COMMANDS }`
* Povečanje za 1, zanka teče dokler pogoj ni več izpolnjen

**Uporaba:**

```plaintext
for (let i = 0 to 10) {
    console i
}
```

---

### 8. Funkcije

Za ponovno uporabo kode na različnih mestih v programu, sprejme parametre in preveri če so ustrezni tudi podani.

**Način implementacije:**

* Definicija: `fun "ime"(PARAMS) {}`
* Omejen dostop do zunanjih spremenljivk (Dostopa lahko samo do podanih parametrov)

**Uporaba:**

```plaintext
fun "izpisi"(st) {
    console st
}
```

**Klic:**

```plaintext
let `st` = 42
call "izpisi"(st)
```

---

### 9. Ukazi za delo z lokacijami

Za olajšanje dela z lokacijami, smo naredili dva posebna ukaza, s pomočjo katerih lahko pridobimo ali nastavimo znesek porabe na določeni lokaciji.

**Način implementacije:**

* `get_spent "ime_lokacije"`: pridobi znesek AMOUNT iz lokacije
* `set_spent "ime_lokacije" vrednost`: nastavi znesek AMOUNT

**Uporaba:**

```plaintext
set_spent "Mercator" 250
```

---

### 10. Vizualizacija lokacij

Omogoča prikaz lokacij na zemljevidu v obliki `GeoJson` za boljšo prostorsko predstavo porabe.

**Način implementacije:**

* To lahko naredimo z ukazi `point`, `circle`, `box`, `bend` in `line`, ki glede na podane koordinate narišejo ustrezne oblike na zemljevidu.
* Koordinate se podajo znotraj bloka
* Lokacije se na koncu pretvorijo v `GeoJson` format tako, da na tem, kar vrne evaluator pokličemo `toGeoJson()`

**Uporaba:**

```plaintext
location "Petrol" fuel 80 {
    box((45.123, 14.456), (45.124, 14.457))
}
```

**Prikaz v GeoJson:**

![GeoJson prikaz lokacije](images/locations.png)


