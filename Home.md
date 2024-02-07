## Welcome to the dredarkLeaderboardLib wiki!

dredarkLeaderboardLib is a package containing everything necessary to scan the Deep Space Airships (drednot.io) player leaderboards.

### Usage
```python
import dredarkLeaderboardLib import basics

statistics = basics.Leaderboard()
print(statistics.fetch_ships("leaderboard_URL",limit=10)
```