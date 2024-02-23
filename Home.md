## Welcome to the dredarkLeaderboardLib wiki!

dredarkLeaderboardLib is a package containing everything necessary to scan the Deep Space Airships (drednot.io) player leaderboards.

### Important
Base URL: `https://drednot.io/leaderboard/`  
URL Format: `https://drednot.io/leaderboard/?cat=CATEGORY&by=KEY`  
The category (?cat=) attached to the URL designates what leaderboard, so bot kills, pvp wins, pvp loot, shield master kills, etc...  
The key (by=) designates what key: this can be: pilot, clan, or ship.  
Example URL: `https://drednot.io/leaderboard/?cat=boss_shield&by=pilot`; This URL fetches the pilot stats for the shield master leaderboard.
###### Categories
- shield_boss
- boss_coward
- boss_lazer
- bots
- pvp_elimination_wins
- pvp_elimination_loot
###### Keys
- Pilot
- Clan
- Ship
### Usage
```python
import dredarkLeaderboardLib

statistics = dredarkLeaderboardLib.Leaderboard() #Initiates the class object
statistics.scan_Leaderboard("leaderboard_URL",limit=10) #Scans the URL given and fetches up to the limit, so in this example, the first 10 ships. Default limit is none
#The data is stored in instance variable, a dictionary, called shipData and can be accessed through statistics.shipData
print(statistics.return_data()) #Returns the shipData dict with a function
print(statistics.shipData) #Returns the data by directly calling the variables.

#Fetching an individual ship:
print(statistics.fetch_ship("hex","abc123") #Fetches the ship with the `hex code` of `abc123`
print(statistics.fetch_ship("name","testShip") #Fetches the ship with the  `name`  of `testShip`
print(statistics.fetch_ship("points","500") #Fetches the ship with `points (score)` of `1,000,000`. Points are stored as strings because they include the comma. If searching by points, it will look for a ship with the EXACT amount given
print(statistics.fetch_ship("rank",1) #Fetches the ship at `rank` `1`
```