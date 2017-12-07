WarGames is an Android application containing a compilation of simple 'war-like' mini-games. The purpose of this application is to learn and sharpen my skills as an Android developer by leveraging Kotlin as the primary platform for WarGames' implementation.

# Games
## Number War
Probably more aptly named "Munitions War." This is basically the 'War' card game that we all know and love.
- Two Players (Me vs. You)
- Players' pieces consist of 13 'Munitions' that vary in power. 0 being the least powerful, 13 being the most
- The 'Munitions Cache' contains four of each type of 'Munition'
- The 'Munitions Cache' is randomly distributed equally between both players (26 'Munitions' for each player)
- 'Number War' is played throughout a series of 'Battles'
    - For a 'Battle' each player will activate a random 'Munition.' The 'Munition' with the highest power of the two will be the winner of the 'Battle'
    - The player that wins the 'Battle' will receive the exhausted 'Munition' of the loser
- In the case of two 'Munitions' of equal power being played, the players will need to call for 'Re-Enforcements' to win the 'Battle'
    - 'Re-Enforcements' will consist of three 'Munitions' being randomly selected and set aside. The fourth 'Munition' will then be played, and the 'Battle' will be decided as normal with the exception that the victor captures all exhausted 'Munitions' AND the 'Re-Enforcements' called in by the other player
    - In the case that a 'Re-Enforcements Battle' results in a tie, another 'Re-Enforcements Battle' will occur until a winner is decided.
    - In the case that a player does not have enough 'Munitions' to call in 'Re-Enforcements' and play a 'Munition,' that player will play as many 'Re-Enforcement' cards as they can while still being able to activate a 'Munition' for the 'Re-Enforcement Battle.'
    - If a player is not able to play all three 'Re-Enforcement Munitions' and the resulting 'Re-Enforcement Battle' results in a draw, the player that could play the most 'Re-Enforcement Munitions' in the previous round is the winner
    - If somehow both players end up running out of cards in a 'Re-Enforcement Battle' with the exact same amount of 'Re-Enforcement Munitions' being spent by both, you deserve a fucking cookie or something. But in the meantime, the sum of the total 'Munitions' on the field will be calculated and the player with the higher total will be the winner. IF SOMEHOW THAT IS STILL THE SAME, you get a draw. Jesus Christ you hit the 'Edge Case' lottery.