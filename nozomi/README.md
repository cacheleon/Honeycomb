# Honeycomb in Nozomi

The same engine, written in [Nozomi](https://github.com/nozomi-lang/nozomi). It searches the
same positions and gives the same scores and moves as the Rust version, if that one orders its
moves with a stable sort.

```bash
cd nozomi
nozomi test
nozomi build -o honeycomb --target-cpu=native
./honeycomb
```

`honeycomb` speaks UCI, so any chess program can play against it.

| File | |
| --- | --- |
| `board.nz` | the board, FEN, making and taking back a move |
| `moves.nz` | legal moves and `perft` |
| `exchange.nz` | what an exchange on one square wins |
| `eval.nz` | the score of a position |
| `table.nz` | the positions that were searched already |
| `search.nz` | alpha-beta, quiescence and the order of moves |
| `uci.nz` | the protocol |
