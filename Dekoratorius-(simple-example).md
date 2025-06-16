==>>> Paprastas dekoratoriaus pavyzdys <<<==

def decFunc(func):

    def nameFunc(value):

        print("name and surname")

        func(value)

    return nameFunc

@decFunc

def test(value):

    print(f"Testuojame reikšmę {value}")


test("\n Tekste yra skaičius")

--------------------------------

1. Paprasta funkcija

def test(value):

    print(f"Testuojame reikšmę {value}")

* Tai tiesiog funkcija, kuri atspausdina tekstą su perduotu argumentu value

--------------------------------

2. Dekoratoriaus funkcija

def decFunc(func):

    def nameFunc(value):

        print("name and surname")

        func(value)

    return nameFunc

* Ši funkcija yra dekoratorius, nes:

* Ji priima kitą funkciją kaip argumentą: func

* Ji apgaubia tą funkciją vidine funkcija nameFunc

* Ji kažką atlieka papildomai (pvz., išspausdina "name and surname")

* Ji grąžina naują funkciją – nameFunc

--------------------------------------------

3. @decFunc dekoratorius

@decFunc

def test(value):

    print(f"Testuojame reikšmę {value}")

* Šitas @decFunc prilygsta šitam => test = decFunc(test)

* Tai reiškia, kad kai vėliau iškviesi test("kažkas"), tu iš tikrųjų kvieti nameFunc, nebe originalų test

------------------------------------------

4. Kai kviečiame test(...), vyksta:

* test("\n Tekste yra skaičius") => test dabar yra nameFunc, todėl įvyksta:

print("name and surname")            # iš dekoratoriaus

func(value)                          # čia `func` – tai originalus `test`

* Tai reiškia, kad išvedimas bus toks => 

name and surname

Testuojame reikšmę 

 Tekste yra skaičius

-------------------------------------------

5. Apibendrinimas

* @decFunc apgaubia test funkciją

* Kiekvieną kartą kviečiant test(), iš pradžių vyksta dekoratoriaus logika

* Tik tada vykdoma originali test funkcija


