Here is a list of outstanding tasks :

### GENERAL :

* Move display logic away from Twig templates and into the Game object : Only forum left (biggest one)
* Variants : Implement Pontifex first
* Other scenarios
* Create a "pay ransom" interface in the action_captives.twig screen  
* Should the layout be moved to jQuery UI (e.g. Swanky purse theme) ?
* Change logs so that **$user_id** is recorded. That way, if a player looks at the logs, his party & user names can be replaced by "you". This was first corrected the other way around. In order to display log messages properly, user ids should be recorded as {id} and replaced within the log file by passing a list of players to the display function. This list is essentially NOT needed when WRITING the log, just when displaying it.

Nice-to-have / Lower priority :

* i18n : currently doing Game.php line 1970 (function forum_rollEvent)
* Move away from the current message format, replace it with sprintf. This could have the added benefit of making i18n much easier by replacing :  
`sprintf('This is a message with %d as a parameter' , $parameter)`  
with :  
`sprintf(_('This is a message with %d as a parameter') , $parameter)`  
* Now that `getSpecificCard()` is done, shouldn't it replace calls to `{foreach party { foreach senator {foreach card}}}` ???
* In the Game class,use 'public function foobar()' only for the functions called from Action.php, but turn most other functions in the Game object into private functions.  
* Check why "Era Ends" is in the discard

### Events

* TO DO - 161;Ally Deserts;Roman Auxiliary Deserts; COMBAT PHASE
*  DONE - 162;Allied Enthusiasm;Extreme Allied Enthusiasm; REVENUE PHASE
*  DONE - 163;Barbarian Raids;Barbarian Raids Increase; REVENUE PHASE
*   80% - 164;Drought;Severe Drought;
* TO DO - 165;Enemy Leader Dies;Enemy Sues For peace; (END OF) FORUM PHASE
* TO DO - 166;Enemy's Ally Deserts;Enemy Mercenaries Desert; COMBAT PHASE
* TO DO - 167;Epidemic;Foreign Epidemic; IMMEDIATE
* TO DO - 168;Evil Omens;More Evil Omens; IMMEDIATE
*  DONE - 169;Internal Disorder;Increased Internal Disorder; REVENUE PHASE
* TO DO - 170;Manpower Shortage;Increased Manpower Shortage; SENATE PHASE
* TO DO - 171;Mob Violence;More Mob Violence; IMMEDIATE
* TO DO - 172;Natural Disaster;Widespread Natural Disaster; IMMEDIATE
* TO DO - 173;New Alliance;Another New Alliance; (END OF)SENATE PHASE
* TO DO - 174;Pretender Emerges;Pretender Victorious; NEXT ACTIVE WAR
* TO DO - 175;Refuge;Rise From Refuge; COMBAT PHASE
* TO DO - 176;Rhodian Maritime Alliance; IMMEDIATE (can be rejected during SENATE PHASE)
* TO DO - 177;Storm At Sea;Another Storm At Sea; IMMEDIATE
* TO DO - 178;Trial Of Verres -70BC;Another Corruption Trial; REVENUE PHASE

### Setup

* Conflicts : change provinces names to provinces numbers
* Provinces need new properties : 'land', 'fleet', and 'frontier'  

### Revenue

* Remove events that expire at the beginning of the forum phase : Should a flag be created in the event file ?
* Rebel legions maintenance.

### Forum

* Finish events (forum_rollEvent)
* Wars and Leaders don't go to forum

### Population

### Senate
* Finish Voting  
* Then handle Assassination  
* Then tribunes  
* Finally, handle all types of proposals  

### Combat
_Not started_  

### Revolution
_Not started_  
