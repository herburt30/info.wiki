> Kai pagauni klaidą su => except Exception as e: => tuomet e yra objektas, atstovaujantis tą klaidą (pvz., ValueError, NameError, KeyError ir t. t.). 
> Naudodamas e.__class__, gali sužinoti, kokios klasės objektas yra e, t. y. kokios rūšies klaida įvyko.
> Pavyzdys

"""

try:

    int("abc")  # Sukels ValueError

except Exception as e:

    print("Įvyko klaida:", e)

    print("Klaidos klasė:", e.__class__)

"""

Išvestis

"""

Įvyko klaida: invalid literal for int() with base 10: 'abc'

Klaidos klasė: <class 'ValueError'>

"""

