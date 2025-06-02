1. Įvadas į importą ir modulius

Modulių importavimas leidžia pridėti išorinį kodą į savo programą, nesikartojant ir neperrašant jau esamų funkcijų ar kodo fragmentų. Tai gali būti bibliotekos, tiekiame jūsų Py sukurti modulius, kurie yra tiekiami per importo mechanizmą.

2. Paprastas importavimas

Importuojant modulį, galime naudoti modulio pavadinimą ir pasiekti jo funkcijas ar klases per taško operatorius.

import random

atsitiktinis_skaicius = random.randint(1, 10)

print(f"Atsitiktinis int skaičius nuo 1 iki 10: {atsitiktinis_skaicius}")

