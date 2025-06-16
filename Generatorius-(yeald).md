Python yield – tai raktažodis, naudojamas funkcijose, kurios veikia kaip generatoriai. Jis leidžia funkcijai laikinai sustabdyti vykdymą ir grąžinti reikšmę, bet išsaugoti visą jos būseną, kad vėliau galėtų tęsti darbą nuo ten, kur buvo sustota.

* Kuo yield skiriasi nuo return?

RETURN

* Grąžina vieną reikšmę ir baigia funkciją
* Kitą kartą iš naujo vykdo funkciją
* Naudojamas paprastose funkcijose

YEALD

* Grąžina reikšmę ir sustabdo funkciją
* Kitą kartą tęsia nuo kur baigė
* Naudojamas generatoriuose

1. Kada naudoti yield?

2. Kai reikia grąžinti daug reikšmių po vieną, pvz., iš didelės sekos.

3. Kai norima taupyti atmintį, nes yield negrąžina visos sekos vienu metu.

4. Kai svarbus lazinis (lazy) duomenų generavimas.

