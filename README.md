### Hi there 👋

I like building programs that make good decisions under tight constraints: a reinforcement-learning scheduler that cuts energy use in Kubernetes clusters, a chess engine that scores 50% against Stockfish set to 2200 Elo, and small tools that automate the boring parts of everyday life.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Reinforcement Learning](https://img.shields.io/badge/Reinforcement_Learning-PPO-555?style=flat-square)

---

#### ♟️ [Nitro: a classical chess engine in C++](https://github.com/giammy01/chess_engine)
UCI engine with bitboard move generation, tapered evaluation and alpha-beta search with quiescence. It plays at **~2200 Elo** against Stockfish at 0.08 s/move and searches **~1.17M nodes/sec**, about 80× faster than my earlier Python version.

#### ⚡ [Energy-aware Kubernetes scheduling with RL](https://github.com/giammy01/Customized_Kube_Sched)
A PPO agent that learns where to place pods so workloads consolidate onto fewer nodes and idle machines can power down. Evaluated in a trace-driven simulator and validated on real hardware.

#### 🔔 [LinkedIn job watcher](https://github.com/giammy01/LinkedIn_Scraper)
Watches LinkedIn for new job postings that match my filters and pushes alerts to Telegram, so I don't have to keep refreshing.

#### ⭕ [Tic-tac-toe engine](https://github.com/giammy01/tictactoe)
A small game-playing engine in Python.
