Implement a skill rating system. Once we have enough players, skill rating might be used for matchmaking (#160), in order to match up equally skilled players (so that they can choose a higher difficulty of a given encounter).

There are at least three popular rating systems used for games:

* http://en.wikipedia.org/wiki/Elo_rating_system
* http://en.wikipedia.org/wiki/Glicko_rating_system
* http://en.wikipedia.org/wiki/TrueSkill

Elo and Glicko-1 are for 1:1 matches, Glicko-2 and TrueSkill are for multiplayer matches. TrueSkill looks best, but is patented by Microsoft. We might have to change the formulas a little bit because we do not have a ranking between players (like in a multiplayer deathmatch), but instead the whole team wins or looses.

Overviews of rating systems:
* http://www.lifewithalacrity.com/2006/01/ranking_systems.html

Other effects to keep in mind:
* Team killers. Players deliberately working against the team.
* Cheating. Players creating fake accounts to farm rating points. Addressed by the eGenesis rating system from the "a tale in the desert" game (they have a rough tracking of who you got points from, preventing you from farming points from the same people over and over).

Other approaches:
* An offline (compute once per week) rating, similar to PageRank (http://en.wikipedia.org/wiki/PageRank). Could use the complete information of which people participated in what rating changes.
