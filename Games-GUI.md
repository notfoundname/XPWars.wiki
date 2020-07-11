1. `features.games-gui: true`
2. There's two options: just display all available games or sort them into categories (doubles, triples ect)

* To enables categories, set `games-gui.enable-categories: true`
* Example category
```yml
categories:
  example: #any name here
    arenas: #List of arenas in this category
    - Arena
    - Shire
    stack: BLACK_CONCRETE;1;&rDoubles #Category item
    skip: 0 #How many slots will it skip 
```
* [more info about skip](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-skip)
* [more info about stack](https://github.com/ScreamingSandals/SimpleInventories/wiki/Variable:-stack)