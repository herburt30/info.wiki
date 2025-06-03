1. Užduotis: Padalink du skaičius
--- Parašyk programą, kuri paprašo vartotojo įvesti du skaičius ir juos padalina. Apdorok padalijimą iš nulio.

Sprendimas =>

try:

    a = float(input("Įveskite pirmą skaičių: "))

    b = float(input("Įveskite antrą skaičių: "))

    result = a / b

    print(f"Rezultatas: {result}")

except ZeroDivisionError:

    print("Klaida: dalyba iš nulio negalima.")

2. Užduotis: Konvertuok į skaičių
--- Parašyk programą, kuri bando konvertuoti vartotojo įvestį į sveikąjį skaičių. Apdorok neteisingą įvedimą.

Sprendimas =>

try:
    number = int(input("Įveskite sveikąjį skaičių: "))

    print(f"Įvestas skaičius: {number}")

except ValueError:

    print("Klaida: tai nėra sveikasis skaičius.")

3. Užduotis: Dirbk su sąrašu
--- Turimas sąrašas [10, 20, 30]. Parašyk programą, kuri leidžia vartotojui įvesti indeksą ir grąžina reikšmę. Apsaugok nuo neteisingo indekso.

Sprendimas => 

numbers = [10, 20, 30]

try:

    index = int(input("Įveskite indekso numerį (0–2): "))

    print(f"Reikšmė: {numbers[index]}")

except IndexError:

    print("Klaida: toks indeksas neegzistuoja.")

except ValueError:

    print("Klaida: įvestas ne sveikasis skaičius.")

4. Užduotis: Apskaičiuok kvadratinę šaknį

--- Parašyk programą, kuri grąžina kvadratinę šaknį iš įvesto skaičiaus. Tvarkyk atvejus, kai skaičius yra neigiamas arba įvedimas neteisingas.

Sprendimas => 

import math

try:

    num = float(input("Įveskite skaičių: "))

    if num < 0:

        raise ValueError("Neigiamas skaičius neturi realios kvadratinės šaknies.")

    print(f"Kvadratinė šaknis: {math.sqrt(num)}")

except ValueError as e:

    print(f"Klaida: {e}")

5. Užduotis: Failo atidarymas
--- Parašyk programą, kuri bando atidaryti failą duomenys.txt skaitymui. Tvarkyk atvejį, jei failo nėra.

Sprendimas =>

try:

    with open("duomenys.txt", "r") as file:

        content = file.read()

        print("Failo turinys:")

        print(content)

except FileNotFoundError:


    print("Klaida: failas 'duomenys.txt' nerastas.")

