Užduotis Nr. 2. Perdarome užduotį ir parašome dekoratorių, kuris, prieš iškviesdamas funkciją apie žaidėją, atspausdins pranešimą „Komandos žaidėjo statistika“. Panaudok šį dekoratorių funkcijai, kuri atspausdina žaidėjo vardą, taškus ir atkovotus kamuolius. Taip patikrink ar žaidėjas surinko daugiau nei 25 taškai ir išvesk pranešimą – „Geras grajus“

--------------------------------------------------

Sprendimas

--------------------------------------------------

* Dekoratorius

def zaidejo_info(func):

    def info(vardas, taskai, kamuoliai):

        print("Ryto žaidėjo statistika")

        if taskai > 25:

            print("Geras grajus!")

        func(vardas, taskai, kamuoliai)

    return info

* Funkcija su dekoratorium

@zaidejo_info

def parodyti_statistika(vardas, taskai, kamuoliai):

    print(f"{vardas}: {taskai} taškai, {kamuoliai} atkovoti kamuoliai")

* Pavyzdiniai kvietimai

parodyti_statistika("Margiris Normantas", 25, 14)

print("---")

parodyti_statistika("Gytis Radzevičius", 12, 3)
