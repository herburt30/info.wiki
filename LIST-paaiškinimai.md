Pradinis kodas

suma = 0

for elem in skaiciai:

    # suma = suma + elem * 100

    suma += elem * 100

print(suma)

--------------------------------

Tarkime, kad turime tokį sąrašą:
skaiciai = [2, 4, 6]

1 žingsnis: suma = 0. Sukuriamas kintamasis suma, jam priskiriama pradinė reikšmė 0. Tai reikšmė, kurioje kaupsime bendrą sumą.

2 žingsnis: for elem in skaiciai. Pradedame ciklą, kuris pereis per kiekvieną skaiciai sąrašo elementą.

Kiekvieną kartą elem reikšmė bus atitinkamas sąrašo skaičius.

Ciklo iteracijos:
Pirmas ciklo kartojimas (kai elem = 2):

suma += elem * 100
suma += 2 * 100
suma += 200

Dabar suma = 0 + 200 = 200

Antras kartojimas (kai elem = 4):

suma += elem * 100
suma += 4 * 100
suma += 400

Dabar suma = 200 + 400 = 600

Trečias kartojimas (kai elem = 6):

suma += elem * 100
suma += 6 * 100
suma += 600

Dabar suma = 600 + 600 = 1200

3 žingsnis: print(suma)
Išvedame galutinę suma reikšmę.

Rezultatas: 1200

Apibendrinimas
Šis kodas:

Pradeda nuo suma = 0. Prie jos prideda kiekvieną sąrašo elementą padaugintą iš 100

Galiausiai išveda bendrą sumą.

-------------------------------
Pradinis kodas

suma = 0 

for elem in skaiciai[::2]: 

    # suma = suma + elem 

    suma += elem 

print(suma)

------------------------------

Tarkime, kad sąrašas yra toks: skaiciai = [10, 20, 30, 40, 50]

1 žingsnis: skaiciai[::2]. Tai sąrašo išrinkimas kas antrą elementą, pradedant nuo pirmo (indeksas 0).

Tokiu būdu gaunamas naujas sąrašas:

skaiciai[::2] => [10, 30, 50]

Paaiškinimas: ::2 reiškia - imti kas antrą elementą (žingsnis 2). Indeksai: 0, 2, 4 → skaiciai[0], skaiciai[2], skaiciai[4].

2 žingsnis: suma = 0. Pradinė suma nustatoma į nulį.

3 žingsnis: for elem in skaiciai[::2]. Einame per sąrašą [10, 30, 50], kiekvieną reikšmę priskirdami elem. 

Pirmas ciklo kartojimas (elem = 10):

suma += elem  # suma = 0 + 10 = 10

Antras kartojimas (elem = 30): 

suma += elem  # suma = 10 + 30 = 40

Trečias kartojimas (elem = 50):

suma += elem  # suma = 40 + 50 = 90

4 žingsnis: print(suma). Spausdinama galutinė suma: 90

Galutinis rezultatas: suma = 90

Jei trumpai:
Iš sąrašo paimami kas antras elementas.

Visi jie sudedami. Gauta suma išvedama.
