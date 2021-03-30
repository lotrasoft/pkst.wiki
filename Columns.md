# Stats Columns
* NS (Number Showdowns): Number of showdowns processed (can vary based on exclude options).
* NW (Number Wins): Number of actual showdown wins.
* EXNW (Expected Number of Wins): Expected number of wins based on accumulated preflop expected win percentages of all processed showdowns.
* SD (Standard Deviation): Standard deviation of distribution of random variable Win (value = 1 for a win, 0 for a loss, with probability of preflop expected win percentage for each event).
* NSD (Number Standard Deviations): Number of standard deviations NW is from EXNW.
* PC (Percentage Confidence): Probability of EXNW falling outside the expected result (NW > NSD from EXNW).
* LF1 (Luck Factor1): NW/EXNW with scaling factor.
* AEXWP (Average Expected Win Percentage): Average preflop expected win percentage among processed showdowns.
* NBB (Number Bad Beats): Number of bad beats among processed showdowns.
* NBB_O (Number Bad Beat Opportunities): Number of bad beat opportunities among processed showdowns.
* BBP (Bad Beat Percentage): NBB/NBB_0
* NSO (Number Suckouts): Number of suckouts among processed showdowns.
* NSO_O (Number Suckout Opportunities): Number of suckout opportunities among processed showdowns.
* SOP (Suckout Percentage): NSO/NSO_0
* LF2 (Luck Factor2): SOP/BBP
* ABB_F (Avearge Bad Beat Factor): Average bad beat factor among processed showdowns.
* ASO_F (Avearge Suckout Factor): Average suckout factor among processed showdowns.
* LF3 (Luck Factor3): ASO_F/ABB_F
* LF (Luck Factor): Combination of LF1,LF2,LF3 with scaling factors.
* Strong cards dealt or flop/turn/river hit that faced stronger hand

# Showdown Columns
* ExWp (Expected Win Percentage): Preflop expected win percentage.
* Won (Won): A flag indicating if this player won the showdown.
* Bb (Bad Beat): A flag indication if this player experienced a bad beat.
* So (Suckout): A flag indication if this player experienced a suckout.
* BbO (Bad Beat Opportunity): A flag indicating if this was a bad beat opportunitiy for this player.
* SoO (Suckout Opportunity): A flag indicating if this was a suckout opportunitiy for this player.
* BbF (Bad Beat Factor): A measure indicating the severity of a bad beat.
* SoF (Suckout Factor): A measure indicating the severity of a bad beat.
* Ribha (Run Into Big Hand Ahead): A lucky situation where this player held a big hand against a player with a slightly less big hand.
* Ribhb (Run Into Big Hand Behind): An unlucky situation where this player held a big hand against a player with a slightly bigger hand.
* exclude (Exclude): Showdown is excluded from calculated statistics.
* ExcludeReason (Exclude Reason): Reason showdown is excluded from calculated statistics
