Insurgency Advanced Middle East

Middle East Insurgents (MEI) units for Insurgency Advanced. Map independent: load it alongside any
scenario that uses the Advanced mode, such as Insurgency Advanced Takistan Plus.

Overrides Insurgency Advanced's game mode prefab, like Insurgency Advanced FIA Ext Veh does:
  Prefabs/MP/Modes/InsurgencyAdvanced/GameMode_InsurgencyAdvanced.et  (same resource GUID and path)
It sets these lists on the prefab manager (INF_PrefabManagerComponent): light vehicles, light and heavy
crew, passengers, defender groups, counterattack squads and field threat groups.
Everything else (heavy vehicles, officer, camp, defences, cache box, faction relations) still comes from
the Advanced FIA / FIA Ext Veh prefab below it.

It also overrides the MEI faction base, which every MEI character inherits from, like Insurgency Advanced
FIA does for FIA:
  {6D6881A8976534B3}Prefabs/Characters/Factions/IND/MEI/Character_MEI_Base.et
It adds INS_BodySearchedComponent and INF_PrisonerComponent, and the Search for Intel, Capture Prisoner and
Question Prisoner actions. The rest of the MEI base still comes from Middle East Insurgents.

Requires:
- Insurgency Advanced FIA Ext Veh (F55AB69D0BB72069)
- Zagoria 89 Vehicles Desert (6A3A9BE6FEB34F4F), which brings in Middle East Insurgents and the Zagoria vehicles
