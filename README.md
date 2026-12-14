# Dadu Tavern

A 1v1 commit-reveal dice duel that lives entirely in a Gno.land realm —
no frontend, no off-chain server. The tavern board is the realm's
`Render()` output on gnoweb.

## Why commit-reveal?

Gno has no on-chain RNG, and block-based randomness is manipulable.
Dadu Tavern turns that constraint into the game mechanic:

1. **Commit** — each player hashes `SHA-256("value:secret")` off-chain
   (dice value 1–6 plus a secret) and posts only the hash.
2. **Reveal** — once both hashes are in, players reveal value + secret;
   the realm verifies each reveal against its commitment.
3. **Settle** — higher dice wins and scores on the leaderboard;
   a tie is a draw and the duel can be replayed.

Neither player can change their dice after seeing the opponent's
reveal — the hash locks it in. That is the whole fairness proof,
enforced by the realm itself.

## Realm API (`r/dadutavern`)

- `CreateDuel(p1, p2) int` — open a duel, returns its id
- `HashCommit(value, secret) string` — the commitment hash format
- `Commit(id, player, hash)` — lock in a dice roll
- `Reveal(id, player, value, secret)` — open it; settles when both are in
- `Winner(id) string` / `Wins(player) int` — result and leaderboard
- `Render(path) string` — tavern board: leaderboard + all duels

## Tests

```
export GNOROOT=<gno-src>   # gno v1.8.0 stdlibs
gno test ./...
```

6 tests: duel creation, commit, reveal settling a winner, draw,
mismatched-reveal rejection (dice cannot be changed after commit),
and board rendering.

## Status / roadmap

- Done: full commit-reveal game loop + leaderboard in one realm, tests green.
- Next: caller checks + coin escrow at live testnet deploy, cross-realm
  tournament leaderboard, demo video.

Built for the Gnome Tavern Hackathon (Gno.land × DoraHacks).
