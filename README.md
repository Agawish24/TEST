  02:31:38.326  > -- SCAN 11: SERVER CONTEXT + MODULE LOADER DISCOVERY
-- READ ONLY. Does not require modules or invoke remotes.

local roots = {
	game:GetService("ServerScriptService"),
	game:GetService("ServerStorage"),
	game:GetService("ReplicatedStorage"),
	workspace
}

local seen = {}

local function readSource(obj)
	local ok, source = pcall(function()
		return obj.Source
	end)
	return ok and source or nil
end

local function inspect(obj)
	if seen[obj] then return end
	seen[obj] = true

	if not (obj:IsA("Script") or obj:IsA("ModuleScript")) then
		return
	end

	local source = readSource(obj)
	local runContext = "N/A"

	if obj:IsA("Script") then
		pcall(function()
			runContext = tostring(obj.RunContext)
		end)
	end

	local serverClues = {}

	if source then
		for lineNo, line in ipairs(string.split(source, "\n")) do
			local lower = string.lower(line)

			if string.find(lower, "require", 1, true)
				or string.find(lower, "onserverevent", 1, true)
				or string.find(lower, "onserverinvoke", 1, true)
				or string.find(lower, "referencebridge", 1, true)
				or string.find(lower, "general_event", 1, true)
				or string.find(lower, "players.playeradded", 1, true)
				or string.find(lower, "playeradded", 1, true) then

				table.insert(serverClues, {
					line = lineNo,
					text = line
				})
			end
		end
	end

	if obj:IsA("Script") or #serverClues > 0 then
		print(
			"OBJECT:", obj:GetFullName(),
			"| CLASS:", obj.ClassName,
			"| RUN CONTEXT:", runContext,
			"| SOURCE:", source and #source or "UNAVAILABLE"
		)

		for _, clue in ipairs(serverClues) do
			print("  L" .. clue.line .. ": " .. clue.text)
		end
	end
end

for _, root in ipairs(roots) do
	print("\n========== ROOT:", root:GetFullName(), "==========")

	inspect(root)

	for _, obj in ipairs(root:GetDescendants()) do
		inspect(obj)
	end
end

print("\n========== SCAN 11 COMPLETE ==========")
print("No modules were required; no remotes were called.")  -  Studio
  02:31:38.336  
========== ROOT: ServerScriptService ==========  -  Edit
  02:31:38.336  
========== ROOT: ServerStorage ==========  -  Edit
  02:31:38.336  
========== ROOT: ReplicatedStorage ==========  -  Edit
  02:31:38.343  OBJECT: ReplicatedStorage.InfiniteMath | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 76475  -  Edit
  02:31:38.343    L4: local Suffixes = require(script_Values.Suffixes);  -  Edit
  02:31:38.343    L5: local FullNames = require(script_Values.FullNames);  -  Edit
  02:31:38.343    L46: - require unknown modules  -  Edit
  02:31:38.343    L103: 			"general_event", "enemy_event", "pet_event",  -  Edit
  02:31:38.343    L104: 			"fireserver", "invokeserver", "onserverevent",  -  Edit
  02:31:38.343    L2814:         error("InfiniteMath.min requires at least 1 argument.");  -  Edit
  02:31:38.343    L2945:         error("InfiniteMath.max requires at least 1 argument.");  -  Edit
  02:31:38.348  OBJECT: ReplicatedStorage.BridgeNet2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11635  -  Edit
  02:31:38.348    L6: local script_Jolt = require(script.Jolt);  -  Edit
  02:31:38.348    L422: function v9.ReferenceBridge(p72) -- Line: 279  -  Edit
  02:31:38.348    L425:         error("[BridgeNet2] ReferenceBridge expects a string name", 2);  -  Edit
  02:31:38.348    L460:     v75 = v9.ReferenceBridge;  -  Edit
  02:31:38.348    L471:     v76 = v9.ReferenceBridge;  -  Edit
  02:31:38.348  OBJECT: ReplicatedStorage.BridgeNet2.Jolt | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 969  -  Edit
  02:31:38.348    L7: local u4 = require("@self/Client");  -  Edit
  02:31:38.348    L8: local u5 = require("@self/Server");  -  Edit
  02:31:38.348    L10: function v1.ReferenceBridge(p6: string) -- Line: 44  -  Edit
  02:31:38.348    L20:     error("Jolt.ReferenceBridge can only be used on the server or the client.");  -  Edit
  02:31:38.348  OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Bridge | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11855  -  Edit
  02:31:38.348    L5: local u1 = require("./Utils/Buffers");  -  Edit
  02:31:38.348    L6: local u2 = require("./Utils/Remotes");  -  Edit
  02:31:38.348  OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Client | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6841  -  Edit
  02:31:38.348    L5: local u2 = require("./Utils/Buffers");  -  Edit
  02:31:38.348    L6: local u3 = require("./Utils/Remotes");  -  Edit
  02:31:38.348    L7: local u4 = require("./Utils/Signal");  -  Edit
  02:31:38.349    L8: local u5 = require("./Bridge");  -  Edit
  02:31:38.349  OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Server | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 17945  -  Edit
  02:31:38.349    L6: local u2 = require("./Utils/Buffers");  -  Edit
  02:31:38.349    L7: local u3 = require("./Utils/Remotes");  -  Edit
  02:31:38.349    L8: local u4 = require("./Utils/Signal");  -  Edit
  02:31:38.349    L9: local u5 = require("./Bridge");  -  Edit
  02:31:38.349    L373:     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:31:38.349    L374:     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:31:38.355  OBJECT: ReplicatedStorage.Indexer.UpdateLogs | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 385662  -  Edit
  02:31:38.355    L21: local APEX_SCREEN = require(game:GetService("ReplicatedStorage").Indexer.Achievements).APEX_SCREEN;  -  Edit
  02:31:38.355    L22: local _ = require(game:GetService("ReplicatedStorage").Indexer.ReleaseInfo).LastNewIsland or 39;  -  Edit
  02:31:38.356  OBJECT: ReplicatedStorage.Indexer.ProductInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 86912  -  Edit
  02:31:38.356    L2524: for i, v in next, require(game.ReplicatedStorage.Indexer.SkinBundles) do  -  Edit
  02:31:38.369  OBJECT: ReplicatedStorage.Indexer.QuestsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 734579  -  Edit
  02:31:38.369    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.369    L18:     local Release = require(game:GetService("ReplicatedStorage").SharedModules.Release);  -  Edit
  02:31:38.369  OBJECT: ReplicatedStorage.Indexer.BasicInfos | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 21501  -  Edit
  02:31:38.369    L952: for i = 1, require(game.ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("BalanceInfo")).MaxDG do  -  Edit
  02:31:38.370  OBJECT: ReplicatedStorage.Indexer.BalanceInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 46568  -  Edit
  02:31:38.370    L1973: require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps).Apply(v1, "MaxRebirth", { {  -  Edit
  02:31:38.373  OBJECT: ReplicatedStorage.Indexer.PetsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 169364  -  Edit
  02:31:38.373    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.373    L4095:             Max = require(game:GetService("ReplicatedStorage").Indexer.BalanceInfo).AwakenedMaxRank  -  Edit
  02:31:38.373    L6180:     ReleaseCaps = require(ReleaseCaps);  -  Edit
  02:31:38.373    L6212:     return require(Indexer.IslandLevels);  -  Edit
  02:31:38.373    L6216:     ReleaseCaps2 = require(ReleaseCaps2);  -  Edit
  02:31:38.374    L6248:     return require(game:GetService("ReplicatedStorage").Indexer.CelestialHost);  -  Edit
  02:31:38.378  OBJECT: ReplicatedStorage.Indexer.EnemyInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 208192  -  Edit
  02:31:38.378    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.378    L8914:     return require(game:GetService("ReplicatedStorage").Indexer.IslandWorldBosses);  -  Edit
  02:31:38.379  OBJECT: ReplicatedStorage.Indexer.MapInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 91324  -  Edit
  02:31:38.379    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.379    L18:     return require(game:GetService("ReplicatedStorage").Indexer.IslandWorldBosses);  -  Edit
  02:31:38.381  OBJECT: ReplicatedStorage.Indexer.ItemsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 64577  -  Edit
  02:31:38.381    L3: local ProductInfo = require(game.ReplicatedStorage.Indexer.ProductInfo);  -  Edit
  02:31:38.381    L2089: local GemsInfo = require(game.ReplicatedStorage.Indexer.GemsInfo);  -  Edit
  02:31:38.381    L2090: local Info = require(game.ReplicatedStorage.Indexer.StatsInfo).Info;  -  Edit
  02:31:38.386  OBJECT: ReplicatedStorage.Indexer.WeaponsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 259779  -  Edit
  02:31:38.386    L4: local WeaponsInfo2 = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("WeaponsInfo2"));  -  Edit
  02:31:38.393  OBJECT: ReplicatedStorage.Indexer.DungeonInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 136996  -  Edit
  02:31:38.393    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.393    L16:     return require(game:GetService("ReplicatedStorage").Indexer.IslandWorldBosses);  -  Edit
  02:31:38.394  OBJECT: ReplicatedStorage.Indexer.EnchantsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3140  -  Edit
  02:31:38.394    L55:         Require = {  -  Edit
  02:31:38.395  OBJECT: ReplicatedStorage.Indexer.GuildInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 41215  -  Edit
  02:31:38.395    L493:             Requires = {},  -  Edit
  02:31:38.395    L504:             Requires = {},  -  Edit
  02:31:38.395    L515:             Requires = {  -  Edit
  02:31:38.395    L530:             Requires = {  -  Edit
  02:31:38.395    L547:             Requires = {  -  Edit
  02:31:38.395    L564:             Requires = {  -  Edit
  02:31:38.395    L583:             Requires = {  -  Edit
  02:31:38.395    L599:             Requires = {  -  Edit
  02:31:38.396    L1258: function u11.UpgradeRequirement(p33, p34, p35, p36) -- Line: 713  -  Edit
  02:31:38.396    L1302: local ReleaseCaps = require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps);  -  Edit
  02:31:38.396  OBJECT: ReplicatedStorage.Indexer.CastleInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 36166  -  Edit
  02:31:38.396    L1390: require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps).Apply(v1.Heavenly, "MaxFloor", v4);  -  Edit
  02:31:38.398  OBJECT: ReplicatedStorage.Indexer.SkinsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5619  -  Edit
  02:31:38.398    L157: for _, v in next, require(game.ReplicatedStorage.Indexer.SkinBundles) do  -  Edit
  02:31:38.398    L163: local PetsInfo = require(game.ReplicatedStorage.Indexer.PetsInfo);  -  Edit
  02:31:38.398    L164: local WeaponsInfo = require(game.ReplicatedStorage.Indexer.WeaponsInfo);  -  Edit
  02:31:38.401  OBJECT: ReplicatedStorage.Indexer.TitleInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 168384  -  Edit
  02:31:38.401    L4320: local MapInfo = require(game.ReplicatedStorage.Indexer.MapInfo);  -  Edit
  02:31:38.401    L4321: local Blocks = require(game.ReplicatedStorage.Indexer.ReleaseInfo).Blocks;  -  Edit
  02:31:38.401    L4480: local IndexTitles = require(game.ReplicatedStorage.Indexer.IndexTitles);  -  Edit
  02:31:38.401    L4499: local SecretTitles = require(game.ReplicatedStorage.Indexer.SecretTitles);  -  Edit
  02:31:38.401    L4503:     return not require(game.ReplicatedStorage.SharedModules.Release).IsOpen("SecretTitles");  -  Edit
  02:31:38.404  OBJECT: ReplicatedStorage.Indexer.Recipes | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 161751  -  Edit
  02:31:38.404    L730:         Requires = {  -  Edit
  02:31:38.405    L753:         Requires = {  -  Edit
  02:31:38.405    L5774:     Requires = {  -  Edit
  02:31:38.405    L5819:     Requires = {  -  Edit
  02:31:38.405    L5858:     Requires = {  -  Edit
  02:31:38.405    L5870: local WeaponArts = require(game:GetService("ReplicatedStorage").Indexer.WeaponArts);  -  Edit
  02:31:38.405    L5901:         Requires = {  -  Edit
  02:31:38.405    L5985:     Requires = {  -  Edit
  02:31:38.405    L6008:     Requires = {  -  Edit
  02:31:38.405    L6096:     Requires = {  -  Edit
  02:31:38.405    L6187: local WeaponArts2 = require(game:GetService("ReplicatedStorage").Indexer.WeaponArts);  -  Edit
  02:31:38.405    L6216:         Requires = {  -  Edit
  02:31:38.405    L6230:         Requires = {  -  Edit
  02:31:38.405    L6243:         Requires = {  -  Edit
  02:31:38.405    L6256:         Requires = {  -  Edit
  02:31:38.405    L6269:         Requires = {  -  Edit
  02:31:38.406  OBJECT: ReplicatedStorage.Indexer.WorldBosses | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 37886  -  Edit
  02:31:38.406    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.406    L15: local PityScale = require(game:GetService("ReplicatedStorage").Indexer.PityScale);  -  Edit
  02:31:38.406    L1223:     return require(game:GetService("ReplicatedStorage").Indexer.IslandWorldBosses);  -  Edit
  02:31:38.408  OBJECT: ReplicatedStorage.Indexer.KeyDungeons | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 141351  -  Edit
  02:31:38.408    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.408    L31: local Pity = require(game:GetService("ReplicatedStorage").Indexer.RaidDrops).Manor.AlucardRoll.Pity;  -  Edit
  02:31:38.408    L32: local v3 = require(game:GetService("ReplicatedStorage").Indexer.RaidDrops).MetaOn == true;  -  Edit
  02:31:38.417  OBJECT: ReplicatedStorage.Indexer.BattlePass | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 582972  -  Edit
  02:31:38.417    L3: local OldBP = require(script.Parent.OldBP);  -  Edit
  02:31:38.417    L17:         Battle14 = require(script.Parent.Battle14),  -  Edit
  02:31:38.417  OBJECT: ReplicatedStorage.Indexer.ExpeditionsInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12770  -  Edit
  02:31:38.418    L4: local MapInfo = require(ReplicatedStorage.Indexer.MapInfo);  -  Edit
  02:31:38.418    L5: local Blocks = require(ReplicatedStorage.Indexer.ReleaseInfo).Blocks;  -  Edit
  02:31:38.418    L131:             MinRequiredDamage = 100000,  -  Edit
  02:31:38.418    L164:             MinRequiredDamage = 200000,  -  Edit
  02:31:38.418    L202:             MinRequiredDamage = 350000,  -  Edit
  02:31:38.418    L240:             MinRequiredDamage = 500000,  -  Edit
  02:31:38.418    L278:             MinRequiredDamage = 800000,  -  Edit
  02:31:38.418    L317:             MinRequiredDamage = 1200000,  -  Edit
  02:31:38.418    L361:             MinRequiredDamage = 2000000,  -  Edit
  02:31:38.418  OBJECT: ReplicatedStorage.Indexer.Talents | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 40410  -  Edit
  02:31:38.418    L48:                 Description = "Reduces the number of hits required for a shadow to activate its ultimate by 1 (from 7 to 6).",  -  Edit
  02:31:38.418    L56:                 Description = "Reduces the resource cost to craft keys. Requires only 80 Common Dust, 1 Key, and 2 Runes instead of the usual 100 Dust and 3 Runes.",  -  Edit
  02:31:38.427  OBJECT: ReplicatedStorage.Indexer.AchievementSwitches | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9416  -  Edit
  02:31:38.427    L354:     local ACHIEVEMENTS = require(ReplicatedStorage.Indexer.Achievements).ACHIEVEMENTS;  -  Edit
  02:31:38.436  OBJECT: ReplicatedStorage.Indexer.Upgrades | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 554213  -  Edit
  02:31:38.436    L13810: local ReleaseCaps = require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps);  -  Edit
  02:31:38.439  OBJECT: ReplicatedStorage.Indexer.WeaponArts | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 38515  -  Edit
  02:31:38.439    L1089:         SourceText = "Forge tab; Apex final record required",  -  Edit
  02:31:38.439    L1118:         SourceText = "Forge tab; Apex final record required",  -  Edit
  02:31:38.439    L1145:         SourceText = "Forge tab; Apex final record required",  -  Edit
  02:31:38.443  OBJECT: ReplicatedStorage.Indexer.Achievements | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 221177  -  Edit
  02:31:38.444    L6162: for _, v in ipairs(require(game:GetService("ReplicatedStorage").Indexer.VeteranVisual).TIERS) do  -  Edit
  02:31:38.444    L6203: local Gachas = require(Indexer.Gachas).Gachas;  -  Edit
  02:31:38.444    L6204: local MapInfo = require(Indexer.MapInfo);  -  Edit
  02:31:38.444    L6205: local ReleaseCaps = require(Indexer.ReleaseCaps);  -  Edit
  02:31:38.444    L6297: local ReleaseCaps2 = require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps);  -  Edit
  02:31:38.444    L6764: local ReleaseCaps3 = require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps);  -  Edit
  02:31:38.444    L6765: local u67 = require(game:GetService("ReplicatedStorage").Indexer.ReleaseInfo).Blocks.Apex.OpenAll == true;  -  Edit
  02:31:38.444    L7011: local ReleaseCaps4 = require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps);  -  Edit
  02:31:38.444    L7125: require(game:GetService("ReplicatedStorage").Indexer.AchievementSwitches).ApplyAll(u2);  -  Edit
  02:31:38.455  OBJECT: ReplicatedStorage.Indexer.SettingsMenu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 50102  -  Edit
  02:31:38.455    L5: local Gachas = require(script_Parent.Gachas);  -  Edit
  02:31:38.455    L6: local Upgrades = require(script_Parent.Upgrades);  -  Edit
  02:31:38.455    L7: local ItemsInfo = require(script_Parent.ItemsInfo);  -  Edit
  02:31:38.455    L8: local MapInfo = require(script_Parent.MapInfo);  -  Edit
  02:31:38.455    L276:                     local success, result = pcall(require, script.Parent.ApexInsignias);  -  Edit
  02:31:38.456    L1220:     u28 = u28 or require(script.Parent.ApexVisual);  -  Edit
  02:31:38.458  OBJECT: ReplicatedStorage.Indexer.SeasonInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 127956  -  Edit
  02:31:38.458    L4:     return require(game:GetService("ReplicatedStorage").Indexer.DragonCast);  -  Edit
  02:31:38.458    L7: local PityScale = require(game:GetService("ReplicatedStorage").Indexer.PityScale);  -  Edit
  02:31:38.458  OBJECT: ReplicatedStorage.Indexer.WeeklyInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12847  -  Edit
  02:31:38.458    L4: local TimeTrialBuffs = require(Indexer.TimeTrialBuffs);  -  Edit
  02:31:38.459  OBJECT: ReplicatedStorage.Indexer.TitleCollections | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3240  -  Edit
  02:31:38.459    L3: local IndexTitles = require(game:GetService("ReplicatedStorage").Indexer.IndexTitles);  -  Edit
  02:31:38.460  OBJECT: ReplicatedStorage.Indexer.SpectralForge | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3020  -  Edit
  02:31:38.460    L3: local PityScale = require(game:GetService("ReplicatedStorage").Indexer.PityScale);  -  Edit
  02:31:38.460  OBJECT: ReplicatedStorage.Indexer.ReleaseCaps | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1365  -  Edit
  02:31:38.460    L10:         u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.460    L39:                     u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.460  OBJECT: ReplicatedStorage.Indexer.WeaponPassives | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5856  -  Edit
  02:31:38.460    L48:                     v13 = require(script.Parent.PetsInfo);  -  Edit
  02:31:38.460    L96:             v23 = require(script.Parent.PetsInfo);  -  Edit
  02:31:38.461  OBJECT: ReplicatedStorage.Indexer.GuideInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 60497  -  Edit
  02:31:38.461    L4: local QuestsInfo = require(Indexer.QuestsInfo);  -  Edit
  02:31:38.461    L5: local DgTestInfo = require(Indexer.DgTestInfo);  -  Edit
  02:31:38.461    L6: local UpdateLogs = require(Indexer.UpdateLogs);  -  Edit
  02:31:38.461    L7: local DailyRewards = require(Indexer.DailyRewards);  -  Edit
  02:31:38.461    L8: local StatsInfo = require(Indexer.StatsInfo);  -  Edit
  02:31:38.461    L9: local Talents = require(Indexer.Talents);  -  Edit
  02:31:38.461    L10: local BalanceInfo = require(Indexer.BalanceInfo);  -  Edit
  02:31:38.461    L11: local ReleaseInfo = require(Indexer.ReleaseInfo);  -  Edit
  02:31:38.461    L12: local KeyDungeons = require(Indexer.KeyDungeons);  -  Edit
  02:31:38.461    L13: local ItemsInfo = require(Indexer.ItemsInfo);  -  Edit
  02:31:38.461    L14: local Acessories = require(Indexer.Acessories);  -  Edit
  02:31:38.461    L15: local MountsInfo = require(Indexer.MountsInfo);  -  Edit
  02:31:38.461    L16: local OffersInfo = require(Indexer.OffersInfo);  -  Edit
  02:31:38.461    L17: local LimitBreak = require(Indexer.LimitBreak);  -  Edit
  02:31:38.461    L18: local NoviceInfo = require(Indexer.NoviceInfo);  -  Edit
  02:31:38.461    L19: local Achievements = require(Indexer.Achievements);  -  Edit
  02:31:38.463  OBJECT: ReplicatedStorage.Indexer.NoviceInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 48593  -  Edit
  02:31:38.463    L6:     return require(ReplicatedStorage:WaitForChild("SharedModules"):WaitForChild("Release"));  -  Edit
  02:31:38.463  OBJECT: ReplicatedStorage.Indexer.LimitBreak | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 27549  -  Edit
  02:31:38.463    L4: local BalanceInfo = require(ReplicatedStorage.Indexer.BalanceInfo);  -  Edit
  02:31:38.463    L595:         u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L732:             u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L774:         u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L843:         u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L860:             u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L898:             u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L963:         u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.463    L1004:             u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.465  OBJECT: ReplicatedStorage.Indexer.IslandLevels | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 20434  -  Edit
  02:31:38.465    L4: local MapInfo = require(Indexer.MapInfo);  -  Edit
  02:31:38.465    L5: local DungeonInfo = require(Indexer.DungeonInfo);  -  Edit
  02:31:38.466  OBJECT: ReplicatedStorage.Indexer.ApexVisual | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6164  -  Edit
  02:31:38.466    L4: local ACHIEVEMENTS = require(script.Parent.Achievements).ACHIEVEMENTS;  -  Edit
  02:31:38.466    L100:     u2 = u2 or require(script.Parent.ApexInsignias);  -  Edit
  02:31:38.466    L123:     u2 = u2 or require(script.Parent.ApexInsignias);  -  Edit
  02:31:38.466    L147:     u2 = u2 or require(script.Parent.ApexInsignias);  -  Edit
  02:31:38.466    L210:     u20 = u20 or require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.466  OBJECT: ReplicatedStorage.Indexer.ApexInsignias | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7751  -  Edit
  02:31:38.466    L191:     u5 = u5 or require(Indexer:WaitForChild("Achievements")).ACHIEVEMENTS;  -  Edit
  02:31:38.466    L201:     u5 = u5 or require(Indexer:WaitForChild("Achievements")).ACHIEVEMENTS;  -  Edit
  02:31:38.467  OBJECT: ReplicatedStorage.Indexer.ProfileInfo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4992  -  Edit
  02:31:38.467    L4: local Release = require(ReplicatedStorage:WaitForChild("SharedModules"):WaitForChild("Release"));  -  Edit
  02:31:38.467  OBJECT: ReplicatedStorage.Indexer.RaidShadowFarm | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 563  -  Edit
  02:31:38.467    L17:     if p4 ~= "Alucard" and p4 ~= "EclipseMadara" or (u2[p5] == nil or not require(game:GetService("ReplicatedStorage").SharedModules.Release).IsOpen("RaidShadowFarm")) then  -  Edit
  02:31:38.468  OBJECT: ReplicatedStorage.Indexer.RankVisual | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4911  -  Edit
  02:31:38.468    L3: local WeeklyInfo = require(script.Parent.WeeklyInfo);  -  Edit
  02:31:38.469  OBJECT: ReplicatedStorage.Indexer.RaidDrops | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30988  -  Edit
  02:31:38.469    L3: local BalanceInfo = require(game:GetService("ReplicatedStorage").Indexer.BalanceInfo);  -  Edit
  02:31:38.469    L7: local PityScale = require(game:GetService("ReplicatedStorage").Indexer.PityScale);  -  Edit
  02:31:38.469    L769:         return require(game:GetService("ReplicatedStorage").Indexer.SeasonInfo).Get().Relics[u8];  -  Edit
  02:31:38.469    L868:                     return require(game:GetService("ReplicatedStorage").Indexer.SeasonInfo).Get().Relics[Name];  -  Edit
  02:31:38.469    L888:     return require(script.Parent.RaidShadowFarm).Resolve(p41, p42, p43, p44);  -  Edit
  02:31:38.469    L902:         local v49 = require(script.Parent.RaidShadowFarm).Resolve("Alucard", p46, v47, v48);  -  Edit
  02:31:38.469    L934:             return require(game:GetService("ReplicatedStorage").Indexer.SeasonInfo).Get().Relics[DarkRelic];  -  Edit
  02:31:38.469    L945:         local Drop = require(script.Parent.SpectralForge).Drop;  -  Edit
  02:31:38.469    L989:         local v62 = require(script.Parent.RaidShadowFarm).Resolve("EclipseMadara", p60, v61, 1);  -  Edit
  02:31:38.469    L1025:             return require(game:GetService("ReplicatedStorage").Indexer.SeasonInfo).Get().Relics[Relic2];  -  Edit
  02:31:38.470  OBJECT: ReplicatedStorage.Indexer.IndexTitles | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5247  -  Edit
  02:31:38.470    L4: local MapInfo = require(ReplicatedStorage.Indexer.MapInfo);  -  Edit
  02:31:38.470    L5: local AchievementSwitches = require(ReplicatedStorage.Indexer.AchievementSwitches);  -  Edit
  02:31:38.470    L6: local Blocks = require(ReplicatedStorage.Indexer.ReleaseInfo).Blocks;  -  Edit
  02:31:38.472  OBJECT: ReplicatedStorage.Indexer.SkillTree | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 58060  -  Edit
  02:31:38.472    L49:         Requires = {},  -  Edit
  02:31:38.472    L62:         Requires = { "B1" },  -  Edit
  02:31:38.472    L75:         Requires = { "B1" },  -  Edit
  02:31:38.472    L91:         Requires = { "B2" },  -  Edit
  02:31:38.472    L112:         Requires = { "B3" },  -  Edit
  02:31:38.472    L129:         Requires = { "B4" },  -  Edit
  02:31:38.472    L142:         Requires = { "B5" },  -  Edit
  02:31:38.472    L158:         Requires = { "B4", "B5" },  -  Edit
  02:31:38.472    L178:         Requires = { "B6", "B7", "B8" },  -  Edit
  02:31:38.472    L194:         Requires = { "B9" },  -  Edit
  02:31:38.472    L207:         Requires = {},  -  Edit
  02:31:38.472    L220:         Requires = { "S1" },  -  Edit
  02:31:38.472    L233:         Requires = { "S1" },  -  Edit
  02:31:38.472    L249:         Requires = { "S2" },  -  Edit
  02:31:38.472    L268:         Requires = { "S3" },  -  Edit
  02:31:38.472    L282:         Requires = { "S4" },  -  Edit
  02:31:38.472    L295:         Requires = { "S5" },  -  Edit
  02:31:38.472    L311:         Requires = { "S4", "S5" },  -  Edit
  02:31:38.472    L330:         Requires = { "S6", "S7", "S8" },  -  Edit
  02:31:38.472    L346:         Requires = { "S9" },  -  Edit
  02:31:38.472    L361:         Requires = { "B9" },  -  Edit
  02:31:38.472    L378:         Requires = { "B10" },  -  Edit
  02:31:38.472    L399:         Requires = { "B10" },  -  Edit
  02:31:38.472    L417:         Requires = { "B11" },  -  Edit
  02:31:38.472    L432:         Requires = { "B12" },  -  Edit
  02:31:38.472    L450:         Requires = { "B13", "B14" },  -  Edit
  02:31:38.472    L466:         Requires = { "B15" },  -  Edit
  02:31:38.472    L481:         Requires = { "B15" },  -  Edit
  02:31:38.472    L496:         Requires = { "B16", "B17" },  -  Edit
  02:31:38.472    L515:         Requires = { "B18" },  -  Edit
  02:31:38.472    L535:         Requires = { "S9" },  -  Edit
  02:31:38.472    L552:         Requires = { "S10" },  -  Edit
  02:31:38.472    L572:         Requires = { "S10" },  -  Edit
  02:31:38.473    L590:         Requires = { "S11" },  -  Edit
  02:31:38.473    L605:         Requires = { "S12" },  -  Edit
  02:31:38.473    L623:         Requires = { "S13", "S14" },  -  Edit
  02:31:38.473    L640:         Requires = { "S15" },  -  Edit
  02:31:38.473    L655:         Requires = { "S15" },  -  Edit
  02:31:38.473    L670:         Requires = { "S16", "S17" },  -  Edit
  02:31:38.473    L689:         Requires = { "S18" },  -  Edit
  02:31:38.473    L712:         Requires = {},  -  Edit
  02:31:38.473    L727:         Requires = { "U1" },  -  Edit
  02:31:38.473    L742:         Requires = { "U1" },  -  Edit
  02:31:38.473    L759:         Requires = { "U2" },  -  Edit
  02:31:38.473    L778:         Requires = { "U3" },  -  Edit
  02:31:38.473    L795:         Requires = { "U4" },  -  Edit
  02:31:38.473    L810:         Requires = { "U5" },  -  Edit
  02:31:38.473    L825:         Requires = { "U6" },  -  Edit
  02:31:38.473    L840:         Requires = { "U7" },  -  Edit
  02:31:38.473    L856:         Requires = { "U8", "U9" },  -  Edit
  02:31:38.473    L871:         Requires = { "U10" },  -  Edit
  02:31:38.473    L887:         Requires = { "U10" },  -  Edit
  02:31:38.473    L906:         Requires = { "U11", "U12" },  -  Edit
  02:31:38.473    L1057:             return require(ReplicatedStorage.Indexer.BalanceInfo).MaxRebirth;  -  Edit
  02:31:38.473    L1164:         return require(ReplicatedStorage.Indexer.CastleInfo).Heavenly.MaxFloor;  -  Edit
  02:31:38.473    L1320:         u4 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.473    L1695: local function RequirementsMet(p96, p97, p98) -- Line: 649  -  Edit
  02:31:38.473    L1697:     local v99 = #p96.Requires == 0;  -  Edit
  02:31:38.473    L1699:     for _, v in p96.Requires do  -  Edit
  02:31:38.473    L1709:         for _, v in p96.Requires do  -  Edit
  02:31:38.473    L1726:     -- upvalues: u2 (copy), u40 (copy), u1 (copy), RequirementsMet (copy)  -  Edit
  02:31:38.473    L1759:     local v108, v109 = RequirementsMet(v105, v107, p102);  -  Edit
  02:31:38.473    L1787:     -- upvalues: u2 (copy), u40 (copy), u1 (copy), RequirementsMet (copy)  -  Edit
  02:31:38.473    L1830:         if not RequirementsMet(v117, table_clone_ret, p112) then  -  Edit
  02:31:38.473    L1839:     -- upvalues: u2 (copy), u40 (copy), u1 (copy), RequirementsMet (copy)  -  Edit
  02:31:38.473    L1868:     return v120.Repeatable and (RequirementsMet(v120, v122, p118) and (u1.Points(p118).Free >= v120.Cost and "Available" or (v122[p119] and "Owned" or "NoPoints")) or "Locked") or (v122[p119] and "Owned" or (RequirementsMet(v120, v122, p118) and (u1.Points(p118).Free >= v120.Cost and "Available" or "NoPoints") or "Locked"));  -  Edit
  02:31:38.473    L1872:     -- upvalues: u1 (copy), u2 (copy), RequirementsMet (copy), u40 (copy)  -  Edit
  02:31:38.473    L1974:                     if not RequirementsMet(u2[i2], table_clone_ret, p123) then  -  Edit
  02:31:38.474  OBJECT: ReplicatedStorage.Indexer.FastW12 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3855  -  Edit
  02:31:38.474    L70:         u5 = u5 or require(game:GetService("ReplicatedStorage").SharedModules.Release);  -  Edit
  02:31:38.474  OBJECT: ReplicatedStorage.Indexer.KeyChain | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6757  -  Edit
  02:31:38.474    L4: local Recipes = require(ReplicatedStorage.Indexer.Recipes);  -  Edit
  02:31:38.474    L5: local KeyDungeons = require(ReplicatedStorage.Indexer.KeyDungeons);  -  Edit
  02:31:38.475  OBJECT: ReplicatedStorage.Indexer.RelicSlotSources | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5406  -  Edit
  02:31:38.475    L4: local ACHIEVEMENTS = require(script_Parent.Achievements).ACHIEVEMENTS;  -  Edit
  02:31:38.475    L5: local Talents = require(script_Parent.Talents);  -  Edit
  02:31:38.475    L6: local GuildInfo = require(script_Parent.GuildInfo);  -  Edit
  02:31:38.476  OBJECT: ReplicatedStorage.SharedModules.BoostModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 25579  -  Edit
  02:31:38.476    L9: local BoostsInfo = require(Indexer.BoostsInfo);  -  Edit
  02:31:38.476    L10: local GuildInfo = require(Indexer.GuildInfo);  -  Edit
  02:31:38.476    L11: require(Indexer.StatsInfo);  -  Edit
  02:31:38.476    L12: local LimitBreak = require(Indexer.LimitBreak);  -  Edit
  02:31:38.476    L13: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.476    L14: require(SharedModules.Release);  -  Edit
  02:31:38.476    L15: local SkillTree = require(Indexer.SkillTree);  -  Edit
  02:31:38.476    L99:         local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L196:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L263:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L304:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L388:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L466:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L483:                 local Achievements = require(Indexer.Achievements);  -  Edit
  02:31:38.476    L502:         local ExpOf = require(Indexer.IndexTitles).ExpOf;  -  Edit
  02:31:38.476    L579:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L650:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L690:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476    L716:     local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.476  OBJECT: ReplicatedStorage.SharedModules.RankGate | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5193  -  Edit
  02:31:38.477    L5: local Release = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.477    L6: local BalanceInfo = require(Indexer.BalanceInfo);  -  Edit
  02:31:38.477    L7: local BasicInfos = require(Indexer.BasicInfos);  -  Edit
  02:31:38.477    L8: local ReleaseInfo = require(Indexer.ReleaseInfo);  -  Edit
  02:31:38.477    L100: function u4.Requirements(p15, p16) -- Line: 126  -  Edit
  02:31:38.477    L139:     for _, v in ipairs(u4.Requirements(p21, p22)) do  -  Edit
  02:31:38.477    L175:         return false, "Requirements", v30;  -  Edit
  02:31:38.477    L190:         if p31 ~= "Requirements" then  -  Edit
  02:31:38.477    L200:         return string.format("Rank %s requires: %s.", v34, table.concat(v35, ", "));  -  Edit
  02:31:38.477    L226:     return u4.Requirements(p41, 53);  -  Edit
  02:31:38.481  OBJECT: ReplicatedStorage.SharedModules.ExtraFunctions | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 178319  -  Edit
  02:31:38.481    L15: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.481    L16: local InfiniteMath = require(ReplicatedStorage.InfiniteMath);  -  Edit
  02:31:38.481    L17: local BoostModule = require(ReplicatedStorage.SharedModules.BoostModule);  -  Edit
  02:31:38.481    L18: local DataAccess = require(ReplicatedStorage.SharedModules.DataAccess);  -  Edit
  02:31:38.481    L19: local GearBonus = require(ReplicatedStorage.SharedModules.GearBonus);  -  Edit
  02:31:38.481    L20: local BalanceInfo = require(Indexer.BalanceInfo);  -  Edit
  02:31:38.481    L21: local StatsInfo = require(Indexer.StatsInfo);  -  Edit
  02:31:38.481    L22: local ItemsInfo = require(Indexer.ItemsInfo);  -  Edit
  02:31:38.481    L23: local Titles = require(Indexer.TitleInfo).Titles;  -  Edit
  02:31:38.481    L24: local ShadowTier = require(Indexer.ShadowTier);  -  Edit
  02:31:38.481    L25: local Talents = require(Indexer.Talents);  -  Edit
  02:31:38.481    L26: local Gachas = require(Indexer.Gachas);  -  Edit
  02:31:38.481    L27: local BasicInfos = require(Indexer.BasicInfos);  -  Edit
  02:31:38.481    L28: local AchievementSwitches = require(Indexer.AchievementSwitches);  -  Edit
  02:31:38.481    L29: local IndexTitles = require(Indexer.IndexTitles);  -  Edit
  02:31:38.481    L30: local GemsInfo = require(Indexer.GemsInfo);  -  Edit
  02:31:38.481    L31: local Upgrades = require(Indexer.Upgrades);  -  Edit
  02:31:38.481    L32: local Acessories = require(Indexer.Acessories);  -  Edit
  02:31:38.481    L33: local MountsInfo = require(Indexer.MountsInfo);  -  Edit
  02:31:38.481    L34: local Multiplier = require(ReplicatedStorage.SharedModules.Mounts.Config).Burst.Multiplier;  -  Edit
  02:31:38.481    L35: local ProductInfo = require(Indexer.ProductInfo);  -  Edit
  02:31:38.481    L36: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:31:38.481    L4876:     if ThirdWeapon and require(script.Parent.ThirdWeapon).Allowed(p66) then  -  Edit
  02:31:38.481    L6144:     for i, v in pairs(require(p280)) do  -  Edit
  02:31:38.481    L6395:     local CooldownModule = require(ReplicatedStorage.SharedModules.CooldownModule);  -  Edit
  02:31:38.481    L6396:     local WarnModule = require(ReplicatedStorage.SharedModules.WarnModule);  -  Edit
  02:31:38.481    L6422:         BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire({  -  Edit
  02:31:38.481    L6502:             BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire(v338);  -  Edit
  02:31:38.481  OBJECT: ReplicatedStorage.SharedModules.PassRules | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7082  -  Edit
  02:31:38.481    L5: local Release = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.481    L6: local BattlePass = require(Indexer.BattlePass);  -  Edit
  02:31:38.481    L41:             v8 = require(Indexer.TitleInfo).Titles;  -  Edit
  02:31:38.481    L45:             v8 = require(Indexer[u2[p7]]);  -  Edit
  02:31:38.481    L147:             v26 = require(Indexer.TitleInfo).Titles;  -  Edit
  02:31:38.481    L151:             v26 = require(Indexer[u2[p24]]);  -  Edit
  02:31:38.483  OBJECT: ReplicatedStorage.SharedModules.WarnModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 69822  -  Edit
  02:31:38.483    L13: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.483    L14: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.483    L15: local UICreation = require(SharedModules.UICreation);  -  Edit
  02:31:38.483    L16: local UiLayers = require(SharedModules.Others.UiLayers);  -  Edit
  02:31:38.483    L17: local GenericEffects = require(ReplicatedStorage.Effects.GenericEffects);  -  Edit
  02:31:38.483    L18: local BoostModule = require(SharedModules.BoostModule);  -  Edit
  02:31:38.483    L19: local InfiniteMath = require(ReplicatedStorage.InfiniteMath);  -  Edit
  02:31:38.483    L175:         u5[p24] = require(v25);  -  Edit
  02:31:38.483    L1283:             u44 = u44 or require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:31:38.484  OBJECT: ReplicatedStorage.SharedModules.PetsService | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10629  -  Edit
  02:31:38.484    L6: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.484    L7: local BoostModule = require(SharedModules.BoostModule);  -  Edit
  02:31:38.484    L8: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.484    L9: local ShadowStats = require(ReplicatedStorage.Indexer.ShadowStats);  -  Edit
  02:31:38.484    L308:         require(game:GetService("ServerStorage").Modules.EnemyModule):RemovePet(p61, p60);  -  Edit
  02:31:38.485  OBJECT: ReplicatedStorage.SharedModules.WeaponsModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 52495  -  Edit
  02:31:38.485    L10: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.485    L11: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.485    L12: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.485    L13: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.485    L14: local CooldownModule = require(SharedModules.CooldownModule);  -  Edit
  02:31:38.485    L15: local EnemyLocal = require(SharedModules.Enemies.EnemyLocal);  -  Edit
  02:31:38.485    L16: local PetsService = require(SharedModules.PetsService);  -  Edit
  02:31:38.485    L17: local GenericEffects = require(ReplicatedStorage.Effects.GenericEffects);  -  Edit
  02:31:38.485    L18: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.485    L19: local WeaponsInfo = require(Indexer.WeaponsInfo);  -  Edit
  02:31:38.485    L20: local u1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:31:38.485    L1126:     require(SharedModules.WarnModule).Warn({  -  Edit
  02:31:38.485    L1143:     local PunchAssist = require(Indexer.NoviceInfo).PunchAssist;  -  Edit
  02:31:38.486    L1156:             require(SharedModules.Pets.PetsController).AutoEnemy(u153);  -  Edit
  02:31:38.486    L1317:     u10 = u10 or require(SharedModules.ThirdWeaponVisual);  -  Edit
  02:31:38.487  OBJECT: ReplicatedStorage.SharedModules.DamageFunctions | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 62040  -  Edit
  02:31:38.487    L10: local InfiniteMath = require(ReplicatedStorage:WaitForChild("InfiniteMath"));  -  Edit
  02:31:38.487    L11: local BoostModule = require(SharedModules.BoostModule);  -  Edit
  02:31:38.487    L12: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.487    L13: local GearBonus = require(SharedModules.GearBonus);  -  Edit
  02:31:38.487    L14: local ForgeRules = require(SharedModules.ForgeRules);  -  Edit
  02:31:38.487    L15: local ThirdWeapon = require(SharedModules.ThirdWeapon);  -  Edit
  02:31:38.487    L19:     v3 = require(game:GetService("ServerStorage").Modules.PlayerDataService);  -  Edit
  02:31:38.487    L24: local BalanceInfo = require(Indexer.BalanceInfo);  -  Edit
  02:31:38.487    L25: local Info = require(Indexer.StatsInfo).Info;  -  Edit
  02:31:38.487    L26: local Titles = require(Indexer.TitleInfo).Titles;  -  Edit
  02:31:38.487    L27: local WeaponsInfo = require(Indexer.WeaponsInfo);  -  Edit
  02:31:38.487    L28: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:31:38.487    L29: local ShadowStats = require(Indexer.ShadowStats);  -  Edit
  02:31:38.487    L30: local Talents = require(Indexer.Talents);  -  Edit
  02:31:38.487    L31: local Gachas = require(Indexer.Gachas).Gachas;  -  Edit
  02:31:38.487    L32: local GemsInfo = require(Indexer.GemsInfo);  -  Edit
  02:31:38.487    L33: local Upgrades = require(Indexer.Upgrades).Upgrades;  -  Edit
  02:31:38.487    L34: local Acessories = require(Indexer.Acessories);  -  Edit
  02:31:38.487    L35: local LimitBreak = require(Indexer.LimitBreak);  -  Edit
  02:31:38.488    L36: local AchievementSwitches = require(Indexer.AchievementSwitches);  -  Edit
  02:31:38.488    L37: local SkillTree = require(Indexer.SkillTree);  -  Edit
  02:31:38.488    L38: local CelestialHost = require(Indexer.CelestialHost);  -  Edit
  02:31:38.488    L2031:     u12 = u12 or require(SharedModules.PetsService);  -  Edit
  02:31:38.488    L2173:     u13 = u13 or require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.488  OBJECT: ReplicatedStorage.SharedModules.DataAccess | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1957  -  Edit
  02:31:38.488    L19:     u3 = require(script.Parent.ClientData) or nil;  -  Edit
  02:31:38.488    L28:         u4 = require(game:GetService("ServerStorage").Modules.PlayerDataService);  -  Edit
  02:31:38.488    L38:             u4 = require(game:GetService("ServerStorage").Modules.PlayerDataService);  -  Edit
  02:31:38.488    L62:         u4 = require(game:GetService("ServerStorage").Modules.PlayerDataService);  -  Edit
  02:31:38.488  OBJECT: ReplicatedStorage.SharedModules.WaveRunClient | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4568  -  Edit
  02:31:38.488    L7: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.488    L8: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.488    L9: local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.488  OBJECT: ReplicatedStorage.SharedModules.PartyClient | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12605  -  Edit
  02:31:38.488    L8: local GuiFunctions = require(script_Parent.Others.GuiFunctions);  -  Edit
  02:31:38.488    L9: local WarnModule = require(script_Parent.WarnModule);  -  Edit
  02:31:38.488    L10: local GameSounds = require(script_Parent.Others.GameSounds);  -  Edit
  02:31:38.489  OBJECT: ReplicatedStorage.SharedModules.ClientData | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 20028  -  Edit
  02:31:38.489    L7: local DataCodec = require(SharedModules:WaitForChild("Others"):WaitForChild("DataCodec"));  -  Edit
  02:31:38.491  OBJECT: ReplicatedStorage.SharedModules.Release | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12460  -  Edit
  02:31:38.491    L5: local ReleaseInfo = require(ReplicatedStorage.Indexer.ReleaseInfo);  -  Edit
  02:31:38.491  OBJECT: ReplicatedStorage.SharedModules.GearBonus | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3306  -  Edit
  02:31:38.491    L4: local AccessorySets = require(Indexer.AccessorySets);  -  Edit
  02:31:38.491    L5: local RelicsInfo = require(Indexer.RelicsInfo);  -  Edit
  02:31:38.492  OBJECT: ReplicatedStorage.SharedModules.Calendar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3543  -  Edit
  02:31:38.492    L5: local Release = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.492    L6: local CalendarInfo = require(Indexer.CalendarInfo);  -  Edit
  02:31:38.492  OBJECT: ReplicatedStorage.SharedModules.AfkCore | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 17192  -  Edit
  02:31:38.492    L4: local AfkInfo = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("AfkInfo"));  -  Edit
  02:31:38.494  OBJECT: ReplicatedStorage.SharedModules.AdminCommands | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 100117  -  Edit
  02:31:38.494    L6: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:31:38.494    L7: local WeaponsInfo = require(Indexer.WeaponsInfo);  -  Edit
  02:31:38.494    L8: local MountsInfo = require(Indexer.MountsInfo);  -  Edit
  02:31:38.494    L9: local RelicsInfo = require(Indexer.RelicsInfo);  -  Edit
  02:31:38.494    L10: local Acessories = require(Indexer.Acessories);  -  Edit
  02:31:38.495    L11: local SkinsInfo = require(Indexer.SkinsInfo);  -  Edit
  02:31:38.495    L12: local ItemsInfo = require(Indexer.ItemsInfo);  -  Edit
  02:31:38.495    L13: local WeaponArts = require(Indexer.WeaponArts);  -  Edit
  02:31:38.495    L14: local Titles = require(Indexer.TitleInfo).Titles;  -  Edit
  02:31:38.495    L15: local EnchantsInfo = require(Indexer.EnchantsInfo);  -  Edit
  02:31:38.495    L16: local ShadowEnchants = require(Indexer.ShadowEnchants);  -  Edit
  02:31:38.495    L17: local Normal = require(Indexer.QuestsInfo).Normal;  -  Edit
  02:31:38.495    L18: local Gachas = require(Indexer.Gachas).Gachas;  -  Edit
  02:31:38.495    L19: local ACHIEVEMENTS = require(Indexer.Achievements).ACHIEVEMENTS;  -  Edit
  02:31:38.495    L20: local Passes = require(Indexer.ProductInfo).Passes;  -  Edit
  02:31:38.495    L21: local WorldBosses = require(Indexer.WorldBosses);  -  Edit
  02:31:38.495    L22: local BasicInfos = require(Indexer.BasicInfos);  -  Edit
  02:31:38.495    L23: local BalanceInfo = require(Indexer.BalanceInfo);  -  Edit
  02:31:38.495    L24: local AdminNewContent = require(script.Parent.AdminNewContent);  -  Edit
  02:31:38.495    L25: local HouseAdsInfo = require(Indexer.HouseAdsInfo);  -  Edit
  02:31:38.495    L219:             Required = true,  -  Edit
  02:31:38.495    L236:             Required = true,  -  Edit
  02:31:38.495    L1302:                     Required = true  -  Edit
  02:31:38.495    L2062:                     Required = true,  -  Edit
  02:31:38.495    L2072:                     Required = true  -  Edit
  02:31:38.495    L2088:                     Required = true  -  Edit
  02:31:38.495    L2144:                     Required = true  -  Edit
  02:31:38.495    L2585:         local Talents = require(Indexer.Talents);  -  Edit
  02:31:38.495    L3010:     if p126.Required and string_gsub_ret2 == "" then  -  Edit
  02:31:38.496  OBJECT: ReplicatedStorage.SharedModules.RankGems | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 607  -  Edit
  02:31:38.496    L4: local Gems = require(ReplicatedStorage.Indexer.BalanceInfo).CurrencyRankMultiplier.Gems;  -  Edit
  02:31:38.496  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 470  -  Edit
  02:31:38.496    L3: local Buttons = require(script.Common).Buttons;  -  Edit
  02:31:38.496    L9:         for i, v in require(child) do  -  Edit
  02:31:38.496  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Common | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 18888  -  Edit
  02:31:38.496    L8: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.496    L9: local InfiniteMath = require(ReplicatedStorage.InfiniteMath);  -  Edit
  02:31:38.496    L22:     EXTRA_FUNCTIONS = require(SharedModules.ExtraFunctions),  -  Edit
  02:31:38.496    L23:     GUI_FUNCTIONS = require(SharedModules.Others.GuiFunctions),  -  Edit
  02:31:38.496    L24:     WARN_MODULES = require(SharedModules.WarnModule),  -  Edit
  02:31:38.496    L25:     COOLDOWN_MODULES = require(SharedModules.CooldownModule),  -  Edit
  02:31:38.496    L26:     DAMAGE_FUNCTIONS = require(SharedModules.DamageFunctions),  -  Edit
  02:31:38.496    L27:     BOOSTS_MODULES = require(SharedModules.BoostModule),  -  Edit
  02:31:38.496    L28:     MAID = require(SharedModules.Others.Maid),  -  Edit
  02:31:38.496    L30:     CLIENT_DATA = require(SharedModules.ClientData),  -  Edit
  02:31:38.496    L31:     DATA_ACCESS = require(SharedModules.DataAccess),  -  Edit
  02:31:38.496    L32:     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:31:38.496    L33:     PET_EVENT = BridgeNet2.ReferenceBridge("PET_EVENT"),  -  Edit
  02:31:38.496    L430:     local GENERAL_EVENT = u16.GENERAL_EVENT;  -  Edit
  02:31:38.496    L441:     GENERAL_EVENT:Fire(v103);  -  Edit
  02:31:38.496    L603:     require(SharedModules.UpdateModule);  -  Edit
  02:31:38.496    L605:     return require(SharedModules.UpdateModule.Systems.CardList).GetList(p150);  -  Edit
  02:31:38.496    L688: function u16.RequireTickets(p164, p165, p166) -- Line: 818  -  Edit
  02:31:38.497    L703: function u16.RequireCurrency(p167, p168, p169) -- Line: 835  -  Edit
  02:31:38.497  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Disabled | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 400  -  Edit
  02:31:38.497    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.498  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Equipment | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 63877  -  Edit
  02:31:38.498    L4: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.498    L11: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.498    L14: local Picker = require(script.Parent.Parent.Systems.Picker);  -  Edit
  02:31:38.498    L15: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.498    L16: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.498    L17: local Enchants = require(script.Parent.Parent.Systems.Enchants);  -  Edit
  02:31:38.498    L18: local WeaponStacks = require(script.Parent.Parent.Systems.WeaponStacks);  -  Edit
  02:31:38.498    L19: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.498    L20: local WeaponsInfo = require(Common.INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.498    L21: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.498    L22: local EnchantsInfo = require(Common.INDEXER_MODULES.EnchantsInfo);  -  Edit
  02:31:38.498    L23: local RelicsInfo = require(Common.INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.498    L24: local StatsInfo = require(Common.INDEXER_MODULES.StatsInfo);  -  Edit
  02:31:38.498    L25: local GemsInfo = require(Common.INDEXER_MODULES.GemsInfo);  -  Edit
  02:31:38.498    L26: local WeaponArts = require(Common.INDEXER_MODULES.WeaponArts);  -  Edit
  02:31:38.498    L27: local GemResonance = require(Common.INDEXER_MODULES.GemResonance);  -  Edit
  02:31:38.498    L28: local Release = require(Common.SHARED_MODULES.Release);  -  Edit
  02:31:38.498    L94:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.498    L95:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.498    L175:     -- upvalues: PlayerData (copy), Common (copy), Enchants (copy), GetEnchantCost (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.498    L209:             if Common.RequireCurrency("Gems", v42) then  -  Edit
  02:31:38.498    L210:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.498    L228:             if Common.RequireTickets(v41.Tickets) then  -  Edit
  02:31:38.498    L229:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.498    L429:     -- upvalues: GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:31:38.498    L430:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.498    L673:         if Common.RequireCurrency("Gems", (GetWeaponUpgradeGems(WeaponsInfo[v149], Attribute))) then  -  Edit
  02:31:38.498    L676:     elseif p144.Type == "Ticket" and Common.RequireTickets(BalanceInfo.UpgraderWeaponPrice[Attribute].Ticket) then  -  Edit
  02:31:38.498    L1061:     -- upvalues: Common (copy), u6 (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.498    L1075:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.498    L1347:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.498    L1348:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.499    L1663:             GemsHelp.Text = string.format("You can equip gems in every available slot. Some slots require the weapon to reach a certain rank. Replacing a gem gives the old one back, but it has a %d%% chance to shatter.", BalanceInfo.GemBreakChance);  -  Edit
  02:31:38.499    L1702:     -- upvalues: PLAYER_GUI (copy), GUI_FUNCTIONS (copy), CLIENT_DATA (copy), ItemsInfo (copy), ShowGemReplaceConfirm (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.499    L1723:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.499    L1737:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.499    L1748:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.499    L1771:     -- upvalues: PLAYER_GUI (copy), u7 (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.499    L1776:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.499    L1809:     -- upvalues: PLAYER_GUI (copy), PlayerData (copy), GENERAL_EVENT (copy), GetEquippedWeaponArts (copy), Common (copy)  -  Edit
  02:31:38.499    L1845:     GENERAL_EVENT:Fire(v358);  -  Edit
  02:31:38.499  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.GameModes | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 18281  -  Edit
  02:31:38.499    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.499    L10: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.499    L12: local Picker = require(script.Parent.Parent.Systems.Picker);  -  Edit
  02:31:38.499    L13: local RankGate = require(Common.SHARED_MODULES.RankGate);  -  Edit
  02:31:38.499    L14: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.499    L15: local CastleInfo = require(Common.INDEXER_MODULES.CastleInfo);  -  Edit
  02:31:38.499    L16: local DgTestInfo = require(Common.INDEXER_MODULES.DgTestInfo);  -  Edit
  02:31:38.499    L17: local FastW12 = require(Common.INDEXER_MODULES.FastW12);  -  Edit
  02:31:38.499    L18: local QuestsInfo = require(Common.INDEXER_MODULES.QuestsInfo);  -  Edit
  02:31:38.499    L27:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.499    L28:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.499    L36:     -- upvalues: LOCAL_PLAYER (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:31:38.499    L38:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.499    L50:     -- upvalues: GENERAL_EVENT (copy), LeaveRoomAndClose (copy), u1 (copy), GUI_FUNCTIONS (copy), Common (copy)  -  Edit
  02:31:38.500    L54:         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.500    L58:         GENERAL_EVENT:Fire(v17);  -  Edit
  02:31:38.500    L67:         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.500    L68:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L76:         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.500    L80:         GENERAL_EVENT:Fire(v24);  -  Edit
  02:31:38.500    L86:                 -- upvalues: v (copy), u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.500    L93:                 GENERAL_EVENT:Fire(v28);  -  Edit
  02:31:38.500    L98:             -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.500    L105:             GENERAL_EVENT:Fire(v32);  -  Edit
  02:31:38.500    L111:             -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.500    L117:             GENERAL_EVENT:Fire(v36);  -  Edit
  02:31:38.500    L123:             -- upvalues: u13 (copy), GENERAL_EVENT (ref), GUI_FUNCTIONS (ref)  -  Edit
  02:31:38.500    L143:             GENERAL_EVENT:Fire(v41);  -  Edit
  02:31:38.500    L190:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L191:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L210:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L211:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L219:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L220:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L228:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L229:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L241:     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L247:         v61 = p60.Type == "Gems" and Common.RequireCurrency("Gems", p59:GetAttribute("Price"));  -  Edit
  02:31:38.500    L251:                 v61 = Common.RequireTickets(p59:GetAttribute("Price"), true);  -  Edit
  02:31:38.500    L259:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L268:     -- upvalues: COOLDOWN_MODULES (copy), REPLICATED_STORAGE (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L282:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L323:         -- upvalues: PLAYER_GUI (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L329:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L354:     -- upvalues: GUI_FUNCTIONS (copy), PLAYER_GUI (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L361:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L374:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L375:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L383:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L384:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L432:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L433:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L443:     -- upvalues: Common (copy), CLIENT_DATA (copy), CastleInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L449:         local RequireCurrency = Common.RequireCurrency;  -  Edit
  02:31:38.500    L451:         v97 = RequireCurrency("Gems", Common.ToBigNum(CastleInfo.Rejoin.Gems) * Common.ToBigNum(CastleInfo.Rejoin.Mult) ^ Common.ToBigNum(v98));  -  Edit
  02:31:38.500    L455:                 v97 = Common.RequireTickets(CastleInfo.Rejoin.Ticket, true);  -  Edit
  02:31:38.500    L461:         v97 = Common.RequireTickets(CastleInfo.Rejoin.Ticket, true);  -  Edit
  02:31:38.500    L467:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L500:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.500    L501:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.500    L582:     -- upvalues: GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L586:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Guild | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 19792  -  Edit
  02:31:38.501    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.501    L11: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.501    L13: local GuildInfo = require(Common.INDEXER_MODULES.GuildInfo);  -  Edit
  02:31:38.501    L136:     -- upvalues: Common (copy), PLAYERS (copy), LOCAL_PLAYER (copy), DATA_ACCESS (copy), EXTRA_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L148:                 -- upvalues: GENERAL_EVENT (ref), v (copy)  -  Edit
  02:31:38.501    L149:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L222:     -- upvalues: u1 (copy), Color3_fromRGB_ret (copy), Color3_fromRGB_ret3 (copy), Color3_fromRGB_ret4 (copy), u2 (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L284:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L345:     -- upvalues: Common (copy), u2 (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L370:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L385:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L394:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L428:     -- upvalues: Common (copy), GENERAL_EVENT (copy), Color3_fromRGB_ret2 (copy), Color3_fromRGB_ret3 (copy), Color3_fromRGB_ret4 (copy), u2 (copy)  -  Edit
  02:31:38.501    L440:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L476:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L527:     -- upvalues: GENERAL_EVENT (copy), Common (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy)  -  Edit
  02:31:38.501    L529:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L565:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L573:     -- upvalues: PLAYER_GUI (copy), GENERAL_EVENT (copy), UDim2_fromScale_ret (copy)  -  Edit
  02:31:38.501    L587:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L599:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L602:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501    L619:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.501    L621:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.501  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Hospital | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1031  -  Edit
  02:31:38.502    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.502    L4: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.502    L13:     -- upvalues: COOLDOWN_MODULES (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.502    L19:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.502  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Indexer | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 24321  -  Edit
  02:31:38.502    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.502    L11: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.502    L13: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.502    L14: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.502    L15: local WeaponsInfo = require(Common.INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.502    L16: local RelicsInfo = require(Common.INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.502    L17: local Acessories = require(Common.INDEXER_MODULES.Acessories);  -  Edit
  02:31:38.502    L18: local MapInfo = require(Common.INDEXER_MODULES.MapInfo);  -  Edit
  02:31:38.502    L19: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.502    L20: local Release = require(Common.SHARED_MODULES.Release);  -  Edit
  02:31:38.502    L545:     -- upvalues: PLAYER_GUI (copy), CLIENT_DATA (copy), u5 (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:31:38.502    L553:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.502    L568:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.503  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Inventory | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 57410  -  Edit
  02:31:38.504    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.504    L11: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.504    L15: local Picker = require(script.Parent.Parent.Systems.Picker);  -  Edit
  02:31:38.504    L16: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.504    L17: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.504    L18: local Enchants = require(script.Parent.Parent.Systems.Enchants);  -  Edit
  02:31:38.504    L19: local ListModes = require(script.Parent.Parent.Systems.ListModes);  -  Edit
  02:31:38.504    L20: local WeaponStacks = require(script.Parent.Parent.Systems.WeaponStacks);  -  Edit
  02:31:38.504    L22: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.504    L23: local WeaponsInfo = require(Common.INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.504    L24: local ThirdWeapon = require(Common.SHARED_MODULES.ThirdWeapon);  -  Edit
  02:31:38.504    L25: local EnchantsInfo = require(Common.INDEXER_MODULES.EnchantsInfo);  -  Edit
  02:31:38.504    L26: local RelicsInfo = require(Common.INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.504    L27: local Acessories = require(Common.INDEXER_MODULES.Acessories);  -  Edit
  02:31:38.504    L226:     -- upvalues: u1 (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:31:38.504    L230:         return Common.FireList(GENERAL_EVENT, {  -  Edit
  02:31:38.504    L238:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L265:         u21 = require(Common.SHARED_MODULES.UpdateModule);  -  Edit
  02:31:38.504    L277:     -- upvalues: Common (copy), WeaponStacks (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L295:         task.delay(((p47 or 0) + i - 1) * Common.LIST_CHUNK_GAP, GENERAL_EVENT.Fire, GENERAL_EVENT, {  -  Edit
  02:31:38.504    L1291:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L1293:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1302:     -- upvalues: GENERAL_EVENT (copy), Common (copy), PLAYER_GUI (copy), u7 (copy)  -  Edit
  02:31:38.504    L1304:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1338:     -- upvalues: ExtraHandStep (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L1343:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1517:         u21 = require(Common.SHARED_MODULES.UpdateModule);  -  Edit
  02:31:38.504    L1828:     -- upvalues: WARN_MODULES (copy), CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L1846:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1866:     -- upvalues: EquipBestRelics (copy), u1 (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy), SUBMENU_BUTTON_SIZE (copy)  -  Edit
  02:31:38.504    L1874:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1892:     -- upvalues: EquipBestAcessorys (copy), u1 (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L1900:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1909:     -- upvalues: PlayerData (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L1923:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.504    L1931:     -- upvalues: PlayerData (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.504    L1947:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.505  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Mounts | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 13054  -  Edit
  02:31:38.505    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.505    L9: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.505    L11: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.505    L12: local ListModes = require(script.Parent.Parent.Systems.ListModes);  -  Edit
  02:31:38.505    L13: local ListSearch = require(script.Parent.Parent.Systems.ListSearch);  -  Edit
  02:31:38.505    L14: local MountsInfo = require(Common.INDEXER_MODULES.MountsInfo);  -  Edit
  02:31:38.505    L228:     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.505    L233:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.505    L241:     -- upvalues: PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.505    L248:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.505    L265:     -- upvalues: ListModes (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.505    L272:     Common.FireList(GENERAL_EVENT, {  -  Edit
  02:31:38.505    L380:     -- upvalues: LOCAL_PLAYER (copy), Common (copy), EXTRA_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.505    L403:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.505  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Pets | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 22385  -  Edit
  02:31:38.505    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.505    L12: local Picker = require(script.Parent.Parent.Systems.Picker);  -  Edit
  02:31:38.505    L13: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.505    L14: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.505    L15: local Enchants = require(script.Parent.Parent.Systems.Enchants);  -  Edit
  02:31:38.505    L16: local ListModes = require(script.Parent.Parent.Systems.ListModes);  -  Edit
  02:31:38.505    L17: local ShadowStats = require(Common.INDEXER_MODULES.ShadowStats);  -  Edit
  02:31:38.506    L18: local ShadowEnchants = require(Common.INDEXER_MODULES.ShadowEnchants);  -  Edit
  02:31:38.506    L283:         Common.GENERAL_EVENT:Fire({  -  Edit
  02:31:38.506  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Profile | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 46004  -  Edit
  02:31:38.506    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.507    L10: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.507    L12: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.507    L13: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.507    L14: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.507    L15: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.507    L16: require(Common.INDEXER_MODULES.StatsInfo);  -  Edit
  02:31:38.507    L17: local Talents = require(Common.INDEXER_MODULES.Talents);  -  Edit
  02:31:38.507    L18: local Titles = require(Common.INDEXER_MODULES.TitleInfo).Titles;  -  Edit
  02:31:38.507    L19: local SkinsInfo = require(Common.INDEXER_MODULES.SkinsInfo);  -  Edit
  02:31:38.507    L20: local EconomyInfo = require(Common.INDEXER_MODULES.EconomyInfo);  -  Edit
  02:31:38.507    L137:     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L165:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L173:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L177:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L246:     -- upvalues: ChosenInTip (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L251:     if not (Common.Confirm(p39.Buttons.Learn, nil, "Change") and Common.RequireTickets(299)) then  -  Edit
  02:31:38.507    L255:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L263:     -- upvalues: CLIENT_DATA (copy), Talents (copy), Common (copy), BalanceInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L283:         Common.Warn("You do not have the required level to learn this talent.");  -  Edit
  02:31:38.507    L288:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L350:     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L361:     if not (v55 and (Common.Confirm(p53) and Common.RequireTickets(299))) then  -  Edit
  02:31:38.507    L365:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L408:     -- upvalues: NextPresetSlot (copy), TalentPresets (copy), Common (copy), CLIENT_DATA (copy), BalanceInfo (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L444:     if not (Common.Confirm(Frame, nil, p62) and Common.RequireTickets(TalentPresets.Price)) then  -  Edit
  02:31:38.507    L448:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L456:     -- upvalues: PLAYER_GUI (copy), TalentPresets (copy), CLIENT_DATA (copy), BuyPreset (copy), Common (copy), BalanceInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L490:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L501:     -- upvalues: CLIENT_DATA (copy), MaxLength (copy), Common (copy), u73 (ref), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L526:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1124:     -- upvalues: EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L1132:         -- upvalues: EXTRA_FUNCTIONS (ref), u196 (copy), u194 (copy), u195 (copy), CLIENT_DATA (ref), u193 (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.507    L1189:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1204:     -- upvalues: EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:31:38.507    L1206:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1265:     -- upvalues: Common (copy), GENERAL_EVENT (copy), EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), CaptureShortcutKey (copy)  -  Edit
  02:31:38.507    L1270:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1278:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1288:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1314:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1336:     -- upvalues: u3 (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.507    L1340:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.507    L1356:     -- upvalues: COOLDOWN_MODULES (copy), CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:31:38.507    L1377:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.508    L1386:     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.508    L1397:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.508    L1418:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.508    L1554:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.508    L1555:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.508    L1562:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.508    L1563:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.509  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Progression | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 54534  -  Edit
  02:31:38.509    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.509    L12: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.509    L15: local Picker = require(script.Parent.Parent.Systems.Picker);  -  Edit
  02:31:38.509    L16: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.509    L17: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.509    L18: local ExpeditionCore = require(Common.SHARED_MODULES.Others.ExpeditionCore);  -  Edit
  02:31:38.509    L19: local PassRules = require(Common.SHARED_MODULES.PassRules);  -  Edit
  02:31:38.509    L20: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.509    L21: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.509    L22: local WeaponsInfo = require(Common.INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.509    L23: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.509    L24: local MountsInfo = require(Common.INDEXER_MODULES.MountsInfo);  -  Edit
  02:31:38.509    L25: local RelicsInfo = require(Common.INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.509    L26: local VideoInfo = require(Common.INDEXER_MODULES.VideoInfo);  -  Edit
  02:31:38.509    L27: local SkinsInfo = require(Common.INDEXER_MODULES.SkinsInfo);  -  Edit
  02:31:38.509    L28: local Recipes = require(Common.INDEXER_MODULES.Recipes);  -  Edit
  02:31:38.509    L29: local KeyChain = require(Common.INDEXER_MODULES.KeyChain);  -  Edit
  02:31:38.510    L30: local Titles = require(Common.INDEXER_MODULES.TitleInfo).Titles;  -  Edit
  02:31:38.510    L31: local Achievements = require(Common.INDEXER_MODULES.Achievements);  -  Edit
  02:31:38.510    L32: local QuestsInfo = require(Common.INDEXER_MODULES.QuestsInfo);  -  Edit
  02:31:38.510    L33: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.510    L416:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.510    L417:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L523:     -- upvalues: FireQuestEvent (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:31:38.510    L538:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L858:     local v149, v150 = ExpeditionCore.PickShadows(v146, Info:GetAttribute("RequiredDamage"), v144);  -  Edit
  02:31:38.510    L899:     local v157 = "Damage Required: " .. Common.FormatNumber(Folder.RequiredDamage or 0);  -  Edit
  02:31:38.510    L902:     Info:SetAttribute("RequiredDamage", (tostring(Folder.RequiredDamage or 0)));  -  Edit
  02:31:38.510    L1018:     local v169 = Info:GetAttribute("RequiredDamage") or 0;  -  Edit
  02:31:38.510    L1026:     local v171 = "Damage Required: " .. Common.FormatNumber(v169);  -  Edit
  02:31:38.510    L1050:     -- upvalues: GetSelectedShadows (copy), AutoPickShadows (copy), GENERAL_EVENT (copy), COOLDOWN_MODULES (copy), CLIENT_DATA (copy), ExpeditionCore (copy), Common (copy)  -  Edit
  02:31:38.510    L1072:             if SkipPrice ~= nil and Common.RequireTickets(SkipPrice) then  -  Edit
  02:31:38.510    L1073:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1085:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1094:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1117:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1340:     -- upvalues: Recipes (copy), KeyChain (copy), Common (copy), GetRecipeItems (copy), ItemsInfo (copy), HasRecipeItems (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:31:38.510    L1380:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1386:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1598:     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.510    L1606:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.510    L1614:     -- upvalues: PLAYER_GUI (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.510    L1622:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.511  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shadows | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 52191  -  Edit
  02:31:38.511    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.511    L10: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.511    L13: local Picker = require(script.Parent.Parent.Systems.Picker);  -  Edit
  02:31:38.511    L14: local PlayerData = require(script.Parent.Parent.Systems.PlayerData);  -  Edit
  02:31:38.511    L15: local Enchants = require(script.Parent.Parent.Systems.Enchants);  -  Edit
  02:31:38.511    L17: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.511    L18: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.511    L19: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.511    L20: local SkinsInfo = require(Common.INDEXER_MODULES.SkinsInfo);  -  Edit
  02:31:38.511    L21: local ShadowStats = require(Common.INDEXER_MODULES.ShadowStats);  -  Edit
  02:31:38.511    L22: local ShadowTier = require(Common.INDEXER_MODULES.ShadowTier);  -  Edit
  02:31:38.511    L23: local ShadowEnchants = require(Common.INDEXER_MODULES.ShadowEnchants);  -  Edit
  02:31:38.511    L328:     -- upvalues: ForEachUpgraderSlot (copy), Common (copy), BalanceInfo (copy), PetsInfo (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:31:38.511    L354:         if not Common.RequireCurrency("Gems", v74.Gems) then  -  Edit
  02:31:38.512    L362:         if not Common.RequireTickets(v74.Ticket) then  -  Edit
  02:31:38.512    L367:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L743:     -- upvalues: ForEachUpgraderSlot (copy), Common (copy), BalanceInfo (copy), EXTRA_FUNCTIONS (copy), ItemsInfo (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:31:38.512    L780:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L907:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L908:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L948:     -- upvalues: GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:31:38.512    L950:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L958:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L959:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L977:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L978:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1060:     -- upvalues: COOLDOWN_MODULES (copy), PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L1089:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1105:     -- upvalues: COOLDOWN_MODULES (copy), PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L1143:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1158:     -- upvalues: PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L1180:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1189:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L1193:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1201:     -- upvalues: GENERAL_EVENT (copy), PlayerData (copy), OkGreen (copy), u3 (copy)  -  Edit
  02:31:38.512    L1229:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1232:                 RequiredStats = v257,  -  Edit
  02:31:38.512    L1240:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1352:     -- upvalues: PlayerData (copy), Common (copy), Enchants (copy), GetEnchantPrice (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.512    L1384:             if not Common.RequireCurrency("Gems", v281) then  -  Edit
  02:31:38.512    L1397:             if not Common.RequireTickets(v280.Tickets) then  -  Edit
  02:31:38.512    L1407:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.512    L1608:     -- upvalues: Common (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:31:38.512    L1616:     if Common.RequireTickets(99) then  -  Edit
  02:31:38.512    L1617:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shop | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 28315  -  Edit
  02:31:38.513    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.513    L13: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.513    L15: local Buffs = require(script.Parent.Parent.Systems.Buffs);  -  Edit
  02:31:38.513    L16: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.513    L17: local ProductInfo = require(Common.INDEXER_MODULES.ProductInfo);  -  Edit
  02:31:38.513    L18: local BattlePass = require(Common.INDEXER_MODULES.BattlePass);  -  Edit
  02:31:38.513    L19: local SpinWheelClient = require(REPLICATED_STORAGE.SharedModules.SpinWheelClient);  -  Edit
  02:31:38.513    L20: local SpinWheelRules = require(REPLICATED_STORAGE.SharedModules.SpinWheelRules);  -  Edit
  02:31:38.513    L268:     -- upvalues: BuyConfirmed (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L274:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L474:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L476:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L487:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L499:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L608:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L609:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L690:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L691:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L722:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L723:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L752:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L753:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L762:     -- upvalues: SpinWheelClient (copy), REPLICATED_STORAGE (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.513    L764:         require(REPLICATED_STORAGE.SharedModules.UpdateModule).SpinWheel();  -  Edit
  02:31:38.513    L778:     GENERAL_EVENT:Fire(v139);  -  Edit
  02:31:38.513    L782:     -- upvalues: GENERAL_EVENT (copy), GUI_FUNCTIONS (copy), CLIENT_DATA (copy), SpinWheelRules (copy), SpinWheelClient (copy), Common (copy), Buttons (copy), REPLICATED_STORAGE (copy)  -  Edit
  02:31:38.513    L784:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L795:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L816:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L826:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.513    L861:     GENERAL_EVENT:Fire(v143);  -  Edit
  02:31:38.513    L881:     -- upvalues: TrySkipLevels (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:31:38.513    L895:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.514  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Upgrades | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 41438  -  Edit
  02:31:38.514    L4: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.514    L10: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.514    L12: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.514    L13: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.514    L14: local Gachas = require(Common.INDEXER_MODULES.Gachas);  -  Edit
  02:31:38.514    L15: local Upgrades = require(Common.INDEXER_MODULES.Upgrades);  -  Edit
  02:31:38.514    L16: local Release = require(game:GetService("ReplicatedStorage").SharedModules.Release);  -  Edit
  02:31:38.515    L107:     if not Common.RequireTickets(p19, nil, "You don\'t have enough Tickets!") then  -  Edit
  02:31:38.515    L404:     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:31:38.515    L405:     GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L480:     -- upvalues: CLIENT_DATA (copy), HookAwayLabel (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:31:38.515    L518:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L553:     GENERAL_EVENT:Fire(v100);  -  Edit
  02:31:38.515    L598:     -- upvalues: BuildExchangeList (copy), Gachas (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.515    L618:             -- upvalues: GENERAL_EVENT (ref), u111 (copy)  -  Edit
  02:31:38.515    L619:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L701:     -- upvalues: Gachas (copy), Common (copy), GENERAL_EVENT (copy), ItemsInfo (copy), ToggleAutoRoll (copy)  -  Edit
  02:31:38.515    L713:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L763:     -- upvalues: PLAYER_GUI (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.515    L773:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L783:     -- upvalues: GUI_FUNCTIONS (copy), Gachas (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:31:38.515    L794:                 -- upvalues: GENERAL_EVENT (ref), BuyGacha (copy)  -  Edit
  02:31:38.515    L795:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L805:             if not Common.RequireTickets(249, nil, "You don\'t have enough Tickets!") then  -  Edit
  02:31:38.515    L815:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L896:         for _, v in p154.Requirements or {} do  -  Edit
  02:31:38.515    L1056:     ShowUpgradeCosts(Info.Requires, v184, FieldOr);  -  Edit
  02:31:38.515    L1061:     -- upvalues: Upgrades (copy), CLIENT_DATA (copy), Common (copy), GetNextLevelCosts (copy), u4 (ref), GENERAL_EVENT (copy)  -  Edit
  02:31:38.515    L1100:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L1180:     -- upvalues: GUI_FUNCTIONS (copy), Upgrades (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:31:38.515    L1190:                 -- upvalues: GENERAL_EVENT (ref), BuyUpgrader (copy)  -  Edit
  02:31:38.515    L1191:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L1201:             if not Common.RequireTickets(149, nil, "You don\'t have enough Tickets!") then  -  Edit
  02:31:38.515    L1211:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515    L1226:     -- upvalues: GUI_FUNCTIONS (copy), BuildExchangeList (copy), Upgrades (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:31:38.515    L1263:             -- upvalues: GENERAL_EVENT (ref), Attribute (copy)  -  Edit
  02:31:38.515    L1264:             GENERAL_EVENT:Fire({  -  Edit
  02:31:38.515  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.Buffs | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3632  -  Edit
  02:31:38.515    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.515    L8: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.515    L9: local LimitBreak = require(Common.INDEXER_MODULES.LimitBreak);  -  Edit
  02:31:38.515    L10: local DataAccess = require(game:GetService("ReplicatedStorage").SharedModules.DataAccess);  -  Edit
  02:31:38.516  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.Enchants | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8788  -  Edit
  02:31:38.516    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.516  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.ListModes | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2785  -  Edit
  02:31:38.516    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.516  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.ListSearch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1748  -  Edit
  02:31:38.516    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.516  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.Picker | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 19832  -  Edit
  02:31:38.516    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.516    L7: local ListSearch = require(script.Parent.ListSearch);  -  Edit
  02:31:38.516    L8: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.516    L9: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.516    L11:     Weapons = require(Common.INDEXER_MODULES.WeaponsInfo),  -  Edit
  02:31:38.516    L13:     Relics = require(Common.INDEXER_MODULES.RelicsInfo),  -  Edit
  02:31:38.516    L14:     Acessorys = require(Common.INDEXER_MODULES.Acessories)  -  Edit
  02:31:38.517  OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.PlayerData | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3936  -  Edit
  02:31:38.517    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.517    L5: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.517    L6: local WeaponsInfo = require(Common.INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.517    L7: local RelicsInfo = require(Common.INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.517    L8: local Acessories = require(Common.INDEXER_MODULES.Acessories);  -  Edit
  02:31:38.517    L9: local MountsInfo = require(Common.INDEXER_MODULES.MountsInfo);  -  Edit
  02:31:38.517  OBJECT: ReplicatedStorage.SharedModules.UpdateModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 507  -  Edit
  02:31:38.517    L3: require(script.Parent.ButtonsModule);  -  Edit
  02:31:38.517    L4: local Updates = require(script.Common).Updates;  -  Edit
  02:31:38.517    L10:         for i, v in require(child) do  -  Edit
  02:31:38.517  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Common | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4588  -  Edit
  02:31:38.517    L4: local Common = require(SharedModules.ButtonsModule.Common);  -  Edit
  02:31:38.517    L8: local ItemsInfo = require(INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.517    L9: local WeaponsInfo = require(INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.517    L10: local PetsInfo = require(INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.517    L11: local MountsInfo = require(INDEXER_MODULES.MountsInfo);  -  Edit
  02:31:38.517    L12: local RelicsInfo = require(INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.517    L13: local Acessories = require(INDEXER_MODULES.Acessories);  -  Edit
  02:31:38.517    L14: local SkinsInfo = require(INDEXER_MODULES.SkinsInfo);  -  Edit
  02:31:38.517    L15: local WeaponArts = require(INDEXER_MODULES.WeaponArts);  -  Edit
  02:31:38.518  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.GameModes | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8507  -  Edit
  02:31:38.518    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.518    L7: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.518    L8: local EnemyInfo = require(Common.INDEXER_MODULES.EnemyInfo);  -  Edit
  02:31:38.518    L9: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.518    L10: local DungeonInfo = require(Common.INDEXER_MODULES.DungeonInfo);  -  Edit
  02:31:38.518    L11: local DungeonMaps = require(Common.INDEXER_MODULES.DungeonMaps);  -  Edit
  02:31:38.518  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Hud | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8034  -  Edit
  02:31:38.518    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.518    L8: local NumberTween = require(script.Parent.Parent.Systems.NumberTween);  -  Edit
  02:31:38.518    L9: local BoostRows = require(script.Parent.Parent.Parent.BoostRows);  -  Edit
  02:31:38.518    L10: local BoostsInfo = require(Common.INDEXER_MODULES.BoostsInfo);  -  Edit
  02:31:38.518    L11: local u1 = require(game:GetService("ReplicatedStorage").BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:31:38.518    L77:         local success, result = pcall(require, Common.INDEXER_MODULES.Talents);  -  Edit
  02:31:38.518  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Indexer | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8321  -  Edit
  02:31:38.518    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.518    L6: local MapInfo = require(Common.INDEXER_MODULES.MapInfo);  -  Edit
  02:31:38.518    L7: local Release = require(Common.SHARED_MODULES.Release);  -  Edit
  02:31:38.519  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Inventory | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 34907  -  Edit
  02:31:38.519    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.519    L13: local CardList = require(script.Parent.Parent.Systems.CardList);  -  Edit
  02:31:38.519    L14: local NumberTween = require(script.Parent.Parent.Systems.NumberTween);  -  Edit
  02:31:38.519    L15: local PlayerData = require(Common.BUTTONS_SYSTEMS.PlayerData);  -  Edit
  02:31:38.519    L16: local ListModes = require(Common.BUTTONS_SYSTEMS.ListModes);  -  Edit
  02:31:38.519    L17: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.519    L18: local WeaponsInfo = require(Common.INDEXER_MODULES.WeaponsInfo);  -  Edit
  02:31:38.519    L19: local RelicsInfo = require(Common.INDEXER_MODULES.RelicsInfo);  -  Edit
  02:31:38.519    L20: local Acessories = require(Common.INDEXER_MODULES.Acessories);  -  Edit
  02:31:38.519    L21: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.519    L22: local WeaponArts = require(Common.INDEXER_MODULES.WeaponArts);  -  Edit
  02:31:38.520  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Mounts | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7761  -  Edit
  02:31:38.520    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.520    L8: local CardList = require(script.Parent.Parent.Systems.CardList);  -  Edit
  02:31:38.520    L9: local ListSearch = require(Common.BUTTONS_SYSTEMS.ListSearch);  -  Edit
  02:31:38.520    L10: local MountsInfo = require(Common.INDEXER_MODULES.MountsInfo);  -  Edit
  02:31:38.520  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Pets | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9509  -  Edit
  02:31:38.520    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.520    L11: local CardList = require(script.Parent.Parent.Systems.CardList);  -  Edit
  02:31:38.520    L12: local PlayerData = require(Common.BUTTONS_SYSTEMS.PlayerData);  -  Edit
  02:31:38.520    L13: local ListModes = require(Common.BUTTONS_SYSTEMS.ListModes);  -  Edit
  02:31:38.520    L14: local PetsInfo = require(Common.INDEXER_MODULES.PetsInfo);  -  Edit
  02:31:38.520    L15: local SkinsInfo = require(Common.INDEXER_MODULES.SkinsInfo);  -  Edit
  02:31:38.521  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Profile | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30507  -  Edit
  02:31:38.521    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.521    L11: local Release = require(Common.SHARED_MODULES.Release);  -  Edit
  02:31:38.521    L12: local TeamOrder = require(Common.SHARED_MODULES.TeamOrder);  -  Edit
  02:31:38.521    L13: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.521    L14: local StatsInfo = require(Common.INDEXER_MODULES.StatsInfo);  -  Edit
  02:31:38.521    L15: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.521    L16: local LimitBreak = require(Common.INDEXER_MODULES.LimitBreak);  -  Edit
  02:31:38.521    L17: local BarSweep = require(Common.SHARED_MODULES.Others.BarSweep);  -  Edit
  02:31:38.521    L18: local SkinsInfo = require(Common.INDEXER_MODULES.SkinsInfo);  -  Edit
  02:31:38.521    L19: local TitleInfo = require(Common.INDEXER_MODULES.TitleInfo);  -  Edit
  02:31:38.521    L20: local MapInfo = require(Common.INDEXER_MODULES.MapInfo);  -  Edit
  02:31:38.521    L21: local Talents = require(Common.INDEXER_MODULES.Talents);  -  Edit
  02:31:38.521    L22: local EconomyInfo = require(Common.INDEXER_MODULES.EconomyInfo);  -  Edit
  02:31:38.522  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Progression | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 38133  -  Edit
  02:31:38.522    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.522    L13: local QuestsInfo = require(Common.INDEXER_MODULES.QuestsInfo);  -  Edit
  02:31:38.522    L14: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.522    L15: local Recipes = require(Common.INDEXER_MODULES.Recipes);  -  Edit
  02:31:38.522    L16: local Achievements = require(Common.INDEXER_MODULES.Achievements);  -  Edit
  02:31:38.522    L17: local AchievementSwitches = require(Common.INDEXER_MODULES.AchievementSwitches);  -  Edit
  02:31:38.522    L18: local VideoInfo = require(Common.INDEXER_MODULES.VideoInfo);  -  Edit
  02:31:38.522    L19: local UpdateLogs = require(Common.INDEXER_MODULES.UpdateLogs);  -  Edit
  02:31:38.522    L20: local ExpeditionCore = require(Common.SHARED_MODULES.Others.ExpeditionCore);  -  Edit
  02:31:38.522    L21: local Release = require(Common.SHARED_MODULES.Release);  -  Edit
  02:31:38.522    L22: local u1 = require(REPLICATED_STORAGE.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:31:38.522  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Settings | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 24611  -  Edit
  02:31:38.522    L5: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.523    L12: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.523    L15: local SettingsModule = require(Common.SHARED_MODULES.Others.SettingsModule);  -  Edit
  02:31:38.523    L16: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.523    L17: local SettingsMenu = require(Common.INDEXER_MODULES.SettingsMenu);  -  Edit
  02:31:38.523    L112:     if p17.Release ~= nil and not require(game:GetService("ReplicatedStorage").SharedModules.Release).IsOpen(p17.Release) then  -  Edit
  02:31:38.523    L403:     -- upvalues: SettingsMenu (copy), SettingsModule (copy), u7 (copy), GENERAL_EVENT (copy), Common (copy), RepaintAll (copy)  -  Edit
  02:31:38.523    L421:                 -- upvalues: u7 (ref), Row (copy), GENERAL_EVENT (ref)  -  Edit
  02:31:38.523    L424:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.523    L432:         GENERAL_EVENT:Fire({  -  Edit
  02:31:38.523  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Shop | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 42004  -  Edit
  02:31:38.524    L4: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.524    L9: local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:31:38.524    L12: local ProductInfo = require(Common.INDEXER_MODULES.ProductInfo);  -  Edit
  02:31:38.524    L13: local BalanceInfo = require(Common.INDEXER_MODULES.BalanceInfo);  -  Edit
  02:31:38.524    L14: local BasicInfos = require(Common.INDEXER_MODULES.BasicInfos);  -  Edit
  02:31:38.524    L15: local ShopInfo = require(Common.INDEXER_MODULES.ShopInfo);  -  Edit
  02:31:38.524    L16: local FastW12 = require(Common.INDEXER_MODULES.FastW12);  -  Edit
  02:31:38.524    L17: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.524    L18: local DailyRewards = require(Common.INDEXER_MODULES.DailyRewards);  -  Edit
  02:31:38.524    L19: local BattlePass = require(Common.INDEXER_MODULES.BattlePass);  -  Edit
  02:31:38.524    L20: local Calendar = require(REPLICATED_STORAGE.SharedModules.Calendar);  -  Edit
  02:31:38.524    L21: local Release = require(REPLICATED_STORAGE.SharedModules.Release);  -  Edit
  02:31:38.524    L22: local SpinWheelRules = require(REPLICATED_STORAGE.SharedModules.SpinWheelRules);  -  Edit
  02:31:38.524    L23: local SpinWheelClient = require(REPLICATED_STORAGE.SharedModules.SpinWheelClient);  -  Edit
  02:31:38.524    L978:     -- upvalues: Common (copy), DailyRewards (copy), White (copy), GENERAL_EVENT (copy)  -  Edit
  02:31:38.524    L1014:                 -- upvalues: GENERAL_EVENT (ref), u167 (copy)  -  Edit
  02:31:38.524    L1015:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.524    L1239:     -- upvalues: BattlePass (copy), Common (copy), FillTierReward (copy), GENERAL_EVENT (copy), CLIENT_DATA (copy), PaintTier (copy)  -  Edit
  02:31:38.524    L1251:         -- upvalues: u204 (copy), Common (ref), u203 (copy), FillTierReward (ref), GENERAL_EVENT (ref), CLIENT_DATA (ref), BattlePass (ref), PaintTier (ref)  -  Edit
  02:31:38.524    L1261:                 -- upvalues: GENERAL_EVENT (ref), v (copy), u206 (copy)  -  Edit
  02:31:38.524    L1262:                 GENERAL_EVENT:Fire({  -  Edit
  02:31:38.524  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Upgrades | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6546  -  Edit
  02:31:38.524    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.524    L7: local ItemsInfo = require(Common.INDEXER_MODULES.ItemsInfo);  -  Edit
  02:31:38.524    L8: local MapInfo = require(Common.INDEXER_MODULES.MapInfo);  -  Edit
  02:31:38.524    L9: local Gachas = require(Common.INDEXER_MODULES.Gachas);  -  Edit
  02:31:38.524    L10: local Upgrades = require(Common.INDEXER_MODULES.Upgrades);  -  Edit
  02:31:38.524    L11: local Release = require(game:GetService("ReplicatedStorage").SharedModules.Release);  -  Edit
  02:31:38.525  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Systems.CardList | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 21976  -  Edit
  02:31:38.525    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.525    L4: local VirtualGrid = require(script.Parent.VirtualGrid);  -  Edit
  02:31:38.525  OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Systems.NumberTween | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10349  -  Edit
  02:31:38.525    L3: local Common = require(script.Parent.Parent.Common);  -  Edit
  02:31:38.525  OBJECT: ReplicatedStorage.SharedModules.BoostRows | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2241  -  Edit
  02:31:38.525    L3: local BoostsInfo = require(game:GetService("ReplicatedStorage").Indexer.BoostsInfo);  -  Edit
  02:31:38.526  OBJECT: ReplicatedStorage.SharedModules.ForgeRules | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11771  -  Edit
  02:31:38.526    L5: local Release = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.526    L6: local SpectralForge = require(Indexer.SpectralForge);  -  Edit
  02:31:38.526  OBJECT: ReplicatedStorage.SharedModules.PaidRandom | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3453  -  Edit
  02:31:38.526    L5: local PaidRandomInfo = require(ReplicatedStorage.Indexer.PaidRandomInfo);  -  Edit
  02:31:38.526  OBJECT: ReplicatedStorage.SharedModules.InviteClient | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3901  -  Edit
  02:31:38.526    L7: local InviteInfo = require(ReplicatedStorage.Indexer.InviteInfo);  -  Edit
  02:31:38.526    L8: local InviteCore = require(ReplicatedStorage.SharedModules.InviteCore);  -  Edit
  02:31:38.526    L9: local Release = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.526    L10: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("INVITE_EVENT");  -  Edit
  02:31:38.526    L11: local WarnModule = require(ReplicatedStorage.SharedModules.WarnModule);  -  Edit
  02:31:38.526  OBJECT: ReplicatedStorage.SharedModules.ThirdWeapon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2446  -  Edit
  02:31:38.526    L40:     u2 = u2 or require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:31:38.526    L53:     u3 = u3 or require(ReplicatedStorage.SharedModules.ExtraFunctions);  -  Edit
  02:31:38.527  OBJECT: ReplicatedStorage.SharedModules.ThirdWeaponVisual | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 15556  -  Edit
  02:31:38.527    L8: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.527    L9: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.527    L10: local ThirdWeapon = require(SharedModules.ThirdWeapon);  -  Edit
  02:31:38.527    L11: local WeaponsInfo = require(ReplicatedStorage.Indexer.WeaponsInfo);  -  Edit
  02:31:38.527  OBJECT: ReplicatedStorage.SharedModules.HouseAdsClient | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4315  -  Edit
  02:31:38.527    L7: local BridgeNet2 = require(ReplicatedStorage:WaitForChild("BridgeNet2"));  -  Edit
  02:31:38.527    L8: local HouseAdsInfo = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("HouseAdsInfo"));  -  Edit
  02:31:38.527    L9: local u1 = BridgeNet2.ReferenceBridge(HouseAdsInfo.Bridge);  -  Edit
  02:31:38.527  OBJECT: ReplicatedStorage.SharedModules.HouseAdsMedia | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9621  -  Edit
  02:31:38.527    L7: local HouseAdsInfo = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("HouseAdsInfo"));  -  Edit
  02:31:38.528  OBJECT: ReplicatedStorage.SharedModules.SpinWheelRules | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7481  -  Edit
  02:31:38.528    L4: local Release = require(script.Parent.Release);  -  Edit
  02:31:38.528    L5: local Spin = require(Indexer.DailyRewards).Spin;  -  Edit
  02:31:38.528    L6: local MapInfo = require(Indexer.MapInfo);  -  Edit
  02:31:38.528    L7: local Normal = require(Indexer.QuestsInfo).Normal;  -  Edit
  02:31:38.528    L8: local ItemsInfo = require(Indexer.ItemsInfo);  -  Edit
  02:31:38.528    L9: local MountsInfo = require(Indexer.MountsInfo);  -  Edit
  02:31:38.528  OBJECT: ReplicatedStorage.SharedModules.SpinWheelClient | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1680  -  Edit
  02:31:38.528    L5: local ClientData = require(script.Parent.ClientData);  -  Edit
  02:31:38.528    L6: local SpinWheelRules = require(script.Parent.SpinWheelRules);  -  Edit
  02:31:38.528    L7: local PaidRandom = require(script.Parent.PaidRandom);  -  Edit
  02:31:38.528    L8: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:31:38.529  OBJECT: ReplicatedStorage.SharedModules.Others.GuiFunctions | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 27984  -  Edit
  02:31:38.529    L11: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.529    L12: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.529    L13: local DamageFunctions = require(SharedModules.DamageFunctions);  -  Edit
  02:31:38.529    L14: local PetsService = require(SharedModules.PetsService);  -  Edit
  02:31:38.529    L15: local UICreation = require(SharedModules.UICreation);  -  Edit
  02:31:38.529    L16: local UiLayers = require(SharedModules.Others.UiLayers);  -  Edit
  02:31:38.529    L775:     require(SharedModules.Others.GuiClassic).Install(u8);  -  Edit
  02:31:38.529    L806:                     require(SharedModules.UpdateModule).UpdateItemShop("Open", {  -  Edit
  02:31:38.529    L813:                     require(SharedModules.ButtonsModule).GachaButtons("Open", {  -  Edit
  02:31:38.529    L820:                     require(SharedModules.ButtonsModule).BasicUpgradeButton("Open", {  -  Edit
  02:31:38.529    L827:                     require(SharedModules.UpdateModule).UpdateDungeon("Open", {  -  Edit
  02:31:38.529    L888:     local UiMode = require(SharedModules.Others.UiMode);  -  Edit
  02:31:38.529  OBJECT: ReplicatedStorage.SharedModules.Others.KeyModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7286  -  Edit
  02:31:38.529    L10: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.529    L11: require(SharedModules.CooldownModule);  -  Edit
  02:31:38.529    L12: local KeyInfo = require(Indexer.KeyInfo);  -  Edit
  02:31:38.529    L13: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.529  OBJECT: ReplicatedStorage.SharedModules.Others.MusicModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3953  -  Edit
  02:31:38.529    L7: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.529    L8: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.530  OBJECT: ReplicatedStorage.SharedModules.Others.SettingsModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7934  -  Edit
  02:31:38.530    L9: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.530    L10: local EnemyController = require(SharedModules.Enemies.EnemyController);  -  Edit
  02:31:38.530    L11: local PetsController = require(SharedModules.Pets.PetsController);  -  Edit
  02:31:38.530    L12: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.530    L13: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.530    L14: BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:31:38.530    L15: local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:31:38.530    L16: require(ReplicatedStorage.Indexer.SettingsMenu);  -  Edit
  02:31:38.530    L154:     require(SharedModules.WarnModule).Warn({  -  Edit
  02:31:38.530    L190:     require(SharedModules.Others.MusicModule).Refresh();  -  Edit
  02:31:38.530  OBJECT: ReplicatedStorage.SharedModules.Others.Interactions | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 22670  -  Edit
  02:31:38.530    L11: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.530    L12: local UtilityEffects = require(ReplicatedStorage.Effects.UtilityEffects);  -  Edit
  02:31:38.530    L13: local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.530    L14: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.530    L15: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.531    L16: local MapInfo = require(Indexer.MapInfo);  -  Edit
  02:31:38.531    L17: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:31:38.531    L18: local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:31:38.531    L188:             u17.Model.SpawnPrompt.RequiresLineOfSight = false;  -  Edit
  02:31:38.531    L197:             ProximityPrompt.RequiresLineOfSight = false;  -  Edit
  02:31:38.531    L241:             ProximityPrompt.RequiresLineOfSight = false;  -  Edit
  02:31:38.531    L267:                 u17.Model.SpawnPrompt.RequiresLineOfSight = false;  -  Edit
  02:31:38.531    L276:                 ProximityPrompt.RequiresLineOfSight = false;  -  Edit
  02:31:38.531    L320:                 ProximityPrompt.RequiresLineOfSight = false;  -  Edit
  02:31:38.531  OBJECT: ReplicatedStorage.SharedModules.Others.SimpleDps | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3425  -  Edit
  02:31:38.531    L5: local InfiniteMath = require(ReplicatedStorage.InfiniteMath);  -  Edit
  02:31:38.531  OBJECT: ReplicatedStorage.SharedModules.Others.AnalyticsClient | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2229  -  Edit
  02:31:38.531    L4: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("ANALYTICS_EVENT");  -  Edit
  02:31:38.531  OBJECT: ReplicatedStorage.SharedModules.Others.DataCodec | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3894  -  Edit
  02:31:38.531    L4: local InfiniteMath = require(ReplicatedStorage:WaitForChild("InfiniteMath"));  -  Edit
  02:31:38.531  OBJECT: ReplicatedStorage.SharedModules.Others.ExpeditionCore | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 17046  -  Edit
  02:31:38.531    L4: local InfiniteMath = require(ReplicatedStorage:WaitForChild("InfiniteMath"));  -  Edit
  02:31:38.531    L5: local ExpeditionsInfo = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("ExpeditionsInfo"));  -  Edit
  02:31:38.532    L6: local LimitBreak = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("LimitBreak"));  -  Edit
  02:31:38.532    L153:     local v34 = InfiniteMath.new(InfiniteMath.max(InfiniteMath.floor(InfiniteMath.new(p28 or 0) * v33), v31.MinRequiredDamage));  -  Edit
  02:31:38.532    L253:         RequiredDamage = v34,  -  Edit
  02:31:38.532    L291:     v59.RequiredDamage = v59.RequiredDamage:ScientificNotation(nil, false);  -  Edit
  02:31:38.532    L470:         local SkillTree = require(ReplicatedStorage.Indexer.SkillTree);  -  Edit
  02:31:38.533  OBJECT: ReplicatedStorage.SharedModules.Others.UiLayers | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 44453  -  Edit
  02:31:38.533    L7: local UiMode = require(script.Parent:WaitForChild("UiMode"));  -  Edit
  02:31:38.533    L638:     RemoteEvent.OnServerEvent:Connect(u11.Serve);  -  Edit
  02:31:38.533    L864:     RemoteEvent.OnServerEvent:Connect(function(p110) -- Line: 673  -  Edit
  02:31:38.533  OBJECT: ReplicatedStorage.SharedModules.Others.GameSounds | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5745  -  Edit
  02:31:38.533    L8: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.534  OBJECT: ReplicatedStorage.SharedModules.Others.GuiClassic | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 49204  -  Edit
  02:31:38.534    L12: local Maid = require(SharedModules.Others.Maid);  -  Edit
  02:31:38.534    L13: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.534    L14: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.534    L15: local DamageFunctions = require(SharedModules.DamageFunctions);  -  Edit
  02:31:38.534    L16: local AnalyticsClient = require(SharedModules.Others.AnalyticsClient);  -  Edit
  02:31:38.534    L17: local BasicInfos = require(Indexer.BasicInfos);  -  Edit
  02:31:38.534    L102:     local success, result = pcall(require, ReplicatedStorage.__OthersModules.TopbarPlus.Icon);  -  Edit
  02:31:38.534    L195:     local success, result = pcall(require, SharedModules.UpdateModule.Systems.CardList);  -  Edit
  02:31:38.534    L216:                 require(SharedModules.ButtonsModule)[u31](nil, {  -  Edit
  02:31:38.534    L266:             require(SharedModules.ButtonsModule)[u34](nil, {  -  Edit
  02:31:38.534    L299:                 require(SharedModules.ButtonsModule)[u36](nil, {  -  Edit
  02:31:38.534    L975:             require(SharedModules.WarnModule).Warn({  -  Edit
  02:31:38.534    L1065:             require(SharedModules.WarnModule).Warn({  -  Edit
  02:31:38.534    L1390:             if RankInfo2 == "N" and (p153.Info.Name ~= "Monarch" and p153.Info.Name ~= "Dad Monarch") or (p153.Rank or 1) >= (require(Indexer.BalanceInfo).MaxSUpgrade or (1 / 0)) then  -  Edit
  02:31:38.534    L1422:         local success, result = pcall(require, SharedModules.UpdateModule.Systems.CardList);  -  Edit
  02:31:38.534    L1438:         local success, result = pcall(require, SharedModules.UpdateModule.Systems.CardList);  -  Edit
  02:31:38.535  OBJECT: ReplicatedStorage.SharedModules.Others.AssetsByPlace | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 16116  -  Edit
  02:31:38.535    L303:         RemoteEvent.OnServerEvent:Connect(OnFetch);  -  Edit
  02:31:38.536  OBJECT: ReplicatedStorage.SharedModules.Pets.PetClass | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 46577  -  Edit
  02:31:38.536    L15: local PetBillboardClass = require(SharedModules.Pets.PetBillboardClass);  -  Edit
  02:31:38.536    L16: local PetPosition = require(SharedModules.Pets.PetPosition);  -  Edit
  02:31:38.536    L17: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.536    L18: local PetsService = require(SharedModules.PetsService);  -  Edit
  02:31:38.536    L19: local WeaponsModule = require(SharedModules.WeaponsModule);  -  Edit
  02:31:38.536    L20: local GenericEffects = require(Effects.GenericEffects);  -  Edit
  02:31:38.536    L21: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:31:38.536    L22: local SkinsInfo = require(Indexer.SkinsInfo);  -  Edit
  02:31:38.536    L23: local ShadowStats = require(Indexer.ShadowStats);  -  Edit
  02:31:38.536    L24: local Passive = require(Indexer.SpectralForge).Passive;  -  Edit
  02:31:38.536    L25: local u1 = require(Indexer.SpectralForge).Soul or Passive;  -  Edit
  02:31:38.536    L26: local u2 = require(Indexer.SpectralForge).Eclipsed or u1;  -  Edit
  02:31:38.536    L163:         v32.RequiresNeck = false;  -  Edit
  02:31:38.536  OBJECT: ReplicatedStorage.SharedModules.Pets.PetBillboardClass | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8918  -  Edit
  02:31:38.536    L7: local ExtraFunctions = require(ReplicatedStorage.SharedModules.ExtraFunctions);  -  Edit
  02:31:38.536    L8: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:31:38.538  OBJECT: ReplicatedStorage.SharedModules.Pets.PetsController | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 63688  -  Edit
  02:31:38.538    L14: local PetsService = require(SharedModules.PetsService);  -  Edit
  02:31:38.538    L15: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.538    L16: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.538    L17: local PetClass = require(SharedModules.Pets.PetClass);  -  Edit
  02:31:38.538    L18: local PetPosition = require(SharedModules.Pets.PetPosition);  -  Edit
  02:31:38.538    L19: local TargetGate = require(SharedModules.Pets.TargetGate);  -  Edit
  02:31:38.538    L20: local UltSound = require(Effects.UltSound);  -  Edit
  02:31:38.538    L21: local GameSounds = require(SharedModules.Others.GameSounds);  -  Edit
  02:31:38.538    L22: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.538    L23: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.538    L24: local EnemyLocal = require(SharedModules.Enemies.EnemyLocal);  -  Edit
  02:31:38.539    L25: local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:31:38.539    L492:             local success, result = pcall(require, IsLocal);  -  Edit
  02:31:38.539    L2008:             require(Effects.UltAssets).Ensure("Ults", u283.Name);  -  Edit
  02:31:38.539    L2009:             require(u283)(Model, u285, u281);  -  Edit
  02:31:38.539    L2306: Players.PlayerAdded:Connect(WatchPlayer);  -  Edit
  02:31:38.541  OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyController | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 69051  -  Edit
  02:31:38.541    L11: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.541    L12: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.541    L13: local PetsService = require(SharedModules.PetsService);  -  Edit
  02:31:38.541    L14: local GenericEffects = require(Effects.GenericEffects);  -  Edit
  02:31:38.541    L15: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.541    L16: local BalanceInfo = require(ReplicatedStorage.Indexer.BalanceInfo);  -  Edit
  02:31:38.541    L17: local EnemyClass = require(SharedModules.Enemies.EnemyClass);  -  Edit
  02:31:38.541    L18: local EnemyLocal = require(SharedModules.Enemies.EnemyLocal);  -  Edit
  02:31:38.541    L19: local EnemyHealthBar = require(SharedModules.Enemies.EnemyHealthBar);  -  Edit
  02:31:38.541    L20: local EnemyInfo = require(ReplicatedStorage.Indexer.EnemyInfo);  -  Edit
  02:31:38.541    L21: local GameSounds = require(SharedModules.Others.GameSounds);  -  Edit
  02:31:38.541    L22: local v1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:31:38.541  OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyHealthBar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11617  -  Edit
  02:31:38.541    L8: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.541    L301:             u1 = u1 or require(ReplicatedStorage:WaitForChild("InfiniteMath", 5));  -  Edit
  02:31:38.542  OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyClass | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 37109  -  Edit
  02:31:38.542    L11: local EnemyHealthBar = require(SharedModules.Enemies.EnemyHealthBar);  -  Edit
  02:31:38.542    L12: local EnemyKits = require(SharedModules.Enemies.EnemyKits);  -  Edit
  02:31:38.542    L13: local EnemyLocal = require(SharedModules.Enemies.EnemyLocal);  -  Edit
  02:31:38.542    L14: local EnemyInfo = require(Indexer.EnemyInfo);  -  Edit
  02:31:38.542    L15: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:31:38.542    L197:         v38.RequiresNeck = false;  -  Edit
  02:31:38.543  OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyKits | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 16477  -  Edit
  02:31:38.543    L485: u7.Light = require(script.Parent.LightKit);  -  Edit
  02:31:38.543    L486: local GateKit = require(script.Parent.GateKit);  -  Edit
  02:31:38.544  OBJECT: ReplicatedStorage.SharedModules.Mounts.FlyingModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 15358  -  Edit
  02:31:38.544    L7: local ExtraFunctions = require(SharedModules:WaitForChild("ExtraFunctions"));  -  Edit
  02:31:38.544    L8: local Maid = require(SharedModules.Others.Maid);  -  Edit
  02:31:38.544    L9: local Rider = require(script.Parent.Rider);  -  Edit
  02:31:38.544    L10: local Collision = require(script.Parent.Collision);  -  Edit
  02:31:38.544    L11: local Flying = require(script.Parent.Config).Flying;  -  Edit
  02:31:38.544    L12: local Burst = require(script.Parent.Config).Burst;  -  Edit
  02:31:38.544    L13: local MountsInfo = require(ReplicatedStorage.Indexer.MountsInfo);  -  Edit
  02:31:38.544  OBJECT: ReplicatedStorage.SharedModules.Mounts.GroundModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 13909  -  Edit
  02:31:38.544    L8: local ExtraFunctions = require(SharedModules:WaitForChild("ExtraFunctions"));  -  Edit
  02:31:38.544    L9: local Maid = require(SharedModules.Others.Maid);  -  Edit
  02:31:38.544    L10: local Rider = require(script.Parent.Rider);  -  Edit
  02:31:38.545    L11: local Collision = require(script.Parent.Collision);  -  Edit
  02:31:38.545    L12: local Ground = require(script.Parent.Config).Ground;  -  Edit
  02:31:38.545    L13: local MountsInfo = require(ReplicatedStorage.Indexer.MountsInfo);  -  Edit
  02:31:38.545  OBJECT: ReplicatedStorage.SharedModules.Mounts.AquaticModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 32611  -  Edit
  02:31:38.545    L7: local ExtraFunctions = require(SharedModules:WaitForChild("ExtraFunctions"));  -  Edit
  02:31:38.545    L8: local Maid = require(SharedModules.Others.Maid);  -  Edit
  02:31:38.545    L9: local Aquatic = require(script.Parent.Config).Aquatic;  -  Edit
  02:31:38.545    L10: local Burst = require(script.Parent.Config).Burst;  -  Edit
  02:31:38.545    L14:     u1 = require(script.Parent.Rider);  -  Edit
  02:31:38.546    L19: local MountsInfo = require(ReplicatedStorage.Indexer.MountsInfo);  -  Edit
  02:31:38.546    L38:     local success, result = pcall(require, p5);  -  Edit
  02:31:38.546    L92:     task.spawn(require(Modules).Dismount, p14);  -  Edit
  02:31:38.546    L419:         local success, result = pcall(require, p85);  -  Edit
  02:31:38.546  OBJECT: ReplicatedStorage.SharedModules.Mounts.Rider | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10348  -  Edit
  02:31:38.546    L8: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.546    L9: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.546    L10: local KeyModule = require(SharedModules.Others.KeyModule);  -  Edit
  02:31:38.546    L11: local GenericEffects = require(ReplicatedStorage.Effects.GenericEffects);  -  Edit
  02:31:38.546    L12: local Config = require(script.Parent.Config);  -  Edit
  02:31:38.546    L13: local GameSounds = require(SharedModules.Others.GameSounds);  -  Edit
  02:31:38.546    L44:             PlayerScripts = require(PlayerScripts):GetControls();  -  Edit
  02:31:38.546    L169:                 PlayerScripts = require(PlayerScripts):GetControls();  -  Edit
  02:31:38.546  OBJECT: ReplicatedStorage.SharedModules.Mounts.Collision | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5407  -  Edit
  02:31:38.547    L3: local Collision = require(script.Parent.Config).Collision;  -  Edit
  02:31:38.547  OBJECT: ReplicatedStorage.SharedModules.GuildBase.Grid | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12557  -  Edit
  02:31:38.547    L4: local GuildBaseInfo = require(ReplicatedStorage.Indexer.GuildBaseInfo);  -  Edit
  02:31:38.547  OBJECT: ReplicatedStorage.SharedModules.GuildBase.Bonus | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4730  -  Edit
  02:31:38.547    L4: local GuildBaseInfo = require(ReplicatedStorage.Indexer.GuildBaseInfo);  -  Edit
  02:31:38.548  OBJECT: ReplicatedStorage.SharedModules.GuildBase.Rooms | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 33976  -  Edit
  02:31:38.548    L4: local GuildBaseInfo = require(ReplicatedStorage.Indexer.GuildBaseInfo);  -  Edit
  02:31:38.548    L5: local Grid = require(ReplicatedStorage.SharedModules.GuildBase.Grid);  -  Edit
  02:31:38.550  OBJECT: ReplicatedStorage.Effects.GenericEffects | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 59054  -  Edit
  02:31:38.550    L49: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.550    L50: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.550    L51: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.550    L52: local Maid = require(SharedModules.Others.Maid);  -  Edit
  02:31:38.550    L53: local CooldownModule = require(SharedModules.CooldownModule);  -  Edit
  02:31:38.550    L54: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.550    L1246:     local GuiFunctions2 = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.550    L1461:         require(SharedModules.WeaponsModule).ApplyVisual(PlayerFromCharacter);  -  Edit
  02:31:38.551  OBJECT: ReplicatedStorage.Effects.RocksModule | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 31343  -  Edit
  02:31:38.551    L13: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.551    L14: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.551    L15: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.551    L16: local u1 = require(__OthersModules.PartCache).new(Instance.new("Part"), 100, __Cache);  -  Edit
  02:31:38.552  OBJECT: ReplicatedStorage.Effects.UtilityEffects | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 41357  -  Edit
  02:31:38.552    L10: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.552    L11: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.552    L463:         u2 = require(ReplicatedStorage.__OthersModules.CameraShaker);  -  Edit
  02:31:38.552    L484:         u2 = require(ReplicatedStorage.__OthersModules.CameraShaker);  -  Edit
  02:31:38.552    L817:     local Maid = require(ReplicatedStorage.SharedModules.Others.Maid);  -  Edit
  02:31:38.552  OBJECT: ReplicatedStorage.Effects.Bezier | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 13625  -  Edit
  02:31:38.552    L313:         error("Bezier:CreateVector3Tween() requires an Instance or a table as the first argument!");  -  Edit
  02:31:38.552    L317:         error("Bezier:CreateVector3Tween() requires a TweenInfo object as the third argument!");  -  Edit
  02:31:38.552    L362:     error("Bezier:CreateVector3Tween() requires a matching property table with Vector3 or nil property names for the object as the second argument!");  -  Edit
  02:31:38.552    L371:         error("Bezier:CreateCFrameTween() requires an Instance or a table as the first argument!");  -  Edit
  02:31:38.552    L375:         error("Bezier:CreateCFrameTween() requires a TweenInfo object as the third argument!");  -  Edit
  02:31:38.552    L422:     error("Bezier:CreateCFrameTween() requires a matching property table with CFrame or nil property names for the object as the second argument!");  -  Edit
  02:31:38.552  OBJECT: ReplicatedStorage.Effects.DungeonEffects | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2595  -  Edit
  02:31:38.552    L13: require(Effects.UtilityEffects);  -  Edit
  02:31:38.552    L14: require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.552    L15: require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.553    L16: require(SharedModules.Others.Maid);  -  Edit
  02:31:38.553    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.553    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.553    L19: require(SharedModules.CooldownModule);  -  Edit
  02:31:38.553  OBJECT: ReplicatedStorage.Effects.StatueEffect | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2553  -  Edit
  02:31:38.553    L15: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.553    L16: require(Effects.RocksModule);  -  Edit
  02:31:38.553    L17: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.553    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.553    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.554  OBJECT: ReplicatedStorage.Effects.HallPower | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 43515  -  Edit
  02:31:38.554    L10: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.554    L27: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.554    L28: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.554    L29: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.554    L30: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.554    L1135:             local success, result = pcall(require, Effects.HallPowers[u192]);  -  Edit
  02:31:38.554    L1167:                 require(Effects.StatueMoves).Act(u196.Power);  -  Edit
  02:31:38.554  OBJECT: ReplicatedStorage.Effects.UltAssets | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3636  -  Edit
  02:31:38.554    L6: local BridgeNet2 = require(ReplicatedStorage.BridgeNet2);  -  Edit
  02:31:38.554    L7: local UltFolders = require(ReplicatedStorage.Effects.UltFolders);  -  Edit
  02:31:38.554    L8: local u1 = BridgeNet2.ReferenceBridge("ASSET_EVENT");  -  Edit
  02:31:38.555  OBJECT: ReplicatedStorage.Effects.UltKit | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 26398  -  Edit
  02:31:38.555    L12: local SkillKit = require(ReplicatedStorage.__OthersModules.SkillKit);  -  Edit
  02:31:38.555    L13: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.555    L14: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.555    L59:         local success, result = pcall(require, Indexer.PetsInfo);  -  Edit
  02:31:38.555    L199:     local v33 = require(Effects.UltAssets).Find(p31.folderName);  -  Edit
  02:31:38.555    L254:             return require(Effects.UltAssets).Get(u37.folderName);  -  Edit
  02:31:38.555    L321:             return require(Effects.UltAssets).Get(u47.folderName);  -  Edit
  02:31:38.555    L441:                     return require(Effects.UltAssets).Get(u67.folderName);  -  Edit
  02:31:38.555  OBJECT: ReplicatedStorage.Effects.HolyArtsKit | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11171  -  Edit
  02:31:38.555    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.556  OBJECT: ReplicatedStorage.Effects.ArchitectAura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 46740  -  Edit
  02:31:38.556    L5: local ClientData = require(ReplicatedStorage.SharedModules.ClientData);  -  Edit
  02:31:38.556    L1392:     Players.PlayerAdded:Connect(function(p178) -- Line: 475, Name: onPlayer  -  Edit
  02:31:38.558  OBJECT: ReplicatedStorage.Effects.TelegraphFX | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 62957  -  Edit
  02:31:38.558    L7: local DataAccess = require(ReplicatedStorage.SharedModules.DataAccess);  -  Edit
  02:31:38.558  OBJECT: ReplicatedStorage.Effects.UltSound | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 16876  -  Edit
  02:31:38.558    L7: local ExtraFunctions = require(ReplicatedStorage.SharedModules.ExtraFunctions);  -  Edit
  02:31:38.558    L8: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.559    L120:         local success, result = pcall(require, __OthersModules.SkillKit);  -  Edit
  02:31:38.559    L250:         local success, result = pcall(require, __OthersModules.SkillKit);  -  Edit
  02:31:38.559    L357:         local success, result = pcall(require, __OthersModules.SkillKit);  -  Edit
  02:31:38.560  OBJECT: ReplicatedStorage.Effects.BoatWake | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 32578  -  Edit
  02:31:38.560    L7: require(SharedModules:WaitForChild("ClientData"));  -  Edit
  02:31:38.560    L8: local Fit = require(script:WaitForChild("Fit"));  -  Edit
  02:31:38.560    L9: local Ribbons = require(script:WaitForChild("Ribbons"));  -  Edit
  02:31:38.560    L10: local MountsInfo = require(ReplicatedStorage:WaitForChild("Indexer"):WaitForChild("MountsInfo"));  -  Edit
  02:31:38.561  OBJECT: ReplicatedStorage.Effects.StatueAwake | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 27484  -  Edit
  02:31:38.561    L8: local Release = require(SharedModules.Release);  -  Edit
  02:31:38.561    L9: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.561    L838:                     require(LocalPlayer.PlayerScripts:WaitForChild("PlayerScripts"):WaitForChild("NewUI"):WaitForChild("Screens"):WaitForChild("Index"):WaitForChild("Shared")).Track(  -  Edit
  02:31:38.561  OBJECT: ReplicatedStorage.Effects.ApexAura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 17803  -  Edit
  02:31:38.561    L7: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.561    L8: local ApexVisual = require(ReplicatedStorage.Indexer.ApexVisual);  -  Edit
  02:31:38.561    L9: local Titles = require(ReplicatedStorage.Indexer.TitleInfo).Titles;  -  Edit
  02:31:38.561    L589:     local success, result = pcall(require, SharedModules.Others.GameSounds);  -  Edit
  02:31:38.562    L645:     Players.PlayerAdded:Connect(function(p92) -- Line: 488, Name: onPlayer  -  Edit
  02:31:38.562  OBJECT: ReplicatedStorage.Effects.AngelicKit | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 40071  -  Edit
  02:31:38.562    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.562    L109:         v15 = require(Effects.UltAssets).Find(p13.folderName) or nil;  -  Edit
  02:31:38.562    L144:             return require(Effects.UltAssets).Get(u16);  -  Edit
  02:31:38.562    L1456:         local success, result = pcall(require, Effects.RocksModule);  -  Edit
  02:31:38.563  OBJECT: ReplicatedStorage.Effects.VeteranAura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 26492  -  Edit
  02:31:38.563    L6: local ClientData = require(ReplicatedStorage.SharedModules.ClientData);  -  Edit
  02:31:38.563    L7: local VeteranVisual = require(ReplicatedStorage.Indexer.VeteranVisual);  -  Edit
  02:31:38.563    L927:     Players.PlayerAdded:Connect(function(p142) -- Line: 572, Name: onPlayer  -  Edit
  02:31:38.564  OBJECT: ReplicatedStorage.Effects.RankAura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30162  -  Edit
  02:31:38.564    L6: local ClientData = require(ReplicatedStorage.SharedModules.ClientData);  -  Edit
  02:31:38.564    L7: local RankVisual = require(ReplicatedStorage.Indexer.RankVisual);  -  Edit
  02:31:38.564    L1099:     Players.PlayerAdded:Connect(Track);  -  Edit
  02:31:38.564  OBJECT: ReplicatedStorage.Effects.Ults.Ace | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2878  -  Edit
  02:31:38.564    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ace");  -  Edit
  02:31:38.564    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.564    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.564    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.564    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.564    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.564  OBJECT: ReplicatedStorage.Effects.Ults.JinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7278  -  Edit
  02:31:38.564    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("JinWoo");  -  Edit
  02:31:38.564    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.564    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.564    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.564    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.564    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.564  OBJECT: ReplicatedStorage.Effects.Ults.Goku | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2605  -  Edit
  02:31:38.564    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kame");  -  Edit
  02:31:38.564    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.564    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.565    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.565    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.565    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.565  OBJECT: ReplicatedStorage.Effects.Ults.Freeza | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4706  -  Edit
  02:31:38.565    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Freeza");  -  Edit
  02:31:38.565    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.565    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.565    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.565    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.565    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.565  OBJECT: ReplicatedStorage.Effects.Ults.Mihalk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2792  -  Edit
  02:31:38.565    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mihalk");  -  Edit
  02:31:38.565    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.565    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.565    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.565    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.565    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.565  OBJECT: ReplicatedStorage.Effects.Ults.Igris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2606  -  Edit
  02:31:38.565    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Igris");  -  Edit
  02:31:38.565    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.565    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.565    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.565    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.565    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.565  OBJECT: ReplicatedStorage.Effects.Ults.Luffy | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6028  -  Edit
  02:31:38.565    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Luffy");  -  Edit
  02:31:38.565    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.565    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.565    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.565    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.565    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.566  OBJECT: ReplicatedStorage.Effects.Ults.JongIn | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5460  -  Edit
  02:31:38.566    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("JongIn");  -  Edit
  02:31:38.566    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.566    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.566    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.566    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.566    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.566  OBJECT: ReplicatedStorage.Effects.Ults.Kargalgan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7734  -  Edit
  02:31:38.566    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kargalgan");  -  Edit
  02:31:38.566    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.566    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.566    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.566    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.566    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.566    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.566  OBJECT: ReplicatedStorage.Effects.Ults.Andre | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2878  -  Edit
  02:31:38.566    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Andre");  -  Edit
  02:31:38.566    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.566    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.566    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.566    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.566    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.566  OBJECT: ReplicatedStorage.Effects.Ults.Dongsoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3484  -  Edit
  02:31:38.566    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Dongsoo");  -  Edit
  02:31:38.566    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.566    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.566    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.566    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.566    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.566  OBJECT: ReplicatedStorage.Effects.Ults.Gunhee | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2824  -  Edit
  02:31:38.566    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gunhee");  -  Edit
  02:31:38.567    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.567    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.567    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.567    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.567    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.567  OBJECT: ReplicatedStorage.Effects.Ults.Ulquiorra | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4775  -  Edit
  02:31:38.567    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ulquiorra");  -  Edit
  02:31:38.567    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.567    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.567    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.567    L17: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.567    L18: local LightningBolt = require(__OthersModules.LightningBolt);  -  Edit
  02:31:38.567    L19: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.567    L20: require(__OthersModules.PartCache);  -  Edit
  02:31:38.567  OBJECT: ReplicatedStorage.Effects.Ults.Renji | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2599  -  Edit
  02:31:38.567    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Renji");  -  Edit
  02:31:38.567    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.567    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.567    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.567    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.567    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.567  OBJECT: ReplicatedStorage.Effects.Ults.Kizaru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6654  -  Edit
  02:31:38.567    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kizaru");  -  Edit
  02:31:38.567    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.567    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.567    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.567    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.567    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.568  OBJECT: ReplicatedStorage.Effects.Ults.Luck | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5931  -  Edit
  02:31:38.568    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Luck");  -  Edit
  02:31:38.568    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.568    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.568    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.568    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.568    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.568  OBJECT: ReplicatedStorage.Effects.Ults.Noelle | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8579  -  Edit
  02:31:38.568    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Noelle");  -  Edit
  02:31:38.568    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.568    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.568    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.568    L17: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.568    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.568    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.568  OBJECT: ReplicatedStorage.Effects.Ults.Yuno | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3058  -  Edit
  02:31:38.568    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yuno");  -  Edit
  02:31:38.568    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.568    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.568    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.568    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.568    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.568  OBJECT: ReplicatedStorage.Effects.Ults.Power | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2274  -  Edit
  02:31:38.568    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Power");  -  Edit
  02:31:38.568    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.568    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.569    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.569    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.569    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.569    L19: require(Effects.Ults.Aki);  -  Edit
  02:31:38.569    L20: require(Effects.Ults.Angel);  -  Edit
  02:31:38.569  OBJECT: ReplicatedStorage.Effects.Ults.Genos | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2871  -  Edit
  02:31:38.569    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Genos");  -  Edit
  02:31:38.569    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.569    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.569    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.569    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.569    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.569  OBJECT: ReplicatedStorage.Effects.Ults.Kame | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2605  -  Edit
  02:31:38.569    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kame");  -  Edit
  02:31:38.569    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.569    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.569    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.569    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.569    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.569  OBJECT: ReplicatedStorage.Effects.Ults.Piccolo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2582  -  Edit
  02:31:38.569    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Piccolo");  -  Edit
  02:31:38.569    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.569    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.569    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.569    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.569    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.569  OBJECT: ReplicatedStorage.Effects.Ults.Pitou | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3417  -  Edit
  02:31:38.569    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Pitou");  -  Edit
  02:31:38.569    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.569    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.569    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.569    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.569    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.569  OBJECT: ReplicatedStorage.Effects.Ults.Sakura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3330  -  Edit
  02:31:38.570    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Sakura");  -  Edit
  02:31:38.570    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.570    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.570    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.570    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.570    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.570  OBJECT: ReplicatedStorage.Effects.Ults.Arlong | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1483  -  Edit
  02:31:38.570    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Arlong");  -  Edit
  02:31:38.570    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.570    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.570    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.570    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.570    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.570  OBJECT: ReplicatedStorage.Effects.Ults.Itachi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1600  -  Edit
  02:31:38.570    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Itachi");  -  Edit
  02:31:38.570    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.570    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.570    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.570    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.570    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.570  OBJECT: ReplicatedStorage.Effects.Ults.Byakuya | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1365  -  Edit
  02:31:38.570    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Byakuya");  -  Edit
  02:31:38.570    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.570    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.570    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.570    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.570    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.570  OBJECT: ReplicatedStorage.Effects.Ults.Enel | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2145  -  Edit
  02:31:38.570    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Enel");  -  Edit
  02:31:38.570    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.570    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.570    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.570    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.570    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.570  OBJECT: ReplicatedStorage.Effects.Ults.Jolyne | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6284  -  Edit
  02:31:38.571    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Jolyne");  -  Edit
  02:31:38.571    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.571    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.571    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.571    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.571    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.571    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.571  OBJECT: ReplicatedStorage.Effects.Ults.Josuke | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9407  -  Edit
  02:31:38.571    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Josuke");  -  Edit
  02:31:38.571    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.571    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.571    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.571    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.571    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.571    L19: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.571  OBJECT: ReplicatedStorage.Effects.Ults.Angel | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2011  -  Edit
  02:31:38.571    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Angel");  -  Edit
  02:31:38.571    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.571    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.571    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.571    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.571    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.571  OBJECT: ReplicatedStorage.Effects.Ults.Aki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2099  -  Edit
  02:31:38.571    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Aki");  -  Edit
  02:31:38.571    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.571    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.571    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.571    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.571    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.571  OBJECT: ReplicatedStorage.Effects.Ults.Reze | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2261  -  Edit
  02:31:38.571    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Reze");  -  Edit
  02:31:38.571    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.571    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.571    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.571    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.571    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.572  OBJECT: ReplicatedStorage.Effects.Ults.Jotaro | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6009  -  Edit
  02:31:38.572    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Jotaro");  -  Edit
  02:31:38.572    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.572    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.572    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.572    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.572    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.572    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.572  OBJECT: ReplicatedStorage.Effects.Ults.Dio | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8898  -  Edit
  02:31:38.572    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Dio");  -  Edit
  02:31:38.572    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.572    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.572    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.572    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.572    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.572  OBJECT: ReplicatedStorage.Effects.Ults.DioOverHeaven | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2477  -  Edit
  02:31:38.572    L12: require(ReplicatedStorage.Effects.UltAssets).Ref("Reze");  -  Edit
  02:31:38.572    L14: require(Effects.UtilityEffects);  -  Edit
  02:31:38.572    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.572    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.572    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.572    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.572  OBJECT: ReplicatedStorage.Effects.Ults.Pucci | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8950  -  Edit
  02:31:38.572    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Pucci");  -  Edit
  02:31:38.572    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.572    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.572    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.572    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.573    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.573    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.573  OBJECT: ReplicatedStorage.Effects.Ults.Diavolo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6473  -  Edit
  02:31:38.573    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Diavolo");  -  Edit
  02:31:38.573    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.573    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.573    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.573    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.573    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.573    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.573  OBJECT: ReplicatedStorage.Effects.Ults.Orochimaru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2832  -  Edit
  02:31:38.573    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Orochimaru");  -  Edit
  02:31:38.573    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.573    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.573    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.573    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.573    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.573  OBJECT: ReplicatedStorage.Effects.Ults.Pain | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5715  -  Edit
  02:31:38.573    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Pain");  -  Edit
  02:31:38.573    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.573    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.573    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.573    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.573    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.573  OBJECT: ReplicatedStorage.Effects.Ults.Madara | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7845  -  Edit
  02:31:38.573    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Madara");  -  Edit
  02:31:38.573    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.573    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.573    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.574    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.574    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.574  OBJECT: ReplicatedStorage.Effects.Ults.Naruto | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4687  -  Edit
  02:31:38.574    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Naruto");  -  Edit
  02:31:38.574    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.574    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.574    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.574    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.574    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.574  OBJECT: ReplicatedStorage.Effects.Ults.Baek | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2929  -  Edit
  02:31:38.574    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baek");  -  Edit
  02:31:38.574    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.574    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.574    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.574    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.574    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.574  OBJECT: ReplicatedStorage.Effects.Ults.Uryu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8494  -  Edit
  02:31:38.574    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Uryu");  -  Edit
  02:31:38.574    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.574    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.574    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.574    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.574    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.574  OBJECT: ReplicatedStorage.Effects.Ults.RedAnt | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3005  -  Edit
  02:31:38.574    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("RedAnt");  -  Edit
  02:31:38.574    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.574    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.574    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.574    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.574    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.574  OBJECT: ReplicatedStorage.Effects.Ults.AntQueen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3338  -  Edit
  02:31:38.575    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("AntQueen");  -  Edit
  02:31:38.575    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.575    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.575    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.575    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.575    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.575  OBJECT: ReplicatedStorage.Effects.Ults.Beru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14734  -  Edit
  02:31:38.575    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Beru");  -  Edit
  02:31:38.575    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.575    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.575    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.575    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.575    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.575  OBJECT: ReplicatedStorage.Effects.Ults.Julius | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6906  -  Edit
  02:31:38.575    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Julius");  -  Edit
  02:31:38.575    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.575    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.575    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.575    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.575    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.576  OBJECT: ReplicatedStorage.Effects.Ults.Denji | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5074  -  Edit
  02:31:38.576    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Denji");  -  Edit
  02:31:38.576    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.576    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.576    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.576    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.576    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.576  OBJECT: ReplicatedStorage.Effects.Ults.Cell | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2228  -  Edit
  02:31:38.576    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Cell");  -  Edit
  02:31:38.576    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.576    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.576    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.576    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.576    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.576  OBJECT: ReplicatedStorage.Effects.Ults.Esil | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2258  -  Edit
  02:31:38.576    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Esil");  -  Edit
  02:31:38.576    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.576    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.576    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.576    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.576    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.576  OBJECT: ReplicatedStorage.Effects.Ults.Metus | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2520  -  Edit
  02:31:38.576    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Metus");  -  Edit
  02:31:38.576    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.576    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.576    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.576    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.576    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.577  OBJECT: ReplicatedStorage.Effects.Ults.Vulcan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2042  -  Edit
  02:31:38.577    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Vulcan");  -  Edit
  02:31:38.577    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.577    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.577    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.577    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.577    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.577  OBJECT: ReplicatedStorage.Effects.Ults.Baran | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2886  -  Edit
  02:31:38.577    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baram");  -  Edit
  02:31:38.577    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.577    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.577    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.577    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.577    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.577  OBJECT: ReplicatedStorage.Effects.Ults.Tornado | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3723  -  Edit
  02:31:38.577    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Tornado");  -  Edit
  02:31:38.577    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.577    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.577    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.577    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.577    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.577  OBJECT: ReplicatedStorage.Effects.Ults.Saitama | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3455  -  Edit
  02:31:38.577    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Saitama");  -  Edit
  02:31:38.577    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.577    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.577    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.578    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.578    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.578  OBJECT: ReplicatedStorage.Effects.Ults.Mumem | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4367  -  Edit
  02:31:38.578    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mumem");  -  Edit
  02:31:38.578    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.578    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.578    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.578    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.578    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.578  OBJECT: ReplicatedStorage.Effects.Ults.Tank | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3333  -  Edit
  02:31:38.578    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Tank");  -  Edit
  02:31:38.578    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.578    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.578    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.578    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.578    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.578  OBJECT: ReplicatedStorage.Effects.Ults.Baraka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4032  -  Edit
  02:31:38.578    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baraka");  -  Edit
  02:31:38.578    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.578    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.578    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.578    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.578    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.578  OBJECT: ReplicatedStorage.Effects.Ults.Elf2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6895  -  Edit
  02:31:38.578    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Elf2");  -  Edit
  02:31:38.579    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.579    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.579    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.579    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.579    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.579  OBJECT: ReplicatedStorage.Effects.Ults.Elf1 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1377  -  Edit
  02:31:38.579    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Elf1");  -  Edit
  02:31:38.579    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.579    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.579    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.579    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.579    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.579  OBJECT: ReplicatedStorage.Effects.Ults.Sillad | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4345  -  Edit
  02:31:38.579    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Sillad");  -  Edit
  02:31:38.579    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.579    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.579    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.579    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.579    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.579  OBJECT: ReplicatedStorage.Effects.Ults.Aira | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4048  -  Edit
  02:31:38.579    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Aira");  -  Edit
  02:31:38.579    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.579    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.579    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.579    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.579    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.579  OBJECT: ReplicatedStorage.Effects.Ults.Mantis | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2225  -  Edit
  02:31:38.579    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mantis");  -  Edit
  02:31:38.579    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.580    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.580    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.580    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.580    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.580  OBJECT: ReplicatedStorage.Effects.Ults.Momo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2187  -  Edit
  02:31:38.580    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Momo");  -  Edit
  02:31:38.580    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.580    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.580    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.580    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.580    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.580  OBJECT: ReplicatedStorage.Effects.Ults.Okarun | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2228  -  Edit
  02:31:38.580    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Okarun");  -  Edit
  02:31:38.580    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.580    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.580    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.580    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.580    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.580  OBJECT: ReplicatedStorage.Effects.Ults.Christopher | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2582  -  Edit
  02:31:38.580    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Christopher");  -  Edit
  02:31:38.580    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.580    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.580    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.580    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.580    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.580  OBJECT: ReplicatedStorage.Effects.Ults.Chae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2540  -  Edit
  02:31:38.580    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Chae");  -  Edit
  02:31:38.580    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.580    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.580    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.580    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.580    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.580  OBJECT: ReplicatedStorage.Effects.Ults.Yuri | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1608  -  Edit
  02:31:38.580    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yuri");  -  Edit
  02:31:38.580    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.580    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.580    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.581    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.581    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.581  OBJECT: ReplicatedStorage.Effects.Ults.Lennart | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3717  -  Edit
  02:31:38.581    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Lennard");  -  Edit
  02:31:38.581    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.581    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.581    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.581    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.581    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.581  OBJECT: ReplicatedStorage.Effects.Ults.Asta | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3242  -  Edit
  02:31:38.581    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Asta");  -  Edit
  02:31:38.581    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.581    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.581    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.581    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.581    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.581  OBJECT: ReplicatedStorage.Effects.Ults.Garou | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3284  -  Edit
  02:31:38.581    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Garou");  -  Edit
  02:31:38.581    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.581    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.581    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.581    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.581    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.581  OBJECT: ReplicatedStorage.Effects.Ults.Goto | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12665  -  Edit
  02:31:38.581    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Goto");  -  Edit
  02:31:38.581    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.581    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.581    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.581    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.582    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.582  OBJECT: ReplicatedStorage.Effects.Ults.Hwan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3083  -  Edit
  02:31:38.582    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Hwan");  -  Edit
  02:31:38.582    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.582    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.582    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.582    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.582    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.582  OBJECT: ReplicatedStorage.Effects.Ults.Aizen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3139  -  Edit
  02:31:38.582    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Aizen");  -  Edit
  02:31:38.582    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.582    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.582    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.582    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.582    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.582  OBJECT: ReplicatedStorage.Effects.Ults.Makima | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1390  -  Edit
  02:31:38.582    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Makima");  -  Edit
  02:31:38.582    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.582    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.582    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.582    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.582    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.582  OBJECT: ReplicatedStorage.Effects.Ults.Serpo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2357  -  Edit
  02:31:38.582    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Serpo");  -  Edit
  02:31:38.582    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.582    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.582    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.582    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.582    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.582  OBJECT: ReplicatedStorage.Effects.Ults.Alice | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4389  -  Edit
  02:31:38.582    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Alice");  -  Edit
  02:31:38.582    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.582    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.582    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.582    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.583    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.583  OBJECT: ReplicatedStorage.Effects.Ults.Hisoka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3035  -  Edit
  02:31:38.583    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Hisoka");  -  Edit
  02:31:38.583    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.583    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.583    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.583    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.583    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.583  OBJECT: ReplicatedStorage.Effects.Ults.Gon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2224  -  Edit
  02:31:38.583    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gon");  -  Edit
  02:31:38.583    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.583    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.583    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.583    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.583    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.583  OBJECT: ReplicatedStorage.Effects.Ults.Killua | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2426  -  Edit
  02:31:38.583    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Killua");  -  Edit
  02:31:38.583    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.583    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.583    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.583    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.583    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.583  OBJECT: ReplicatedStorage.Effects.Ults.Meruem | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2970  -  Edit
  02:31:38.583    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Meruem");  -  Edit
  02:31:38.583    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.583    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.583    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.583    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.583    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.583  OBJECT: ReplicatedStorage.Effects.Ults.Shuna | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1540  -  Edit
  02:31:38.583    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Shuna");  -  Edit
  02:31:38.583    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.583    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.583    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.583    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.583    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.584  OBJECT: ReplicatedStorage.Effects.Ults.Shion | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3318  -  Edit
  02:31:38.584    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Shion");  -  Edit
  02:31:38.584    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.584    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.584    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.584    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.584    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.584  OBJECT: ReplicatedStorage.Effects.Ults.Benimaru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3364  -  Edit
  02:31:38.584    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Benimaru");  -  Edit
  02:31:38.584    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.584    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.584    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.584    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.584    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.584  OBJECT: ReplicatedStorage.Effects.Ults.Diablo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1947  -  Edit
  02:31:38.584    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Diablo");  -  Edit
  02:31:38.584    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.584    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.584    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.584    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.584    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.584  OBJECT: ReplicatedStorage.Effects.Ults.Rimuru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4585  -  Edit
  02:31:38.584    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Rimuru");  -  Edit
  02:31:38.584    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.584    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.584    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.584    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.584    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.584  OBJECT: ReplicatedStorage.Effects.Ults.SummerJinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7284  -  Edit
  02:31:38.584    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("SummerJinWoo");  -  Edit
  02:31:38.584    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.584    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.584    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.584    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.584    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.585  OBJECT: ReplicatedStorage.Effects.Ults.SummerChae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2546  -  Edit
  02:31:38.585    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("SummerChae");  -  Edit
  02:31:38.585    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.585    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.585    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.585    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.585    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.585  OBJECT: ReplicatedStorage.Effects.Ults.SummerBeru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14740  -  Edit
  02:31:38.585    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("SummerBeru");  -  Edit
  02:31:38.585    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.585    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.585    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.585    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.585    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.585  OBJECT: ReplicatedStorage.Effects.Ults.SummerIgris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2612  -  Edit
  02:31:38.585    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("SummerIgris");  -  Edit
  02:31:38.585    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.585    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.585    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.585    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.585    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.585  OBJECT: ReplicatedStorage.Effects.Ults.SummerTusk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7735  -  Edit
  02:31:38.585    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("SummerTusk");  -  Edit
  02:31:38.585    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.585    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.585    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.585    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.585    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.585    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.586  OBJECT: ReplicatedStorage.Effects.Ults.SummerIron | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3339  -  Edit
  02:31:38.586    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("SummerIron");  -  Edit
  02:31:38.586    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.586    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.586    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.586    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.586    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.586  OBJECT: ReplicatedStorage.Effects.Ults.Yuta | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4463  -  Edit
  02:31:38.586    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yuta");  -  Edit
  02:31:38.586    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.586    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.586    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.586    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.586    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.586  OBJECT: ReplicatedStorage.Effects.Ults.MeiMei | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2023  -  Edit
  02:31:38.586    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("MeiMei");  -  Edit
  02:31:38.586    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.586    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.586    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.586    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.586    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.586  OBJECT: ReplicatedStorage.Effects.Ults.Jugo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2847  -  Edit
  02:31:38.586    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Jugo");  -  Edit
  02:31:38.586    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.586    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.586    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.586    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.586    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.586  OBJECT: ReplicatedStorage.Effects.Ults.Megumi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2293  -  Edit
  02:31:38.586    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Megumi");  -  Edit
  02:31:38.586    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.586    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.586    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.586    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.586    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.587  OBJECT: ReplicatedStorage.Effects.Ults.Nanami | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2176  -  Edit
  02:31:38.587    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Nanami");  -  Edit
  02:31:38.587    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.587    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.587    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.587    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.587    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.587  OBJECT: ReplicatedStorage.Effects.Ults.Giyu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1423  -  Edit
  02:31:38.587    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Giyu");  -  Edit
  02:31:38.587    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.587    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.587    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.587    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.587    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.587  OBJECT: ReplicatedStorage.Effects.Ults.Zenitsu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8385  -  Edit
  02:31:38.587    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Zenitsu");  -  Edit
  02:31:38.587    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.587    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.587    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.587    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.587    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.587  OBJECT: ReplicatedStorage.Effects.Ults.Rengoku | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2235  -  Edit
  02:31:38.587    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Rengoku");  -  Edit
  02:31:38.587    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.587    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.587    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.587    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.587    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.587  OBJECT: ReplicatedStorage.Effects.Ults.Inosuke | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2058  -  Edit
  02:31:38.587    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Inosuke");  -  Edit
  02:31:38.587    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.588    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.588    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.588    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.588    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.588  OBJECT: ReplicatedStorage.Effects.Ults.Tanjiro | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3568  -  Edit
  02:31:38.588    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Tanjiro");  -  Edit
  02:31:38.588    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.588    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.588    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.588    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.588    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.588  OBJECT: ReplicatedStorage.Effects.Ults.Kafka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4424  -  Edit
  02:31:38.588    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kafka");  -  Edit
  02:31:38.588    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.588    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.588    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.588    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.588    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.588  OBJECT: ReplicatedStorage.Effects.Ults.Soshiro | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2434  -  Edit
  02:31:38.588    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Soshiro");  -  Edit
  02:31:38.588    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.588    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.588    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.588    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.588    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.588  OBJECT: ReplicatedStorage.Effects.Ults.Kikoru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1859  -  Edit
  02:31:38.588    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kikoru");  -  Edit
  02:31:38.588    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.588    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.588    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.588    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.588    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.588  OBJECT: ReplicatedStorage.Effects.Ults.Reno | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7048  -  Edit
  02:31:38.589    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Reno");  -  Edit
  02:31:38.589    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.589    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.589    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.589    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.589    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.589  OBJECT: ReplicatedStorage.Effects.Ults.Ashiro | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3940  -  Edit
  02:31:38.589    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ashiro");  -  Edit
  02:31:38.589    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.589    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.589    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.589    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.589    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.589  OBJECT: ReplicatedStorage.Effects.Ults.HomemLobo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2105  -  Edit
  02:31:38.589    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("WereWolf");  -  Edit
  02:31:38.589    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.589    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.589    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.589    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.589    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.589  OBJECT: ReplicatedStorage.Effects.Ults.Keran | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2857  -  Edit
  02:31:38.589    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Keran");  -  Edit
  02:31:38.589    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.589    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.589    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.589    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.589    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.589  OBJECT: ReplicatedStorage.Effects.Ults.WareWolf | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1998  -  Edit
  02:31:38.589    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HomemLobo");  -  Edit
  02:31:38.589    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.589    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.589    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.589    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.589    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.590  OBJECT: ReplicatedStorage.Effects.Ults.Boros | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3174  -  Edit
  02:31:38.590    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Boros");  -  Edit
  02:31:38.590    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.590    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.590    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.590    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.590    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.590  OBJECT: ReplicatedStorage.Effects.Ults.Eren | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7248  -  Edit
  02:31:38.590    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Eren");  -  Edit
  02:31:38.590    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.590    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.590    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.590    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.590    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.590  OBJECT: ReplicatedStorage.Effects.Ults.Erwin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2191  -  Edit
  02:31:38.590    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Erwin");  -  Edit
  02:31:38.590    L14: require(Effects.UtilityEffects);  -  Edit
  02:31:38.590    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.590    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.590    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.590    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.590  OBJECT: ReplicatedStorage.Effects.Ults.Armin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3335  -  Edit
  02:31:38.590    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Armin");  -  Edit
  02:31:38.590    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.590    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.590    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.590    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.590    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.590  OBJECT: ReplicatedStorage.Effects.Ults.Levi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1614  -  Edit
  02:31:38.590    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Levi");  -  Edit
  02:31:38.590    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.591    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.591    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.591    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.591    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.591  OBJECT: ReplicatedStorage.Effects.Ults.Mikasa | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3561  -  Edit
  02:31:38.591    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mikasa");  -  Edit
  02:31:38.591    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.591    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.591    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.591    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.591    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.591  OBJECT: ReplicatedStorage.Effects.Ults.ATitan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7248  -  Edit
  02:31:38.591    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Eren");  -  Edit
  02:31:38.591    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.591    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.591    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.591    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.591    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.591  OBJECT: ReplicatedStorage.Effects.Ults.ACollosal | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3335  -  Edit
  02:31:38.591    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Armin");  -  Edit
  02:31:38.591    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.591    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.591    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.591    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.591    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.591  OBJECT: ReplicatedStorage.Effects.Ults.ABeast | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5978  -  Edit
  02:31:38.591    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("ABeast");  -  Edit
  02:31:38.591    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.591    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.592    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.592    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.592    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.592  OBJECT: ReplicatedStorage.Effects.Ults.Stark | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3504  -  Edit
  02:31:38.592    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Stark");  -  Edit
  02:31:38.592    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.592    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.592    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.592    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.592    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.592  OBJECT: ReplicatedStorage.Effects.Ults.Fern | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5045  -  Edit
  02:31:38.592    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Fern");  -  Edit
  02:31:38.592    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.592    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.592    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.592    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.592    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.592  OBJECT: ReplicatedStorage.Effects.Ults.Ubel | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3101  -  Edit
  02:31:38.592    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ubel");  -  Edit
  02:31:38.592    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.592    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.592    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.592    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.592    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.592  OBJECT: ReplicatedStorage.Effects.Ults.Himmel | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3423  -  Edit
  02:31:38.592    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Himmel");  -  Edit
  02:31:38.592    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.592    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.592    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.592    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.592    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.593  OBJECT: ReplicatedStorage.Effects.Ults.Frieren | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5336  -  Edit
  02:31:38.593    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Frieren");  -  Edit
  02:31:38.593    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.593    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.593    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.593    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.593    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.593  OBJECT: ReplicatedStorage.Effects.Ults.StoneFern | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5045  -  Edit
  02:31:38.593    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Fern");  -  Edit
  02:31:38.593    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.593    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.593    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.593    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.593    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.593  OBJECT: ReplicatedStorage.Effects.Ults.StoneFrieren | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5336  -  Edit
  02:31:38.593    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Frieren");  -  Edit
  02:31:38.593    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.593    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.593    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.593    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.593    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.593  OBJECT: ReplicatedStorage.Effects.Ults.StoneStark | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3504  -  Edit
  02:31:38.593    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Stark");  -  Edit
  02:31:38.593    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.593    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.593    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.593    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.593    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.594  OBJECT: ReplicatedStorage.Effects.Ults.Raphtalia | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4764  -  Edit
  02:31:38.594    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Raphtalia");  -  Edit
  02:31:38.594    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.594    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.594    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.594    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.594    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.594  OBJECT: ReplicatedStorage.Effects.Ults.Motoyasu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4176  -  Edit
  02:31:38.594    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Motoyasu");  -  Edit
  02:31:38.594    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.594    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.594    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.594    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.594    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.594  OBJECT: ReplicatedStorage.Effects.Ults.Naofumi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3048  -  Edit
  02:31:38.594    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Naofumi");  -  Edit
  02:31:38.594    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.594    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.594    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.594    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.594    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.594  OBJECT: ReplicatedStorage.Effects.Ults.Melty | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3524  -  Edit
  02:31:38.594    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Melty");  -  Edit
  02:31:38.594    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.594    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.594    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.594    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.594    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.594    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.594  OBJECT: ReplicatedStorage.Effects.Ults.Filo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1994  -  Edit
  02:31:38.594    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Filo");  -  Edit
  02:31:38.594    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.594    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.594    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.594    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.594    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.594  OBJECT: ReplicatedStorage.Effects.Ults.Akaza | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2244  -  Edit
  02:31:38.595    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Akaza");  -  Edit
  02:31:38.595    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.595    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.595    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.595    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.595    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.595  OBJECT: ReplicatedStorage.Effects.Ults.Kokushibo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1502  -  Edit
  02:31:38.595    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kokushibo");  -  Edit
  02:31:38.595    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.595    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.595    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.595    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.595    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.595  OBJECT: ReplicatedStorage.Effects.Ults.Doma | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4149  -  Edit
  02:31:38.595    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Doma");  -  Edit
  02:31:38.595    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.595    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.595    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.595    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.595    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.595  OBJECT: ReplicatedStorage.Effects.Ults.Yoriichi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2284  -  Edit
  02:31:38.595    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yoriichi");  -  Edit
  02:31:38.595    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.595    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.595    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.595    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.595    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.595  OBJECT: ReplicatedStorage.Effects.Ults.Shinobu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2350  -  Edit
  02:31:38.595    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Shinobu");  -  Edit
  02:31:38.595    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.595    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.595    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.595    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.595    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.595  OBJECT: ReplicatedStorage.Effects.Ults.Uzui | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2004  -  Edit
  02:31:38.595    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Uzui");  -  Edit
  02:31:38.595    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.596    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.596    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.596    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.596    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.596  OBJECT: ReplicatedStorage.Effects.Ults.RatGod | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1712  -  Edit
  02:31:38.596    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("RatGod");  -  Edit
  02:31:38.596    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.596    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.596    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.596    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.596    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.596  OBJECT: ReplicatedStorage.Effects.Ults.Touka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4271  -  Edit
  02:31:38.596    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Touka");  -  Edit
  02:31:38.596    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.596    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.596    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.596    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.596    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.596  OBJECT: ReplicatedStorage.Effects.Ults.RenjiT | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2824  -  Edit
  02:31:38.596    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("RenjiT");  -  Edit
  02:31:38.596    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.596    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.596    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.596    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.596    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.596  OBJECT: ReplicatedStorage.Effects.Ults.Arima | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4771  -  Edit
  02:31:38.596    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Arima");  -  Edit
  02:31:38.596    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.596    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.596    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.596    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.596    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.596  OBJECT: ReplicatedStorage.Effects.Ults.Joozu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3423  -  Edit
  02:31:38.596    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Joozu");  -  Edit
  02:31:38.596    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.597    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.597    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.597    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.597    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.597  OBJECT: ReplicatedStorage.Effects.Ults.Kaneki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3627  -  Edit
  02:31:38.597    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kaneki");  -  Edit
  02:31:38.597    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.597    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.597    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.597    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.597    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.597  OBJECT: ReplicatedStorage.Effects.Ults.Beerus | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4804  -  Edit
  02:31:38.597    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Beerus");  -  Edit
  02:31:38.597    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.597    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.597    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.597    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.597    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.597  OBJECT: ReplicatedStorage.Effects.Ults.Rize | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3625  -  Edit
  02:31:38.597    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Rize");  -  Edit
  02:31:38.597    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.597    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.597    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.597    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.597    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.597  OBJECT: ReplicatedStorage.Effects.Ults.KanekiRe | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3629  -  Edit
  02:31:38.597    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("KanekiRe");  -  Edit
  02:31:38.597    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.597    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.597    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.597    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.597    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.597  OBJECT: ReplicatedStorage.Effects.Ults.Amon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3421  -  Edit
  02:31:38.598    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Amon");  -  Edit
  02:31:38.598    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.598    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.598    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.598    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.598    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.598  OBJECT: ReplicatedStorage.Effects.Ults.Cid | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2700  -  Edit
  02:31:38.598    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Cid");  -  Edit
  02:31:38.598    L14: require(Effects.UtilityEffects);  -  Edit
  02:31:38.598    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.598    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.598    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.598    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.598  OBJECT: ReplicatedStorage.Effects.Ults.Alpha | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4409  -  Edit
  02:31:38.598    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Alpha");  -  Edit
  02:31:38.598    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.598    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.598    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.598    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.598    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.598  OBJECT: ReplicatedStorage.Effects.Ults.Beta | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2575  -  Edit
  02:31:38.598    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Beta");  -  Edit
  02:31:38.598    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.598    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.598    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.598    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.598    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.598  OBJECT: ReplicatedStorage.Effects.Ults.Gamma | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1851  -  Edit
  02:31:38.598    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gamma");  -  Edit
  02:31:38.598    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.598    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.598    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.598    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.598    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.598  OBJECT: ReplicatedStorage.Effects.Ults.Delta | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2187  -  Edit
  02:31:38.598    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Delta");  -  Edit
  02:31:38.598    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.598    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.599    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.599    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.599    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.599  OBJECT: ReplicatedStorage.Effects.Ults.Yhwach | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5504  -  Edit
  02:31:38.599    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yhwach");  -  Edit
  02:31:38.599    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.599    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.599    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.599    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.599    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.599  OBJECT: ReplicatedStorage.Effects.Ults.HLGunhee | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5555  -  Edit
  02:31:38.599    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLGunhee");  -  Edit
  02:31:38.599    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.599    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.599    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.599    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.599    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.599  OBJECT: ReplicatedStorage.Effects.Ults.HLBeru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3035  -  Edit
  02:31:38.599    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLBeru");  -  Edit
  02:31:38.599    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.599    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.599    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.599    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.599    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.599  OBJECT: ReplicatedStorage.Effects.Ults.HLGhost | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1611  -  Edit
  02:31:38.599    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLGhost");  -  Edit
  02:31:38.599    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.599    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.599    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.599    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.599    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.599  OBJECT: ReplicatedStorage.Effects.Ults.HLScare | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2023  -  Edit
  02:31:38.599    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLPump");  -  Edit
  02:31:38.600    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.600    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.600    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.600    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.600    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.600  OBJECT: ReplicatedStorage.Effects.Ults.HLPump | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3331  -  Edit
  02:31:38.600    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLScare");  -  Edit
  02:31:38.600    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.600    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.600    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.600    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.600    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.600  OBJECT: ReplicatedStorage.Effects.Ults.HLIgris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3603  -  Edit
  02:31:38.600    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLIgris");  -  Edit
  02:31:38.600    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.600    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.600    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.600    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.600    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.600  OBJECT: ReplicatedStorage.Effects.Ults.HLAndre | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3496  -  Edit
  02:31:38.600    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLAndre");  -  Edit
  02:31:38.600    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.600    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.600    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.600    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.600    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.600  OBJECT: ReplicatedStorage.Effects.Ults.Liu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1549  -  Edit
  02:31:38.600    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Liu");  -  Edit
  02:31:38.600    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.600    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.600    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.600    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.600    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.600  OBJECT: ReplicatedStorage.Effects.Ults.Atsushi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2007  -  Edit
  02:31:38.600    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Atsushi");  -  Edit
  02:31:38.600    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.600    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.601    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.601    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.601    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.601  OBJECT: ReplicatedStorage.Effects.Ults.Kei | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3719  -  Edit
  02:31:38.601    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kei");  -  Edit
  02:31:38.601    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.601    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.601    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.601    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.601    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.601  OBJECT: ReplicatedStorage.Effects.Ults.Akari | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1482  -  Edit
  02:31:38.601    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Akari");  -  Edit
  02:31:38.601    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.601    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.601    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.601    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.601    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.601  OBJECT: ReplicatedStorage.Effects.Ults.Ippei | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1603  -  Edit
  02:31:38.601    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ippei");  -  Edit
  02:31:38.601    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.601    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.601    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.601    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.601    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.601  OBJECT: ReplicatedStorage.Effects.Ults.HLJinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2455  -  Edit
  02:31:38.601    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLJinWoo");  -  Edit
  02:31:38.601    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.601    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.601    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.601    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.601    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.601  OBJECT: ReplicatedStorage.Effects.Ults.HLChae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2301  -  Edit
  02:31:38.602    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLChae");  -  Edit
  02:31:38.602    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.602    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.602    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.602    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.602    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.602  OBJECT: ReplicatedStorage.Effects.Ults.Ichigo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2792  -  Edit
  02:31:38.602    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ichigo");  -  Edit
  02:31:38.602    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.602    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.602    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.602    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.602    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.602  OBJECT: ReplicatedStorage.Effects.Ults.HLMonarch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7281  -  Edit
  02:31:38.602    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLMonarch");  -  Edit
  02:31:38.602    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.602    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.602    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.602    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.602    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.602  OBJECT: ReplicatedStorage.Effects.Ults.Escanor | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2878  -  Edit
  02:31:38.602    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ace");  -  Edit
  02:31:38.602    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.602    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.602    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.602    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.602    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.602  OBJECT: ReplicatedStorage.Effects.Ults.Meliodas | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4034  -  Edit
  02:31:38.602    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Meliodas");  -  Edit
  02:31:38.602    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.602    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.602    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.602    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.602    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.603  OBJECT: ReplicatedStorage.Effects.Ults.Ban | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2003  -  Edit
  02:31:38.603    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ban");  -  Edit
  02:31:38.603    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.603    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.603    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.603    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.603    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.603  OBJECT: ReplicatedStorage.Effects.Ults.Elizabeth | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1615  -  Edit
  02:31:38.603    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Elizabeth");  -  Edit
  02:31:38.603    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.603    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.603    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.603    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.603    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.603  OBJECT: ReplicatedStorage.Effects.Ults.King | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4962  -  Edit
  02:31:38.603    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("King");  -  Edit
  02:31:38.603    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.603    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.603    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.603    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.603    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.603  OBJECT: ReplicatedStorage.Effects.Ults.Yami | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2145  -  Edit
  02:31:38.603    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Power");  -  Edit
  02:31:38.603    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.603    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.603    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.603    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.603    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.603  OBJECT: ReplicatedStorage.Effects.Ults.Netero | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1549  -  Edit
  02:31:38.603    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Liu");  -  Edit
  02:31:38.603    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.603    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.603    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.603    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.603    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.603  OBJECT: ReplicatedStorage.Effects.Ults.Seiko | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1609  -  Edit
  02:31:38.603    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Seiko");  -  Edit
  02:31:38.604    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.604    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.604    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.604    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.604    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.604  OBJECT: ReplicatedStorage.Effects.Ults.Gowther | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3853  -  Edit
  02:31:38.604    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gowther");  -  Edit
  02:31:38.604    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.604    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.604    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.604    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.604    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.604  OBJECT: ReplicatedStorage.Effects.Ults.Diane | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4723  -  Edit
  02:31:38.604    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Diane");  -  Edit
  02:31:38.604    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.604    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.604    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.604    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.604    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.604  OBJECT: ReplicatedStorage.Effects.Ults.Merlin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3809  -  Edit
  02:31:38.604    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Merlin");  -  Edit
  02:31:38.604    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.604    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.604    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.604    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.604    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.604  OBJECT: ReplicatedStorage.Effects.Ults.Kirito | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2006  -  Edit
  02:31:38.604    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kirito");  -  Edit
  02:31:38.604    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.604    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.604    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.604    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.604    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.604  OBJECT: ReplicatedStorage.Effects.Ults.Asuna | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2541  -  Edit
  02:31:38.605    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Asuna");  -  Edit
  02:31:38.605    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.605    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.605    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.605    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.605    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.605  OBJECT: ReplicatedStorage.Effects.Ults.Leafa | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2348  -  Edit
  02:31:38.605    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Leafa");  -  Edit
  02:31:38.605    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.605    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.605    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.605    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.605    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.605  OBJECT: ReplicatedStorage.Effects.Ults.Klein | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3422  -  Edit
  02:31:38.605    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Klein");  -  Edit
  02:31:38.605    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.605    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.605    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.605    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.605    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.605  OBJECT: ReplicatedStorage.Effects.Ults.Sinon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3939  -  Edit
  02:31:38.605    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Sinon");  -  Edit
  02:31:38.605    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.605    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.605    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.605    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.605    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.605  OBJECT: ReplicatedStorage.Effects.Ults.Lisbeth | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3331  -  Edit
  02:31:38.605    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Lisbeth");  -  Edit
  02:31:38.605    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.605    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.605    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.605    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.605    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.606  OBJECT: ReplicatedStorage.Effects.Ults.Lilica | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7048  -  Edit
  02:31:38.606    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Reno");  -  Edit
  02:31:38.606    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.606    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.606    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.606    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.606    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.606  OBJECT: ReplicatedStorage.Effects.Ults.Yui | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1835  -  Edit
  02:31:38.606    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yui");  -  Edit
  02:31:38.606    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.606    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.606    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.606    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.606    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.606  OBJECT: ReplicatedStorage.Effects.Ults.Yuuki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3504  -  Edit
  02:31:38.606    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yuuki");  -  Edit
  02:31:38.606    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.606    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.606    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.606    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.606    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.606  OBJECT: ReplicatedStorage.Effects.Ults.Eugeo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3633  -  Edit
  02:31:38.606    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Eugeo");  -  Edit
  02:31:38.606    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.606    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.606    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.606    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.606    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.607  OBJECT: ReplicatedStorage.Effects.Ults.Drakaina | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 46922  -  Edit
  02:31:38.607    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.607    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.607    L94:             return require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.607  OBJECT: ReplicatedStorage.Effects.Ults.Giant | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2878  -  Edit
  02:31:38.607    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Giant");  -  Edit
  02:31:38.607    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.607    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.607    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.607    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.607    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.608  OBJECT: ReplicatedStorage.Effects.Ults.Legia | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2226  -  Edit
  02:31:38.608    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Legia");  -  Edit
  02:31:38.608    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.608    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.608    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.608    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.608    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.608  OBJECT: ReplicatedStorage.Effects.Ults.ArmorGiant | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2046  -  Edit
  02:31:38.608    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("ArmorGiant");  -  Edit
  02:31:38.608    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.608    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.608    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.608    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.608    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.608  OBJECT: ReplicatedStorage.Effects.Ults.Querah | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3988  -  Edit
  02:31:38.608    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("AntQueen");  -  Edit
  02:31:38.608    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.608    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.608    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.608    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.608    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.608  OBJECT: ReplicatedStorage.Effects.Ults.Emilia | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4155  -  Edit
  02:31:38.608    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Emilia");  -  Edit
  02:31:38.608    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.608    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.608    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.608    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.608    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.608  OBJECT: ReplicatedStorage.Effects.Ults.Felt | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2970  -  Edit
  02:31:38.608    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Meruem");  -  Edit
  02:31:38.608    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.609    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.609    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.609    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.609    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.609  OBJECT: ReplicatedStorage.Effects.Ults.Ram | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3241  -  Edit
  02:31:38.609    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ram");  -  Edit
  02:31:38.609    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.609    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.609    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.609    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.609    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.609  OBJECT: ReplicatedStorage.Effects.Ults.Rem | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5072  -  Edit
  02:31:38.609    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Rem");  -  Edit
  02:31:38.609    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.609    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.609    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.609    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.609    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.609  OBJECT: ReplicatedStorage.Effects.Ults.Garfield | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3629  -  Edit
  02:31:38.609    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Garfield");  -  Edit
  02:31:38.609    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.609    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.609    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.609    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.609    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.609  OBJECT: ReplicatedStorage.Effects.Ults.Subaru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1947  -  Edit
  02:31:38.609    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Subaru");  -  Edit
  02:31:38.609    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.609    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.609    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.609    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.609    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.609  OBJECT: ReplicatedStorage.Effects.Ults.Otto | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2258  -  Edit
  02:31:38.610    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Otto");  -  Edit
  02:31:38.610    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.610    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.610    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.610    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.610    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.610  OBJECT: ReplicatedStorage.Effects.Ults.Beatriz | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3856  -  Edit
  02:31:38.610    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gowther");  -  Edit
  02:31:38.610    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.610    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.610    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.610    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.610    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.610  OBJECT: ReplicatedStorage.Effects.Ults.Reinhard | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3507  -  Edit
  02:31:38.610    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Reinhard");  -  Edit
  02:31:38.610    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.610    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.610    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.610    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.610    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.610  OBJECT: ReplicatedStorage.Effects.Ults.Echidna | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3856  -  Edit
  02:31:38.610    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Echidna");  -  Edit
  02:31:38.610    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.610    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.610    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.610    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.610    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.610  OBJECT: ReplicatedStorage.Effects.Ults.Roswall | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1365  -  Edit
  02:31:38.610    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Roswall");  -  Edit
  02:31:38.610    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.610    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.610    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.610    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.610    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.611  OBJECT: ReplicatedStorage.Effects.Ults.XSnow | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4155  -  Edit
  02:31:38.611    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Emilia");  -  Edit
  02:31:38.611    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.611    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.611    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.611    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.611    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.611  OBJECT: ReplicatedStorage.Effects.Ults.XElf | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1377  -  Edit
  02:31:38.611    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Elf1");  -  Edit
  02:31:38.611    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.611    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.611    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.611    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.611    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.611  OBJECT: ReplicatedStorage.Effects.Ults.XGinger | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1998  -  Edit
  02:31:38.611    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HomemLobo");  -  Edit
  02:31:38.611    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.611    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.611    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.611    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.611    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.611  OBJECT: ReplicatedStorage.Effects.Ults.Yuti | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1423  -  Edit
  02:31:38.611    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yuti");  -  Edit
  02:31:38.611    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.611    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.611    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.611    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.611    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.611  OBJECT: ReplicatedStorage.Effects.Ults.Aura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7730  -  Edit
  02:31:38.611    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Aura");  -  Edit
  02:31:38.611    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.611    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.611    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.611    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.611    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.612  OBJECT: ReplicatedStorage.Effects.Ults.Mere | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7603  -  Edit
  02:31:38.612    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mere");  -  Edit
  02:31:38.612    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.612    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.612    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.612    L17: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.612    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.612    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.612  OBJECT: ReplicatedStorage.Effects.Ults.Sebas | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3455  -  Edit
  02:31:38.612    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Saitama");  -  Edit
  02:31:38.612    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.612    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.612    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.612    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.612    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.612  OBJECT: ReplicatedStorage.Effects.Ults.Demiurge | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2851  -  Edit
  02:31:38.612    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Demiurge");  -  Edit
  02:31:38.612    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.612    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.612    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.612    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.612    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.612  OBJECT: ReplicatedStorage.Effects.Ults.XEsil | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2259  -  Edit
  02:31:38.612    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XEsil");  -  Edit
  02:31:38.612    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.612    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.612    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.612    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.612    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.613  OBJECT: ReplicatedStorage.Effects.Ults.XChoi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5418  -  Edit
  02:31:38.613    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XChoi");  -  Edit
  02:31:38.613    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.613    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.613    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.613    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.613    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.613  OBJECT: ReplicatedStorage.Effects.Ults.XTank | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3334  -  Edit
  02:31:38.613    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XTank");  -  Edit
  02:31:38.613    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.613    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.613    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.613    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.613    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.613  OBJECT: ReplicatedStorage.Effects.Ults.Esil_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2258  -  Edit
  02:31:38.613    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Esil");  -  Edit
  02:31:38.613    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.613    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.613    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.613    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.613    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.613  OBJECT: ReplicatedStorage.Effects.Ults.Vulcan_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2042  -  Edit
  02:31:38.613    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Vulcan");  -  Edit
  02:31:38.613    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.613    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.613    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.613    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.613    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.613  OBJECT: ReplicatedStorage.Effects.Ults.Metus_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2520  -  Edit
  02:31:38.613    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Metus");  -  Edit
  02:31:38.613    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.613    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.613    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.613    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.613    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.613  OBJECT: ReplicatedStorage.Effects.Ults.Baran_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2886  -  Edit
  02:31:38.614    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baram");  -  Edit
  02:31:38.614    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.614    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.614    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.614    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.614    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.614  OBJECT: ReplicatedStorage.Effects.Ults.Boros_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3174  -  Edit
  02:31:38.614    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Boros");  -  Edit
  02:31:38.614    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.614    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.614    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.614    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.614    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.614  OBJECT: ReplicatedStorage.Effects.Ults.Madara_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7845  -  Edit
  02:31:38.614    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Madara");  -  Edit
  02:31:38.614    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.614    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.614    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.614    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.614    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.614  OBJECT: ReplicatedStorage.Effects.Ults.Beerus_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4804  -  Edit
  02:31:38.614    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Beerus");  -  Edit
  02:31:38.614    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.614    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.614    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.614    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.614    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.614  OBJECT: ReplicatedStorage.Effects.Ults.Yhwach_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5504  -  Edit
  02:31:38.614    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yhwach");  -  Edit
  02:31:38.614    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.614    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.614    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.615    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.615    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.615  OBJECT: ReplicatedStorage.Effects.Ults.Luffy_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6028  -  Edit
  02:31:38.615    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Luffy");  -  Edit
  02:31:38.615    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.615    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.615    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.615    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.615    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.615  OBJECT: ReplicatedStorage.Effects.Ults.Ichigo_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2792  -  Edit
  02:31:38.615    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ichigo");  -  Edit
  02:31:38.615    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.615    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.615    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.615    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.615    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.615  OBJECT: ReplicatedStorage.Effects.Ults.Jotaro_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6009  -  Edit
  02:31:38.615    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Jotaro");  -  Edit
  02:31:38.615    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.615    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.615    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.615    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.615    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.615    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.615  OBJECT: ReplicatedStorage.Effects.Ults.Goku_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2605  -  Edit
  02:31:38.615    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kame");  -  Edit
  02:31:38.615    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.615    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.615    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.615    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.615    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.615  OBJECT: ReplicatedStorage.Effects.Ults.Seiko_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1609  -  Edit
  02:31:38.616    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Seiko");  -  Edit
  02:31:38.616    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.616    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.616    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.616    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.616    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.616  OBJECT: ReplicatedStorage.Effects.Ults.Makima_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1390  -  Edit
  02:31:38.616    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Makima");  -  Edit
  02:31:38.616    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.616    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.616    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.616    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.616    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.616  OBJECT: ReplicatedStorage.Effects.Ults.Yami_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2145  -  Edit
  02:31:38.616    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Power");  -  Edit
  02:31:38.616    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.616    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.616    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.616    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.616    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.616  OBJECT: ReplicatedStorage.Effects.Ults.Netero_Frozen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1549  -  Edit
  02:31:38.616    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Liu");  -  Edit
  02:31:38.616    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.616    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.616    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.616    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.616    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.616  OBJECT: ReplicatedStorage.Effects.Ults.SilladAwk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4345  -  Edit
  02:31:38.616    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Sillad");  -  Edit
  02:31:38.616    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.616    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.616    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.616    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.616    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.616  OBJECT: ReplicatedStorage.Effects.Ults.KeranAwk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2857  -  Edit
  02:31:38.616    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Keran");  -  Edit
  02:31:38.616    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.616    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.616    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.616    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.617    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.617  OBJECT: ReplicatedStorage.Effects.Ults.LegiaAwk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2226  -  Edit
  02:31:38.617    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Legia");  -  Edit
  02:31:38.617    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.617    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.617    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.617    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.617    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.617  OBJECT: ReplicatedStorage.Effects.Ults.BaranAwk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2886  -  Edit
  02:31:38.617    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baram");  -  Edit
  02:31:38.617    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.617    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.617    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.617    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.617    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.617  OBJECT: ReplicatedStorage.Effects.Ults.XIron2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3335  -  Edit
  02:31:38.617    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XIron2");  -  Edit
  02:31:38.617    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.617    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.617    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.617    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.617    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.617  OBJECT: ReplicatedStorage.Effects.Ults.XChae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2541  -  Edit
  02:31:38.617    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XChae");  -  Edit
  02:31:38.617    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.617    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.617    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.617    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.617    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.617  OBJECT: ReplicatedStorage.Effects.Ults.XJinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7279  -  Edit
  02:31:38.618    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XJinWoo");  -  Edit
  02:31:38.618    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.618    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.618    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.618    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.618    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.618  OBJECT: ReplicatedStorage.Effects.Ults.Mirajane | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4052  -  Edit
  02:31:38.618    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mirajane");  -  Edit
  02:31:38.618    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.618    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.618    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.618    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.618    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.618  OBJECT: ReplicatedStorage.Effects.Ults.Wendy | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1995  -  Edit
  02:31:38.618    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Wendy");  -  Edit
  02:31:38.618    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.618    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.618    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.618    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.618    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.618  OBJECT: ReplicatedStorage.Effects.Ults.Lucy | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5333  -  Edit
  02:31:38.618    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Lucy");  -  Edit
  02:31:38.618    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.618    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.618    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.618    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.618    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.618  OBJECT: ReplicatedStorage.Effects.Ults.Laxus | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2292  -  Edit
  02:31:38.618    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Laxus");  -  Edit
  02:31:38.618    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.618    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.618    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.618    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.618    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.618  OBJECT: ReplicatedStorage.Effects.Ults.Gajael | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2225  -  Edit
  02:31:38.619    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mantis");  -  Edit
  02:31:38.619    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.619    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.619    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.619    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.619    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.619  OBJECT: ReplicatedStorage.Effects.Ults.XBeru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14735  -  Edit
  02:31:38.619    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XBeru");  -  Edit
  02:31:38.619    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.619    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.619    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.619    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.619    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.619  OBJECT: ReplicatedStorage.Effects.Ults.XIgris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2607  -  Edit
  02:31:38.619    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XIgris");  -  Edit
  02:31:38.619    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.619    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.619    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.619    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.619    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.619  OBJECT: ReplicatedStorage.Effects.Ults.XKar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7729  -  Edit
  02:31:38.619    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XKar");  -  Edit
  02:31:38.619    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.619    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.619    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.619    L17: local Bezier = require(Effects.Bezier);  -  Edit
  02:31:38.619    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.619    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.620  OBJECT: ReplicatedStorage.Effects.Ults.XJinWoo2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3087  -  Edit
  02:31:38.620    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XJinWoo2");  -  Edit
  02:31:38.620    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.620    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.620    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.620    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.620    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.620  OBJECT: ReplicatedStorage.Effects.Ults.Natsu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2520  -  Edit
  02:31:38.620    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Natsu");  -  Edit
  02:31:38.620    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.620    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.620    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.620    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.620    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.620  OBJECT: ReplicatedStorage.Effects.Ults.Gray | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2187  -  Edit
  02:31:38.620    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gray");  -  Edit
  02:31:38.620    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.620    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.620    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.620    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.620    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.620  OBJECT: ReplicatedStorage.Effects.Ults.Erza | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2258  -  Edit
  02:31:38.620    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Erza");  -  Edit
  02:31:38.620    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.620    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.620    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.620    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.620    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.620  OBJECT: ReplicatedStorage.Effects.Ults.XJinWoo3 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3087  -  Edit
  02:31:38.620    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("XJinWoo3");  -  Edit
  02:31:38.620    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.620    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.620    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.620    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.620    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.620  OBJECT: ReplicatedStorage.Effects.Ults.Isyaviel | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2232  -  Edit
  02:31:38.620    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Isyaviel");  -  Edit
  02:31:38.621    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.621    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.621    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.621    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.621    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.621  OBJECT: ReplicatedStorage.Effects.Ults.Iskandar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3425  -  Edit
  02:31:38.621    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Iskandar");  -  Edit
  02:31:38.621    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.621    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.621    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.621    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.621    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.621  OBJECT: ReplicatedStorage.Effects.Ults.Sakura2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1484  -  Edit
  02:31:38.621    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Sakura2");  -  Edit
  02:31:38.621    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.621    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.621    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.621    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.621    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.621  OBJECT: ReplicatedStorage.Effects.Ults.Rin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4769  -  Edit
  02:31:38.621    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Rin");  -  Edit
  02:31:38.621    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.621    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.621    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.621    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.621    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.621  OBJECT: ReplicatedStorage.Effects.Ults.Shiro | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2101  -  Edit
  02:31:38.621    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Shiro");  -  Edit
  02:31:38.621    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.621    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.621    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.621    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.621    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.621  OBJECT: ReplicatedStorage.Effects.Ults.Saber | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4389  -  Edit
  02:31:38.622    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Alice");  -  Edit
  02:31:38.622    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.622    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.622    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.622    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.622    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.622  OBJECT: ReplicatedStorage.Effects.Ults.Gilga | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5228  -  Edit
  02:31:38.622    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Gilgamesh");  -  Edit
  02:31:38.622    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.622    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.622    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.622    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.622    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.622  OBJECT: ReplicatedStorage.Effects.Ults.Emiya | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7736  -  Edit
  02:31:38.622    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Emiya");  -  Edit
  02:31:38.622    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.622    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.622    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.622    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.622    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.622  OBJECT: ReplicatedStorage.Effects.Ults.Arthur | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2102  -  Edit
  02:31:38.622    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Arthur");  -  Edit
  02:31:38.622    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.622    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.622    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.622    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.622    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.622  OBJECT: ReplicatedStorage.Effects.Ults.Tamaki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2006  -  Edit
  02:31:38.622    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Tamaki");  -  Edit
  02:31:38.622    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.622    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.622    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.622    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.622    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.623  OBJECT: ReplicatedStorage.Effects.Ults.Shinra | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2433  -  Edit
  02:31:38.623    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Shinra");  -  Edit
  02:31:38.623    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.623    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.623    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.623    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.623    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.623  OBJECT: ReplicatedStorage.Effects.Ults.Iris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3360  -  Edit
  02:31:38.623    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Iris");  -  Edit
  02:31:38.623    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.623    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.623    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.623    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.623    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.623  OBJECT: ReplicatedStorage.Effects.Ults.Maki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1945  -  Edit
  02:31:38.623    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Maki");  -  Edit
  02:31:38.623    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.623    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.623    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.623    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.623    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.623  OBJECT: ReplicatedStorage.Effects.Ults.GGBeru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14734  -  Edit
  02:31:38.623    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Beru");  -  Edit
  02:31:38.623    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.623    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.623    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.623    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.623    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.624  OBJECT: ReplicatedStorage.Effects.Ults.HLJack | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 16536  -  Edit
  02:31:38.624    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.624    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.624    L9: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.624    L27:         u6 = require(Effects.UltAssets).Get("HLScare");  -  Edit
  02:31:38.625  OBJECT: ReplicatedStorage.Effects.Ults.HLVampire | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 77847  -  Edit
  02:31:38.626    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.626    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.626    L830:         local v20 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.626    L840:         local v21 = require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.626    L1897:     local UltKit2 = require(Effects2.UltKit);  -  Edit
  02:31:38.626  OBJECT: ReplicatedStorage.Effects.Ults.HLSkeleton | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 37628  -  Edit
  02:31:38.626    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.626    L6: local RocksModule = require(ReplicatedStorage.Effects.RocksModule);  -  Edit
  02:31:38.626  OBJECT: ReplicatedStorage.Effects.Ults.Antares | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6122  -  Edit
  02:31:38.626    L10: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ulquiorra");  -  Edit
  02:31:38.626    L11: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.627    L12: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.627    L13: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.627    L14: local LightningBolt = require(__OthersModules.LightningBolt);  -  Edit
  02:31:38.627  OBJECT: ReplicatedStorage.Effects.Ults.HLMummy | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 49748  -  Edit
  02:31:38.627    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.627    L5: local RocksModule = require(ReplicatedStorage.Effects.RocksModule);  -  Edit
  02:31:38.628  OBJECT: ReplicatedStorage.Effects.Ults.HLPhantom | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 61650  -  Edit
  02:31:38.628    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.628    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.628    L715:         local v12 = require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.628    L725:         local v13 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.628    L735:         local v14 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.JackOTank | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 13718  -  Edit
  02:31:38.629    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.629    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.HwangDongsuk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 82  -  Edit
  02:31:38.629    L3: return require(script.Parent.Dongsoo);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.MaDongWook | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 82  -  Edit
  02:31:38.629    L3: return require(script.Parent.Dongsoo);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.Goblin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81  -  Edit
  02:31:38.629    L3: return require(script.Parent.RedAnt);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.Regent | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 17047  -  Edit
  02:31:38.629    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.MinByungGyu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.629    L3: return require(script.Parent.Chae);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.IceElf3 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.629    L3: return require(script.Parent.Elf1);  -  Edit
  02:31:38.629  OBJECT: ReplicatedStorage.Effects.Ults.Orc2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 84  -  Edit
  02:31:38.629    L3: return require(script.Parent.Kargalgan);  -  Edit
  02:31:38.630  OBJECT: ReplicatedStorage.Effects.Ults.Tamak | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30340  -  Edit
  02:31:38.630    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.630  OBJECT: ReplicatedStorage.Effects.Ults.Orc3 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 84  -  Edit
  02:31:38.630    L3: return require(script.Parent.Kargalgan);  -  Edit
  02:31:38.630  OBJECT: ReplicatedStorage.Effects.Ults.ChoKyuhwan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.630    L3: return require(script.Parent.Baek);  -  Edit
  02:31:38.631  OBJECT: ReplicatedStorage.Effects.Ults.Ashborn | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 36229  -  Edit
  02:31:38.631    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.631    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.631    L8: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.631    L29:         local v8 = require(Effects.UltAssets).Get("Diablo");  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.DeathKnight | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 34568  -  Edit
  02:31:38.632    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.632    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.632    L38:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.HLZombie | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8415  -  Edit
  02:31:38.632    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.Orc4 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 84  -  Edit
  02:31:38.632    L3: return require(script.Parent.Kargalgan);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.IceElf4 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.632    L3: return require(script.Parent.Elf2);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.HornDemon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.632    L3: return require(script.Parent.Baran);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.LimTaeGyu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 78  -  Edit
  02:31:38.632    L3: return require(script.Parent.Liu);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.WeakJinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81  -  Edit
  02:31:38.632    L3: return require(script.Parent.JinWoo);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.GoblinScout | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81  -  Edit
  02:31:38.632    L3: return require(script.Parent.RedAnt);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.Magician | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.632    L3: return require(script.Parent.Esil);  -  Edit
  02:31:38.632  OBJECT: ReplicatedStorage.Effects.Ults.Jinsuk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.632    L3: return require(script.Parent.Tank);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.StoneTitan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.633    L3: return require(script.Parent.Giant);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.MinSeok | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.633    L3: return require(script.Parent.Tank);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.KangTaeshik | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.633    L3: return require(script.Parent.Hwan);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.Yeti | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.633    L3: return require(script.Parent.XSnow);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.RazorClaw | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 83  -  Edit
  02:31:38.633    L3: return require(script.Parent.WareWolf);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.WooJinChul | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.633    L3: return require(script.Parent.Goto);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.YooJinHo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 86  -  Edit
  02:31:38.633    L3: return require(script.Parent.Christopher);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.HornBeast | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 85  -  Edit
  02:31:38.633    L3: return require(script.Parent.ArmorGiant);  -  Edit
  02:31:38.633  OBJECT: ReplicatedStorage.Effects.Ults.LeeChul | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.633    L3: return require(script.Parent.Tank);  -  Edit
  02:31:38.634  OBJECT: ReplicatedStorage.Effects.Ults.Yogumunt | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 44713  -  Edit
  02:31:38.634    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.634    L5: local RocksModule = require(ReplicatedStorage.Effects.RocksModule);  -  Edit
  02:31:38.634  OBJECT: ReplicatedStorage.Effects.Ults.LeeJooHee | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.634    L3: return require(script.Parent.Chae);  -  Edit
  02:31:38.634  OBJECT: ReplicatedStorage.Effects.Ults.Groctar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 84  -  Edit
  02:31:38.634    L3: return require(script.Parent.Kargalgan);  -  Edit
  02:31:38.634  OBJECT: ReplicatedStorage.Effects.Ults.GooJantae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.634    L3: return require(script.Parent.Tank);  -  Edit
  02:31:38.634  OBJECT: ReplicatedStorage.Effects.Ults.Orc1 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 84  -  Edit
  02:31:38.634    L3: return require(script.Parent.Kargalgan);  -  Edit
  02:31:38.635  OBJECT: ReplicatedStorage.Effects.Ults.JackOTank_Kit | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 55847  -  Edit
  02:31:38.635    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.637  OBJECT: ReplicatedStorage.Effects.Ults.WitchQuerah | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80850  -  Edit
  02:31:38.637    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.637    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.637    L9: local u1 = require(ReplicatedStorage.__OthersModules.SkillKitArise)(UltKit.Kit);  -  Edit
  02:31:38.637    L720:         local v14 = require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.637    L730:         local v15 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.637    L740:         local v16 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.638  OBJECT: ReplicatedStorage.Effects.Ults.JackOChoi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 73253  -  Edit
  02:31:38.638    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.638    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.638    L899:         local v12 = require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.639  OBJECT: ReplicatedStorage.Effects.Ults.MummyBaek | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81739  -  Edit
  02:31:38.639    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.639    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.639    L738:         local v16 = require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.639    L748:         local v17 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.639    L758:         local v18 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.640  OBJECT: ReplicatedStorage.Effects.Ults.ZombieGoto | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11447  -  Edit
  02:31:38.640    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.640  OBJECT: ReplicatedStorage.Effects.Ults.PhantomLiu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 19881  -  Edit
  02:31:38.640    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.640    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.641  OBJECT: ReplicatedStorage.Effects.Ults.CandyReaper | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 50203  -  Edit
  02:31:38.641    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.641    L5: local RocksModule = require(ReplicatedStorage.Effects.RocksModule);  -  Edit
  02:31:38.642  OBJECT: ReplicatedStorage.Effects.Ults.VampireJinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 50099  -  Edit
  02:31:38.642    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.642    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.644  OBJECT: ReplicatedStorage.Effects.Ults.SugarWitch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 147810  -  Edit
  02:31:38.644    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.644    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.644    L1703:         return require(Effects.UltAssets).Get("Lisbeth");  -  Edit
  02:31:38.644    L1721:         return require(Effects.UltAssets).Get("Gowther");  -  Edit
  02:31:38.644    L1739:         return require(Effects.UltAssets).Get("Gowther");  -  Edit
  02:31:38.644    L1757:         return require(Effects.UltAssets).Get("Tamaki");  -  Edit
  02:31:38.645    L1775:         return require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.645    L1793:         return require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.646  OBJECT: ReplicatedStorage.Effects.Ults.CountessWesil | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 68966  -  Edit
  02:31:38.646    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.646    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.646    L720:         local v16 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.646    L730:         local v17 = require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.646  OBJECT: ReplicatedStorage.Effects.Ults.Anos | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 23062  -  Edit
  02:31:38.646    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.646    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.647  OBJECT: ReplicatedStorage.Effects.Ults.Misha | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 25836  -  Edit
  02:31:38.647    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.647    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.647    L97:         u12 = u12 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.647    L783:                 u12 = u12 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.647  OBJECT: ReplicatedStorage.Effects.Ults.Sasha | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14473  -  Edit
  02:31:38.647    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.647    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.647    L8: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.647    L38:         u5 = require(Effects.UltAssets).Get("Freeza");  -  Edit
  02:31:38.647  OBJECT: ReplicatedStorage.Effects.Ults.Eleonore | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9318  -  Edit
  02:31:38.647    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.647    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.648  OBJECT: ReplicatedStorage.Effects.Ults.Zeshia | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 26980  -  Edit
  02:31:38.648    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.649  OBJECT: ReplicatedStorage.Effects.Ults.Misa | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 72093  -  Edit
  02:31:38.649    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.649    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.649    L1063:         local v22 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.649    L1073:         local v23 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.649    L1083:         local v24 = require(Effects.UltAssets).Get("Motoyasu");  -  Edit
  02:31:38.649    L1093:         local v25 = require(Effects.UltAssets).Get("HLJinWoo");  -  Edit
  02:31:38.650  OBJECT: ReplicatedStorage.Effects.Ults.Tsubaki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 62110  -  Edit
  02:31:38.650    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.650    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.650    L735:         local v15 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.651    L745:         local v16 = require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.652  OBJECT: ReplicatedStorage.Effects.Ults.BlackStar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 72572  -  Edit
  02:31:38.652    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.652    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.652    L933:         local v15 = require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.652    L943:         local v16 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.652    L953:         local v17 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.652    L963:         local v18 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.653  OBJECT: ReplicatedStorage.Effects.Ults.Crona | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81569  -  Edit
  02:31:38.653    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.653    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.653    L1012:         local v23 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.653    L1022:         local v24 = require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.655  OBJECT: ReplicatedStorage.Effects.Ults.DeathTheKid | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 92470  -  Edit
  02:31:38.655    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.655    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.655    L984:         local v26 = require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.655    L994:         local v27 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.655    L1004:         local v28 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.655    L1014:         local v29 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.657  OBJECT: ReplicatedStorage.Effects.Ults.Maka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79146  -  Edit
  02:31:38.657    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.657    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.657    L756:         local v19 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.657    L766:         local v20 = require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.658  OBJECT: ReplicatedStorage.Effects.Ults.KishinAsura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 82278  -  Edit
  02:31:38.658    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.658    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.658    L942:         local v21 = require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.658    L952:         local v22 = require(Effects.UltAssets).Get("Tank");  -  Edit
  02:31:38.658    L962:         local v23 = require(Effects.UltAssets).Get("HLMonarch");  -  Edit
  02:31:38.658    L972:         local v24 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.658  OBJECT: ReplicatedStorage.Effects.Ults.Yuzuriha | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9078  -  Edit
  02:31:38.658    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.659  OBJECT: ReplicatedStorage.Effects.Ults.Chobei | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 32488  -  Edit
  02:31:38.659    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.659    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.659    L37:             return require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.660  OBJECT: ReplicatedStorage.Effects.Ults.Tenza | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 50438  -  Edit
  02:31:38.660    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.660    L8: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.660    L212:             return require(Effects.UltAssets).Get("Igris");  -  Edit
  02:31:38.661  OBJECT: ReplicatedStorage.Effects.Ults.Sagiri | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 21080  -  Edit
  02:31:38.661    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.661    L105:         u13 = u13 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.661    L639:                 u13 = u13 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.661  OBJECT: ReplicatedStorage.Effects.Ults.Gabimaru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 38058  -  Edit
  02:31:38.661    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.661    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.661    L48:             return require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.662  OBJECT: ReplicatedStorage.Effects.Ults.LordRien | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 32213  -  Edit
  02:31:38.662    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.662    L142:         u15 = u15 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.662    L982:                 u15 = u15 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.662  OBJECT: ReplicatedStorage.Effects.Ults.Bellion | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 22961  -  Edit
  02:31:38.662    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.663  OBJECT: ReplicatedStorage.Effects.Ults.Kaisel | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5752  -  Edit
  02:31:38.663    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.663  OBJECT: ReplicatedStorage.Effects.Ults.LanternImp | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 18660  -  Edit
  02:31:38.663    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.663    L6: local RocksModule = require(ReplicatedStorage.Effects.RocksModule);  -  Edit
  02:31:38.664  OBJECT: ReplicatedStorage.Effects.Ults.CandyMimic | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 28195  -  Edit
  02:31:38.664    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.664    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.664  OBJECT: ReplicatedStorage.Effects.Ults.BrutePumpkinTusk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 33247  -  Edit
  02:31:38.664    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.664    L5: local RocksModule = require(ReplicatedStorage.Effects.RocksModule);  -  Edit
  02:31:38.666  OBJECT: ReplicatedStorage.Effects.Ults.VampireBaran | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 82021  -  Edit
  02:31:38.666    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.666    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.666    L302:         local v23 = require(Effects.UltAssets).Get("Baram");  -  Edit
  02:31:38.667  OBJECT: ReplicatedStorage.Effects.Ults.BloodButler | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81631  -  Edit
  02:31:38.667    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.667    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.667    L722:         local v19 = require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.667    L732:         local v20 = require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.667  OBJECT: ReplicatedStorage.Effects.Ults.MoonHunter | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.667    L3: return require(script.Parent.Sinon);  -  Edit
  02:31:38.668  OBJECT: ReplicatedStorage.Effects.Ults.BruteWerewolfIron | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 70758  -  Edit
  02:31:38.669    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.669    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.669    L899:         local v16 = require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.669  OBJECT: ReplicatedStorage.Effects.Ults.BruteLichKargalgan | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 21150  -  Edit
  02:31:38.669    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.669    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.670  OBJECT: ReplicatedStorage.Effects.Ults.NightmareMonarch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30660  -  Edit
  02:31:38.670    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.670  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Cid | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14054  -  Edit
  02:31:38.670    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.670    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.670    L8:     return require(script.Parent.Cid);  -  Edit
  02:31:38.670  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Rimuru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 19129  -  Edit
  02:31:38.670    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.670    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.670    L8:     return require(script.Parent.Rimuru);  -  Edit
  02:31:38.671  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Escanor | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9764  -  Edit
  02:31:38.671    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.671    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.671    L8:     return require(script.Parent.Escanor);  -  Edit
  02:31:38.671  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Emilia | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 20890  -  Edit
  02:31:38.672    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.672    L7: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.672    L10:     return require(script.Parent.Emilia);  -  Edit
  02:31:38.672    L64:             return require(Effects.UltAssets).Get("Emilia");  -  Edit
  02:31:38.672  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Kirito | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9261  -  Edit
  02:31:38.672    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.672    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.672    L8:     return require(script.Parent.Kirito);  -  Edit
  02:31:38.672  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Meliodas | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14373  -  Edit
  02:31:38.672    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.672    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.672    L8:     return require(script.Parent.Meliodas);  -  Edit
  02:31:38.672  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Mirajane | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14099  -  Edit
  02:31:38.673    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.673    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.673    L8:     return require(script.Parent.Mirajane);  -  Edit
  02:31:38.673  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Iskandar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 16298  -  Edit
  02:31:38.673    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.673    L7: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.673    L10:     return require(script.Parent.Iskandar);  -  Edit
  02:31:38.673    L491:         u28 = u28 or require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.673  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Demiurge | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 18913  -  Edit
  02:31:38.673    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.673    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.673    L8:     return require(script.Parent.Demiurge);  -  Edit
  02:31:38.674  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Yoriichi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2284  -  Edit
  02:31:38.674    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yoriichi");  -  Edit
  02:31:38.674    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.674    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.674    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.674    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.674    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.674  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Shinra | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14732  -  Edit
  02:31:38.674    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.674    L5: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.674    L8:     return require(script.Parent.Shinra);  -  Edit
  02:31:38.674  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Rengoku | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2235  -  Edit
  02:31:38.674    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Rengoku");  -  Edit
  02:31:38.674    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.674    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.674    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.674    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.674    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.674  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Frieren | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5336  -  Edit
  02:31:38.674    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Frieren");  -  Edit
  02:31:38.674    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.674    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.674    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.674    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.674    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.675  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Eren | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7248  -  Edit
  02:31:38.675    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Eren");  -  Edit
  02:31:38.675    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.675    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.675    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.675    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.675    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.675  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Kaneki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3627  -  Edit
  02:31:38.675    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kaneki");  -  Edit
  02:31:38.675    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.675    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.675    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.675    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.675    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.675  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Yuta | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4463  -  Edit
  02:31:38.675    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yuta");  -  Edit
  02:31:38.675    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.675    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.675    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.675    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.675    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.676  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Anos | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 23062  -  Edit
  02:31:38.676    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.676    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.676  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Goku | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2605  -  Edit
  02:31:38.676    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kame");  -  Edit
  02:31:38.676    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.676    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.676    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.676    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.676    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.676  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Jugo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2847  -  Edit
  02:31:38.676    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Jugo");  -  Edit
  02:31:38.676    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.676    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.676    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.676    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.676    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.676  OBJECT: ReplicatedStorage.Effects.Ults.Angelic_JinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7278  -  Edit
  02:31:38.676    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("JinWoo");  -  Edit
  02:31:38.676    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.676    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.676    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.676    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.676    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.677  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Maka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 26974  -  Edit
  02:31:38.677    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.677  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Tamak | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30340  -  Edit
  02:31:38.677    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.678  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Gabimaru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 38058  -  Edit
  02:31:38.678    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.678    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.678    L48:             return require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.678  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Ichigo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2792  -  Edit
  02:31:38.678    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ichigo");  -  Edit
  02:31:38.678    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.678    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.678    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.678    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.678    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.678  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Madara | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7845  -  Edit
  02:31:38.679    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Madara");  -  Edit
  02:31:38.679    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.679    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.679    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.679    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.679    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.679  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Beerus | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4804  -  Edit
  02:31:38.679    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Beerus");  -  Edit
  02:31:38.679    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.679    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.679    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.679    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.679    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.679  OBJECT: ReplicatedStorage.Effects.Ults.Divine_BaranAwk | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2886  -  Edit
  02:31:38.679    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baram");  -  Edit
  02:31:38.679    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.679    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.679    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.679    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.679    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.679  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Netero | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1549  -  Edit
  02:31:38.679    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Liu");  -  Edit
  02:31:38.679    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.679    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.679    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.679    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.679    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.680  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Bellion | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 22961  -  Edit
  02:31:38.680    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.680  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Antares | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 34855  -  Edit
  02:31:38.680    L4: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.681  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Sagiri | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 21080  -  Edit
  02:31:38.681    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.681    L105:         u13 = u13 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.681    L639:                 u13 = u13 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.681  OBJECT: ReplicatedStorage.Effects.Ults.Divine_DeathTheKid | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9901  -  Edit
  02:31:38.681    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.681  OBJECT: ReplicatedStorage.Effects.Ults.Divine_Yhwach | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5504  -  Edit
  02:31:38.681    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yhwach");  -  Edit
  02:31:38.681    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.681    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.681    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.681    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.681    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.682  OBJECT: ReplicatedStorage.Effects.Ults.Divine_KishinAsura | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14227  -  Edit
  02:31:38.682    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.682  OBJECT: ReplicatedStorage.Effects.Ults.Divine_LordRien | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 32213  -  Edit
  02:31:38.682    L7: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.682    L142:         u15 = u15 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.682    L982:                 u15 = u15 or require(Effects.UtilityEffects);  -  Edit
  02:31:38.683  OBJECT: ReplicatedStorage.Effects.Ults.Alucard | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 6364  -  Edit
  02:31:38.683    L10: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ulquiorra");  -  Edit
  02:31:38.683    L11: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.683    L12: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.683    L13: local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:31:38.683    L14: local LightningBolt = require(__OthersModules.LightningBolt);  -  Edit
  02:31:38.683  OBJECT: ReplicatedStorage.Effects.Ults.Paiidos | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 27630  -  Edit
  02:31:38.683    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.683    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.684  OBJECT: ReplicatedStorage.Effects.Ults.PaidosDev | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 24553  -  Edit
  02:31:38.684    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.685  OBJECT: ReplicatedStorage.Effects.Ults.EclipseSaber | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 57868  -  Edit
  02:31:38.685    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.685    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.685    L39:             return require(Effects.UltAssets).Get("Alice");  -  Edit
  02:31:38.686  OBJECT: ReplicatedStorage.Effects.Ults.EclipseMadara | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 39230  -  Edit
  02:31:38.686    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.686    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.686    L56:             return require(Effects.UltAssets).Get("Madara");  -  Edit
  02:31:38.686  OBJECT: ReplicatedStorage.Effects.Ults.EclipseKokushibo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 40997  -  Edit
  02:31:38.686    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.686    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.687    L91:             return require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.687    L106:             return require(Effects.UltAssets).Get("Kokushibo");  -  Edit
  02:31:38.688  OBJECT: ReplicatedStorage.Effects.Ults.EclipseAizen | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 50271  -  Edit
  02:31:38.688    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.688    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.688    L347:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.688    L678:             return require(Effects.UltAssets).Get("Aizen");  -  Edit
  02:31:38.688  OBJECT: ReplicatedStorage.Effects.Ults.EclipseNatsu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 39630  -  Edit
  02:31:38.688    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.688    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.688    L282:             return require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.688    L298:             return require(Effects.UltAssets).Get("Natsu");  -  Edit
  02:31:38.689  OBJECT: ReplicatedStorage.Effects.Ults.EclipseMakima | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 29484  -  Edit
  02:31:38.689    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.689    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.689    L211:             return require(Effects.UltAssets).Get("Makima");  -  Edit
  02:31:38.690  OBJECT: ReplicatedStorage.Effects.Ults.NightmareMonarchV2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 59774  -  Edit
  02:31:38.690    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.690    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.690    L73:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.691  OBJECT: ReplicatedStorage.Effects.Ults.HL26Chae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 50178  -  Edit
  02:31:38.691    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.691    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.691    L87:             return require(Effects.UltAssets).Get("Chae");  -  Edit
  02:31:38.691    L103:             return require(Effects.UltAssets).Get("Diavolo");  -  Edit
  02:31:38.692  OBJECT: ReplicatedStorage.Effects.Ults.HL26Igris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 49742  -  Edit
  02:31:38.692    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.692    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.692    L102:             return require(Effects.UltAssets).Get("Igris");  -  Edit
  02:31:38.692    L118:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.693  OBJECT: ReplicatedStorage.Effects.Ults.HL26Beru | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 56474  -  Edit
  02:31:38.693    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.693    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.693    L81:             return require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.693    L97:             return require(Effects.UltAssets).Get("Beru");  -  Edit
  02:31:38.694  OBJECT: ReplicatedStorage.Effects.Ults.HL26Bellion | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 35776  -  Edit
  02:31:38.694    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.694    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.694    L40:             return require(Effects.UltAssets).Get("HLScare");  -  Edit
  02:31:38.694  OBJECT: ReplicatedStorage.Effects.Ults.BellionV2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 82  -  Edit
  02:31:38.694    L3: return require(script.Parent.Bellion);  -  Edit
  02:31:38.696  OBJECT: ReplicatedStorage.Effects.Ults.Rudo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 63820  -  Edit
  02:31:38.696    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.696    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.696    L87:             return require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.697  OBJECT: ReplicatedStorage.Effects.Ults.Zanka | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 62620  -  Edit
  02:31:38.697    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.697    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.697    L79:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.698  OBJECT: ReplicatedStorage.Effects.Ults.Riyo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 56350  -  Edit
  02:31:38.698    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.698    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.698    L79:             return require(Effects.UltAssets).Get("Levi");  -  Edit
  02:31:38.700  OBJECT: ReplicatedStorage.Effects.Ults.Enjin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 76853  -  Edit
  02:31:38.700    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.700    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.700    L65:             return require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.701  OBJECT: ReplicatedStorage.Effects.Ults.Jabber | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 59740  -  Edit
  02:31:38.701    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.701    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.701    L68:             return require(Effects.UltAssets).Get("AntQueen");  -  Edit
  02:31:38.702  OBJECT: ReplicatedStorage.Effects.Ults.Arkha | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 59590  -  Edit
  02:31:38.702    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.702    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.702    L80:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.703  OBJECT: ReplicatedStorage.Effects.Ults.Architect | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 48431  -  Edit
  02:31:38.703    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.703    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.703    L103:             return require(Effects.UltAssets).Get("Ulquiorra");  -  Edit
  02:31:38.705  OBJECT: ReplicatedStorage.Effects.Ults.BloodMoonSovereign | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 69208  -  Edit
  02:31:38.705    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.705    L7: local AngelicKit = require(Effects.AngelicKit);  -  Edit
  02:31:38.705    L192:             return require(Effects.UltAssets).Get("Madara");  -  Edit
  02:31:38.705    L205:             return require(Effects.UltAssets).Get("Asta");  -  Edit
  02:31:38.705    L232:             return require(Effects.UltAssets).Get("Ulquiorra");  -  Edit
  02:31:38.705    L1672:         local success, result = pcall(require, Effects.RocksModule);  -  Edit
  02:31:38.706  OBJECT: ReplicatedStorage.Effects.Ults.EmberLancer | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 57345  -  Edit
  02:31:38.706    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.706    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.706    L84:             return require(Effects.UltAssets).Get("JongIn");  -  Edit
  02:31:38.707  OBJECT: ReplicatedStorage.Effects.Ults.WyvernWitch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 42976  -  Edit
  02:31:38.707    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.707    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.707    L85:             return require(Effects.UltAssets).Get("HLGhost");  -  Edit
  02:31:38.708  OBJECT: ReplicatedStorage.Effects.Ults.DrakeValkyrie | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 40662  -  Edit
  02:31:38.708    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.708    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.708    L72:             return require(Effects.UltAssets).Get("Power");  -  Edit
  02:31:38.708  OBJECT: ReplicatedStorage.Effects.Ults.Seiryu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 35674  -  Edit
  02:31:38.708    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.708    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.708  OBJECT: ReplicatedStorage.Effects.Ults.BrazilEsil | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.708    L3: return require(script.Parent.Esil);  -  Edit
  02:31:38.708  OBJECT: ReplicatedStorage.Effects.Ults.BrazilChae | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.708    L3: return require(script.Parent.Chae);  -  Edit
  02:31:38.708  OBJECT: ReplicatedStorage.Effects.Ults.BrazilIgris | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.708    L3: return require(script.Parent.Igris);  -  Edit
  02:31:38.708  OBJECT: ReplicatedStorage.Effects.Ults.BrazilJinWoo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81  -  Edit
  02:31:38.708    L3: return require(script.Parent.JinWoo);  -  Edit
  02:31:38.709  OBJECT: ReplicatedStorage.Effects.Ults.Umbrael | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 39212  -  Edit
  02:31:38.709    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.709    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.709    L56:             return require(Effects.UltAssets).Get("Madara");  -  Edit
  02:31:38.710  OBJECT: ReplicatedStorage.Effects.Ults.Shin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 24784  -  Edit
  02:31:38.710    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.710    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.710  OBJECT: ReplicatedStorage.Effects.Ults.LuXiaotang | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30570  -  Edit
  02:31:38.710    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.710    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.711  OBJECT: ReplicatedStorage.Effects.Ults.Heisuke | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 38195  -  Edit
  02:31:38.711    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.711    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.712  OBJECT: ReplicatedStorage.Effects.Ults.Nagumo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 39984  -  Edit
  02:31:38.712    L6: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.712    L7: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.712  OBJECT: ReplicatedStorage.Effects.Ults.Osaragi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 23689  -  Edit
  02:31:38.712    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.712    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.714  OBJECT: ReplicatedStorage.Effects.Ults.Sakamoto | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 74472  -  Edit
  02:31:38.714    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.714    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.715  OBJECT: ReplicatedStorage.Effects.Ults.Hanayama | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 40645  -  Edit
  02:31:38.715    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.715    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.715  OBJECT: ReplicatedStorage.Effects.Ults.Doppo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 25302  -  Edit
  02:31:38.715    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.715    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.715  OBJECT: ReplicatedStorage.Effects.Ults.Retsu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.715    L3: return require(script.Parent.Akaza);  -  Edit
  02:31:38.716  OBJECT: ReplicatedStorage.Effects.Ults.BakiHanma | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 33477  -  Edit
  02:31:38.716    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.716    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.716  OBJECT: ReplicatedStorage.Effects.Ults.Pickle | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 79  -  Edit
  02:31:38.716    L3: return require(script.Parent.Eren);  -  Edit
  02:31:38.717  OBJECT: ReplicatedStorage.Effects.Ults.Yujiro | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 39496  -  Edit
  02:31:38.717    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.717    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.717  OBJECT: ReplicatedStorage.Effects.Ults.Deku | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 27708  -  Edit
  02:31:38.717    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.717    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.718  OBJECT: ReplicatedStorage.Effects.Ults.Bakugo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 30832  -  Edit
  02:31:38.718    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.718    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.719  OBJECT: ReplicatedStorage.Effects.Ults.Todoroki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 45175  -  Edit
  02:31:38.719    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.719    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.720  OBJECT: ReplicatedStorage.Effects.Ults.Hawks | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 28826  -  Edit
  02:31:38.720    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.720    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.720  OBJECT: ReplicatedStorage.Effects.Ults.AllForOne | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 39735  -  Edit
  02:31:38.720    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.720    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Shigaraki | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 43618  -  Edit
  02:31:38.721    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.721    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Akame | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81  -  Edit
  02:31:38.721    L3: return require(script.Parent.Sagiri);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Leone | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 81  -  Edit
  02:31:38.721    L3: return require(script.Parent.Chobei);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Myne | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 83  -  Edit
  02:31:38.721    L3: return require(script.Parent.Yuzuriha);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Tatsumi | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 83  -  Edit
  02:31:38.721    L3: return require(script.Parent.Gabimaru);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Budo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80  -  Edit
  02:31:38.721    L3: return require(script.Parent.Tenza);  -  Edit
  02:31:38.721  OBJECT: ReplicatedStorage.Effects.Ults.Esdeath | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 83  -  Edit
  02:31:38.721    L3: return require(script.Parent.LordRien);  -  Edit
  02:31:38.722  OBJECT: ReplicatedStorage.Effects.Ults.Casca | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 24113  -  Edit
  02:31:38.722    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.722    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.723  OBJECT: ReplicatedStorage.Effects.Ults.Griffith | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 28990  -  Edit
  02:31:38.723    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.723    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.723  OBJECT: ReplicatedStorage.Effects.Ults.Farnese | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 27704  -  Edit
  02:31:38.723    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.723    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.724  OBJECT: ReplicatedStorage.Effects.Ults.Guts | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 35615  -  Edit
  02:31:38.724    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.724    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.724  OBJECT: ReplicatedStorage.Effects.Ults.Zodd | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 28332  -  Edit
  02:31:38.724    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.724    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.725  OBJECT: ReplicatedStorage.Effects.Ults.Femto | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 28834  -  Edit
  02:31:38.725    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.725    L5: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.725  OBJECT: ReplicatedStorage.Effects.Cutscenes.AriseNormal | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9438  -  Edit
  02:31:38.725    L13: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.725    L14: require(Effects.RocksModule);  -  Edit
  02:31:38.725    L15: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.725    L16: require(Effects.GenericEffects);  -  Edit
  02:31:38.725    L17: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.725    L18: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.725    L19: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.725    L20: require(__OthersModules.PartCache);  -  Edit
  02:31:38.725    L30:     local v6 = require(Indexer.PetsInfo)[p5.Pet];  -  Edit
  02:31:38.726  OBJECT: ReplicatedStorage.Effects.Cutscenes.BeruSpawn | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3210  -  Edit
  02:31:38.726    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.726    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.726    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.726    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.726    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.726    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.726    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.726    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.726  OBJECT: ReplicatedStorage.Effects.Cutscenes.QueenDeath | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2876  -  Edit
  02:31:38.726    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.726    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.726    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.726    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.726    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.726    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.726    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.726    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.726  OBJECT: ReplicatedStorage.Effects.Cutscenes.Arise | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 15286  -  Edit
  02:31:38.726    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.726    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.726    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.727    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.727    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.727    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.727    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.727    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.727    L93:         local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.727    L172:         local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.727    L385:         local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.727    L420:             local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.727    L442:         local WarnModule = require(SharedModules.WarnModule);  -  Edit
  02:31:38.727  OBJECT: ReplicatedStorage.Effects.Cutscenes.BossRoom | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5975  -  Edit
  02:31:38.727    L14: require(Effects.UtilityEffects);  -  Edit
  02:31:38.727    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.727    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.727    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.727    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.727    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.727    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.727    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.727  OBJECT: ReplicatedStorage.Effects.Cutscenes.SnowSpawn | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7955  -  Edit
  02:31:38.727    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.727    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.727    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.727    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.727    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.727    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.727    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.727    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.728  OBJECT: ReplicatedStorage.Effects.Cutscenes.UpgradePet | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9093  -  Edit
  02:31:38.728    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.728    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.728    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.728    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.728    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.728    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.728    L20: local UiLayers = require(SharedModules.Others.UiLayers);  -  Edit
  02:31:38.728    L21: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.728    L22: require(__OthersModules.PartCache);  -  Edit
  02:31:38.728  OBJECT: ReplicatedStorage.Effects.Cutscenes.GateEnter | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10849  -  Edit
  02:31:38.728    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.728    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.728    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.728    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.728    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.728    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.728    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.728    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.728    L316:         require(SharedModules.PartyClient).ShowWorldTeleport(p30.World);  -  Edit
  02:31:38.728    L354:         local ShowWorldTeleport = require(SharedModules.PartyClient).ShowWorldTeleport;  -  Edit
  02:31:38.728  OBJECT: ReplicatedStorage.Effects.Cutscenes.QueenDeath2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2895  -  Edit
  02:31:38.728    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.728    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.728    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.728    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.728    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.728    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.728    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.729    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.729    L73:     require(ReplicatedStorage.Effects.Cutscenes.BeruSpawn2)();  -  Edit
  02:31:38.729  OBJECT: ReplicatedStorage.Effects.Cutscenes.BeruSpawn2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3176  -  Edit
  02:31:38.729    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.729    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.729    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.729    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.729    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.729    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.729    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.729    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.729  OBJECT: ReplicatedStorage.Effects.Cutscenes.Arise2 | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8997  -  Edit
  02:31:38.729    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.729    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.729    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.729    L17: require(Effects.GenericEffects);  -  Edit
  02:31:38.729    L18: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.729    L19: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.729    L20: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.729    L21: require(__OthersModules.PartCache);  -  Edit
  02:31:38.729  OBJECT: ReplicatedStorage.Effects.Cutscenes.StatueAwaken | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3801  -  Edit
  02:31:38.729    L6: local StatueAwake = require(ReplicatedStorage.Effects.StatueAwake);  -  Edit
  02:31:38.729    L7: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.729    L43:     local Icon = require(ReplicatedStorage.__OthersModules.TopbarPlus.Icon);  -  Edit
  02:31:38.730  OBJECT: ReplicatedStorage.Effects.Cutscenes.WorldBossSpawn | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14249  -  Edit
  02:31:38.730    L12: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.730    L13: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.730    L14: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.730    L15: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.730    L16: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.730    L17: local GameSounds = require(SharedModules.Others.GameSounds);  -  Edit
  02:31:38.730    L261:     local Icon = require(ReplicatedStorage.__OthersModules.TopbarPlus.Icon);  -  Edit
  02:31:38.730  OBJECT: ReplicatedStorage.Effects.Cutscenes.AntaresEclipse | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 25308  -  Edit
  02:31:38.730    L13: local UtilityEffects = require(ReplicatedStorage.Effects.UtilityEffects);  -  Edit
  02:31:38.730    L14: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.730    L15: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.730    L16: local AssetsByPlace = require(SharedModules.Others.AssetsByPlace);  -  Edit
  02:31:38.730    L17: local GameSounds = require(SharedModules.Others.GameSounds);  -  Edit
  02:31:38.730    L430:     local Icon = require(ReplicatedStorage.__OthersModules.TopbarPlus.Icon);  -  Edit
  02:31:38.731  OBJECT: ReplicatedStorage.Effects.Cutscenes.DragonRaidCut | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 18035  -  Edit
  02:31:38.731    L10: local UtilityEffects = require(ReplicatedStorage.Effects.UtilityEffects);  -  Edit
  02:31:38.731    L11: local GuiFunctions = require(SharedModules.Others.GuiFunctions);  -  Edit
  02:31:38.731    L12: local GameSounds = require(SharedModules.Others.GameSounds);  -  Edit
  02:31:38.731    L353:     local success, result = pcall(require, ReplicatedStorage.__OthersModules.TopbarPlus.Icon);  -  Edit
  02:31:38.731  OBJECT: ReplicatedStorage.Effects.Arts.BlueHellfire | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2989  -  Edit
  02:31:38.731    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Baram");  -  Edit
  02:31:38.731    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.731    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.731    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.731    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.731    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.731  OBJECT: ReplicatedStorage.Effects.Arts.InfernalReign | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2261  -  Edit
  02:31:38.731    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("HLJinWoo");  -  Edit
  02:31:38.731    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.731    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.731    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.731    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.731    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.731  OBJECT: ReplicatedStorage.Effects.Arts.EmeraldEdge | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2706  -  Edit
  02:31:38.731    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Mihalk");  -  Edit
  02:31:38.731    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.731    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.731    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.731    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.731    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.731  OBJECT: ReplicatedStorage.Effects.Arts.TitanDance | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1716  -  Edit
  02:31:38.731    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Levi");  -  Edit
  02:31:38.731    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.731    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.731    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.732    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.732    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.732  OBJECT: ReplicatedStorage.Effects.Arts.CrimsonOath | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2090  -  Edit
  02:31:38.732    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Igris");  -  Edit
  02:31:38.732    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.732    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.732    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.732    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.732    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.732  OBJECT: ReplicatedStorage.Effects.Arts.AxeRift | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3098  -  Edit
  02:31:38.732    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Stark");  -  Edit
  02:31:38.732    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.732    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.732    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.732    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.732    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.732  OBJECT: ReplicatedStorage.Effects.Arts.ShadowBreak | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7481  -  Edit
  02:31:38.732    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("JinWoo");  -  Edit
  02:31:38.732    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.732    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.732    L16: local GenericEffects = require(Effects.GenericEffects);  -  Edit
  02:31:38.732    L17: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.732    L18: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.732    L19: require(__OthersModules.PartCache);  -  Edit
  02:31:38.732  OBJECT: ReplicatedStorage.Effects.Arts.MoonFall | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1600  -  Edit
  02:31:38.732    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kokushibo");  -  Edit
  02:31:38.732    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.732    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.732    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.732    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.732    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.732  OBJECT: ReplicatedStorage.Effects.Arts.FlameDivine | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2123  -  Edit
  02:31:38.732    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yoriichi");  -  Edit
  02:31:38.733    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.733    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.733    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.733    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.733    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.733  OBJECT: ReplicatedStorage.Effects.Arts.WesilGrace | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2258  -  Edit
  02:31:38.733    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Esil");  -  Edit
  02:31:38.733    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.733    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.733    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.733    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.733    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.733  OBJECT: ReplicatedStorage.Effects.Arts.HwanExecution | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2986  -  Edit
  02:31:38.733    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Hwan");  -  Edit
  02:31:38.733    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.733    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.733    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.733    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.733    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.733  OBJECT: ReplicatedStorage.Effects.Arts.YhamchSpiritBarrage | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5121  -  Edit
  02:31:38.733    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Yhwach");  -  Edit
  02:31:38.733    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.733    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.733    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.733    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.733    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.733  OBJECT: ReplicatedStorage.Effects.Arts.AstaBlackCrimson | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2870  -  Edit
  02:31:38.733    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Asta");  -  Edit
  02:31:38.733    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.733    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.734    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.734    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.734    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.734  OBJECT: ReplicatedStorage.Effects.Arts.KanekiBloodFrenzy | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3324  -  Edit
  02:31:38.734    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kaneki");  -  Edit
  02:31:38.734    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.734    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.735    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.735    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.735    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.735  OBJECT: ReplicatedStorage.Effects.Arts.TankCataclysm | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3334  -  Edit
  02:31:38.735    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Tank");  -  Edit
  02:31:38.735    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.735    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.735    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.735    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.735    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.735  OBJECT: ReplicatedStorage.Effects.Arts.KafkaMeteorDive | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3948  -  Edit
  02:31:38.735    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Kafka");  -  Edit
  02:31:38.735    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.735    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.735    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.735    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.735    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.735  OBJECT: ReplicatedStorage.Effects.Arts.JungleMonarchRush | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1935  -  Edit
  02:31:38.735    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Keran");  -  Edit
  02:31:38.735    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.735    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.735    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.735    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.735    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.735  OBJECT: ReplicatedStorage.Effects.Arts.SangoGetsuga | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2879  -  Edit
  02:31:38.735    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Ichigo");  -  Edit
  02:31:38.735    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.735    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.735    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.735    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.735    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.736  OBJECT: ReplicatedStorage.Effects.Arts.TornadoEarthWrath | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3723  -  Edit
  02:31:38.736    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Tornado");  -  Edit
  02:31:38.736    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.736    L15: require(Effects.RocksModule);  -  Edit
  02:31:38.736    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.736    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.736    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.736  OBJECT: ReplicatedStorage.Effects.Arts.LongInFlameJudgment | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5118  -  Edit
  02:31:38.736    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("JongIn");  -  Edit
  02:31:38.736    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.736    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.736    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.736    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.736    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.736  OBJECT: ReplicatedStorage.Effects.Arts.SaitamaSeriousPunch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3167  -  Edit
  02:31:38.736    L12: local u1 = require(ReplicatedStorage.Effects.UltAssets).Ref("Saitama");  -  Edit
  02:31:38.736    L14: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.736    L15: local RocksModule = require(Effects.RocksModule);  -  Edit
  02:31:38.736    L16: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.736    L17: require(__OthersModules.FastCastRedux);  -  Edit
  02:31:38.736    L18: require(__OthersModules.PartCache);  -  Edit
  02:31:38.736  OBJECT: ReplicatedStorage.Effects.Arts.SeraphVerdict | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2364  -  Edit
  02:31:38.736    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.736    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.736  OBJECT: ReplicatedStorage.Effects.Arts.HeavensJudgment | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2632  -  Edit
  02:31:38.736    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.736    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.736  OBJECT: ReplicatedStorage.Effects.Arts.HaloRend | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 2634  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.SanctuaryBloom | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3145  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.CelestialLance | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3060  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.AureoleThunder | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3167  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.GateOfHeaven | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4399  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.StarfallRequiem | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3185  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.ArchangelCross | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4864  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.737  OBJECT: ReplicatedStorage.Effects.Arts.DivineWings | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4023  -  Edit
  02:31:38.737    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.737    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.738  OBJECT: ReplicatedStorage.Effects.Arts.SunlitPride | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4574  -  Edit
  02:31:38.738    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.738    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.738  OBJECT: ReplicatedStorage.Effects.Arts.AbsoluteGenesis | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4766  -  Edit
  02:31:38.738    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.738    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.738  OBJECT: ReplicatedStorage.Effects.Arts.EclipseCrescent | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8231  -  Edit
  02:31:38.738    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.738    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.738  OBJECT: ReplicatedStorage.Effects.Arts.ScrapfallRend | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8812  -  Edit
  02:31:38.738    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.738    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.738  OBJECT: ReplicatedStorage.Effects.Arts.BlackSunDescent | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9997  -  Edit
  02:31:38.738    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.738    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.739  OBJECT: ReplicatedStorage.Effects.Arts.FrostHalo | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8770  -  Edit
  02:31:38.739    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.739    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.739  OBJECT: ReplicatedStorage.Effects.Arts.SolarLion | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9524  -  Edit
  02:31:38.739    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.739    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.739  OBJECT: ReplicatedStorage.Effects.Arts.WingedReprisal | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7799  -  Edit
  02:31:38.739    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.739    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.739  OBJECT: ReplicatedStorage.Effects.Arts.RiftSeverance | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9839  -  Edit
  02:31:38.739    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.739    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.739  OBJECT: ReplicatedStorage.Effects.Arts.Thunderclaw | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7008  -  Edit
  02:31:38.740    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.740    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.740  OBJECT: ReplicatedStorage.Effects.Arts.BlackSunExecution | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10304  -  Edit
  02:31:38.740    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.740    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.740  OBJECT: ReplicatedStorage.Effects.Arts.WaterPrison | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10100  -  Edit
  02:31:38.740    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.740    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.740  OBJECT: ReplicatedStorage.Effects.Arts.BlackFlameBrand | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8991  -  Edit
  02:31:38.740    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.740    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.740  OBJECT: ReplicatedStorage.Effects.Arts.SeraphGuard | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4788  -  Edit
  02:31:38.740    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.740    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.741  OBJECT: ReplicatedStorage.Effects.Arts.TitansGuillotine | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7862  -  Edit
  02:31:38.741    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.741    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.741  OBJECT: ReplicatedStorage.Effects.Arts.DesertCrescent | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10491  -  Edit
  02:31:38.741    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.741    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.741  OBJECT: ReplicatedStorage.Effects.Arts.SandCoffin | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8608  -  Edit
  02:31:38.741    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.741    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.741  OBJECT: ReplicatedStorage.Effects.Arts.DragonRoar | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8445  -  Edit
  02:31:38.741    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.741    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.742  OBJECT: ReplicatedStorage.Effects.Arts.KingsCommand | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9476  -  Edit
  02:31:38.742    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.742    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.742  OBJECT: ReplicatedStorage.Effects.Arts.VermillionSweep | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5449  -  Edit
  02:31:38.742    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.742    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.742  OBJECT: ReplicatedStorage.Effects.Arts.ChronoCut | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9779  -  Edit
  02:31:38.742    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.742    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.742  OBJECT: ReplicatedStorage.Effects.Arts.Flashpoint | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8150  -  Edit
  02:31:38.742    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.742    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.742  OBJECT: ReplicatedStorage.Effects.Arts.ClockbreakRequiem | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12899  -  Edit
  02:31:38.742    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.742    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.743  OBJECT: ReplicatedStorage.Effects.Arts.MonarchHarpoon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10944  -  Edit
  02:31:38.743    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.743    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.743  OBJECT: ReplicatedStorage.Effects.Arts.Gatebreaker | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10134  -  Edit
  02:31:38.743    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.743    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.743  OBJECT: ReplicatedStorage.Effects.Arts.BloodMoonFang | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 11090  -  Edit
  02:31:38.743    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.743    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.743  OBJECT: ReplicatedStorage.Effects.Arts.SusanooRupture | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10627  -  Edit
  02:31:38.743    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.743    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.744  OBJECT: ReplicatedStorage.Effects.Arts.ArchitectsEdict | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10811  -  Edit
  02:31:38.744    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.744    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.744  OBJECT: ReplicatedStorage.Effects.Arts.EmberSovereign | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9680  -  Edit
  02:31:38.744    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.744    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.744  OBJECT: ReplicatedStorage.Effects.Arts.Cloudsplitter | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10243  -  Edit
  02:31:38.744    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.744    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.744  OBJECT: ReplicatedStorage.Effects.Arts.ApexPredator | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9264  -  Edit
  02:31:38.744    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.744    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.745  OBJECT: ReplicatedStorage.Effects.Arts.TwinFangSpiral | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10199  -  Edit
  02:31:38.745    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.745    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.745  OBJECT: ReplicatedStorage.Effects.Arts.ReaperPromise | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8824  -  Edit
  02:31:38.745    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.745    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.745  OBJECT: ReplicatedStorage.Effects.Arts.NightfallAegis | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7577  -  Edit
  02:31:38.745    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.745    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.745  OBJECT: ReplicatedStorage.Effects.Arts.ScrapVortex | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14297  -  Edit
  02:31:38.745    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.745    L5: local HolyArtsKit = require(Effects.HolyArtsKit);  -  Edit
  02:31:38.746  OBJECT: ReplicatedStorage.Effects.HallPowers.TrickOrTreat | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 55992  -  Edit
  02:31:38.746    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.747  OBJECT: ReplicatedStorage.Effects.HallPowers.BloodmoonManor | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 18467  -  Edit
  02:31:38.747    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.748  OBJECT: ReplicatedStorage.Effects.HallPowers.DragonMonarch | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 49824  -  Edit
  02:31:38.748    L5: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.749  OBJECT: ReplicatedStorage.Effects.HallPowers.Architect | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 36784  -  Edit
  02:31:38.749    L4: local UltKit = require(Effects.UltKit);  -  Edit
  02:31:38.749    L5: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.750  OBJECT: ReplicatedStorage.Effects.HallPowers.EclipseCourt | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 80677  -  Edit
  02:31:38.750    L6: local UltKit = require(ReplicatedStorage.Effects.UltKit);  -  Edit
  02:31:38.750    L7: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.751  OBJECT: ReplicatedStorage.Effects.TalentFX.Kit | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 12125  -  Edit
  02:31:38.751    L9: local ClientData = require(SharedModules.ClientData);  -  Edit
  02:31:38.751    L10: local ExtraFunctions = require(SharedModules.ExtraFunctions);  -  Edit
  02:31:38.751    L11: local UtilityEffects = require(Effects.UtilityEffects);  -  Edit
  02:31:38.751    L52:         u1 = require(Effects.UltKit);  -  Edit
  02:31:38.752  OBJECT: ReplicatedStorage.Effects.TalentFX.Sword | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 75303  -  Edit
  02:31:38.752    L5: local Kit = require(script.Parent.Kit);  -  Edit
  02:31:38.754  OBJECT: ReplicatedStorage.Effects.TalentFX.Shadow | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 91204  -  Edit
  02:31:38.754    L4: local Kit = require(script.Parent.Kit);  -  Edit
  02:31:38.756  OBJECT: ReplicatedStorage.Effects.TalentFX.Utility | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 94298  -  Edit
  02:31:38.756    L6: local Kit = require(script.Parent.Kit);  -  Edit
  02:31:38.759  OBJECT: ReplicatedStorage.Effects.TalentFX.Tree | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 192054  -  Edit
  02:31:38.759    L10: local Kit = require(script.Parent.Kit);  -  Edit
  02:31:38.759    L311:             return require(ReplicatedStorage.SharedModules.Enemies.EnemyController);  -  Edit
  02:31:38.760  OBJECT: ReplicatedStorage.__OthersModules.FastCastRedux | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 1641  -  Edit
  02:31:38.760    L13: local script_ActiveCast = require(script.ActiveCast);  -  Edit
  02:31:38.760    L14: local script_Signal = require(script.Signal);  -  Edit
  02:31:38.760    L15: require(script.Table);  -  Edit
  02:31:38.760    L16: require(script.TypeDefinitions);  -  Edit
  02:31:38.760  OBJECT: ReplicatedStorage.__OthersModules.FastCastRedux.ActiveCast | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 32591  -  Edit
  02:31:38.760    L3: require(script.Parent.TypeDefinitions);  -  Edit
  02:31:38.760    L4: local TypeMarshaller = require(script.Parent.TypeMarshaller);  -  Edit
  02:31:38.760    L9: local Table = require(script.Parent.Table);  -  Edit
  02:31:38.760  OBJECT: ReplicatedStorage.__OthersModules.FastCastRedux.Signal | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5191  -  Edit
  02:31:38.760    L3: require(script.Parent.TypeDefinitions);  -  Edit
  02:31:38.760    L5: local Table = require(script.Parent.Table);  -  Edit
  02:31:38.761  OBJECT: ReplicatedStorage.__OthersModules.PartCache | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5730  -  Edit
  02:31:38.761    L3: local Table = require(script:WaitForChild("Table"));  -  Edit
  02:31:38.761  OBJECT: ReplicatedStorage.__OthersModules.CameraShaker | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4971  -  Edit
  02:31:38.761    L11: local script_CameraShakeInstance = require(script.CameraShakeInstance);  -  Edit
  02:31:38.761    L14: u1.Presets = require(script.CameraShakePresets);  -  Edit
  02:31:38.761  OBJECT: ReplicatedStorage.__OthersModules.CameraShaker.CameraShakePresets | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 4792  -  Edit
  02:31:38.761    L3: local CameraShakeInstance = require(script.Parent.CameraShakeInstance);  -  Edit
  02:31:38.761  OBJECT: ReplicatedStorage.__OthersModules.Janitor | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 9161  -  Edit
  02:31:38.761    L6:     u1 = require(script.Parent.Promise);  -  Edit
  02:31:38.762  OBJECT: ReplicatedStorage.__OthersModules.LightningBolt.LightningSparks | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5400  -  Edit
  02:31:38.762    L3: local script_Parent = require(script.Parent);  -  Edit
  02:31:38.762  OBJECT: ReplicatedStorage.__OthersModules.LightningBolt.LightningExplosion | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 5783  -  Edit
  02:31:38.762    L3: local script_Parent = require(script.Parent);  -  Edit
  02:31:38.762    L4: local LightningSparks = require(script.Parent.LightningSparks);  -  Edit
  02:31:38.768  OBJECT: ReplicatedStorage.__OthersModules.SkillKit | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 212422  -  Edit
  02:31:38.769    L416:     local success, result = pcall(require, SkillKitArise);  -  Edit
  02:31:38.769    L7378:         require(SkillKitFX)(u1, {  -  Edit
  02:31:38.769    L7399:         require(SkillKitScreen)(u1);  -  Edit
  02:31:38.769    L7415:         require(SkillKitSFX)(u1);  -  Edit
  02:31:38.769  OBJECT: ReplicatedStorage.__OthersModules.SkillKitArise | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 14809  -  Edit
  02:31:38.769    L31:             Rocks = require(Effects:WaitForChild("RocksModule", 10)),  -  Edit
  02:31:38.769    L32:             Utility = require(Effects:WaitForChild("UtilityEffects", 10)),  -  Edit
  02:31:38.769    L33:             Data = require(SharedModules:WaitForChild("DataAccess", 10))  -  Edit
  02:31:38.771  OBJECT: ReplicatedStorage.__OthersModules.SkillKitSFX | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 71203  -  Edit
  02:31:38.771    L65:             return require(ReplicatedStorage.SharedModules.ExtraFunctions).GetSoundGroup("Effects");  -  Edit
  02:31:38.771    L170:                     return require(ReplicatedStorage.SharedModules.ExtraFunctions).GetSoundGroup("Effects");  -  Edit
  02:31:38.771    L272:             local success, result = pcall(require, ReplicatedStorage.SharedModules.ClientData);  -  Edit
  02:31:38.772  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 37203  -  Edit
  02:31:38.772    L7: require(script.Types);  -  Edit
  02:31:38.772    L9: local Reference = require(l_script.Reference);  -  Edit
  02:31:38.772    L20:     return require(v1);  -  Edit
  02:31:38.772    L27: local GoodSignal = require(l_script.Packages.GoodSignal);  -  Edit
  02:31:38.772    L28: local Janitor = require(l_script.Packages.Janitor);  -  Edit
  02:31:38.772    L29: local Utility = require(l_script.Utility);  -  Edit
  02:31:38.772    L30: local Themes = require(l_script.Features.Themes);  -  Edit
  02:31:38.772    L31: local Gamepad = require(l_script.Features.Gamepad);  -  Edit
  02:31:38.772    L32: local Overflow = require(l_script.Features.Overflow);  -  Edit
  02:31:38.772    L48: u2.baseTheme = require(Themes2.Default);  -  Edit
  02:31:38.772    L52: u2.container = require(Elements.Container)(u2);  -  Edit
  02:31:38.772    L133:     require(l_script.Attribute);  -  Edit
  02:31:38.772    L205:     u14.widget = v15:add(require(Elements.Widget)(u14, u2));  -  Edit
  02:31:38.772    L741:         p91.notice = require(Elements.Notice)(p91, u2);  -  Edit
  02:31:38.772    L1135:     local v188 = captionJanitor:add(require(Elements.Caption)(p186));  -  Edit
  02:31:38.772    L1203:         dropdown = require(Elements.Dropdown)(p203);  -  Edit
  02:31:38.772    L1229:         p209.indicator = p209.janitor:add(require(Elements.Indicator)(p209, u2));  -  Edit
  02:31:38.772  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Attribute | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 350  -  Edit
  02:31:38.772    L5:     local AppVersion = require(script.Parent.VERSION).getAppVersion();  -  Edit
  02:31:38.772  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Utility | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 20732  -  Edit
  02:31:38.773    L142: local Janitor = require(script.Parent.Packages.Janitor);  -  Edit
  02:31:38.773    L173:     local iconModule = require(u27.iconModule);  -  Edit
  02:31:38.773    L612:         local IconByUID = require(u55.iconModule).getIconByUID(u55.parentIconUID);  -  Edit
  02:31:38.773  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Caption | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 13643  -  Edit
  02:31:38.773    L347:     local iconModule = require(u1.iconModule);  -  Edit
  02:31:38.773  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Container | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 8391  -  Edit
  02:31:38.773    L12:     local u5 = require(script.Parent.Parent.Packages.GoodSignal).new();  -  Edit
  02:31:38.773    L51:                 local Classic = require(script.Parent.Parent.Features.Themes.Classic);  -  Edit
  02:31:38.773  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Menu | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7564  -  Edit
  02:31:38.773    L23:     local iconModule = require(u1.iconModule);  -  Edit
  02:31:38.773    L36:     local Themes = require(script.Parent.Parent.Features.Themes);  -  Edit
  02:31:38.773  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Notice | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 3784  -  Edit
  02:31:38.774    L36:     local Janitor = require(Packages.Janitor);  -  Edit
  02:31:38.774    L37:     local GoodSignal = require(Packages.GoodSignal);  -  Edit
  02:31:38.774    L38:     local Utility = require(Parent.Utility);  -  Edit
  02:31:38.774  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Widget | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 19142  -  Edit
  02:31:38.774    L47:     local u4 = require(script.Parent.Menu)(u1);  -  Edit
  02:31:38.774    L80:     require(script.Parent.Parent.Features.Gamepad).registerButton(TextButton);  -  Edit
  02:31:38.774    L346:     local u21 = require(script.Parent.Parent.Utility).createStagger(0.01, handleLabelAndImageChangesUnstaggered);  -  Edit
  02:31:38.774  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Dropdown | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 13866  -  Edit
  02:31:38.774    L5: local Themes = require(script.Parent.Parent.Features.Themes);  -  Edit
  02:31:38.774    L75:     local iconModule = require(u1.iconModule);  -  Edit
  02:31:38.775  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Gamepad | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 7508  -  Edit
  02:31:38.775    L46:         local Selection = require(script.Parent.Parent.Elements.Selection);  -  Edit
  02:31:38.775  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Overflow | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10261  -  Edit
  02:31:38.775    L10: local Utility = require(script.Parent.Parent.Utility);  -  Edit
  02:31:38.775  OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Themes | CLASS: ModuleScript | RUN CONTEXT: N/A | SOURCE: 10709  -  Edit
  02:31:38.775    L4: local Utility = require(script.Parent.Parent.Utility);  -  Edit
  02:31:38.775    L5: local script_Default = require(script.Default);  -  Edit
  02:31:38.775    L298:         p63 = require(p63);  -  Edit
  02:31:38.777  OBJECT: ReplicatedStorage.__Assets.__Templates.Freecam.FreecamScript | CLASS: LocalScript | RUN CONTEXT: Enum.RunContext.Legacy | SOURCE: 15890  -  Edit
  02:31:38.783  
========== ROOT: Workspace ==========  -  Edit
  02:31:38.799  OBJECT: Workspace.__Main.__World.GuildHall.Script | CLASS: Script | RUN CONTEXT: Enum.RunContext.Legacy | SOURCE: 40  -  Edit
  02:31:38.800  
========== SCAN 11 COMPLETE ==========  -  Edit
  02:31:38.800  No modules were required; no remotes were called.  -  Edit
