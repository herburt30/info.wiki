1. Python turi daugybę įrankių, kuriais jau galite naudotis. Šiandien apžvelgsime operatorius. Operatoriai yra instrukcijos skirtos nurodyti Python interpretatoriui, ką daryti su pateiktais elementais(kintamaisiais ar duomenimis įrašytais programos tekste). Gera analogija yra operacijos, kurias atliekate su skaičiuotuvu - + (sudėtis), - (atimtis), * (daugyba), / (dalyba), % (modulis arba likutis), ** (eksponensija arba pakėlimas laipsniu) ir // (padalijimas iš apačios arba sveikoji liekana) 

2. Pasirinkite apačioje konsolės (IDE) terminalo ženkliuką ir lauke parašykite Python arba jei neveikia Python3. Spaudžiame enter

3.  2 + 2 => operandas yra 2, operatorius yra + . Operandas yra elementas, kuriam priskiriamas operatorius.

4. Pasitreniruojame operatorius

10 + 10

20

10 - 5

5

10 % 3

1

20 // 4

5

5. Norėdami išeiti suvedame => quit()

6. Norėdami išvalyti terminalo lauką, suvedame => clear

7. Norėdami paleisti failą ne per konsolę, o per terminalą, suvedame => python failo_pavadinimas.py

8. Komentarų rašymas:

--- # => naudojamas nedideliems komentarams rašyti
--- /* ... */ => naudojamas didesniems komentarams rašyti

9. Kintamųjų rašymas. Pirmiausia rašomas kintamasis ir po to priskiriame jo reikšmė. Pvz. Age = 54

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

1name = "Jonas" # klaida – prasideda skaičiumi
my-name = "Asta" # klaida – minusas neleidžiamas
for = 5  # klaida – "for" yra Python raktažodis
name surname = "..." # klaida – tarpai draudžiami

10. Kodą kurį sudaro - kintamasis + operatorius + reikšmė, išskaidžius vadinami tokenais:

pvz. x = 1

Tokenai yra:

x => kintamasis
+ => operatorius
1 => reikšmė

11. turint kodą => x = 1 tarp tokenų tarpai nesvarbūs, tačiau rekomenduotina, kad būtų po vieną
