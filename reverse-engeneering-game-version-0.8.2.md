## game.activeAcquisitions
> _is a function, that returns an array :exclamation: as of game version 0.8.2 there will always be just one available acquisition_

`game.activeAcquisitions()[0].activeValBonus`
> _is a function, that returns true or false | depending if fudging is currently active ( or not )_

( i used that, to prove, that you can automate number-fudging; even while leaving the acquisition tab in-game. )

`game.activeAcquisitions()[0].employeePercentageRemaining`
> _is a function that returns a string; e.g._ `92.253257080980%`

( i used that, to check for automation that won't work, if you leave the acquisition tab in-game. )
## game.locked
> _is a function, that returns an object, of the schema_ `game-feature: true or false`

**features**
1. acquisitions
2. bankruptcy
3. careerDev
4. chatAway :question:
5. electionNotifications :question:
6. elections
7. emailAway :question:
8. goals
9. investments
10. mail
11. obstacles
12. outgoingMail
13. policyAway :question:
14. research
15. windfallGuarantee
> :question: i strongly believe, that this is somewhat broken; as it shows `locked == false` for things that are currently unavailable; whereas it states `locked == true` for available thingies..