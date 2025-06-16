Pavyzdys
----------------------------------------------
def registratorius(funkcija):

    def apvalkalas(argumentas):

        rezultatas = funkcija(argumentas)

        if rezultatas % 2 == 0:

            print(f"{rezultatas} yra lyginis")

        else:

            print(f"{rezultatas} yra nelyginis")

        return rezultatas

    return apvalkalas

@registratorius

def kvadratu(skaicius):

    return skaicius ** 2

print(kvadratu(8))

-------------------------------------------------------

* Ką daro šis kodas?

def registratorius(funkcija):

    def apvalkalas(argumentas):

        rezultatas = funkcija(argumentas)

        if rezultatas % 2 == 0:

            print(f"{rezultatas} yra lyginis")

        else:

            print(f"{rezultatas} yra nelyginis")

        return rezultatas

    return apvalkalas

=> Tai yra dekoratorius registratorius, kuris:

* priima funkciją kaip argumentą,

* vykdo ją su vienu argumentu,

* patikrina, ar rezultatas yra lyginis ar nelyginis,

* išveda atitinkamą tekstą,

* ir grąžina originalų rezultatą.

-----------------------------------------------------

* Funkcija, kurią dekoruosime:

@registratorius

def kvadratu(skaicius):

    return skaicius ** 2

* Funkcija kvadratu tiesiog kelia skaičių kvadratu.

* Dekoratorius @registratorius ją apgaubia ir prideda papildomą logiką – tikrina lyginį/nelyginį rezultatą.

----------------------------------------------------

* Kas vyksta su print(kvadratu(8))?

1. kvadratu(8) kviečia dekoruotą versiją => apvalkalas(8)

rezultatas = kvadratu(8)  # iš tikrųjų kviečia apvalkalas(8)

2. Vyksta skaičiavimas:

rezultatas = funkcija(argumentas) # tai reiškia:

rezultatas = 8 ** 2  # rezultatas = 64

3. Tikrinama:

if rezultatas % 2 == 0:  # 64 % 2 == 0 → lyginis

    print("64 yra lyginis")

4. Grąžinamas rezultatas:

return rezultatas  # 64

5. Ir spausdiname jį:

print(kvadratu(8))  # tai spausdina 64

6. Išvestis bus:

64 yra lyginis

64

==>> Ką šis pavyzdys parodo? <<==

* Kaip dekoratorius gali įterpti papildomą logiką tarp funkcijos kvietimo ir jos rezultato grąžinimo.

* Kaip sulaikomas (intercepted) rezultatas, kad su juo būtų galima kažką padaryti.

* Kad dekoratoriai gali analizuoti ar logiškai apdoroti funkcijos grąžinamą reikšmę – ne tik įvestį.





