1. Enable `features.permission-to-join-game`
2. Add an arena to `permission-to-join-game.arenas` like this:
```yml
permission-to-join-game:
  message: '&cYou don't have permission %perm% to join arena %arena%!'
  arenas:
    Pancake: bw.allow.pancake
    ArenaNameCaseSensetive: bw.arenanamepermissionanynameyouwant
    Arena: bw.arena
    test: test.test
```