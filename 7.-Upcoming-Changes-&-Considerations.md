**Item Data**
* Change Core of Ar'kelos (29776) from phase -1 to phase 1
* Change Ancient Draenei War Talisman (31617) from phase -1 to phase 1
* Ravager (7717) needs to be added to the fetcher (already in weapons.json, though kinda scuffed cos manual entry)

**Major**
* Add support for multiple Battle Squawks
* Crusader Strike delay simulation
  * Test how much and how DPS is effected by CS delay. If its highly effected, build a UI page to sim that.

**Medium**
* Unequipping items (right click?)
* Filters for items & gems
* Always enabled meta gem option
* Haste Leeway
  * Test how much of an impact this makes. If any real impact, consider adding an input field

**Minor**
* Ticking an item should not equip it
* Saving selected items to settings
* Importing / exporting from Wowhead / 70Upgrades
* Pawn export string on stat weights page
* Colors / skins?

**Considerations**
* The shared rings/trinkets pages seem to be causing some confusion. Perhaps make them separate
* Select all gems without changing the selected items?

**Planned**
* Implement mutually exclusive spell cooldowns
* Improve the statistics page
  * View individual logs?
  * Spell use timeline view
  * Aura uptime view
  * Filters for events: Source (Player / Enemy), Target (Player / Enemy), Ability name / ID, event type (damage / school, aura / gain, loss, refresh, etc)
* Enhance cooldown manager system
  * Add support for manual Heroism timings
  * Align cooldowns with each other where possible (heat map?)
* Enhance proc system
  * Randomness in proc event priority?
* Uptime simulation
  * Player downtime: Cannot attack, recalculate next auto attack
  * Buffs / debuffs like Expose Weakness
* More tactics
  * "Old school strategy": Keep up Seal of Blood and use CS / Judgement on cooldown
  * Player reaction time support
* Mana System
  * Using / gaining mana
  * Cannot use spell because not enough mana (toggle?)
  * Mana regen events (mana per 5)
  * Procs (Judgement renew, Judgement of Wisdom, Sanctified Judgements, meta gems, etc)
* Spells
  * Filler spells
    * Exorcism
    * Consecration 
  * Periodic spells
    * Create CastEvents for every tick (but this "sounds wrong")
  * Cast time spells
    * Low priority
    * (Player State casting -> OnCast spell with cast time -> casting = spell, new CastEvent(castTime, spell))
