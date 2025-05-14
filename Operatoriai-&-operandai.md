1. Python turi daugybę įrankių, kuriais jau galite naudotis. Šiandien apžvelgsime operatorius. Operatoriai yra instrukcijos skirtos nurodyti Python interpretatoriui, ką daryti su pateiktais elementais(kintamaisiais ar duomenimis įrašytais programos tekste). Gera analogija yra operacijos, kurias atliekate su skaičiuotuvu - + (sudėtis), - (atimtis), * (daugyba), / (dalyba), % (modulis arba likutis), ** (eksponensija arba pakėlimas laipsniu) ir // (padalijimas iš apačios arba sveikoji liekana) 

2. Pasirinkite apačioje konsolės (IDE) terminalo ženkliuką ir lauke parašykite Python arba jei neveikia Python3. Spaudžiame enter

3. Pasitreniruojame operatorius

10 + 10
# Output : 20

10 - 5
# Output : 5

10 % 3
# Output : 1

20 // 4
# Output : 5

4. Norėdami išeiti suvedame => quit()

5. Norėdami išvalyti terminalo lauką, suvedame => clear

6. Norėdami paleisti failą ne per konsolę, o per terminalą, suvedame => python failo_pavadinimas.py

7. Komentarų rašymas:

--- # => naudojamas nedideliems komentarams rašyti
--- /* ... */ => naudojamas didesniems komentarams rašyti

8. Kintamųjų rašymas

Galima >>> 

--- Pradėti raide (a–z, A–Z) arba pabraukimu (_)

--- Naudoti skaičius, bet ne pradžioje

--- Tik raidės, skaičiai ir _ (jokių tarpų ar simbolių)

--- Python skiria didžiąsias ir mažąsias raides

Pavyzdys =>

name = "Jonas"
age = 25
_question = True
name2 = "Asta"
oneHundred = 100
two_hundred = 100

Negalima >>>

--- Negalima pradėti skaičiumi

--- Negalima naudoti tarpų ar specialių simbolių (pvz., !, -, @)

--- Negalima naudoti Python rezervuotų žodžių (pvz., class, if, def, for, True ir pan.)

Pavyzdys =>

1name = "Jonas"       # klaida – prasideda skaičiumi
my-name = "Asta"    # klaida – minusas neleidžiamas
for = 5                 # klaida – "for" yra Python raktažodis
name surname = "..." # klaida – tarpai draudžiami


