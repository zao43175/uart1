uart1 project
===========================

Účel/Zadání/Funkce
-----------------------

LED bliká a já pomocí klávesnice ovládám rychlost blikání.

Číslice 1, 2, 3, 4, 5, 6, 7, 8, 9 nastavují rychlost blikání. 0 blikání zastaví

Schema zapojení
-----------------------
[skola](https://www.spseol.cz/)

Schéma zatím ponechám, potom dokreslím a zařadím

![schema zapojení](./docs/schema.png)

Popis funkce
-----------------------

1. rozblikám LED; rychlost je uložena v proměnné
1. povolím přerušení od UART1
2. rutina přerušení čte znak a nastavuje proměnnou, která ovládá rychlost

ToDo
-----------------------

* tohle

