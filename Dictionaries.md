1. ŽODYNAS labai panašus į LIST, TUPLE ir SET.

2. ŽODYNAS susideda iš reikšmių, kurios neturi eiliškumo ir vienodumo. Jis neprasideda nuo nulinės reikšmės.

3. Sukuriant ŽODYNAS sudaromos reikšmių poros. Pirmoji dalis vadinama raktu, antroji reikšmė.

4. Raktas negali būti LIST, nes jis gali būti keičiamas.

5. ŽODYNAS reikšmėms atskirti naudojami grafiniai skliaustai {} .

6. Programuojame tuščią ŽODYNĄ

name_dict = {}

7. Užpildome žodyną rankiniu būdu

name_dict = {

    "name": "Vardenis",

    "surname": "Pavardenis",

    "birthday": 1978-12-30,

    "nationality": "Lithuanian",

    "hobby": ['military history', "collection", "baseball"]

}


print(name_dict)

8. Ieškome duomenų pagal raktą

search_name = name_dict['surname']

print(search_name)
