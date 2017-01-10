##Natives
 - bool hl_isInChallenge(int client) 
    - Returns if a player is in their challenge. A player is in their challenge when they are loaded into their arena. Do NOT use before Multi1v1_OnPostArenaRankingsSet is called

 - bool hl_isInChallengeQueue(int client)
    -  Returns if a player is in the queue for the challenge. A player is in the queue if they accepted the challenge request and are waiting to be pushed into the main ranking queue.

 - int hl_getChallengePartner(int client)
    - Returns the client's challenge partner index, they must be already in their challenge before you can use this.

 - void hl_placeInChallengeQueue(int player1, int player2)
    -  Places two players into the challenge queue to be put into the same challenge in the next round.

##Forwards
 - hl_onRankingQueueBuilt(ArrayList rankingQueue)
    -  Called after all challenge players have been pushed to the ranking queue. Keep in mind that challenge players are not simply added to the end of the array. If the array is odd, then the last player had to have been carried over and is referred to in the plugin as the "remainder"

 - hl_onChallengeWon(int winner, int loser)
    - Called after a player has won the challenge and their cooldown has been set.
