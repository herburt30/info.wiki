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

