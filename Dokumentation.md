Dokumentation för Enkelt 3.2
Senast uppdaterad 6 Maj 2020
___

# Funktioner
## Skriv()
Skriver data till konsolen.

**Hur Skriv() används:**

`skriv([parametrar])`

## Längd()
Returnerar längden på data. *Längd()* kan användas för att få antalet tecken i en sträng, antalet siffror i en variabel eller antalet element i en lista.

**Hur Längd() används:**

`längd([data])`

## In()
Tar in användarinput från konsolen. *In()* används för att göra program interaktiva.

**Hur In() används:**

`in ([titel])`

**Exempel**
```php
$namn = in("Skriv ditt namn: ")
skriv($namn)
```
**Utdata**
```
Skriv ditt namn: Edvard
Edvard
```

## Töm()
Tömmer konsolen. Det kan vara praktiskt om ditt program behöver visa mycket information.

**Hur Töm() används:**

`töm ()`

**Exempel**
```php
skriv("Hej, Världen!")
töm()
skriv("Hej")
```
**Utdata**
```
Hej
```

## Typ()
Returnerar vilken datatyp något är.

**Hur Typ() används**

`typ([data])`

**Exempel**
```php
skriv(typ("Hej"))
skriv(typ(1))
skriv(typ([1, 2, 3]))
```
**Utdata**
```
Sträng
Heltal
Lista
```

## Konvertering av datatyper
### Sträng()
Konverterar data till sträng-/textdatatypen.

**Hur Sträng() används **

`Sträng([data])`

**Exempel**
```php
skriv(Sträng(20) + "3")
```
**Utdata**
```
203
```

### Heltal()
Konverterar data till heltals-/nummerdatatypen.

**Hur Heltal() används **

`Heltal([data])`

**Exempel**
```php
skriv(Heltal("20") + 3)
```
**Utdata**
```
23
```

### Bool()
Konverterar data till booleskdatatypen

**Hur Bool() används **

`Bool([data])`

**Exempel**
```php
skriv(Bool(0))
skriv(Bool(1))
skriv(Bool("hej"))
skriv(Bool(""))
```
**Utdata**
```
Falskt
Sant
Sant
Falskt
```
### Decimal()
Konverterar data till decimaldatatypen

**Hur Decimal() används **

`Decimal([data])`

**Exempel**
```php
skriv(Decimal("3.3") + 3)
```
**Utdata**
```
6.3
```
### Lista()
Konverterar data till listdatatypen

**Hur Lista() används **

`Lista([sekvens])`

**Exempel**
```php
skriv(Lista("abc"))
```
**Utdata**
```
['a', 'b', 'c']
```
## Versaler & Gemener
### Versal()
Konverterar text till versaler (stora bokstäver).

**Hur Versal() används:**

`[sträng].versal()`

**Exempel**
```php
skriv("hej".versal())
```
**Utdata**
```
HEJ
```

### Gemen()
Konverterar text till gemener (småbokstäver).

**Hur Gemen() används:**

`[sträng].genen()`

**Exempel**
```php
skriv("Hej".gemen())
```
**Utdata**
```
hej
```

### Ärversal()
Returnerar sant om en sträng är endast versaler.

**Hur Ärversal() används:**

`[sträng].ärversal()`

**Exempel**
```php
skriv("HEJ".ärversal())
skriv("Hej".ärversal())
```
**Utdata**
```
Sant
Falskt
```

### Ärgemen()
Returnerar sant om en sträng är endast gemener.

**Hur Ärgemen() används:**

`[sträng].ärgemen()`

**Exempel**
```php
skriv ("hej".ärgemen())
skriv ("Hej".ärgemen())
```
**Utdata**
```
Sant
Falskt
```

## Runda()
Avrundar decimaltal till närmaste heltal. Du kan också avrunda till ett decimaltal genom att specificera antalet decimaler.

**Hur Runda() används:**

`runda([decimaltal], [antalet decimaler])`

**Exempel 1**
```php
skriv(runda(1.2))
```
**Utdata**
```
1
```
**Exempel 2**
```php
skriv(runda(8.5673, 3))
```
**Utdata**
```
8.567
```

## Funktioner för listor
### Lista()
/i/ Se konvertering av datatyper -> Lista()

### Till()
### Bort()
### Infoga()
### Index()
### Sortera()
### Dela()
### Blanda

## Funktioner för lexikon
### Lexikon()
### .nycklar()
## Foga()
## Ersätt()

## Slump
### Slump()
### Slumpval()

## Ärnum()
## Ärdecimal()

## Matte
### Abs()
### Tak()
### Golv()
### Fakultet()
### Sin()
### Cos()
### Tan()
### Asin()
### Acos()
### Atan()
### Potens()
### Kvadratrot()
### Log()
### Grader()
### Radianer()

## Datum & Tid
### Epok()
### Tid()
### Datum()
### Nu()
### Idag()

## Arbete med filer
### Öppna()
### Läs()
### Överför()

___

# Variabler
## Sträng
## Heltal
## Lista
## Lexikon
## Boolesk
## Funktion

___

# Kontroll

## Villkorssatser
### Om()
### Annars
### Anom()
### Ternära operatorer

## Loopar
### För-loop
### Medan-loop
### Nyckelord

## Funktioner
## Klasser

## Felhantering
### Försök
### Kasta()
### Fånga
### Slutligen

___

# Nyckelord

___

# Operatorer

___

# Avancerade funktioner

## Importering
### Bibliotek
### Utökningar

## Pilfunktioner
## Lambda-funktioner
## Flykt

___