16 Types of proposals :  
* Consuls
* Pontifex Maximus
* Dictator
* Censor
* Prosecutions
* Governors  
**Other business** (_can be proposed in any order, senate can be adjourned any-time_) :  
* Concessions
* Land bills
* Forces
* Garrison
* Deploy
* Recall Proconsul
* Recall Pontifex
* Priests
* Consul for life (_**Anytime**_ after Consuls elections)  
* Minor  
**Special proposals**
* Assassin Prosecution
**Not a proposal, but happens during Senate**:  
* Automatic recalls (which are not exactly proposals)

Extra status :
* Unanimous defeat : tells us to solve the way the Presiding Magistrate handles his defeat before proceeding

# Details :

## Consuls.
**4 Parameters** : Senator 1, Senator 2, Rome Consul Senator, Field Consul Senator
* Propose a pair  

> **DECISION**: After successful vote, the 2 senators agrees between themselves who will be what, or roll dice if can't agree (This is not a proposal)  

## Dictator :  
**2 Parameters** : Senator, MoH
* First of all, conditions must be fulfilled (3+ active wars OR 1 war of 20+ strength)  
* Both consuls agree to appoint (This is not a proposal)  
* OR President calls for an election  
* OR Any player with a tribune calls for an election
* The phase should not change before both the president AND players with tribunes have had a chance to propose a dictator  

> **DECISION**: After vote, Dictator appoints MoH (This is not a proposal)  

## Censor :  
**1 Parameter** : Senator
* Must have a prior consul marker  
* May succeed himself  
* Is elected automatically if there is no choice left  
* Temporarily accessible to all senators if no prior consuls present  

## Prosecutions :  
**5 Parameters** : Accused senator, Reason , Prosecutor, Prosecutor accepts (boolean), Popular appeal (boolean)
* Censor is president  
* 2 minor or 1 major  
* Unanimous defeat applies : stepping down means ending prosecutions  
* We **must** remove the "corrupt" flag for all senators at that point, in order to be able to set it again during Governors recalls

## Prosecutions :  
**5 Parameters** : Accused senator, Reason , Prosecutor, Prosecutor accepts (boolean), Popular appeal (boolean)
* Censor is president  
* 2 minor or 1 major  
* Unanimous defeat applies : stepping down means ending prosecutions  
* We **must** remove the "corrupt" flag for all senators at that point, in order to be able to set it again during Governors recalls


***

**Warning : all proposals below are basically optional (Governors elections can be optional if there is provinces but they all already have a governor, in which case, a governor election is a recall)
This means : always give the opportunity to players other than the HRAO to make proposals.**

***


## Governors :
**3X Parameters** : Senator1, SenatorAccepts1, Province1, Senator2, SenatorAccepts2, Province2, ... , SenatorX, SenatorAcceptsX, ProvinceX
* Recall : There is no such thing as a "recall proposal". A recall is simply a governor proposal for a province that already has a governor, as long as it's not his first term there.
* The SenatorAccepts parameter is only used if the governor is a returning governor AND there is other choices than him. Possible values : 'PENDING' - not yet set , 'NA' - Not applicable (this is not a returning governor) , TRUE - Accepts , FALSE - Refuses

> **DECISION**: Prior to vote, the Senator must consent to the governorship if he is a returning governor AND there is other choices than him.  

## Other Business
Proposals below are optional and can be conducted in any order

### Concessions :
**2X Parameters** : Senator1, Concession1, Senator2, Concession2, ... ,SenatorX, ConcessionX

* Can be grouped
* Can only be proposed once per Senate phase, flip them if rejected
* Land commissioner only if Land Bill is in effect. **Must be removed** at the end of the Senate phase if this condition doesn't apply anymore

### Land bills :
**5 Parameters** : Type, Sponsor, Co-Sponsor, Sponsor accepts, Co-Sponsor accepts.
* Assassination for land bill is a special option possible only during Land Bill vote.

> **DECISION**: Before vote, Sponsor and Co-Sponsor must accept/reject appointment

### Forces :

### Garrisons :

### Deploy :

> **DECISION**: The commander may refuse to go if the force is inadequate. This decision is made before the vote.

## Assassin Prosecution :  
_This one is special, it happens on a ad hoc basis_
**5 Parameters** : Accused senator, Reason , Prosecutor, Prosecutor accepts (boolean), Popular appeal (boolean)
* Censor is president  
* 2 minor or 1 major  
* Unanimous defeat applies : stepping down means ending prosecutions  
* We **must** remove the "corrupt" flag for all senators at that point, in order to be able to set it again during Governors recalls
> **DECISION**: Prior to vote, Prosecutor must accept/reject appointment
