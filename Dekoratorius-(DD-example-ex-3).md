* Dekoratorius

def rungtyniu_apzvalga(funkcija):

    def apvalkalas(atakos):

        ivarciai = funkcija(atakos)

        if ivarciai % 2 == 0:

            print(f"{ivarciai} įvarčiai – Komanda žaidė užtikrintai")

        else:

            print(f"{ivarciai} įvarčiai – Komandai šiek tiek pritrūko tikslumo")

        return ivarciai

    return apvalkalas

* Funkcija, kuri grąžina įvarčių skaičių (pvz., 1 įvartis kas 5 atakas)

@rungtyniu_apzvalga

def ivarciai_is_ataku(atakos):

    return atakos // 5

* Testavimas

print("Rungtynės 1:")

print(ivarciai_is_ataku(13))  # 13 atakų → 2 įvarčiai

print("\n Rungtynės 2:")

print(ivarciai_is_ataku(12))  # 12 atakų → 2 įvarčiai

print("\n Rungtynės 3:")

print(ivarciai_is_ataku(9))   # 9 atakos → 1 įvartis

