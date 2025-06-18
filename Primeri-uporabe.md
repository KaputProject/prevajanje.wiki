Pri tem predmetu smo se odločili da bomo pod primeri uporabe prikazali kako se naš jezik izpise v geojson, saj se nam je to zdelo najbolj smiselno.

Da lahko to testirate spremenite primere v datoteki `src/Main.kt`. Izpis vseh lahko preizkuste na spletni strani [geojson.io](https://geojson.io/).

### 3.1 Definiranje lokacije

Blok `location` predstavlja fizično lokacijo na zemljevidu, kjer so bile izvedene transakcije. Vsaka lokacija ima ime, tip (`TYPE`) in skupno količino transakcij (`AMOUNT`).

#### 3.1.1 Koraki izvedbe

* V testni primer vnesite `location` z ustreznimi atributi
* Definirajte `TYPE`, `AMOUNT` in ukaze za risanje znotraj bloka

```plaintext
location "Merkator" TRGOVINA 320 {
    // dodatni ukazi za izris lokacije ali druge operacije
}
```

#### 3.1.2 Rezultat

Lokacija se izriše na zemljevidu kot točka ali poligon. Barva lokacije je določena glede na njen `TYPE`.

![Primer izpisa lokacije](images/location.png)

---

### 3.2 Izjave za računanje

Podprti so različni matematični in logični izrazi: `Bitwise`, `Additive`, `Multiplicative`, `Unary`, `Primary`.

#### 3.2.1 Koraki izvedbe

* Uporabite matematične izraze pri dodelitvi ali v drugih izrazih
* Lahko jih kombinirate v gnezdene izraze

```plaintext
let x = 5 + 3 * 2
```

#### 3.2.2 Rezultat

Spremenljivka `x` dobi izračunano vrednost 11.

---

### 3.3 Izpis v konzolo

Možno je izpisati vrednosti izrazov za lažjo diagnostiko ali preverjanje.

#### 3.3.1 Koraki izvedbe

* Uporabite ukaz `console` z izrazom (Bitwise)

```plaintext
console 7
```

#### 3.3.2 Rezultat

Konzola izpiše 7.

---

### 3.4 If – else stavek

Pogojno izvajanje ukazov glede na vrednost izraza.

#### 3.4.1 Koraki izvedbe

* Zapišite pogoj znotraj oklepajev
* Uporabite lahko `==`, `!=`, `<`, `>` za primerjavo
* Določite ostale operacije za vsako vejo
* Prav tako ima stavek lahko samo `if` brez `else`

```plaintext
let x = 15
if ( x > 10 ) {
    console x
} else {
    console 0
}
```

#### 3.4.2 Rezultat

Izpiše se vrednost `x`, če je večja od 10, sicer 0. V tem primeru je to 15.

---

### 3.5 Definiranje in klic funkcij

Funkcije omogočajo ponovno uporabo kode. Imajo lasten obseg in sprejmejo parametre.

#### 3.5.1 Koraki izvedbe

* Definirajte funkcijo z imenom in parametri
* Parametri naj sledijo `PARAMS` iz gramatike

```plaintext
fun "izpisiX"(x) {
    console x
}
```

* Klic funkcije se izvede z `call` in imenom funkcije

```plaintext
let x = 10
call "izpisiX"(x)
```

#### 3.5.2 Rezultat

Izvede se klic funkcije, zaradi katerega se izpiše vrednost `x`, torej 10.