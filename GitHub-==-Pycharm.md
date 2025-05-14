1. Norint atlikti failų susiejimą vieną su kitu, reikia turėti GitHub ir Pycharm

-------> Einame į GitHub

2. Įeiname į katalogą => Repositories ir spaudžiame ant nuorodos => New
3. Atsidaro langas => Create a new repository
4. Įrašome => Repository name
5. Renkamės => Public
6. Toliau dedame žymeklius ant Add a README file ir Add .gitignore 
7. Spaudžiame => Creating repository

-------> Grįžtame į Pycharm

8. Kuriame naują projektą => New project
9. Nurodome => Location
10. Spaudžiame => create
11. Kuriame naują Python failą => main.py
12. Rašome kodą => print("Hello World") ir spaudžiame => run
11. Surandame nuorodą VCS
12. Toliau surandame joje =. Create Git Repository ... mus nukreipia į projekto katalogą, kuris yra lokalus ir spaudžiame => open . Dabar mums reikės susieti lokalų Repository su Github

-------> Grįžtame į GitHub

13. Einame į projekto puslapį ir spaudžiame ant => Code ir kopijuojame HTTPS nuorodą

-------> Grįžtame į Pycharm

14. Ir matome, kad vietoje VCS yra Git. Ir norėdami susieti, renkamės => Manage Remotes
15. Spaudžiame + ir įkopijuojame nuorodą. Spaudžiame => ok. Susiejome Repositorius, tačiau matome, kad failas yra raudonas. tai reiškia, kad jis yra nematomas GitHub
16. Grįžtame į GIT ir spaudžiame =. Git commit
17. Kairėje atsiranda langas => Amend ir joje bus keičiami kodo duomenys
18. Įrašome į Amend => pavadinimą
19. Pasirenkame iš lango Changelist visus failus ir spaudžiame => commit
20. Jei pažiūrėsime kairėje ant projekto, tai matysime savo failą - main.py jau aktyvų
21. Dabar reikia failą perkelti į GitHub. Einame į Git ir spaudžiame => Push . Matome langą, kuriame yra mūsų failai. Spaudžiame => Push ir po pranešimo, kad viskas pavyko ...

-------> Grįžtame į GitHub

22. Atnaujiname puslapį ir faile matome master pavadinimą. Šiame katalohe yra perkelti failai. .idea yra perkeltoi failai. Toliau matome savo main.py failą. Atidarome => main.py ir matome savo pirminį kodą

-------> Grįžtame į Pycharm ir testuojame

23. main.py faile pridedame kodą => name = "Vardenis" ir print(name) . Spaudžiame => Run
24. Atidarome nuorodą Git ir spaudžiame commit
25. Lange Default Changelist pasirenkame failą, kuris pasikeitė ir lange Amend įvedame vietoje seno pavadinimo, naują pavadinimą ir psaudžiame =. commit
26. Tada nuorodoje Git pasirenkame Push ir spaudžiame pakartotinai => Push

-------> Grįžtame į GitHub 

26. Atnaujiname puslapį ir užėję į main.py failą matome, kad duomenys pasikeitė
