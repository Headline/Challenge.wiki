#Natives & Forwards

##Natives
 - bool hl_isInChallenge(int client) 
    - Returns if a player is in their challenge. A player is in their challenge when they are loaded into their arena. Do NOT use before Multi1v1_OnPostArenaRankingsSet is called
 - bool hl_isInChallengeQueue(int client)
    -  Returns if a player is in the queue for the challenge. A player is in the queue if they accepted the challenge request and is waiting to be pushed into
 - int hl_getChallengePartner(int client)
    - Returns the client's challenge partner, they must be already in their challenge before you can use this.
 - void hl_placeInChallengeQueue(int player1, int player2)
    -  Places two players into the challenge queue. To be put into the same challenge in the next round.

##Forwards
 - hl_onRankingQueueBuilt(ArrayList rankingQueue)
    -  Called after all challenge players have been pushed to the ranking queue. The last player in the array is not always a player that's in a challenge. If the length of the array is odd, then you know the last player is NOT in a challenge. This is to ensure that whoever the challengers are, they  will be in the same arena and the odd player will be the remainder.
 - hl_onChallengeWon(int winner, int loser)
    - Called after a player has won the challenge and their cooldown has been set.
