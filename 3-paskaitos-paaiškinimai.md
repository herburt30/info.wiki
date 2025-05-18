Pradinis kodas

suma = 0
for elem in skaiciai:
    # suma = suma + elem * 100
    suma += elem * 100

print(suma)

--------------------------------

Tarkime, kad turime tokį sąrašą:
skaiciai = [2, 4, 6]

1 žingsnis: suma = 0
Sukuriamas kintamasis suma, jam priskiriama pradinė reikšmė 0.

Tai reikšmė, kurioje kaupsime bendrą sumą.

2 žingsnis: for elem in skaiciai
Pradedame ciklą, kuris pereis per kiekvieną skaiciai sąrašo elementą.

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

Pradeda nuo suma = 0

Prie jos prideda kiekvieną sąrašo elementą padaugintą iš 100

Galiausiai išveda bendrą sumą.


