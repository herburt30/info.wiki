I. Exeption handling įvadas

--- Exceptionsyra įvykiai, kurie sukeliami, kai programa vykdymo metu aptinka klaidą . Kai įvyksta klaida, galime apdoroti šias išimtis, kad išvengtume programos gedimų.

--- Klaidų tvarkymas : vykdymo metu įvykus klaidoms, programa gali besąlygiškai nutraukti veiklą. Naudodami išimčių tvarkymą, galime apdoroti gedimų scenarijų ir išvengti programos nutraukimo.

--- Kodo atskyrimas : klaidų apdorojimas gali padėti atskirti kodą, reikalingą klaidų apdorojimui, nuo pagrindinės logikos. Su klaidomis susijęs kodas gali būti patalpintas „išskyrus“ bloke, kuris jį atskiria nuo įprasto kodo, kuriame yra programos logika.

--- Klaidų tipų grupavimas ir klaidų diferenciacija : tai gali padėti atskirti skirtingų tipų klaidas, su kuriomis susiduriama vykdymo metu. Galime turėti kelis „išskyrus“ blokus, kurių kiekvienas apdoroja konkretaus tipo klaidą. Žemiau esančiame straipsnyje pamatysime kelių „išskyrus“ blokų, skirtų skirtingų tipų klaidoms apdoroti, įgyvendinimą.

--- Svarbu aiškiai atskirti, kas yra klaida „Python“ kalboje, nes jų yra dvi. Viena klaida vadinama sintaksės klaida arba analizavimo klaida. Tai įvyksta, kai mūsų programa analizuojama ir aptinka neteisingą sakinį kode. Tokio tipo klaidų negalima tvarkyti.

--- klaidų tipai

* ImportError ... importuojamo failo klaida
* IndexError ... indeksuoto sąrašo su pertekline informacija klaida. Kodas užklausiamas daugiau nei yra suprogramuota duomenų
* NameError ... nežinomo kintamojo klaida
* SyntaxError ... neteisingai parašytas kodas
* TypeError ... failo tipo klaida
* ValueError ... vertės ir reikšmės klaida

Pavyzdys """

print(Hello World)

SyntaxError: invalid syntax

"""
--- Kitas klaidos tipas, kurį galime pastebėti, yra Exception klaida. Šio tipo klaidos atsiranda, kai mūsų kodas yra sintaksiškai teisingas, bet programos vykdymo metu įvyko netikėtas įvykis. Jos nėra besąlygiškai kritinės ir gali būti ištaisytos vykdymo metu

--- Išimtys būna try => except => else => finally



II. Klaidos ir išimtys

1. Negalima atlikti dalybos iš 0

Yankees = 1901

Dodgers = 0

print(Yankees / Dodgers)

Rezultatas """

print(Yankees / Dodgers)

ZeroDivisionError: division by zero

"""

<<< Savarankiška užduotis >>> iš Exeption handling tasks => 1 task

2. Programuojame išvestį, kuri neturi priskirtos reikšmės. Žinoma mes gauname NameError sintaksės klaidą

Yankees = 1901

Dodgers = 0

print(Yankees / Dodgers)


Rezultatas """

print(Yankees / Dodgers)

NameError: name 'Dodgers' is not defined

"""

3. Programuojame try kodą, kuris turi galimybę išvengti kodo klaidų. Tačiau turime SyntaxError klaidą

try:

    print(Yankees / Dodgers)

Rezultatas """

print(Yankees / Dodgers)

SyntaxError: expected 'except' or 'finally' block

"""
4. Programuojame except kodą ir nurodome, ką turi parodyti, kai bus identifikuota klaida

Yankees = 1901

Dodgers = 0

Dodgers = 1883

try:

    print(Yankees / Dodgers)

except:

    print("Nėra reikšmių kintamiesiems")

Rezultatas """

Nėra reikšmių kintamiesiems

"""

<<< Savarankiška užduotis 

* Parašyti žodyną su pavadinimu => mlb_teams
* Iš komandų ir miestų sukurti raktus ir reikšmes. Raktas - komandos pavadinimas, reikšmė - komandos miestas. Komandos => New York Yankees, Los Angeles Dodgers, Boston Red Sox ir Chicago Cubs
* Raktas turi būti įvedamas, kaip užklausa
* Išvestis - komanda yra iš miesto
* Žemiau pateikta programa turėtų paprašyti vartotojo įvesti mėgstamos Major League Baseball (MLB) komandos pavadinimą iš sąrašo ir išvesti žinutę, jei komanda egzistuoja. Tačiau jei įvedame nesančią komandą, tai gauname klaidą. Naudokite try ir except, kad ją identifikuotumėte ir apdorotumėte.
* Užduoties tikslas - Apsaugoti programą nuo klaidos, kai vartotojas įveda neegzistuojančią komandą. Naudoti tik try ir except (be if ar in).

>>>

Išvesti pranešimą:

Jei komanda rasta: „Komanda yra iš miesto: ...“

Jei klaida: „Tokios komandos sąraše nėra.“

Sprendimas

"""

mlb_teams = {

    "Yankees": "New York",

    "Dodgers": "Los Angeles",

    "Red Sox": "Boston",

    "Cubs": "Chicago"

}

team = input("Įveskite savo mėgstamos MLB komandos pavadinimą: ")

try:

    print("Komanda yra iš miesto:", mlb_teams[team])

except KeyError:

    print("Tokios komandos sąraše nėra.")

"""

5. Programuojame except kodą, kuriame nurodome, kad reikia išvengti NameError klaidos ir gauname atsakymą, kad klaida ignoruojama

Yankees = 1901

try:
    print(NewYork)
except NameError:
    print("Nėra tokio kintamojo")
except:
    print("Klaida identifikuota, bet pasitikrinkite kintamuosius")

Rezultatas

"""

Nėra tokio kintamojo

"""

--- Pastaba. Tą patį galima daryti ir su kitomis klaidomis

6. Programuojame except kodą, kuriame nurodome, kad reikia išvengti SyntaxError ir ValueError klaidų ir gauname atsakymą, kad yra kodo klaida

team_name = "Dodgers"

try:

    year = int(team_name)  

except NameError:

    print("Nėra tokio kintamojo")

except ValueError:

    print("Nėra tokios reikšmės")

except:

    print("Klaida identifikuota, bet pasitikrinkite kintamuosius ir reikšmes")

7. Apjungiame išimčių taisykles su sąlyga else

Dodgers = 1883

Yankees = 1901 #

try:

    print(Dodgers, Yankees)

except:

    print("Nėra tokio kintamojo")

else:

    print("Klaida ištaisyta, programuojame toliau")

Rezultatas 

"""

1883 1901

Klaida ištaisyta, programuojame toliau

"""

8. Norint įgyvendinti kodus, neskaitant klaidų, naudojame finally komandą. finally kodas rašomas po try ir except kodų. Finally kodas visada veikia po komandos try kodo atlikimo ir tikėtina po except kodo  

Dodgers = 1883

try:

    print(Dodgers, Yankees)

except NameError:

    print("Nėra tokio kintamojo")

else:

    print("Klaida ištaisyta, programuojame toliau")

finally:

    print("Programa baigė darbą – finally visada vykdomas")

--- Paaiškinimas:

* Kadangi Yankees nėra apibrėžtas, įvyks NameError, todėl įvykdys except NameError ir išves - nėra tokio kintamojo
* else NEBUS vykdomas, nes įvyko klaida
* finally bus vykdomas visada ir išves - Programa baigė darbą

--- Teisingas kodas:

Dodgers = 1883

Yankees = 1903

try:

    print(Dodgers, Yankees)

except NameError:

    print("Nėra tokio kintamojo")

else:

    print("Klaida ištaisyta, programuojame toliau")

finally:

    print("Programa baigė darbą")

Rezultatas """

1883 1903

Klaida ištaisyta, programuojame toliau

Programa baigė darbą

"""

9. Norint įgyvendinti kodus, neskaitant klaidų, naudojame finally komandą. finally kodas rašomas po try ir except kodų. Finally kodas visada veikia po komandos try kodo atlikimo ir tikėtina po except kodo

Number = 1

Number2 = 0

try:

    print(Number / Number2)

except:

    print("Taisome reikšmę")

try:

    print(Number2 / Number3)

except:

    print("Taisome sintaksę")

finally:

    print("Testavimo pabaiga")






