# dino_ML
A simple clone of the dino run game by google, but added ML layers to crack the scores

## At a glance

```mermaid
flowchart TD
  MAIN["main.py<br/>pygame loop"] --> IG["in_game.py<br/>score, speed, collisions"]
  IG --> DI["dino.py<br/>run, jump, duck"]
  IG --> OB["obstacle.py<br/>cacti and birds"]
  SET["settings.py"] --> IG
  IG -.->|"planned"| ML["ML player<br/>not written yet"]
```

Today it is the playable clone; the machine-learning part is still to do. Run with `pip install pygame && python main.py`.
