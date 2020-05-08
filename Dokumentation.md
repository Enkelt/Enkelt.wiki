Dokumentation för Enkelt 3.2
Senast uppdaterad 8 Maj 2020.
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

**Hur Typ() används:**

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

**Hur Sträng() används:**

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

**Hur Heltal() används:**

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

**Hur Bool() används:**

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

**Hur Decimal() används:**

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
Konverterar data till listdatatypen, och/eller skapar listor.

**Hur Lista() används:**

`Lista([sekvens])`

**Exempel**
```php
skriv(Lista("abc"))
```
**Utdata**
```
['a', 'b', 'c']
```
### Lexikon()
Konverterar data till lexikondatatypen, och/eller skapar lexikon.

**Hur Lexikon() används:**

`Lexikon([parametrar])`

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
/i/ Se *Konvertering av datatyper* -> *Lista()*.

### Till()
Lägger till element i listor.

**Hur Till() används:**

`[lista].till([data])`

**Exempel**
```php
$lista = ["a", "b"]
skriv ($lista)
$lista.till("c")
skriv($lista)
```
**Utdata**
```
["a", "b"]
["a", "b", "c"]
```

### Bort()
Tar bort element från listor.

**Hur Bort() används:**

`[lista].bort([indexnummer])`

**Exempel**
```php
$lista = ["a", "b"]
skriv($lista)
$lista.bort(1)
skriv($lista)
```
**Utdata**
```
["a", "b"]
["a"]
```

### Infoga()
Infogar element till specifika platser i listor.

**Hur Infoga() används:**

`[lista].infoga([index], [element])`

**Exempel**
```php
$lista = ["a", "b"]
skriv($lista)
$lista.infoga(1, "c")
skriv($lista)
```
**Utdata**
```
["a", "b"]
["a", "c", "b"]
```

### Index()
Returnerar indexnumret för ett element i en lista.

**Hur Index() används:**

`[lista].index([element])`

**Exempel**
```php
$lista = ["a", "b", "c"]
skriv($lista.index("a"))
skriv($lista.index("c"))
skriv($lista.index("b"))
```
**Utdata**
```
0
2
1
```

### Sortera()
Sorterar listor (a-ö/0-9).

**Hur Sortera() används:**

`sortera([lista])`

**Exempel 1**
```php
$lista = ["a", "c", "b"]
skriv(sortera($lista))
```
**Utdata**
```
["a", "b", "c"]
```
**Exempel 2**
```php
$lista = [1, 10, 2, 0]
skriv(sortera($lista))
```
**Utdata**
```
[0, 1, 2, 10]
```

### Dela()
Konvertera strängar till en listor. Du kan specificera separatorn (förvalet är blanksteg), och hur lång du vill att listan ska vara.

**Hur Dela() används:**

`[sträng].dela([separator], [längd])`

**Exempel 1**
```php
$sträng = "Hej världen"
skriv($sträng.dela())
```
**Utdata**
```
["Hej", "världen"]
```
**Exempel 2**
```php
$sträng = "1,2,3,4"
skriv($sträng.dela(","))
```
**Utdata**
```
["1", "2", "3", "4"]
```
**Exempel 3**
```
$sträng = "1,2,3,4"
skriv($sträng.dela(",", 2))
```
**Utdata**
```
["1", "2", "3,4"]
```

### Foga()
Motsatsen till *Dela()*. Fogar ihop listor till strängar.

**Hur Foga() används:**

`[separator].foga([lista])`

**Exempel 1**
```php
$lista = ["a", "b", "c"]
skriv("".foga($lista))
```
**Utdata**
```
abc
```
**Exempel 2**
```php
$lista = ["a", "b", "c"]
skriv(",".foga($lista))
```
**Utdata**
```
a,b,c
```
**Exempel 3**
```php
$lista = ["a", "b", "c"]
skriv(" -*- ".foga($lista))
```
**Utdata**
```
a -*- b -*- c
```

### Blanda
Blandar en lista slumpmässigt.

**Hur Blanda() används:**

`[lista].blanda()`

**Exempel**
```php
$lista = ["a", "c", "b"]
skriv($lista.blanda())
skriv($lista.blanda())
```
**Utdata**
```
["a", "c", "b"]
["c", "a", "b"]
```

## Funktioner för lexikon
### Lexikon()
/i/ Se *Konvertering av datatyper* -> *Lexikon()*.

### Nycklar()
Returnera en lista med alla nycklar i ett lexikon.

**Hur används Nycklar()**

`[lexikon].nycklar()`

**Exempel**
```php
$lexikon = {"a": "Ananas", "b": "Banan", "c": "Citron"}
skriv ($lexikon.nycklar())
```
**Utdata**
```
['a', 'b', 'c']
```

## Ersätt()
Ersätta tecken och/eller strängdelar i strängar.

**Hur Ersätt() används:**

`[sträng].ersätt([tecken], [ersättning])`

**Exempel 1**
```php
$var = "Haj!"
$var = $var.ersätt("a", "e")
skriv($var)
```
**Utdata**
```
Hej!
```
**Exempel 2**
```php
$var = "Hej!"
$var = $var.ersätt("!", "")
skriv($var)
```
**Utdata**
```
Hej
```
## Slump
### Slump()
Genererar slumpmässiga heltal.

**Hur Slump () används:**

`slump([start], [slut])`

**Exempel**
```php
skriv(slump(0, 2))
skriv(slump(0, 2))
skriv(slump(0, 2))
```
**Utdata**
```
2
0
1
```

### Slumpval()
Genererar ett slumpmässigt val från en lista eller ett lexikon.

**Hur Slumpval() används:** 

`slumpval([lista eller lexikon])`

**Exempel**
```php
$val = ["a", "b", "c"]
skriv(slumpval($val))
```
**Utdata**
```
b
```

### Blanda()
/i/ Se *Funktioner för listor* -> *Blanda()*.

## Ärnum()
Kollar om en sträng är en siffra.

**Hur Ärnum () används:**

`[data].ärnum()`

**Exempel 1**
```php
$nummer = 2
skriv($nummer.ärnum())
```
**Utdata**
```
Attributfel (rad 2)
```
**Exempel 2**
```php
$nummer = "2"
skriv($nummer.ärnum())
```
**Utdata**
```
Sant
```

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
/i/ Går inte att använda i webbredigeraren
### Öppna()
Öppnar textfiler. Funktionen tar in två argument: ett filnamn/sökväg och ett öppningsläge som kan vara *'l'* för läs eller *'ö'* för överför. Man kan också lägga till ett *'+'* för *'l'* för att skapa filen om den inte hittas: *'l+'*, medan ett *'+''* efter *'ö'* öppnar filen för både läsning och skrivning: *'ö+''*.

**Hur Öppna() används:**

`öppna([fil], [läge]) som [variabel för filen] {}`

**Exempel**
```php
öppna('min_fil.txt', 'l') som $minFil {
    ...
}
```

### Läs()
Läser innehållet från öppna texfiler.

**Hur Läs() används:**

`[fil].läs()`

**Exempel**
```php
öppna('min_fil.txt', 'l') som $minFil {
    skriv($minFil.läs())
}
```

### Överför()
Överför/skriver text till öppna textfiler.

**Hur Överför() används:**

`[fil].överför([data])`

**Exempel**
```php
öppna("fil.txt", "ö+") som $fil {
    skriv ($fil.läs())
    skriv($fil.överför("ny text"))
    skriv ($fil.läs())
}
```
**Utdata**
```
Hej, Världen!
ny text!
```

___

# Variabler
## Sträng
Text-/strängvariabler deklareras med enkla eller dubbla citattecken. En sträng kan innehålla bokstäver, tecken och siffror.

**Hur strängvariabler används:**

`$variabel = "text"`

## Heltal
Heltalsvariabler innehåller heltal.

**Hur heltalsvariabler används:**

`$variabel = 2`

## Lista
Listor är en variabeldatatyp där du kan spara flera värden i samma variabel och under samma variabelnamn. Listor deklareras med fyrkantiga parenteser, alltså *\[* och *\]*. Saker i listor kallas för element och de separeras med kommatecken.

**Hur listor används:**

`$variabel = ["a", 1]`

## Lexikon
Lexikon är en variabeldatatyp som fungera lite som listor men med den skillnaden att istället för att ge alla element en indexnummer har de en nyckel. Lexikon deklareras med krulliga parenteser, alltså *{* och *}*. Varje element beskrivs först med en nyckel följt av ett kolon och sedan ett värde för elementet.

**Hur lexikon används:**

`$variabel = {"a": "alpha", "b": "beta", "namn": "Edvard"}`

**Exempel**
```php
$var = {"a": "alpha", "b": "beta", "namn": "Edvard"}
skriv($var["a"])
skriv($var["namn"])
```
**Utdata**
```
alpha
Edvard
```

## Boolesk
Boolesk-variabler är antingen sanna eller falska.

**Hur booleskvariabler används:**

`$variabel = Sant`

`$variabel = Falskt`

___

# Kontroll

## Villkorssatser
### Om()
Kör koden innom satsen om uttrycket stämmer.

**Hur Om() används:**

`om([uttryck]) {}`

**Exempel 1**
```php
$var = Sant
om($var == Sant) {
    skriv("Sant!")
}
```
**Utdata**
```
Sant!
```
**Exempel 2**
```php
$var = Falskt
om ($var == Sant) {
    skriv ("Sant!")
}
```
**Utdata**
```

```

### Anom()
Kör koden inom satsen om uttrycket stämmer och det föregående uttrycket inte stämmer.

**Hur Anom() används:**

`anom([uttryck]) {}`

**Exempel**
```php
$var = Sant
om($var == Sant) {
    skriv("Sant!")
} anom($var == Falskt) {
    skriv("Falskt!")
}
```
**Utdata**
```
Falskt!
```

### Annars
Kör koden inom satsen om alla tidigare *Om()*- & *Anom()*-uttryck inte stämmer.

**Hur annars används:**

`annars {}`

**Exempel**
/i/ Du kan använda dig av nyckelorden: *och* & *eller*, i om- och anom-uttryck.
```php
$var = Sant
om($var == Sant och längd($var) == 3) {
    skriv("Sant!")
} annars {
    skriv("Falskt!")
}
```
**Utdata**
```
Falskt!
```

### Ternära operatorer
Ett sätt att använda om- och annars-uttryck på en rad.

**Hur ternära opertorer används:**

`[stämmer] om [uttryck] annars [stämmer inte]`

**Exempel**

Skriv en hälsning om ett namn givits.
```php
$namn = in("Skriv ditt namn: ")
skriv("Hej" + $namn om $namn != "" annars "Inget namn givet!")
```
**Utdata**
```
Skriv ditt namn: Jonas
Hej Jonas
Skriv ditt namn:
Inget namn givet!
```

## Loopar
Loopar behövs om man ska göra något flera gånger. Enkelt har två typer av loopar: *för-loopar* och *medan-loopar*.

### För-loop
En för loop används för att "loopa över" något. Man kan b.la. loopa igenom en lista eller räkna upp (eller) ner till ett tal.

**Exempel 1**

Här är en för loop som skriver ut siffrorna 0 till 10. I för-loopen har man en variabel som ändras, man brukar ofta kalla den variabeln för i.

```php
för($i; inom området(0,11)) {
    skriv($i)
}
```
**Utdata**
```
0
1
2
3
4
5
6
7
8
9
10
```

Lägg märke till att om man du vill loopa upp till 10 måste du skriva `området(0,11)` om man istället skulle skriva `området(0,10)` skulle loopen bara räkna till 9!

/i/ Märker du att man kan läsa vad loopen gör så här: *för i inom området 0 till 11, skriv i*.

**Exempel 2**

Här är en för-loop som loopar genom alla element i en lista.

```php
$lista = ["a", "b", "c"]

för($ak; inom $lista) {
    skriv ($sak)
}
```
**Utdata**
```
a
b
c
```
**Exempel 3**

Här är en för-loop som loopar genom alla element i en lista samt numrerar elementen.

```php
$lista = ["a", "b", "c"]

för($index, $sak; inom numrera($lista)) {
    skriv ($sak)
    skriv ($index)
}
```
**Utdata**
```
a
0
b
1
c
2
```

### Medan-loop
Medan-loopen kör koden inom sig så länge som ett uttryck stämmer.

**Exempel 1**

Här är en medan-loop som räknar upp siffrorna 0 till 10.
```php
$i = 0

medan($i < 10) {
    skriv ($i)
}
```
**Utdata**
```
0
1
2
3
4
5
6
7
8
9
10
```

/i/ Lägg märke till att man här också kan läsa loopen rakt: *medan i är mindre än 10, skriv i*.

### Nyckelord
Det finns två nyckelord du kan använda dig av i loopar. Dessa är:

- **Bryt**
- **Fortsätt**

#### Bryt
Används då du vill bryta dig ut från en loop. Då du skriver `bryt` inuti en loop så avslutas loopen och programmet fortsätter som vanligt utanför/efter loopen.

#### Fortsätt
Fortsätt är nästan motsatsen till bryt, loopen fortsätter men hoppar över resten av loopen. Fortsätt är något man inte behöver använda väldigt ofta och för det mesta kan man skriva om loopen så att `fortsätt` inte behövs.

## Funktioner
En funktion är som en maskin som tar in *argument*/*parametrar*. Argument kan vara vilken datatyp som helst (sträng, heltal, boolesk, osv.). Funktionen använder sedan dessa argument och antingen returnerar funktionen något eller så utför den sin uppgift utan att returnera något.

När man vill returnera något så använder man nyckelordet `returnera` + det man vill returnera: `returnera [något att returnera]`

**Hur funktioner används:**

`def funktionsnamn([argument]) {}`

**Exempel 1**

Här är en funktion som adderar ihop två nummer.
```php
def addition($num_a, $num_b) {
    returnera $num_a+$num_b
}

skriv(addition(1, 2))
```
**Utdata**
```
3
```

**Exempel 2**

Här är en funktion som skriver ut text.
```php
def skrivare($text) {
    skriv($text)
}

skrivare("Hej, Världen!")
```
**Utdata**
```
Hej, Världen!
```

## Klasser
Klasser är ett lite mer komplicerat koncept inom programmering men de är väldigt användbara och öppnar upp en helt ny värld av möjlighetet med så kallad Objektorienterad programmering. En klass är egentligen ett block med funktioner som är relaterade. När man talar om klasser talar man ofta om objekt och de är också i den kontexten som den här dokumentationen kommer att följa. Ett objekt är en samling funktioner och värden som kan användas som en sorts ritning (exempel följer:)

**Hur Klasser används:**

`klass klassensNamn {}`

**Exempel 1**

Ett objekt som representerar en person
```php
klass person {
    def __init__($själv, $namn, $ålder) {
        $själv.$namn = $namn
        $själv.$ålder = $ålder
    }

    def åldra($själv) {
        $själv.ålder = $själv.ålder + 1
    }
}

# En person 
$person1 = person("Karl", 25)
skriv($person1.$namn)
skriv($person1.$ålder)
$person1.åldra()
skriv($person.$ålder)

# En annan person.
$person2 = person("Jonas", 2)
skriv($person2.$namn)
skriv($person2.$ålder)
```
**Utdata**
```
Karl
25
26
Jonas
2
```
/i/ OBS! Märkt att funktioner i klasser altid tar `$själv` som första argument!

## Felhantering
Felhantering gå ut på att fånga och kasta felmeddelanden i sitt program.

### Försök
Används då du inte kan vara säker på att något kommer att fungera, d.v.s. att något inte kommer orsaka ett felmeddelande.

**Hur försök används:**

`försök {}`

**Exempel**
```php
försök {
    # Kod som kan kasta felmeddelanden.
}
```
### Kasta()
Med *Kasta()*-funktionen kan du skapa ett felmeddelande som kan fångas i `fånga`.

**Hur Kasta() används:**

`kasta([felmeddelande])`

**Exempel**
```php
$var = in("Skriv ett nummer lägre en 5: ")

försök {
    om ($var < 5) {
        skriv ("OK!")
    } annars {
        kasta("För stort!")
    }
}
```

### Fånga
Med *Fånga()* fångar du felmeddelanden.

**Hur Fånga() används:**

`fånga $[variabelnamn för felmeddelander] {}`

**Exempel**
```php
$var = in("Skriv ett nummer lägre en 5: ")

försök {
    om ($var < 5) {
        skriv ("OK!")
    } annars {
        kasta("För stort!")
    }
}
fånga $error {
    skriv ($error)
}
```
**Utdata (variation 1)**
```
Skriv ett nummer lägre en 5: 3
OK!
```
**Utdata (variation 2)**
```
Skriv ett nummer lägre en 5: 7
För stort!
```

### Slutligen
*Slutligen* används då du avslutningsvis vill göra något (exempel snart). *Slutligen* används oftast i kontext med felhantering med kan också används med b.la. för-loopar.

**Hur slutligen används:**

`slutligen {}`

**Exempel**
```php
$var = in("Skriv ett nummer lägre en 5: ")

försök {
    om ($var < 5) {
        skriv ("OK!")
    } annars {
        kasta("För stort!")
    }
}
fånga $error {
    skriv ($error)
}
slutligen {
    skriv ("Hej då!")
}
```
**Utdata (variation 1)**
```
Skriv ett nummer lägre en 5: 3
OK!
Hej då!
```
**Utdata (variation 2)**
```
Skriv ett nummer lägre en 5: 7
För stort!
Hej då!
```

Som du kan se så körs koden innuti *slutligen* alltid. 

___

# Nyckelord
Här är en lista och en kort beskrivining för alla nyckelord i språket.

**Hur Nyckelord används:**

`[nykelord]`

Nyckelord | Beskrivning
--- | ---
Falskt  | Boolesk, sant
Sant | Boolesk, sant.
annars | Används efter Om () och/eller Anom (). Körs bara om Om () -uttrycket och/ellerAnom () -uttrycket inte stämmer/är falskt.
bryt | Används i loopar. Bryter ut ur loopen och fortsätter programmet som vanligt. Används främst i medan-loopar.
def | Kort för: definiera. Används för att definiera/deklarera funktioner. Funktioner deklareras alltid högst upp i koden.
fortsätt | Används i loopar. Hoppar över resten av loopen och går vidare till början.
inom | Används i för-loopar: för $i, inom området(0,11) {}.
matte_e | Används för att få siffran e.
matte_pi | Används för att få pi.
inte | Används i Om () och Anom () "svänger om" en boolesk.
returnera | Används i funktioner när man ska returnera ett värde.
och	| och kan användas i om/anom uttryck samt i medan-loopar. Och gör att man kan kolla om två uttryck stämmer.
eller | eller kan användas i om/anom uttryck samt i medan-loopar. Och gör att man kan kolla om ett eller ett annat uttryck stämmer.

___

# Operatorer
Här är en lista och en kort beskrivining för alla operatorer i språket.

**Hur Operatorer används:**

`[operator]`

Operator | Beskrivning
--- | ---
+ | Addition och sammanfogning, plus.
- | Subtraktion, minus.
* | Multiplikation, gånger.
/ | Division, snedstreck.
% | Modulo, procent, procent tecken.
< | Mindre än.
> | Större än.
= | Lika med.
== | Kontroll-lika med.
! | Inte.
!= | Inte lika med.
. | Punkt.
: | Separator i b.la. loopar.
; | Slut.
, | Separator.
( | Funktionsstart.
) | Funktionsslut.

___

# Avancerade funktioner

## Importering
*Importering* går ut på att använda externa bibliotek i sin kod. Vad betyder det? Jo, I Enkelt så finns det mycket inbyggda funktioner, men om du har gjort en funktion som du tycker är praktisk så kan du göra den till ett *bibliotek*. Ett bibliotek är en enkelt-fil som innehåller en eller flera funktioner. Du kan sedan importera filen in i ett annat enkelt-projekt och använda funktionerna från biblioteket där utan att behöva kopiera in dem eller skriva av dem.

**Hur Importering används:**

`importera = [bibliotek]`

**Exempel**
Exempel på hur importering kan användas. Vi har två enkelt-filer: *matematik.e* och *kod.e*. Matematik.e är ett bibliotek och kod.e är skriptet där vi vill använda biblioteket.

#### matematik.e
```php
def addera($num1, $num2) {
    returnera $num1+$num2
}

def subtrahera($num1, $num2) {
    returnera $num1-$num2
}
```
#### kod.e
```php
importera matematik

skriv(matematik.addera(1, 2))
skriv(matematik.subtrahera(10, 5))
```
**Utdata**
```
3
5
```
Här så importerade alltså filen *kod.e* *matematik.e* och då kunde funktionerna från *matetik.e* användas i *kod.e*!

### Bibliotek
Bibliotek är skript med samlade funktioner som kan importeras och användas i andra skript.

**Hur Bibliotek används:**

`importera = [bibliotek]`

Om du har gjort ett bibliotek och du vill dela det med dig så kan du ladda upp det till [bibliotek.enkelt.io](https://bibliotek.enkelt.io) så att andra kan använda ditt bibliotek i sina program. Klicka bara på länken för att läsa mer.


### Utökningar

## Pilfunktioner
## Lambda-funktioner
*Lambda-funktioner* är ett ganska så avancerat koncept, men i sin enklaste form är de enradiga funktioner.

**Hur lambda-funktioner används:**
#### Deklarering
`$[variabel] => ([kommaseparerade argument]) {[kod...]}`
#### Användning
`$[variabel]([kommaseparerade värden])`

**Exempel**
```php
$var => ($a, $b) {$a + $b}
skriv($var(1, 2))
```
**Utdata**
```
3
```

## Flykt
Flykt (*escaping*) behövs då en sträng behöver innehålla vissa specialtecken, b.la. *\\* och *"*, samt *'*.

**Hur flykt används:**

`\[tecken du vill fly]`

**Exempel 1**

Här förväntar vi oss utdatan: `Hej "Edvard", hur mår du?`
```php
skriv("Hej "Edvard", hur mår du?")
```
**Utdata**
```
Hej , hur mår du?
```
Det blev fel! Man måste fly citationstecken.

**Exempel 2**

Här förväntar vi oss samma som i exempel 1.
```php
skriv("Hej \"Edvard\", hur mår du?")
```
**Utdata**
```
Hej "Edvard", hur mår du?
```
Nu blev det rätt!

___
