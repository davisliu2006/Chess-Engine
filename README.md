# Chess Engine

This project implements a simple chess AI algorithm from scratch in C++.

It uses a minimax algorithm to compute optimal chess moves by maximizing an evaluation function up to a certain depth over possible game states. The engine also supports multithreading to evaluate moves concurrently and speed up execution time in multi-core processors.

## Headers

```cpp
// include the main library
#include "chess/chess.hpp"
```

## Compile Linking

To link the library manually:

```sh
<clang++/g++> <files-to-compile.cpp> chess/*.cpp -std=c++17 -O2 -o <output-path>
```

Or more simply:

```sh
# (Powershell)
scripts/build <file.cpp>
# (bash)
source scripts/build.sh
```

## Concurrency

`ChessBoard::get_best_move_concurrent` computes moves concurrently.

`ChessBoard::get_best_move` is the non-concurrent equivalent.

## Electron App

The [Electron app](electron/) is a UI wrapper around the engine. It uses NAPI to run the native engine in a NodeJS app environment.

<div align="center">
    <img style="width: 500px;" src="https://davisliu2006.github.io/images/other-projects/chess.webp">
</div>

## Project Structure

`chess` — Chess engine headers and implementations

[`electron`](electron/) — Electron game app

[`napi_wrapper`](napi_wrapper/) — NAPI wrapper for the engine, used by the Electron app

`benchmark.cpp` — Benchmark the engine on a fixed random seed

`Chess.cpp` — Run a game in the command line

`test_game.cpp` — Test an AI vs. AI game

- Capped to a certain number of moves by default, which can be changed by editing the loop 