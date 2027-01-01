# Taint.log Fixes

WoW Forever / Camelot (`Interface 16001`) `taint.log` reports for addon authors.

Each file is one issue: symptom, cause, and the hunk to ship. Local disk patches on the reporter's install are temporary and wipe on a CurseForge update.

Start with [author_summary.txt](author_summary.txt), then [INDEX.txt](INDEX.txt).

## Reports

### 2027-01-01 leftovers

- [AckisRecipeList_load_taint.txt](AckisRecipeList_load_taint.txt) — NIT / Attune reads after Ackis load
- [TomTom_libstub_taint.txt](TomTom_libstub_taint.txt) — LibStub reads
- [slash_macro_click_taint.txt](slash_macro_click_taint.txt) — macro click `SLASH_*` reads
- [Plater_cooltip_frame_taint.txt](Plater_cooltip_frame_taint.txt) — `GameCooltipFrame1/2` on CloseWindows
- [HealBot_hook_global_taint.txt](HealBot_hook_global_taint.txt) — PartyJoin `hooksecurefunc` + `HEALBOT_HEALBOT`
- [Prat-3.0_global_taint.txt](Prat-3.0_global_taint.txt) — `AceGUIWidgetLSMlists` + `FCF_Close`

### 2026-12-31 slash / binding / dropdown / named frames

- [TacoTip_dropdown_taint.txt](TacoTip_dropdown_taint.txt)
- [TacoTip_slash_taint.txt](TacoTip_slash_taint.txt)
- [Notepad_dropdown_taint.txt](Notepad_dropdown_taint.txt)
- [Notepad_binding_taint.txt](Notepad_binding_taint.txt)
- [Notepad_slash_taint.txt](Notepad_slash_taint.txt)
- [AtlasLootClassic_constants_taint.txt](AtlasLootClassic_constants_taint.txt)
- [AtlasLootClassic_dropdown_taint.txt](AtlasLootClassic_dropdown_taint.txt)
- [AtlasLootClassic_slash_binding_taint.txt](AtlasLootClassic_slash_binding_taint.txt)
- [Bartender4_binding_taint.txt](Bartender4_binding_taint.txt)
- [TomTom_cooltip_frame_taint.txt](TomTom_cooltip_frame_taint.txt) — outdated 2027-01-01, see Plater cooltip report
- [OneForAll_binding_taint.txt](OneForAll_binding_taint.txt)
- [Prat-3.0_binding_taint.txt](Prat-3.0_binding_taint.txt)
- [HealBot_binding_taint.txt](HealBot_binding_taint.txt)
- [ForeverAuras_binding_taint.txt](ForeverAuras_binding_taint.txt)
- [Bagnon_binding_frame_taint.txt](Bagnon_binding_frame_taint.txt)
- [GTFO_getglobal_taint.txt](GTFO_getglobal_taint.txt)
- [NovaInstanceTracker_frame_taint.txt](NovaInstanceTracker_frame_taint.txt)
- [BuyEmAllForeverFix_frame_taint.txt](BuyEmAllForeverFix_frame_taint.txt)
- [EditModeExpanded_frame_taint.txt](EditModeExpanded_frame_taint.txt)
- [ShadowedUnitFrames_global_taint.txt](ShadowedUnitFrames_global_taint.txt)
- [IncognitoResurrected_dropdown_taint.txt](IncognitoResurrected_dropdown_taint.txt)
- [Leatrix_Sounds_global_taint.txt](Leatrix_Sounds_global_taint.txt)
- [GSE_options_taint.txt](GSE_options_taint.txt)
- [Attune_global_taint.txt](Attune_global_taint.txt)
- [TalentsForeverBook_binding_frame_taint.txt](TalentsForeverBook_binding_frame_taint.txt)
- [FishingBuddy_binding_frame_taint.txt](FishingBuddy_binding_frame_taint.txt)
- [CampfireGames_binding_frame_taint.txt](CampfireGames_binding_frame_taint.txt)
- [HunterPetAtlas_binding_taint.txt](HunterPetAtlas_binding_taint.txt)
- [CompassHUD_binding_taint.txt](CompassHUD_binding_taint.txt)
- [EasyFind_GPS_binding_taint.txt](EasyFind_GPS_binding_taint.txt)
- [QuickFoodBar_binding_taint.txt](QuickFoodBar_binding_taint.txt)
- [LFG_HowItShouldBe_binding_taint.txt](LFG_HowItShouldBe_binding_taint.txt)
- [GatherMate2_binding_taint.txt](GatherMate2_binding_taint.txt)
