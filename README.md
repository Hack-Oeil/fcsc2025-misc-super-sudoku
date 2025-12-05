# FCSC 2025 Super Sudoku

Voici un super sudoku hexadécimal. Vous devez résoudre ce sudoku en plaçant un caractère hexadécimal (entre 0 et f) dans chaque case, en respectant les contraintes classiques des sudokus : les caractères hexadécimaux d’une même ligne, d’une même colonne ou d’un même carré surligné doivent être tous différents.
<br /><br />
Les diaboliques concepteurs, fidèles à leur mesquinerie traditionnelle, ont cependant ajouté une contrainte supplémentaire. Vous devez fournir la solution qui maximise le PGCD des 16 lignes, interpretées comme des nombres hexadécimaux de 16 caractères (donc, compris entre 0 et 16^16 - 1). Par exemple, la ligne 0 1 2 3 4 5 6 7 8 9 a b c d e f est représentée par l’entier 0x0123456789abcdef.
<br /><br />
Une fois la grille complétée, concaténez toutes les lignes de haut en bas, et encadrez le résultat S dans `FCSC{}` (par exemple si la concaténation des lignes donne S = 1234abcd, le flag serait `FCSC{1234abcd}`).

Bonne chance !

![sudoku.jpg](sudoku.jpg)


Fichier :
- [sudoku.py](sudoku.py)


Auteur : graniter

Origine : [Shrimp Say](https://hackropole.fr/fr/challenges/misc/fcsc2025-misc-super-sudoku/)



-----------


## Installation manuel
Vous n'utilisez pas l'application **les CTFs de Cyrhades** ? C'est dommage !
Mais voici comment installer ce CTF manuellement :

> git clone https://github.com/Hack-Oeil/fcsc2025-misc-super-sudoku.git

> cd fcsc2025-misc-super-sudoku


-----------

## Sur le site officiel hackropole.fr
> https://hackropole.fr/fr/challenges/misc/fcsc2025-misc-super-sudoku/