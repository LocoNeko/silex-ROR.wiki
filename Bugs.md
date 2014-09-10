* **Option looks selected but is not**

An option looks selected but is actually not, leading to weird results. _e.g. In revenue redistribution, "party treasury" seems selected when loading, but the corresponding amount is not refreshed_

**Solution** : Just as in action_senate.twig, auto select options at the end of the page, so they are selected when loading.


* **Senate stuck on consuls election**

Just after the Censor was nominated, an assassination attempt is made, and the Senate phase goes back to Consuls election

Solution : Change senate_setSubPhaseBack() to simply look at the latest proposal with an outcome equal to TRUE. Then handle the following cases:

1. _Prosecutions_ : (the next sub phase is 'Governors' or 'Other business' depending on the availability of provinces)

2. _Dictator_ : next sub phase is 'Censor', handle auto election there, too

3. _Assassin Prosecution_ : sub phase just after whichever is the latest non 'Assassin Prosecution' proposal


