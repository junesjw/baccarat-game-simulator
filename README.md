# Baccarat console game

A C++ console exercise with a simulated balance. Choose banker or player, enter a stake and play another round with `Y` or quit with `N`.

## Run locally

```sh
git clone https://github.com/junesjw/baccarat-game-simulator.git
cd baccarat-game-simulator
g++ -std=c++17 main.cpp -o baccarat
./baccarat
```

On Windows you can also open `CasinoNumberGame.sln` in Visual Studio. The console color command is specific to Windows.

## Simplified rules

[main.cpp](main.cpp) draws independent values from 1 to 10 and takes the last digit of the sum. A hand draws a third value unless the first two total 8 or 9 modulo 10. Banker and player follow the same simplified rule. The game is unsuitable for estimating casino odds.

[MIT license](LICENSE)
