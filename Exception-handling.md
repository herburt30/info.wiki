I. Exeption handling įvadas

ImportError ... importuojamo failo klaida

IndexError ... indeksuoto sąrašo su pertekline informacija klaida. Kodas užklausiamas daugiau nei yra suprogramuota duomenų

NameError ... nežinomo kintamojo klaida

SyntaxError ... neteisingai parašytas kodas

TypeError ... failo tipo klaida

ValueError ... vertės ir reikšmės klaida

II. Klaidos ir išimtys

1. Negalima atlikti dalybos iš 0

Yankees = 1901
Dodgers = 0
print(Yankees / Dodgers)

Rezultatas """

print(Yankees / Dodgers)
ZeroDivisionError: division by zero

"""

2. Programuojame išvestį, kuri neturi priskirtos reikšmės. Žinoma mes gauname NameError sintaksės klaidą

Yankees = 1901

# Dodgers = 0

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








