# API reference

Loader version 2.91.5.

## Namespaces

| Namespace | Summary |
| --- | --- |
| [`rq`](api/rq.md) | The global table every mod uses to reach the game. |
| [`rq.agent`](api/rq.agent.md) | Lets the test pipe (`rqmod-ctl`) see and press a mod's controls. |
| [`rq.ain`](api/rq.ain.md) | Reaches into the game's own code (the AIN): call, hook and patch its functions, and read and write its globals. |
| [`rq.battle`](api/rq.battle.md) | Hooks into fights: events, ally skill select, marks and buffs on the cards, faces, states, drops, and scripted fights. |
| [`rq.camera`](api/rq.camera.md) | The 3D view's camera, held and moved by a mod, on a quest's map and in a fight. |
| [`rq.castle`](api/rq.castle.md) | Reads the castle: whether it is open, its rooms and who is in them. |
| [`rq.cgmode`](api/rq.cgmode.md) | CG mode's entries of a mod's own: pictures and recollections the player unlocks, beside the game's. |
| [`rq.chara`](api/rq.chara.md) | Reads and changes characters: their skills, stats, the skill buy list, and the roster. |
| [`rq.chest`](api/rq.chest.md) | The chance of opening a red chest. |
| [`rq.combat`](api/rq.combat.md) | Changes physical damage, accuracy and criticals. |
| [`rq.config`](api/rq.config.md) | A Mods tab in the game's Config screen. |
| [`rq.counter`](api/rq.counter.md) | Lets the Counter skill (259) work after Ally Guard. |
| [`rq.debug`](api/rq.debug.md) | Adds rows to the engine's F3 debug menu. |
| [`rq.dungeon`](api/rq.dungeon.md) | Reads and changes the dungeon: the map, the player's place, objects on it, and the camera. |
| [`rq.encounters`](api/rq.encounters.md) | Random fights on a quest's map. |
| [`rq.game`](api/rq.game.md) | The player's money and charisma, as the system bar shows them, the game's mode, and a game of a mod's own (`own`, `owner`, `on_new_game`). |
| [`rq.gamebutton`](api/rq.gamebutton.md) | Buttons of mods in the game's own menus, made by the game itself. |
| [`rq.hud`](api/rq.hud.md) | Draws text, boxes and CGs over the game, and reads clicks on them. |
| [`rq.ids`](api/rq.ids.md) | The game's numbers by name: characters, items, monsters, quests, skills, and the small lists the game names (classes, states, races, character types, elements, item kinds, skill targets). |
| [`rq.image`](api/rq.image.md) | Images from a mod's folder, shown by the game as CGs. |
| [`rq.input`](api/rq.input.md) | Reads the mouse and keyboard, and drives them for the game. |
| [`rq.item`](api/rq.item.md) | Defines, gives and changes items. |
| [`rq.items`](api/rq.items.md) | Lists the item instances the player owns. |
| [`rq.knownskills`](api/rq.knownskills.md) | More known skills than the game's 17, shown 17 at a time on the status page and in the skill window. |
| [`rq.lang`](api/rq.lang.md) | Language packs: the game's text in another language, picked in the game. |
| [`rq.loot`](api/rq.loot.md) | Chest loot: what the pools roll, and the items the player will find, known in advance. |
| [`rq.mod`](api/rq.mod.md) | Finds out about other mods, and reaches what they share. |
| [`rq.monster`](api/rq.monster.md) | The game's list of monsters: read a monster's data, change it each time the game builds it, and change each enemy a fight builds. A mod's own monsters, enemy groups and models. |
| [`rq.music`](api/rq.music.md) | Music from a mod's own file, in place of one of the game's tracks. |
| [`rq.orb`](api/rq.orb.md) | The blue Recovery Spring on the map (`回復の泉`, object 203). |
| [`rq.pad`](api/rq.pad.md) | Reads the gamepad, and drives a pad for the game. |
| [`rq.party`](api/rq.party.md) | Reads and changes who is in the party. |
| [`rq.quests`](api/rq.quests.md) | Lists the quests and follows them: clears, endings, quest moments and state. |
| [`rq.random`](api/rq.random.md) | Controls the random number generator the game and the loader share. |
| [`rq.savedata`](api/rq.savedata.md) | Each mod's data that follows the game's save. |
| [`rq.saves`](api/rq.saves.md) | Save profiles: whole save folders the player can switch between. |
| [`rq.scene`](api/rq.scene.md) | Plays scenes with the game's own commands, so a mod can do anything a game scene does. |
| [`rq.shop`](api/rq.shop.md) | Adds stock to Frostbuy, the item shop, and reports purchases. |
| [`rq.skill`](api/rq.skill.md) | Reads, defines and patches skills, and rewrites their hover text. |
| [`rq.skilllist`](api/rq.skilllist.md) | Pages the Potential Skills grid, 36 skills a page. |
| [`rq.sound`](api/rq.sound.md) | Plays sounds: a game sound number, a file in the mod folder, or a sound inside a game Flash file. |
| [`rq.speed`](api/rq.speed.md) | Runs the game clock faster or slower than real time. |
| [`rq.sprite`](api/rq.sprite.md) | Sprites a mod makes once and changes later, drawn among the game's own in z order. |
| [`rq.status`](api/rq.status.md) | Battle states made by mods, such as a burn, a bleed, a regeneration, a freeze or a weaken, that live beside the game's poison, stun and ▲▼, in one registry every mod shares. |
| [`rq.statuspage`](api/rq.statuspage.md) | A character's status page, for mods. |
| [`rq.store`](api/rq.store.md) | Small key and value storage for each mod and each save profile. |
| [`rq.store.global`](api/rq.store.global.md) | The same calls as `rq.store`, in one file for every save profile. |
| [`rq.town`](api/rq.town.md) | A hub of a mod's own: a town with its picture, its music and its places, in the game's hub's place. |
| [`rq.trivia`](api/rq.trivia.md) | Trivia's entries of a mod's own: pages the player unlocks and reads, beside the game's. |
| [`rq.ui`](api/rq.ui.md) | Reads what is on the screen and saves screenshots. |
| [`rq.uikit`](api/rq.uikit.md) | Widgets in the look of the game's Config screen and, since 2.6.0, of its hub. |
| [`rq.units`](api/rq.units.md) | Lists the recruited characters. |
| [`rq.world`](api/rq.world.md) | The world and the game's world transfer. |

## Types

| Type | Summary |
| --- | --- |
| [`rq.AccuracyCtx`](types/rq.AccuracyCtx.md) | What `rq.combat.on_accuracy` gets for one accuracy check. |
| [`rq.AgentOpts`](types/rq.AgentOpts.md) | How `rq.agent.control` finds a control: a game button, or a rectangle a mod draws. |
| [`rq.AgentWidget`](types/rq.AgentWidget.md) | A control a mod drew on this update, for `rqmod-ctl ui`. |
| [`rq.AinHookCtx`](types/rq.AinHookCtx.md) | What an `rq.ain.hook` callback gets. |
| [`rq.AinHookOpts`](types/rq.AinHookOpts.md) | What `rq.ain.hook` takes. |
| [`rq.AreaCtx`](types/rq.AreaCtx.md) | What `rq.dungeon.on_area` gets. |
| [`rq.BackgroundColor`](types/rq.BackgroundColor.md) | The colour a mod's background lays over the fight's 3D view (`rq.BackgroundDef`'s `color`), as the game's table of fight backgrounds gives one: a sprite of one colour over the view, under the fight's 2D. |
| [`rq.BackgroundDef`](types/rq.BackgroundDef.md) | What `rq.battle.background` takes. |
| [`rq.BackgroundFog`](types/rq.BackgroundFog.md) | The fog of a mod's background (`rq.BackgroundDef`'s `fog`): linear, nothing at `near` and all `color` at `far`, by the distance from the fight's camera. |
| [`rq.BackgroundLight`](types/rq.BackgroundLight.md) | The fight's sun on a mod's background (`rq.BackgroundDef`'s `light`). Rance Quest draws its 3D unlit, whatever light the game sets, and its own fights stay so. A fight on a background with a `light` or an `ambient` is lit: a side facing the sun takes its colour, a side turned away the ambient, and a side between them a blend (half-Lambert). It lights the monsters and the background's meshes with a lit material (Blender's Principled BSDF); an unlit material (glTF's `KHR_materials_unlit`, as each of the game's backgrounds has, its light baked into its pictures) takes none of it. |
| [`rq.BagInfo`](types/rq.BagInfo.md) | One enemy in `rq.battle.bags`. |
| [`rq.BattleActor`](types/rq.BattleActor.md) | The ally whose turn it is, from `rq.battle.actor`. |
| [`rq.BattleDownCtx`](types/rq.BattleDownCtx.md) | What `rq.battle.on_down` gets. |
| [`rq.BattleEndCtx`](types/rq.BattleEndCtx.md) | What `rq.battle.on_end` gets. |
| [`rq.BattleFamiliar`](types/rq.BattleFamiliar.md) | The familiar of a fight, as `rq.battle.familiar` returns it. |
| [`rq.BattleForecastCtx`](types/rq.BattleForecastCtx.md) | What `rq.battle.on_forecast` gets for one forecast line. |
| [`rq.BattleHitCtx`](types/rq.BattleHitCtx.md) | What `rq.battle.on_hit` gets for one hit. |
| [`rq.BattleLogCtx`](types/rq.BattleLogCtx.md) | What `rq.battle.on_log` gets for one line of the battle log. |
| [`rq.BattleOrderAfterCtx`](types/rq.BattleOrderAfterCtx.md) | What `rq.battle.on_order_after` gets after the game built the turn list. |
| [`rq.BattleOrderCtx`](types/rq.BattleOrderCtx.md) | What `rq.battle.on_order` gets before the game builds the turn list. |
| [`rq.BattleSelectKeyCtx`](types/rq.BattleSelectKeyCtx.md) | What `rq.battle.on_select_key` gets. |
| [`rq.BattleShownCtx`](types/rq.BattleShownCtx.md) | What `rq.battle.on_shown` gets. |
| [`rq.BattleShownEnemy`](types/rq.BattleShownEnemy.md) | An enemy in `rq.BattleShownCtx`. |
| [`rq.BattleSnap`](types/rq.BattleSnap.md) | What `rq.battle.snapshot` returns: a copy of the fight screen. |
| [`rq.BattleStartCtx`](types/rq.BattleStartCtx.md) | What `rq.battle.on_start` gets. |
| [`rq.BattleStates`](types/rq.BattleStates.md) | Every state of a character, from `rq.battle.states`. |
| [`rq.BattleSupportCtx`](types/rq.BattleSupportCtx.md) | What `rq.battle.on_support` gets. |
| [`rq.BattleSwitchCtx`](types/rq.BattleSwitchCtx.md) | What `rq.battle.on_switch` gets for one rank. |
| [`rq.BattleTurnCtx`](types/rq.BattleTurnCtx.md) | What `rq.battle.on_turn` gets: the character whose turn starts, and what can change it. |
| [`rq.BattleUseEvent`](types/rq.BattleUseEvent.md) | What `rq.battle.on_use` gets. |
| [`rq.BoostRow`](types/rq.BoostRow.md) | One Boost, from `rq.chara.boosts`. |
| [`rq.BuffDef`](types/rq.BuffDef.md) | A mod's buff on a card, for `rq.battle.set_buff` and `set_rank_buff`. |
| [`rq.BuffInfo`](types/rq.BuffInfo.md) | One mark a card shows, from `rq.battle.buffs`. |
| [`rq.BuyCtx`](types/rq.BuyCtx.md) | What an `rq.shop.on_buy` callback gets. |
| [`rq.CameraGamePose`](types/rq.CameraGamePose.md) | The game's own camera, in `rq.CameraInfo` while a mod holds the camera. |
| [`rq.CameraInfo`](types/rq.CameraInfo.md) | What `rq.camera.get` gives. |
| [`rq.CameraMove`](types/rq.CameraMove.md) | A move of `rq.camera.move`: a pose, or a `path` of poses, with its time. |
| [`rq.CameraPlace`](types/rq.CameraPlace.md) | A point by a place in the view, for `rq.camera.move`: one of `cell`, `party` and `on`. |
| [`rq.CameraPose`](types/rq.CameraPose.md) | A pose of the camera, for `rq.camera.move` and its `path`. |
| [`rq.CameraRelease`](types/rq.CameraRelease.md) | A release of `rq.camera.release`. |
| [`rq.CanBuyCtx`](types/rq.CanBuyCtx.md) | What an `rq.shop.on_can_buy` callback gets. |
| [`rq.CanEquipCtx`](types/rq.CanEquipCtx.md) | What `rq.item.on_can_equip` gets for one item and one character. |
| [`rq.CapCtx`](types/rq.CapCtx.md) | What `rq.combat.on_cap` gets for one hit. |
| [`rq.Castle`](types/rq.Castle.md) | The castle's state, from `rq.castle()`. |
| [`rq.CastleRoom`](types/rq.CastleRoom.md) | A castle room, from `rq.castle()`. |
| [`rq.CastleRoomHandle`](types/rq.CastleRoomHandle.md) | A mod's room, from `rq.castle.room`. |
| [`rq.CastleRoomInfo`](types/rq.CastleRoomInfo.md) | A mod's room, as `rq.castle.rooms` lists it. |
| [`rq.CastleRoomPlace`](types/rq.CastleRoomPlace.md) | Where a mod's room is this time, from a room's `where()`. |
| [`rq.CastleRoomSpec`](types/rq.CastleRoomSpec.md) | A mod's room in Rance Castle, for `rq.castle.room`. |
| [`rq.CgModeEntry`](types/rq.CgModeEntry.md) | An entry of `rq.cgmode.add`. |
| [`rq.CgModeInfo`](types/rq.CgModeInfo.md) | An entry from `rq.cgmode.entries`. |
| [`rq.CgModeReplayCtx`](types/rq.CgModeReplayCtx.md) | What a recollection's function gets after its scene. |
| [`rq.CharaDef`](types/rq.CharaDef.md) | A character template for `rq.chara.define`. |
| [`rq.CharaEdit`](types/rq.CharaEdit.md) | A patch for `rq.chara.edit`. `level`, `level_max` and `skills` do not apply. |
| [`rq.CharaEvent`](types/rq.CharaEvent.md) | A character's event on a quest's map, in `rq.chara.events` and `rq.CharaDef.events`. |
| [`rq.CharaFields`](types/rq.CharaFields.md) | The fields `rq.chara.define` and `rq.chara.edit` share. |
| [`rq.CharaInit`](types/rq.CharaInit.md) | Stat bonuses that each recalculation adds, in `rq.CharaFields.init`. |
| [`rq.CharaLines`](types/rq.CharaLines.md) | A character's lines by kind, for `rq.chara.lines`, `rq.CharaDef.lines` and `rq.CharaEdit.lines`. |
| [`rq.CharaLinesOpts`](types/rq.CharaLinesOpts.md) | How `rq.chara.lines` gives its lines. |
| [`rq.CharaSkillGrant`](types/rq.CharaSkillGrant.md) | A skill a character gets, in `rq.CharaFields.skills` and `rq.CharaEdit.learn`. |
| [`rq.CharaSlot`](types/rq.CharaSlot.md) | One row of a character's skill list, from `rq.chara.slots`. |
| [`rq.CharaState`](types/rq.CharaState.md) | Everything `rq.chara.get` returns about a character. `rq.chara.set` takes the same names. |
| [`rq.ChestAttemptResult`](types/rq.ChestAttemptResult.md) | What `rq.chest.on_attempt` may return instead of a number. |
| [`rq.ChestInfo`](types/rq.ChestInfo.md) | What `rq.chest.on_attempt` and `on_result` get for a red chest. |
| [`rq.ChooseCtx`](types/rq.ChooseCtx.md) | What `rq.battle.on_choose` gets on an enemy's or the familiar's turn. |
| [`rq.ChooseSkill`](types/rq.ChooseSkill.md) | A skill in `rq.ChooseCtx.skills`: one slot of the actor's list as it is now. |
| [`rq.ClassDef`](types/rq.ClassDef.md) | A class's name and pictures, for `rq.chara.class`; each field left out stays the game's. |
| [`rq.CombatRules`](types/rq.CombatRules.md) | What a skill can do in a fight, from `rq.combat.rules`. |
| [`rq.ConfigPage`](types/rq.ConfigPage.md) | A page in the Mods tab of the game's Config screen. |
| [`rq.CounterCtx`](types/rq.CounterCtx.md) | What `rq.combat.on_counter` gets after a hit. |
| [`rq.CounterGuardCtx`](types/rq.CounterGuardCtx.md) | What `rq.counter.on_guard_counter` gets. |
| [`rq.CreateCtx`](types/rq.CreateCtx.md) | What `rq.chara.on_create` gets. |
| [`rq.Credits`](types/rq.Credits.md) | What `rq.scene.credits` takes. |
| [`rq.CreditsCast`](types/rq.CreditsCast.md) | A character beside a page of `rq.scene.credits`, as the game's roll shows the party. |
| [`rq.CreditsSection`](types/rq.CreditsSection.md) | A section of `rq.scene.credits`: a title and the names under it. |
| [`rq.CritCtx`](types/rq.CritCtx.md) | What `rq.combat.on_crit` gets where the game rolls a critical. |
| [`rq.DebugAction`](types/rq.DebugAction.md) | A row on the F3 debug menu. |
| [`rq.DebugStats`](types/rq.DebugStats.md) | The game's frame and CPU times, and the GPU and monitor it draws for, as `rq.debug.stats` returns them. |
| [`rq.DungeonArea`](types/rq.DungeonArea.md) | One area of `rq.dungeon.areas()`. |
| [`rq.DungeonCamera`](types/rq.DungeonCamera.md) | The camera range `rq.dungeon.camera` patches. |
| [`rq.DungeonInfo`](types/rq.DungeonInfo.md) | Where the party is in a dungeon, from `rq.dungeon.info()`. |
| [`rq.EffectDef`](types/rq.EffectDef.md) | What `rq.battle.effect` takes. |
| [`rq.EffectHandle`](types/rq.EffectHandle.md) | A play of a 3D effect (`rq.battle.play_effect`). |
| [`rq.EffectPlay`](types/rq.EffectPlay.md) | What `rq.battle.play_effect` takes. |
| [`rq.EffectRow`](types/rq.EffectRow.md) | An effect as `rq.battle.effect` gives it back and `rq.battle.effects()` lists it. |
| [`rq.ElementCtx`](types/rq.ElementCtx.md) | What `rq.combat.on_element` gets for one physical hit. |
| [`rq.EncounterCtx`](types/rq.EncounterCtx.md) | What `rq.encounters.on_encounter` callbacks get. |
| [`rq.EncounterInfo`](types/rq.EncounterInfo.md) | What `rq.encounters.info` returns. |
| [`rq.EquipCtx`](types/rq.EquipCtx.md) | What `rq.item.on_equip` gets. |
| [`rq.EscapeCtx`](types/rq.EscapeCtx.md) | What `rq.combat.on_escape` gets. |
| [`rq.FamiliarDef`](types/rq.FamiliarDef.md) | A familiar, for `rq.ItemDef.familiar`: the item its owner holds to call a monster into a fight. |
| [`rq.FightBackground`](types/rq.FightBackground.md) | One of the game's fight backgrounds, or a mod's (`rq.battle.background`). |
| [`rq.FightOpts`](types/rq.FightOpts.md) | What `rq.battle.start` takes. Only `enemies` is needed. |
| [`rq.FightResult`](types/rq.FightResult.md) | How a fight from `rq.battle.start` ended, its second value. |
| [`rq.FigureDef`](types/rq.FigureDef.md) | What `rq.dungeon.figure` and `rq.chara.figure` take: a file of the mod's own or a model, one of the two. |
| [`rq.FigureMotions`](types/rq.FigureMotions.md) | The animations the party's figure plays on a quest's map (`rq.FigureDef`'s `motions`), each by its name in the file, round and round at the game's 30 frames a second. |
| [`rq.FlashBitmap`](types/rq.FlashBitmap.md) | One bitmap of a game Flash file, as `rq.image.flash_bitmaps` lists it. |
| [`rq.FlashBitmapOpts`](types/rq.FlashBitmapOpts.md) | Options for `rq.image.flash_bitmap`. |
| [`rq.FlashInfo`](types/rq.FlashInfo.md) | What `rq.image.flash_info` returns. |
| [`rq.FlashSound`](types/rq.FlashSound.md) | A sound inside a Flash file, from `rq.sound.flash_info`. |
| [`rq.ForgetCtx`](types/rq.ForgetCtx.md) | What `rq.chara.on_forget` gets. |
| [`rq.GameButtonGroup`](types/rq.GameButtonGroup.md) | A group, from `rq.gamebutton.groups`. |
| [`rq.GameButtonHandle`](types/rq.GameButtonHandle.md) | An entry, from `rq.gamebutton.add`. |
| [`rq.GameButtonInfo`](types/rq.GameButtonInfo.md) | An entry, as `rq.gamebutton.groups` lists it. |
| [`rq.GameButtonList`](types/rq.GameButtonList.md) | The status page's MODS button and its list, as `rq.gamebutton.groups` gives them. |
| [`rq.GameButtonSpec`](types/rq.GameButtonSpec.md) | An entry for `rq.gamebutton.add`. |
| [`rq.GameText`](types/rq.GameText.md) | One of the game's texts `rq.game.texts` found. |
| [`rq.GifInfo`](types/rq.GifInfo.md) | What `rq.image.gif_info` returns. |
| [`rq.GifOpts`](types/rq.GifOpts.md) | Options for `rq.image.add_gif`. |
| [`rq.GoHomeCtx`](types/rq.GoHomeCtx.md) | What an `rq.party.on_go_home` callback gets. |
| [`rq.HasSkillCtx`](types/rq.HasSkillCtx.md) | What `rq.chara.on_has_skill` gets for one check. |
| [`rq.HealCtx`](types/rq.HealCtx.md) | What `rq.combat.on_heal` gets for one heal; `amount` is writable. |
| [`rq.HpEvent`](types/rq.HpEvent.md) | What `rq.battle.on_hp` gets. |
| [`rq.HudCgOpts`](types/rq.HudCgOpts.md) | How `rq.hud.cg` draws a CG. |
| [`rq.HudTextStyle`](types/rq.HudTextStyle.md) | How `rq.hud.text` draws text. |
| [`rq.ImageFile`](types/rq.ImageFile.md) | A picture file at a scale, where a character's `face` and `portrait` or an item's `icon` take a path: `{ path = "faces/alice@2x.png", scale = 2 }` is a file at twice the picture's size (see `rq.image`). The same path and scale give the same CG number. |
| [`rq.ImageInfo`](types/rq.ImageInfo.md) | What `rq.image.info` returns. |
| [`rq.ImageLayer`](types/rq.ImageLayer.md) | One layer of `rq.image.compose`: a part of a CG, a fill, or text. |
| [`rq.ImageOpts`](types/rq.ImageOpts.md) | Options for `rq.image.add` and `rq.image.replace`. |
| [`rq.Item`](types/rq.Item.md) | An owned item instance, from `rq.items()`. |
| [`rq.ItemDef`](types/rq.ItemDef.md) | An item template for `rq.item.define`. |
| [`rq.ItemEffect`](types/rq.ItemEffect.md) | One of an item's effects: the game's own code and amount. |
| [`rq.ItemFindOpts`](types/rq.ItemFindOpts.md) | What `rq.item.find` and `rq.item.count` take. |
| [`rq.ItemInfo`](types/rq.ItemInfo.md) | What `rq.item.info` returns: an item number's row data, as `rq.uikit.item_data` gives it for an instance, without the fields that belong to one instance (`ii`, `locked`, `place`). The kit's item lists take it as a row. |
| [`rq.LangChange`](types/rq.LangChange.md) | What an `rq.lang.on_change` callback gets. |
| [`rq.LangInfo`](types/rq.LangInfo.md) | A language, from `rq.lang.list`. |
| [`rq.LangPack`](types/rq.LangPack.md) | A language pack, for `rq.lang.pack`. |
| [`rq.LearnableRow`](types/rq.LearnableRow.md) | One row of the skill buy list, from `rq.chara.learnable`. |
| [`rq.LearnCtx`](types/rq.LearnCtx.md) | What `rq.chara.on_learn` gets for one purchase. |
| [`rq.LevelUpCtx`](types/rq.LevelUpCtx.md) | What `rq.chara.on_level_up` callbacks get. |
| [`rq.LookDef`](types/rq.LookDef.md) | What `rq.dungeon.look` takes. |
| [`rq.LookMotions`](types/rq.LookMotions.md) | The animations a mod's own look plays on a quest's map (`rq.dungeon.look`'s `motions`), each by its name in the file, at the game's 30 frames a second. |
| [`rq.LootAdd`](types/rq.LootAdd.md) | An item for `rq.loot.add`. |
| [`rq.LootItem`](types/rq.LootItem.md) | An item the player will find, from `rq.loot.list`. |
| [`rq.MagicCtx`](types/rq.MagicCtx.md) | What `rq.combat.on_magic` gets for one spell. |
| [`rq.MapCtx`](types/rq.MapCtx.md) | What `rq.dungeon.on_map` gets. |
| [`rq.MapObject`](types/rq.MapObject.md) | An object on the current map, from `rq.dungeon.objects()`. |
| [`rq.MarkDef`](types/rq.MarkDef.md) | How `rq.battle.set_mark` shows one of the game's marks. |
| [`rq.ModelDef`](types/rq.ModelDef.md) | What `rq.monster.model` takes. |
| [`rq.ModelEffects`](types/rq.ModelEffects.md) | A model's own attack effects (`rq.monster.model`'s `effects`): for each attack, the Flash file the game plays as the monster starts it, by its name in the game's folder of monsters' effects, `Data/Flash/Monster/<name>.swf`. It is one of the game's 96 (Rance Browser's Flash tab lists them under Monster, and its 3D tab names a game model's), or a file of the mod's own added under that name with `rq.image.add_flash` before the call. |
| [`rq.ModelInfo`](types/rq.ModelInfo.md) | A model in the game's model table, as `rq.monster.models` lists it. |
| [`rq.ModelMotions`](types/rq.ModelMotions.md) | The animations a model of a mod's own file plays in a fight (`rq.monster.model`'s `motions`), each by its name in the file. Each plays from its first frame to its last at the game's 30 frames a second: the idle round and round, the others once. With `animations`, none is needed: a moment with no animation plays the base's own motion. |
| [`rq.ModInfo`](types/rq.ModInfo.md) | What `rq.mod.info` gives about a mod found in the mods folder, and each entry of `rq.Updates.mods`. |
| [`rq.Monster`](types/rq.Monster.md) | A monster's data, as `rq.monster.get` returns it. The names are `rq.chara.get`'s. |
| [`rq.MonsterCapture`](types/rq.MonsterCapture.md) | A mod's monster's capture (`rq.MonsterDef.capture`): what the game's capture skills (the two Capture skills, 166 and 451, and Capture Thread, 531) give when they catch it. |
| [`rq.MonsterCreateCtx`](types/rq.MonsterCreateCtx.md) | What `rq.monster.on_create` callbacks get. Fields marked writable change the enemy in its slot. |
| [`rq.MonsterDef`](types/rq.MonsterDef.md) | What `rq.monster.define` takes: a game monster to start from, then any field of `rq.MonsterEdit` for the mod's monster. |
| [`rq.MonsterDrop`](types/rq.MonsterDrop.md) | An item a monster may leave after a won fight (`rq.MonsterEdit.drops`). |
| [`rq.MonsterEdit`](types/rq.MonsterEdit.md) | What `rq.monster.edit` changes. Every field is optional; the numbers are whole and 0 or more. |
| [`rq.MonsterGroup`](types/rq.MonsterGroup.md) | A mod's enemy group, as `rq.monster.group` takes it. |
| [`rq.MonsterSkill`](types/rq.MonsterSkill.md) | A skill in a monster's list (`rq.Monster.skills`). |
| [`rq.MonsterSkillEdit`](types/rq.MonsterSkillEdit.md) | A skill's fields in `rq.MonsterEdit.skills`: the ones given replace the list's. |
| [`rq.MusicInfo`](types/rq.MusicInfo.md) | What `rq.music.info` tells about a track. |
| [`rq.MusicListOpts`](types/rq.MusicListOpts.md) | What `rq.uikit.music_list` takes. |
| [`rq.MusicMoment`](types/rq.MusicMoment.md) | A moment a pack names on its Config page, with a switch the player turns on and off. |
| [`rq.MusicNow`](types/rq.MusicNow.md) | What `rq.music.current` gives: the track that plays now. |
| [`rq.MusicOpts`](types/rq.MusicOpts.md) | How `rq.music.replace` and `ctx:file` play a file. |
| [`rq.MusicPageOpts`](types/rq.MusicPageOpts.md) | What `rq.music.page` takes. |
| [`rq.MusicPlayCtx`](types/rq.MusicPlayCtx.md) | What `rq.music.on_play` gets: a track the game is about to play. |
| [`rq.NewGameCtx`](types/rq.NewGameCtx.md) | What an `rq.game.on_new_game` callback gets. |
| [`rq.NewThisRun`](types/rq.NewThisRun.md) | What `rq.quests.new_this_run` returns. |
| [`rq.ObjectCtx`](types/rq.ObjectCtx.md) | What an `rq.dungeon.on_object` function gets. |
| [`rq.Offer`](types/rq.Offer.md) | A row `rq.chara.on_offer` adds to the skill buy list. |
| [`rq.OfferCtx`](types/rq.OfferCtx.md) | What `rq.chara.on_offer` gets for the character whose buy list the game just filled. |
| [`rq.OfferRow`](types/rq.OfferRow.md) | A row of the skill buy list, from `rq.chara.offers`. |
| [`rq.OrbMember`](types/rq.OrbMember.md) | A roster member, from `rq.orb.roster`. |
| [`rq.OrderUnit`](types/rq.OrderUnit.md) | One unit of a fight, as `rq.battle.on_order` lists it. |
| [`rq.OwnGame`](types/rq.OwnGame.md) | What `rq.game.own` takes. |
| [`rq.OwnGameStart`](types/rq.OwnGameStart.md) | A mod's new game, from `rq.game.own`'s `start`. |
| [`rq.PadInfo`](types/rq.PadInfo.md) | What `rq.pad.info` gives. |
| [`rq.PartyMember`](types/rq.PartyMember.md) | A recruited character, from `rq.party.roster`. |
| [`rq.PhysicalCtx`](types/rq.PhysicalCtx.md) | What `rq.combat.on_physical` gets for one physical hit. |
| [`rq.PlaceDef`](types/rq.PlaceDef.md) | What `rq.world.place` takes: a place of the mod's own on the game's world map. |
| [`rq.PlaceInfo`](types/rq.PlaceInfo.md) | A place a mod made, from `rq.world.places`. |
| [`rq.PlayFlashOpts`](types/rq.PlayFlashOpts.md) | Options for `rq.image.play_flash`: the sprite's (`rq.SpriteOpts`, such as `x`, `y`, `z`, `scale`, `attach` and `sound`) and the play's. |
| [`rq.PoisonCtx`](types/rq.PoisonCtx.md) | What `rq.combat.on_poison` gets where the game works out a poison. |
| [`rq.Quest`](types/rq.Quest.md) | A quest, from `rq.quests()`. |
| [`rq.QuestArea`](types/rq.QuestArea.md) | An area of a mod's quest's map, in `rq.QuestMap.areas`. |
| [`rq.QuestAreaCtx`](types/rq.QuestAreaCtx.md) | What an area's `setup` gets (`rq.QuestArea.setup`). |
| [`rq.QuestBonus`](types/rq.QuestBonus.md) | A quest bonus in `rq.QuestRun.bonuses`. |
| [`rq.QuestClearCtx`](types/rq.QuestClearCtx.md) | What an `rq.quests.on_clear` callback gets. |
| [`rq.QuestCondition`](types/rq.QuestCondition.md) | A condition to take part in a quest, from `rq.QuestData.conditions` and for `rq.quests.edit`. |
| [`rq.QuestData`](types/rq.QuestData.md) | A quest's data as the quest list shows it, from `rq.quests.get`. |
| [`rq.QuestDef`](types/rq.QuestDef.md) | What `rq.quests.define` takes: a quest of the mod's own, with a map or with none. |
| [`rq.QuestEdit`](types/rq.QuestEdit.md) | A patch for `rq.quests.edit`: the fields to change; one left out keeps the game's. |
| [`rq.QuestEndCtx`](types/rq.QuestEndCtx.md) | What an `rq.quests.on_end` callback gets. |
| [`rq.QuestEvent`](types/rq.QuestEvent.md) | What `rq.quests.on_event` and `on_event_after` callbacks get. |
| [`rq.QuestFloor`](types/rq.QuestFloor.md) | A floor of a mod's quest's map, in `rq.QuestMap.floors`: 16 areas of its own on the grid, as a map of areas has them. The settings from `tileset` to `groups` are the floor's, over the map's, and an area may give its own over them. Since 2.74.0. |
| [`rq.QuestLink`](types/rq.QuestLink.md) | A link on an exit of a mod's quest's area (`rq.QuestArea.links`). Since 2.74.0. |
| [`rq.QuestListCtx`](types/rq.QuestListCtx.md) | What a filter of `rq.quests.list_filter` or `rq.quests.show_list` gets for a quest. |
| [`rq.QuestListOpts`](types/rq.QuestListOpts.md) | Options of `rq.quests.show_list`. |
| [`rq.QuestMap`](types/rq.QuestMap.md) | A mod's quest's map, in `rq.QuestDef.map`. |
| [`rq.QuestMapShape`](types/rq.QuestMapShape.md) | The shape of a mod's quest's map, in `rq.QuestData.map`. |
| [`rq.QuestObject`](types/rq.QuestObject.md) | An object of a mod's quest's area, in `rq.QuestArea.objects`. |
| [`rq.QuestRun`](types/rq.QuestRun.md) | The quest being played, from `rq.quests.run`. |
| [`rq.QuestRunCtx`](types/rq.QuestRunCtx.md) | What a quest's `run` gets (`rq.QuestDef.run`). |
| [`rq.QuestRunEdit`](types/rq.QuestRunEdit.md) | What `rq.quests.set_run` writes; a field left out stays. |
| [`rq.QuestStairsTo`](types/rq.QuestStairsTo.md) | Where stairs lead (`rq.QuestObject.to`, `rq.MapObject.to`). Since 2.74.0. |
| [`rq.RecruitOpts`](types/rq.RecruitOpts.md) | Options for `rq.chara.recruit`. |
| [`rq.RevealOpts`](types/rq.RevealOpts.md) | Options for `rq.battle.reveal_weakness`. |
| [`rq.RewardAlly`](types/rq.RewardAlly.md) | One ally in `rq.battle.on_reward`'s `ctx.allies`. |
| [`rq.RewardCtx`](types/rq.RewardCtx.md) | What `rq.battle.on_reward` callbacks get. Fields marked writable change what the game gives. |
| [`rq.RoomCell`](types/rq.RoomCell.md) | A cell of a quest's map, as `rq.dungeon.grid` counts the 50 by 50 cells of a room: `{ x, z }` or `{ x = x, z = z }`. |
| [`rq.RoomDef`](types/rq.RoomDef.md) | What `rq.dungeon.room` takes: an id and a `file` or a `layout`. The start, the exits, the spots and the wide spots are the file's empties (a layout's own markers) unless the call gives them. |
| [`rq.RoomInfo`](types/rq.RoomInfo.md) | A room a mod made, in `rq.dungeon.rooms()`. |
| [`rq.RoomStart`](types/rq.RoomStart.md) | Where the party starts in a mod's room (`rq.RoomDef`'s `start`). |
| [`rq.SaveCtx`](types/rq.SaveCtx.md) | What `rq.saves.on_save` and `on_load` callbacks get. |
| [`rq.SaveFaces`](types/rq.SaveFaces.md) | What `rq.saves.faces` returns: the folders of the character creator's faces. |
| [`rq.SaveMod`](types/rq.SaveMod.md) | A mod, as a profile records it. |
| [`rq.SaveProfile`](types/rq.SaveProfile.md) | A save profile, from `rq.saves.list`. |
| [`rq.SaveSummary`](types/rq.SaveSummary.md) | What a profile's save holds, read from its file. |
| [`rq.SceneBeeps`](types/rq.SceneBeeps.md) | A face's beeps of a mod's own: the sounds the game plays in turn while a line's letters come in. |
| [`rq.SceneChoice`](types/rq.SceneChoice.md) | One row of `rq.scene.choice`. |
| [`rq.SceneCtx`](types/rq.SceneCtx.md) | What a scene file's function gets first (`rq.scene.functions`). |
| [`rq.SceneFile`](types/rq.SceneFile.md) | A scene file from `rq.scene.file`. Pass it to `rq.scene.play`, `once` or `start`, or call it with a scene's `s` in a scene that plays already. |
| [`rq.SceneFileOpts`](types/rq.SceneFileOpts.md) | How `rq.scene.file` starts a file. |
| [`rq.SceneRow`](types/rq.SceneRow.md) | One row of `rq.sprite.scene`. |
| [`rq.SceneTextOpts`](types/rq.SceneTextOpts.md) | How `rq.scene.say`, `think` and `narrate` show a line. |
| [`rq.Settings`](types/rq.Settings.md) | A settings page's values, from `rq.config.settings`. |
| [`rq.SettingsOpts`](types/rq.SettingsOpts.md) | What `rq.config.settings` takes. |
| [`rq.SettingsRow`](types/rq.SettingsRow.md) | One row of a settings page, for `rq.config.settings`. |
| [`rq.ShopCopy`](types/rq.ShopCopy.md) | What `rq.shop.next` gives for each copy: `rq.item.info`'s row data and the copy's shop level. |
| [`rq.ShopEntry`](types/rq.ShopEntry.md) | One thing a shop of `rq.uikit.shop` sells. |
| [`rq.ShopSpec`](types/rq.ShopSpec.md) | What `rq.uikit.shop` takes. |
| [`rq.SkillBrief`](types/rq.SkillBrief.md) | A skill as `rq.units()` lists it. |
| [`rq.SkillInfo`](types/rq.SkillInfo.md) | What `rq.skill.get` returns. |
| [`rq.SkillLevel`](types/rq.SkillLevel.md) | A skill and its level, as `rq.chara.base_skills` lists them and `edit`'s `learn` takes them. |
| [`rq.SkillListCtx`](types/rq.SkillListCtx.md) | What `rq.skilllist.on_page` gets. |
| [`rq.SkillPatch`](types/rq.SkillPatch.md) | Fields for `rq.skill.patch`, named after the game's. |
| [`rq.SkillResetCtx`](types/rq.SkillResetCtx.md) | What `rq.chara.on_skill_reset` gets. |
| [`rq.SkillSpec`](types/rq.SkillSpec.md) | A new skill for `rq.skill.define`. |
| [`rq.SkillStep`](types/rq.SkillStep.md) | A step for `rq.chara.learnable`'s `after`: a skill set to a level. |
| [`rq.SkillUseCtx`](types/rq.SkillUseCtx.md) | What a skill's `on_use` gets (`rq.skill.define`): the skill's user and one target, and what the skill does to them. |
| [`rq.SkinFloor`](types/rq.SkinFloor.md) | A floor tile of a skin, in `rq.SkinInfo`'s `floors`. |
| [`rq.SkinInfo`](types/rq.SkinInfo.md) | A skin RQ MOD builds a layout of cells in (`rq.RoomDef`'s `layout`), in `rq.dungeon.skins()`. |
| [`rq.SkinProp`](types/rq.SkinProp.md) | A prop of a skin, in `rq.SkinInfo`'s `props`. |
| [`rq.SoundOpts`](types/rq.SoundOpts.md) | How `rq.sound.play` and `play_flash` play a sound. |
| [`rq.SpawnHandle`](types/rq.SpawnHandle.md) | What `rq.spawn` returns, to follow or stop the job. |
| [`rq.Sprite`](types/rq.Sprite.md) | A mod sprite among the game's own, made by `rq.sprite.new`. |
| [`rq.SpriteAttach`](types/rq.SpriteAttach.md) | What an attached sprite follows. Give one of these. |
| [`rq.SpriteMotion`](types/rq.SpriteMotion.md) | The values `Sprite:to` moves to, and how. |
| [`rq.SpriteOpts`](types/rq.SpriteOpts.md) | Options for `rq.sprite.new` and `Sprite:set`. |
| [`rq.StatusDef`](types/rq.StatusDef.md) | What `rq.status.define` takes. |
| [`rq.StatusImmune`](types/rq.StatusImmune.md) | Who cannot take a state, for `rq.StatusDef.immune`. Any one field that matches is enough. |
| [`rq.StatusInfo`](types/rq.StatusInfo.md) | What `rq.status.info` gives about a definition. |
| [`rq.StatusInstance`](types/rq.StatusInstance.md) | A state on one character, from `rq.status.add`, `get` and `list`. |
| [`rq.StepsCtx`](types/rq.StepsCtx.md) | What `rq.encounters.on_steps` callbacks get. |
| [`rq.StudyCtx`](types/rq.StudyCtx.md) | What `rq.battle.on_study` gets for one Study that fired. |
| [`rq.StunCtx`](types/rq.StunCtx.md) | What `rq.combat.on_stun` gets where the game works out a stun. |
| [`rq.TakeContext`](types/rq.TakeContext.md) | What an `rq.quests.on_take` callback gets. |
| [`rq.TextureColors`](types/rq.TextureColors.md) | Colors by numbers on a texture, as `rq.image.texture` takes them. At least one field. |
| [`rq.TextureInfo`](types/rq.TextureInfo.md) | One texture of a game model, as `rq.image.textures` lists it. |
| [`rq.TownDef`](types/rq.TownDef.md) | What `rq.town.define` takes. |
| [`rq.TownInfo`](types/rq.TownInfo.md) | A town, from `rq.town.towns`. |
| [`rq.TownPlace`](types/rq.TownPlace.md) | One place of a town: a tab on the town's top. |
| [`rq.TownPlaceInfo`](types/rq.TownPlaceInfo.md) | A place of a town, from `rq.town.towns`. |
| [`rq.TransferContext`](types/rq.TransferContext.md) | What `rq.world.on_transfer` and `on_transfer_after` callbacks get. |
| [`rq.TrapCtx`](types/rq.TrapCtx.md) | What an `rq.dungeon.on_trap` callback gets. |
| [`rq.TrapWeights`](types/rq.TrapWeights.md) | The weights of the trap kinds, from `rq.dungeon.traps()`: each 0 to 10. |
| [`rq.TravelMap`](types/rq.TravelMap.md) | A travel map that `rq.uikit.travel_map` opened. |
| [`rq.TravelMapSpec`](types/rq.TravelMapSpec.md) | What `rq.uikit.travel_map` takes. |
| [`rq.TriviaEntry`](types/rq.TriviaEntry.md) | An entry of `rq.trivia.add`. |
| [`rq.TriviaInfo`](types/rq.TriviaInfo.md) | An entry from `rq.trivia.entries`. |
| [`rq.TriviaTextCtx`](types/rq.TriviaTextCtx.md) | What an entry's text function gets. |
| [`rq.TryEquipCtx`](types/rq.TryEquipCtx.md) | What `rq.item.on_try_equip` gets. |
| [`rq.UiAskRow`](types/rq.UiAskRow.md) | One row of `rq.ui.ask`. |
| [`rq.UiBarOpts`](types/rq.UiBarOpts.md) | What `rq.uikit.bar` takes. |
| [`rq.UiBox`](types/rq.UiBox.md) | A row or column for `rq.uikit.row` and `col`. |
| [`rq.UiButtonStyle`](types/rq.UiButtonStyle.md) | A button style of the hub theme: two states of a grey button and its text. |
| [`rq.UiChoice`](types/rq.UiChoice.md) | One row of `rq.ui.choose`. |
| [`rq.UiCommentOpts`](types/rq.UiCommentOpts.md) | What `rq.uikit.comment` takes besides the text. |
| [`rq.UiFilterState`](types/rq.UiFilterState.md) | A filter state for `rq.uikit.filters` and `rq.uikit.item_filter`: what the vault's filter column has picked. 0 or nil is "all". |
| [`rq.UiInputOpts`](types/rq.UiInputOpts.md) | What `rq.uikit.input` takes. |
| [`rq.UiItemIconOpts`](types/rq.UiItemIconOpts.md) | What `rq.uikit.item_icon` takes. |
| [`rq.UiItemRow`](types/rq.UiItemRow.md) | An item row's data, as `rq.uikit.item_data` reads it from the game. A table of your own with the same fields draws a made-up row. |
| [`rq.UiItemWindowEntry`](types/rq.UiItemWindowEntry.md) | An entry of `rq.uikit.item_window`'s list, when a tile needs more than the item. |
| [`rq.UiItemWindowOpts`](types/rq.UiItemWindowOpts.md) | Options for `rq.uikit.item_window`. |
| [`rq.UiMenuItem`](types/rq.UiMenuItem.md) | One entry of `rq.uikit.menu`. |
| [`rq.UiOptionRow`](types/rq.UiOptionRow.md) | One row of `rq.uikit.options`. |
| [`rq.UiPiece`](types/rq.UiPiece.md) | A part of a CG drawn at any size: the edges stay as they are, the middle stretches. |
| [`rq.UiPlace`](types/rq.UiPlace.md) | Where a widget goes. |
| [`rq.UiQuestStorage`](types/rq.UiQuestStorage.md) | What `rq.ui.quest_storage` returns. |
| [`rq.UiQuestStorageTile`](types/rq.UiQuestStorageTile.md) | A tile of the game's Quest Storage window, from `rq.ui.quest_storage`. |
| [`rq.UiScrollPieces`](types/rq.UiScrollPieces.md) | The pieces of the game's scroll bar. |
| [`rq.UiShotOpts`](types/rq.UiShotOpts.md) | Options of `rq.ui.shot`. |
| [`rq.UiSkillOpts`](types/rq.UiSkillOpts.md) | What `rq.uikit.skill_button` takes. |
| [`rq.UiStepperOpts`](types/rq.UiStepperOpts.md) | What `rq.uikit.stepper` takes. |
| [`rq.UiTabsStyle`](types/rq.UiTabsStyle.md) | A tabs style of the hub theme. |
| [`rq.UiTheme`](types/rq.UiTheme.md) | A look for the kit: pieces, text styles, colors and sounds. |
| [`rq.UiTip`](types/rq.UiTip.md) | A widget's tip: what `rq.uikit.comment` shows, and where. |
| [`rq.UiWide`](types/rq.UiWide.md) | What `rq.ui.wide` returns. |
| [`rq.UiWideOpts`](types/rq.UiWideOpts.md) | Options of `rq.ui.set_wide`. |
| [`rq.UiWindow`](types/rq.UiWindow.md) | What `rq.ui.window` returns. |
| [`rq.UnequipCtx`](types/rq.UnequipCtx.md) | What `rq.item.on_unequip` gets. |
| [`rq.Unit`](types/rq.Unit.md) | A recruited character, from `rq.units()`. |
| [`rq.Updates`](types/rq.Updates.md) | What `rq.mod.updates` gives: what RQ Manager's list had that is newer for this game. |
| [`rq.UpdatesRqmod`](types/rq.UpdatesRqmod.md) | A newer RQ MOD in `rq.Updates`. |
| [`rq.VanillaSave`](types/rq.VanillaSave.md) | What `rq.saves.vanilla` returns. |
| [`rq.WorldSetOpts`](types/rq.WorldSetOpts.md) | Options of `rq.world.set`. |

## Aliases

| Alias | Type |
| --- | --- |
| `rq.QuestArrival` | `"start"\|"N"\|"S"\|"E"\|"W"\|{x: integer, z: integer, face?: "north"\|"east"\|"south"\|"west"}` |
| `rq.ImageFit` | `"stretch"\|"contain"\|"cover"\|"none"` |
| `rq.CameraPoint` | `number[]\|rq.CameraPlace` |
| `rq.GameButtonState` | `"button"\|"row"\|"aside"\|"hidden"` |
| `rq.StatusPageMode` | `"party"\|"party-edit"\|"party-store"\|"battle-result"` |

## Deprecated

A deprecated call or field keeps working in every 2.x. The first time a mod makes a deprecated call, `logs\rqmod.log` gets one line naming the mod and the call. 3.0.0 removes only what a 2.x deprecated first, and keeps each removed call working where it can, with that line.

| Entry | Deprecated in | Instead |
| --- | --- | --- |
| [`rq.OrbMember`](types/rq.OrbMember.md) | 2.70.0 | Use `rq.PartyMember`, the rows of `rq.party.roster`, with `hp_max` in the place of `max_hp`, and `status`. |
| [`rq.Quest.id`](types/rq.Quest.md) | 2.70.0 | Use `no`: elsewhere a quest's `id` is the id of a quest a mod defined. |
| [`rq.QuestData.id`](types/rq.QuestData.md) | 2.70.0 | Use `no`: elsewhere a quest's `id` is the id of a quest a mod defined (`text_id` here). |
| [`rq.battle.install`](api/rq.battle.md#rqbattleinstall) | 2.70.0 | Remove the call: `rq.battle.on_select_key`, `in_ally_select`, `actor` and `skill_usable` place the hooks. |
| [`rq.battle.install_flame`](api/rq.battle.md#rqbattleinstall_flame) | 2.70.0 | Remove the call: `rq.battle.set_flame` and `set_mark` place the hook. |
| [`rq.chara.install`](api/rq.chara.md#rqcharainstall) | 2.70.0 | Remove the call: the calls that need its hooks place them. |
| [`rq.chest.install`](api/rq.chest.md#rqchestinstall) | 2.70.0 | Remove the call: `rq.chest.on_attempt` and `on_result` place the patch. |
| [`rq.combat.install`](api/rq.combat.md#rqcombatinstall) | 2.70.0 | Remove the call: the callbacks place the hooks. |
| [`rq.counter.install`](api/rq.counter.md#rqcounterinstall) | 2.70.0 | Remove the call: `rq.counter.on_guard_counter` places the patch. |
| [`rq.orb.full_heal`](api/rq.orb.md#rqorbfull_heal) | 2.70.0 | Use `rq.chara.heal`; for a downed character, `rq.chara.set(iic, { status = 0 })` first. |
| [`rq.orb.get_hp`](api/rq.orb.md#rqorbget_hp) | 2.70.0 | Use `rq.chara.get(iic).hp`. |
| [`rq.orb.get_max_hp`](api/rq.orb.md#rqorbget_max_hp) | 2.70.0 | Use `rq.chara.get(iic).hp_max`. |
| [`rq.orb.get_state`](api/rq.orb.md#rqorbget_state) | 2.70.0 | Use `rq.party.state`. |
| [`rq.orb.install`](api/rq.orb.md#rqorbinstall) | 2.70.0 | Remove the call: every `rq.orb` call places the patch. |
| [`rq.orb.roster`](api/rq.orb.md#rqorbroster) | 2.70.0 | Use `rq.party.roster`, whose rows give `hp_max` in the place of `max_hp`, and `status`. |
| [`rq.orb.set_hp`](api/rq.orb.md#rqorbset_hp) | 2.70.0 | Use `rq.chara.set(iic, { hp = n })`. |
| [`rq.orb.set_state`](api/rq.orb.md#rqorbset_state) | 2.70.0 | Use `rq.party.set_state`, which checks the move. |
| [`rq.orb.set_status`](api/rq.orb.md#rqorbset_status) | 2.70.0 | Use `rq.chara.set(iic, { status = n })`. |
| [`rq.saves.install`](api/rq.saves.md#rqsavesinstall) | 2.70.0 | Remove the call: the engine places the hook when the game starts. |
| [`rq.shop.install`](api/rq.shop.md#rqshopinstall) | 2.70.0 | Remove the call: `rq.shop.on_stock`, `in_stock` and `stock` place the hook. |
| [`rq.skill.install`](api/rq.skill.md#rqskillinstall) | 2.70.0 | Remove the call: every `rq.skill` call places the hook. |
| [`rq.skilllist.on_buttons`](api/rq.skilllist.md#rqskillliston_buttons) | 2.70.0 | Make the page buttons with `rq.gamebutton` (group `"skill-window"`) and `rq.skilllist.set_page`, as the example under `rq.skilllist` does: each `rq.gamebutton` entry is already an agent control. |
| [`rq.skilllist.on_page`](api/rq.skilllist.md#rqskillliston_page) | 2.70.0 | Make the page buttons with `rq.gamebutton` (group `"skill-window"`) and `rq.skilllist.set_page`, as the example under `rq.skilllist` does: `on_page` decides only the Previous and Next that `install` adds. |
