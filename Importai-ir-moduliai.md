I. Įvadas į importą ir modulius

Modulių importavimas leidžia pridėti išorinį kodą į savo programą, nesikartojant ir neperrašant jau esamų funkcijų ar kodo fragmentų. Tai gali būti bibliotekos, tiekiame jūsų Py sukurti modulius, kurie yra tiekiami per importo mechanizmą.

Importuojant modulį, galime naudoti modulio pavadinimą ir pasiekti jo funkcijas ar klases per taško operatorius.

II. STL. Jis išsiverčia, kaip įprastinės bibliotekos (Standart Library)

Pagrindiniai integruoti moduliai:

--- RANDOM (atsitiktiniams elementams atrinkti)

--- MATH (matematiniams veiksmams atlikti) 

--- TIME (laiko nustatymo veiksmams atlikti)

--- OS (operacinės sistemos informacijai apdoroti)

--- EMAIL (darbui su elektroniniu paštu) ir daugelis kitų

III. Python programavimo kalba turi PyPI (pilnas pavadinimas: Python Package Index) – tai oficialusis Python programų paketų saugykla, kurioje programuotojai gali publikuoti ir dalintis savo Python bibliotekomis ir moduliais.

Ką gali daryti PyPI?
Leisti naudotojams įdiegti Python bibliotekas per komandą pip install <paketo_pavadinimas>;

Leisti kūrėjams publikuoti savo paketus, kad kiti galėtų juos naudoti;

Saugo tūkstančius atviro kodo paketų – nuo mašinų mokymosi bibliotekų iki „web“ programavimo įrankių.

III. 1. RANDOM modulis

--- Paprastas importavimas

import random

print(random.randint(0, 4))

--- Importuojant modulį, galime naudoti modulio pavadinimą ir pasiekti jo funkcijas ar klases per taško operatorius.

x = random.randint(1, 10)

print(f"Atsitiktinis int skaičius nuo 1 iki 10: {x}")

Apibendrinimas => labai svarbu importuoti, pasiekti visą modulį ir taško operatorių, kad iškviečiame reikalingas funkcijas.

--- Programuojame random float

print(random.random() * 100)

--- Programuojame string su pasirinkimo metodu - choice

r = random.choice(['Python', 'PHP', 'JAVA', 'HTML', 'JAVASCRIPT'])

print(r)

--- Programuojame random data type

r1 = ['string', 123, 5.5, True]

rnd = random.choice(r1)

print(rnd)

IV. Specifinių funkcijų importavimas

1. --- Galime importuoti tik tas funkcijas ar klases, kurios yra reikalingos, taip sumažinant kodą ir nereikalaudami naudoti taško operatoriaus.

from random import randint, choice

x = randint(1, 10)

y = choice(["sausis", "vasaris", "kovas"])

print("x")

Apibendrinimas => Specifinių funkcijų importavimas leidžia tiesiogiai naudoti funkcijas be modulio pavadinimo, taip supaprastinant kodą.

2. --- Metodas shuffle – tai funkcija iš Python standartinės bibliotekos random modulio, kuri atsitiktinai permaišo sąrašo elementų eiliškumą vietoje (in-place).

masyvas =['list', '2nd_list', 4587, 2.3, False, 879, True]

random.shuffle(masyvas)

print(masyvas)

3.
