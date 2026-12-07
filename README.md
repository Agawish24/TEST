  02:34:02.918  > -- SCAN 13: SERVER EXECUTION INDICATORS
-- READ ONLY. Static source inspection only.

local RunService = game:GetService("RunService")

local patterns = {
	"IsServer",
	"IsClient",
	"DataStoreService",
	"MemoryStoreService",
	"MessagingService",
	"BindToClose",
	"ProcessReceipt",
	"PlayerAdded",
	"PlayerRemoving",
	"OnServerEvent",
	"OnServerInvoke",
	"ReferenceBridge",
	"GENERAL_EVENT"
}

local roots = {
	game:GetService("ReplicatedStorage"),
	game:GetService("ServerScriptService"),
	game:GetService("ServerStorage"),
	workspace
}

local seen = {}
local total = 0

local function readSource(obj)
	local ok, source = pcall(function()
		return obj.Source
	end)

	return ok and source or nil
end

print("========== SCAN 13: SERVER INDICATORS ==========")

for _, root in ipairs(roots) do
	for _, obj in ipairs(root:GetDescendants()) do
		if not seen[obj]
			and (obj:IsA("Script") or obj:IsA("ModuleScript")) then

			seen[obj] = true

			local source = readSource(obj)

			if source then
				local matches = {}

				for lineNo, line in ipairs(string.split(source, "\n")) do
					for _, pattern in ipairs(patterns) do
						if string.find(
							string.lower(line),
							string.lower(pattern),
							1,
							true
							) then
							table.insert(matches, {
								line = lineNo,
								pattern = pattern,
								source = line
							})
						end
					end
				end

				if #matches > 0 then
					total += 1

					print(
						"\nOBJECT:", obj:GetFullName(),
						"| CLASS:", obj.ClassName,
						"| MATCHES:", #matches
					)

					for _, match in ipairs(matches) do
						print(
							"  L" .. match.line,
							"[" .. match.pattern .. "]",
							match.source
						)
					end
				end
			end
		end
	end
end

print("\n========== SCAN 13 SUMMARY ==========")
print("Objects with server indicators:", total)
print("Read-only source inspection complete.")  -  Studio
  02:34:02.931  ========== SCAN 13: SERVER INDICATORS ==========  -  Edit
  02:34:02.945  
OBJECT: ReplicatedStorage.InfiniteMath | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:02.945    L103 [GENERAL_EVENT] 			"general_event", "enemy_event", "pet_event",  -  Edit
  02:34:02.946    L104 [OnServerEvent] 			"fireserver", "invokeserver", "onserverevent",  -  Edit
  02:34:02.970  
OBJECT: ReplicatedStorage.BridgeNet2 | CLASS: ModuleScript | MATCHES: 6  -  Edit
  02:34:02.970    L7 [IsServer] local u1 = RunService:IsServer();  -  Edit
  02:34:02.970    L422 [ReferenceBridge] function v9.ReferenceBridge(p72) -- Line: 279  -  Edit
  02:34:02.970    L425 [ReferenceBridge]         error("[BridgeNet2] ReferenceBridge expects a string name", 2);  -  Edit
  02:34:02.970    L460 [ReferenceBridge]     v75 = v9.ReferenceBridge;  -  Edit
  02:34:02.970    L471 [ReferenceBridge]     v76 = v9.ReferenceBridge;  -  Edit
  02:34:02.970    L511 [PlayerRemoving]         Players.PlayerRemoving:Connect(function(p79) -- Line: 329  -  Edit
  02:34:02.970  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt | CLASS: ModuleScript | MATCHES: 4  -  Edit
  02:34:02.970    L5 [IsServer] local u2 = RunService:IsServer();  -  Edit
  02:34:02.970    L6 [IsClient] local u3 = RunService:IsClient();  -  Edit
  02:34:02.970    L10 [ReferenceBridge] function v1.ReferenceBridge(p6: string) -- Line: 44  -  Edit
  02:34:02.970    L20 [ReferenceBridge]     error("Jolt.ReferenceBridge can only be used on the server or the client.");  -  Edit
  02:34:02.972  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Bridge | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:02.972    L8 [IsServer] local u4 = RunService:IsServer();  -  Edit
  02:34:02.972    L107 [PlayerRemoving]         Players.PlayerRemoving:Connect(function(p29) -- Line: 108  -  Edit
  02:34:02.974  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Server | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:02.974    L373 [OnServerEvent]     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:34:02.974    L374 [OnServerEvent]     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:34:02.974    L375 [PlayerRemoving]     Players.PlayerRemoving:Connect(function(p61) -- Line: 309  -  Edit
  02:34:03.675  
OBJECT: ReplicatedStorage.SharedModules.BoostModule | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.675    L763 [PlayerRemoving] Players.PlayerRemoving:Connect(function(p96) -- Line: 525  -  Edit
  02:34:03.676  
OBJECT: ReplicatedStorage.SharedModules.CooldownModule | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.676    L17 [PlayerRemoving] Players.PlayerRemoving:Connect(function(p7) -- Line: 22  -  Edit
  02:34:03.699  
OBJECT: ReplicatedStorage.SharedModules.ExtraFunctions | CLASS: ModuleScript | MATCHES: 5  -  Edit
  02:34:03.699    L37 [IsClient] local u1 = RunService:IsClient();  -  Edit
  02:34:03.699    L6422 [ReferenceBridge]         BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire({  -  Edit
  02:34:03.699    L6422 [GENERAL_EVENT]         BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire({  -  Edit
  02:34:03.699    L6502 [ReferenceBridge]             BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire(v338);  -  Edit
  02:34:03.699    L6502 [GENERAL_EVENT]             BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire(v338);  -  Edit
  02:34:03.708  
OBJECT: ReplicatedStorage.SharedModules.WarnModule | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:03.708    L1283 [ReferenceBridge]             u44 = u44 or require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.708    L1283 [GENERAL_EVENT]             u44 = u44 or require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.710  
OBJECT: ReplicatedStorage.SharedModules.PetsService | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.710    L11 [IsServer] local u1 = RunService:IsServer();  -  Edit
  02:34:03.716  
OBJECT: ReplicatedStorage.SharedModules.WeaponsModule | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.716    L20 [ReferenceBridge] local u1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:34:03.723  
OBJECT: ReplicatedStorage.SharedModules.DamageFunctions | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:03.723    L8 [IsClient] local v1 = RunService:IsClient();  -  Edit
  02:34:03.723    L9 [IsServer] local v2 = RunService:IsServer();  -  Edit
  02:34:03.723    L2245 [PlayerRemoving] Players.PlayerRemoving:Connect(function(p372) -- Line: 1362  -  Edit
  02:34:03.723  
OBJECT: ReplicatedStorage.SharedModules.DataAccess | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.723    L5 [IsServer] local u1 = RunService:IsServer();  -  Edit
  02:34:03.727  
OBJECT: ReplicatedStorage.SharedModules.ClientData | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.728    L29 [IsServer] if RunService:IsServer() then  -  Edit
  02:34:03.755  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Common | CLASS: ModuleScript | MATCHES: 5  -  Edit
  02:34:03.755    L32 [ReferenceBridge]     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:34:03.755    L32 [GENERAL_EVENT]     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:34:03.755    L33 [ReferenceBridge]     PET_EVENT = BridgeNet2.ReferenceBridge("PET_EVENT"),  -  Edit
  02:34:03.755    L430 [GENERAL_EVENT]     local GENERAL_EVENT = u16.GENERAL_EVENT;  -  Edit
  02:34:03.755    L441 [GENERAL_EVENT]     GENERAL_EVENT:Fire(v103);  -  Edit
  02:34:03.761  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Equipment | CLASS: ModuleScript | MATCHES: 20  -  Edit
  02:34:03.761    L11 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.761    L94 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.761    L95 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.761    L175 [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), Enchants (copy), GetEnchantCost (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.761    L210 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.761    L229 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.761    L429 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:34:03.761    L430 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.762    L1061 [GENERAL_EVENT]     -- upvalues: Common (copy), u6 (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.762    L1075 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.762    L1347 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.762    L1348 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.762    L1702 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), GUI_FUNCTIONS (copy), CLIENT_DATA (copy), ItemsInfo (copy), ShowGemReplaceConfirm (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.762    L1723 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.762    L1737 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.762    L1748 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.762    L1771 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), u7 (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.762    L1776 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.762    L1809 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), PlayerData (copy), GENERAL_EVENT (copy), GetEquippedWeaponArts (copy), Common (copy)  -  Edit
  02:34:03.762    L1845 [GENERAL_EVENT]     GENERAL_EVENT:Fire(v358);  -  Edit
  02:34:03.764  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.GameModes | CLASS: ModuleScript | MATCHES: 48  -  Edit
  02:34:03.764    L10 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.764    L27 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.764    L28 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.764    L36 [GENERAL_EVENT]     -- upvalues: LOCAL_PLAYER (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:34:03.764    L38 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.764    L50 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), LeaveRoomAndClose (copy), u1 (copy), GUI_FUNCTIONS (copy), Common (copy)  -  Edit
  02:34:03.764    L54 [GENERAL_EVENT]         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.764    L58 [GENERAL_EVENT]         GENERAL_EVENT:Fire(v17);  -  Edit
  02:34:03.765    L67 [GENERAL_EVENT]         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.765    L68 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L76 [GENERAL_EVENT]         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.765    L80 [GENERAL_EVENT]         GENERAL_EVENT:Fire(v24);  -  Edit
  02:34:03.765    L86 [GENERAL_EVENT]                 -- upvalues: v (copy), u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.765    L93 [GENERAL_EVENT]                 GENERAL_EVENT:Fire(v28);  -  Edit
  02:34:03.765    L98 [GENERAL_EVENT]             -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.765    L105 [GENERAL_EVENT]             GENERAL_EVENT:Fire(v32);  -  Edit
  02:34:03.765    L111 [GENERAL_EVENT]             -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.765    L117 [GENERAL_EVENT]             GENERAL_EVENT:Fire(v36);  -  Edit
  02:34:03.765    L123 [GENERAL_EVENT]             -- upvalues: u13 (copy), GENERAL_EVENT (ref), GUI_FUNCTIONS (ref)  -  Edit
  02:34:03.765    L143 [GENERAL_EVENT]             GENERAL_EVENT:Fire(v41);  -  Edit
  02:34:03.765    L190 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L191 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L210 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L211 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L219 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L220 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L228 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L229 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L241 [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L259 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L268 [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), REPLICATED_STORAGE (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L282 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L323 [GENERAL_EVENT]         -- upvalues: PLAYER_GUI (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L329 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L354 [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), PLAYER_GUI (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L361 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L374 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L375 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L383 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L384 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L432 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L433 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.765    L443 [GENERAL_EVENT]     -- upvalues: Common (copy), CLIENT_DATA (copy), CastleInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.765    L467 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.766    L500 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.766    L501 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.766    L582 [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.766    L586 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.768  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Guild | CLASS: ModuleScript | MATCHES: 22  -  Edit
  02:34:03.769    L11 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.769    L136 [GENERAL_EVENT]     -- upvalues: Common (copy), PLAYERS (copy), LOCAL_PLAYER (copy), DATA_ACCESS (copy), EXTRA_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L148 [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), v (copy)  -  Edit
  02:34:03.769    L149 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L222 [GENERAL_EVENT]     -- upvalues: u1 (copy), Color3_fromRGB_ret (copy), Color3_fromRGB_ret3 (copy), Color3_fromRGB_ret4 (copy), u2 (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L284 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L345 [GENERAL_EVENT]     -- upvalues: Common (copy), u2 (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L370 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L385 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L394 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L428 [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy), Color3_fromRGB_ret2 (copy), Color3_fromRGB_ret3 (copy), Color3_fromRGB_ret4 (copy), u2 (copy)  -  Edit
  02:34:03.769    L440 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L476 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L527 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), Common (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy)  -  Edit
  02:34:03.769    L529 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L565 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L573 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), GENERAL_EVENT (copy), UDim2_fromScale_ret (copy)  -  Edit
  02:34:03.769    L587 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L599 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L602 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769    L619 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L621 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.769  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Hospital | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:03.769    L4 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.769    L13 [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.769    L19 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.772  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Indexer | CLASS: ModuleScript | MATCHES: 4  -  Edit
  02:34:03.772    L11 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.772    L545 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), CLIENT_DATA (copy), u5 (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:34:03.772    L553 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.772    L568 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.778  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Inventory | CLASS: ModuleScript | MATCHES: 22  -  Edit
  02:34:03.778    L11 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.778    L226 [GENERAL_EVENT]     -- upvalues: u1 (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:34:03.779    L230 [GENERAL_EVENT]         return Common.FireList(GENERAL_EVENT, {  -  Edit
  02:34:03.779    L238 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L277 [GENERAL_EVENT]     -- upvalues: Common (copy), WeaponStacks (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L295 [GENERAL_EVENT]         task.delay(((p47 or 0) + i - 1) * Common.LIST_CHUNK_GAP, GENERAL_EVENT.Fire, GENERAL_EVENT, {  -  Edit
  02:34:03.779    L1291 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L1293 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1302 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), Common (copy), PLAYER_GUI (copy), u7 (copy)  -  Edit
  02:34:03.779    L1304 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1338 [GENERAL_EVENT]     -- upvalues: ExtraHandStep (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L1343 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1828 [GENERAL_EVENT]     -- upvalues: WARN_MODULES (copy), CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L1846 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1866 [GENERAL_EVENT]     -- upvalues: EquipBestRelics (copy), u1 (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy), SUBMENU_BUTTON_SIZE (copy)  -  Edit
  02:34:03.779    L1874 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1892 [GENERAL_EVENT]     -- upvalues: EquipBestAcessorys (copy), u1 (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L1900 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1909 [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L1923 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.779    L1931 [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.779    L1947 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.780  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Mounts | CLASS: ModuleScript | MATCHES: 9  -  Edit
  02:34:03.780    L9 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.780    L228 [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.780    L233 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.780    L241 [GENERAL_EVENT]     -- upvalues: PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.780    L248 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.780    L265 [GENERAL_EVENT]     -- upvalues: ListModes (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.781    L272 [GENERAL_EVENT]     Common.FireList(GENERAL_EVENT, {  -  Edit
  02:34:03.781    L380 [GENERAL_EVENT]     -- upvalues: LOCAL_PLAYER (copy), Common (copy), EXTRA_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.781    L403 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.783  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Pets | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.783    L283 [GENERAL_EVENT]         Common.GENERAL_EVENT:Fire({  -  Edit
  02:34:03.788  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Profile | CLASS: ModuleScript | MATCHES: 38  -  Edit
  02:34:03.788    L10 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.788    L137 [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.788    L165 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.788    L173 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.788    L177 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.788    L246 [GENERAL_EVENT]     -- upvalues: ChosenInTip (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.788    L255 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.788    L263 [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Talents (copy), Common (copy), BalanceInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.788    L288 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L350 [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L365 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L408 [GENERAL_EVENT]     -- upvalues: NextPresetSlot (copy), TalentPresets (copy), Common (copy), CLIENT_DATA (copy), BalanceInfo (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L448 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L456 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), TalentPresets (copy), CLIENT_DATA (copy), BuyPreset (copy), Common (copy), BalanceInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L490 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L501 [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), MaxLength (copy), Common (copy), u73 (ref), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L526 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1124 [GENERAL_EVENT]     -- upvalues: EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L1132 [GENERAL_EVENT]         -- upvalues: EXTRA_FUNCTIONS (ref), u196 (copy), u194 (copy), u195 (copy), CLIENT_DATA (ref), u193 (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.789    L1189 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1204 [GENERAL_EVENT]     -- upvalues: EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:34:03.789    L1206 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1265 [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy), EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), CaptureShortcutKey (copy)  -  Edit
  02:34:03.789    L1270 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1278 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1288 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1314 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1336 [GENERAL_EVENT]     -- upvalues: u3 (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L1340 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1356 [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:34:03.789    L1377 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1386 [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L1397 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1418 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1554 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L1555 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.789    L1562 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.789    L1563 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Progression | CLASS: ModuleScript | MATCHES: 17  -  Edit
  02:34:03.795    L12 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.795    L416 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.795    L417 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L523 [GENERAL_EVENT]     -- upvalues: FireQuestEvent (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:34:03.795    L538 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1050 [GENERAL_EVENT]     -- upvalues: GetSelectedShadows (copy), AutoPickShadows (copy), GENERAL_EVENT (copy), COOLDOWN_MODULES (copy), CLIENT_DATA (copy), ExpeditionCore (copy), Common (copy)  -  Edit
  02:34:03.795    L1073 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1085 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1094 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1117 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1340 [GENERAL_EVENT]     -- upvalues: Recipes (copy), KeyChain (copy), Common (copy), GetRecipeItems (copy), ItemsInfo (copy), HasRecipeItems (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:34:03.795    L1380 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1386 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1598 [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.795    L1606 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.795    L1614 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.795    L1622 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.801  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shadows | CLASS: ModuleScript | MATCHES: 28  -  Edit
  02:34:03.801    L10 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.801    L328 [GENERAL_EVENT]     -- upvalues: ForEachUpgraderSlot (copy), Common (copy), BalanceInfo (copy), PetsInfo (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:34:03.801    L367 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.801    L743 [GENERAL_EVENT]     -- upvalues: ForEachUpgraderSlot (copy), Common (copy), BalanceInfo (copy), EXTRA_FUNCTIONS (copy), ItemsInfo (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:34:03.801    L780 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.801    L907 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.801    L908 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.801    L948 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:34:03.801    L950 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.801    L958 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L959 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L977 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L978 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1060 [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L1089 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1105 [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L1143 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1158 [GENERAL_EVENT]     -- upvalues: PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L1180 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1189 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L1193 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1201 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), PlayerData (copy), OkGreen (copy), u3 (copy)  -  Edit
  02:34:03.802    L1229 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1240 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1352 [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), Enchants (copy), GetEnchantPrice (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.802    L1407 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.802    L1608 [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:34:03.802    L1617 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shop | CLASS: ModuleScript | MATCHES: 25  -  Edit
  02:34:03.805    L13 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.805    L268 [GENERAL_EVENT]     -- upvalues: BuyConfirmed (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L274 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L474 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L476 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L487 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L499 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L608 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L609 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L690 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L691 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L722 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L723 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L752 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L753 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L762 [GENERAL_EVENT]     -- upvalues: SpinWheelClient (copy), REPLICATED_STORAGE (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.805    L778 [GENERAL_EVENT]     GENERAL_EVENT:Fire(v139);  -  Edit
  02:34:03.805    L782 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), GUI_FUNCTIONS (copy), CLIENT_DATA (copy), SpinWheelRules (copy), SpinWheelClient (copy), Common (copy), Buttons (copy), REPLICATED_STORAGE (copy)  -  Edit
  02:34:03.805    L784 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L795 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L816 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.805    L826 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.806    L861 [GENERAL_EVENT]     GENERAL_EVENT:Fire(v143);  -  Edit
  02:34:03.806    L881 [GENERAL_EVENT]     -- upvalues: TrySkipLevels (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:34:03.806    L895 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Upgrades | CLASS: ModuleScript | MATCHES: 26  -  Edit
  02:34:03.810    L10 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.810    L404 [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:34:03.810    L405 [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L480 [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), HookAwayLabel (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:34:03.810    L518 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L553 [GENERAL_EVENT]     GENERAL_EVENT:Fire(v100);  -  Edit
  02:34:03.810    L598 [GENERAL_EVENT]     -- upvalues: BuildExchangeList (copy), Gachas (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.810    L618 [GENERAL_EVENT]             -- upvalues: GENERAL_EVENT (ref), u111 (copy)  -  Edit
  02:34:03.810    L619 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L701 [GENERAL_EVENT]     -- upvalues: Gachas (copy), Common (copy), GENERAL_EVENT (copy), ItemsInfo (copy), ToggleAutoRoll (copy)  -  Edit
  02:34:03.810    L713 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L763 [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.810    L773 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L783 [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), Gachas (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:34:03.810    L794 [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), BuyGacha (copy)  -  Edit
  02:34:03.810    L795 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L815 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L1061 [GENERAL_EVENT]     -- upvalues: Upgrades (copy), CLIENT_DATA (copy), Common (copy), GetNextLevelCosts (copy), u4 (ref), GENERAL_EVENT (copy)  -  Edit
  02:34:03.810    L1100 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L1180 [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), Upgrades (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:34:03.810    L1190 [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), BuyUpgrader (copy)  -  Edit
  02:34:03.810    L1191 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L1211 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.810    L1226 [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), BuildExchangeList (copy), Upgrades (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:34:03.810    L1263 [GENERAL_EVENT]             -- upvalues: GENERAL_EVENT (ref), Attribute (copy)  -  Edit
  02:34:03.810    L1264 [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:34:03.817  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Hud | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:03.817    L11 [ReferenceBridge] local u1 = require(game:GetService("ReplicatedStorage").BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.817    L11 [GENERAL_EVENT] local u1 = require(game:GetService("ReplicatedStorage").BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.831  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Progression | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:03.831    L22 [ReferenceBridge] local u1 = require(REPLICATED_STORAGE.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.831    L22 [GENERAL_EVENT] local u1 = require(REPLICATED_STORAGE.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.834  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Settings | CLASS: ModuleScript | MATCHES: 5  -  Edit
  02:34:03.834    L12 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.834    L403 [GENERAL_EVENT]     -- upvalues: SettingsMenu (copy), SettingsModule (copy), u7 (copy), GENERAL_EVENT (copy), Common (copy), RepaintAll (copy)  -  Edit
  02:34:03.834    L421 [GENERAL_EVENT]                 -- upvalues: u7 (ref), Row (copy), GENERAL_EVENT (ref)  -  Edit
  02:34:03.834    L424 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.834    L432 [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:34:03.838  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Shop | CLASS: ModuleScript | MATCHES: 8  -  Edit
  02:34:03.838    L9 [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:34:03.838    L978 [GENERAL_EVENT]     -- upvalues: Common (copy), DailyRewards (copy), White (copy), GENERAL_EVENT (copy)  -  Edit
  02:34:03.838    L1014 [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), u167 (copy)  -  Edit
  02:34:03.838    L1015 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.838    L1239 [GENERAL_EVENT]     -- upvalues: BattlePass (copy), Common (copy), FillTierReward (copy), GENERAL_EVENT (copy), CLIENT_DATA (copy), PaintTier (copy)  -  Edit
  02:34:03.838    L1251 [GENERAL_EVENT]         -- upvalues: u204 (copy), Common (ref), u203 (copy), FillTierReward (ref), GENERAL_EVENT (ref), CLIENT_DATA (ref), BattlePass (ref), PaintTier (ref)  -  Edit
  02:34:03.838    L1261 [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), v (copy), u206 (copy)  -  Edit
  02:34:03.838    L1262 [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:34:03.847  
OBJECT: ReplicatedStorage.SharedModules.InviteClient | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.847    L10 [ReferenceBridge] local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("INVITE_EVENT");  -  Edit
  02:34:03.850  
OBJECT: ReplicatedStorage.SharedModules.ThirdWeaponVisual | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.850    L546 [PlayerRemoving]     Players.PlayerRemoving:Connect(function(p93) -- Line: 424  -  Edit
  02:34:03.851  
OBJECT: ReplicatedStorage.SharedModules.HouseAdsClient | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.851    L9 [ReferenceBridge] local u1 = BridgeNet2.ReferenceBridge(HouseAdsInfo.Bridge);  -  Edit
  02:34:03.854  
OBJECT: ReplicatedStorage.SharedModules.SpinWheelClient | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:03.854    L8 [ReferenceBridge] local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.854    L8 [GENERAL_EVENT] local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.857  
OBJECT: ReplicatedStorage.SharedModules.Others.GuiFunctions | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.857    L887 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:03.858  
OBJECT: ReplicatedStorage.SharedModules.Others.KeyModule | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.858    L16 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:03.859  
OBJECT: ReplicatedStorage.SharedModules.Others.SettingsModule | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:03.859    L14 [ReferenceBridge] BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.859    L14 [GENERAL_EVENT] BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.859    L15 [ReferenceBridge] local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:34:03.862  
OBJECT: ReplicatedStorage.SharedModules.Others.Interactions | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:03.862    L17 [ReferenceBridge] local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.862    L17 [GENERAL_EVENT] local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:34:03.862    L18 [ReferenceBridge] local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:34:03.863  
OBJECT: ReplicatedStorage.SharedModules.Others.AnalyticsClient | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.863    L4 [ReferenceBridge] local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("ANALYTICS_EVENT");  -  Edit
  02:34:03.870  
OBJECT: ReplicatedStorage.SharedModules.Others.UiLayers | CLASS: ModuleScript | MATCHES: 10  -  Edit
  02:34:03.870    L638 [OnServerEvent]     RemoteEvent.OnServerEvent:Connect(u11.Serve);  -  Edit
  02:34:03.870    L864 [OnServerEvent]     RemoteEvent.OnServerEvent:Connect(function(p110) -- Line: 673  -  Edit
  02:34:03.870    L1065 [IsClient]     if u5[p135] or not RunService:IsClient() then  -  Edit
  02:34:03.870    L1084 [IsClient]     if not u5[p136] and RunService:IsClient() then  -  Edit
  02:34:03.870    L1202 [IsClient]     if not RunService:IsClient() then  -  Edit
  02:34:03.871    L1224 [IsClient]         if u5[v] or not RunService:IsClient() then  -  Edit
  02:34:03.871    L1280 [IsClient]     if u5.__Disable or not RunService:IsClient() then  -  Edit
  02:34:03.871    L1405 [IsClient]     if v177 or not (RunService:IsClient() and u11.IsOnDemand(u176)) then  -  Edit
  02:34:03.871    L1539 [IsClient]     if u190 or not RunService:IsClient() then  -  Edit
  02:34:03.871    L1580 [IsClient]     if v196 or not RunService:IsClient() then  -  Edit
  02:34:03.872  
OBJECT: ReplicatedStorage.SharedModules.Others.GameSounds | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.872    L9 [IsClient] local u1 = RunService:IsClient();  -  Edit
  02:34:03.872  
OBJECT: ReplicatedStorage.SharedModules.Others.UiMode | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.872    L32 [IsClient]     if Attribute == nil and RunService:IsClient() then  -  Edit
  02:34:03.880  
OBJECT: ReplicatedStorage.SharedModules.Others.AssetsByPlace | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:03.880    L6 [IsServer] local u1 = RunService:IsServer();  -  Edit
  02:34:03.880    L303 [OnServerEvent]         RemoteEvent.OnServerEvent:Connect(OnFetch);  -  Edit
  02:34:03.880    L304 [PlayerRemoving]         Players.PlayerRemoving:Connect(function(p32) -- Line: 248  -  Edit
  02:34:03.895  
OBJECT: ReplicatedStorage.SharedModules.Pets.PetsController | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:03.895    L25 [ReferenceBridge] local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:34:03.895    L2306 [PlayerAdded] Players.PlayerAdded:Connect(WatchPlayer);  -  Edit
  02:34:03.895    L2307 [PlayerRemoving] Players.PlayerRemoving:Connect(function(p322) -- Line: 1624  -  Edit
  02:34:03.903  
OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyController | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:03.903    L22 [ReferenceBridge] local v1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:34:03.903    L288 [IsServer] local function IsServerAlive(p77) -- Line: 299  -  Edit
  02:34:03.920  
OBJECT: ReplicatedStorage.SharedModules.Mounts.AquaticModule | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.920    L13 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:03.939  
OBJECT: ReplicatedStorage.Effects.UtilityEffects | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.939    L74 [IsServer]         local v21 = game:GetService("RunService"):IsServer();  -  Edit
  02:34:03.947  
OBJECT: ReplicatedStorage.Effects.UltAssets | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:03.947    L8 [ReferenceBridge] local u1 = BridgeNet2.ReferenceBridge("ASSET_EVENT");  -  Edit
  02:34:03.947    L9 [IsClient] local u2 = RunService:IsClient();  -  Edit
  02:34:03.950  
OBJECT: ReplicatedStorage.Effects.UltKit | CLASS: ModuleScript | MATCHES: 5  -  Edit
  02:34:03.950    L312 [IsClient]     if not RunService:IsClient() then  -  Edit
  02:34:03.950    L435 [IsClient]         if not (u67.ready or (u67.loading or not (u67.folderName and (RunService:IsClient() and os.clock() >= u67.retryAt)))) then  -  Edit
  02:34:03.950    L728 [IsClient]     if u111.Prewarm and RunService:IsClient() then  -  Edit
  02:34:03.950    L732 [IsClient]     if u111.Beams and RunService:IsClient() then  -  Edit
  02:34:03.951    L866 [IsClient]     if u140.Prewarm and RunService:IsClient() then  -  Edit
  02:34:03.957  
OBJECT: ReplicatedStorage.Effects.ArchitectAura | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.957    L1392 [PlayerAdded]     Players.PlayerAdded:Connect(function(p178) -- Line: 475, Name: onPlayer  -  Edit
  02:34:03.966  
OBJECT: ReplicatedStorage.Effects.UltSound | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.966    L9 [IsClient] local u1 = RunService:IsClient();  -  Edit
  02:34:03.977  
OBJECT: ReplicatedStorage.Effects.ApexAura | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.977    L645 [PlayerAdded]     Players.PlayerAdded:Connect(function(p92) -- Line: 488, Name: onPlayer  -  Edit
  02:34:03.982  
OBJECT: ReplicatedStorage.Effects.AngelicKit | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.982    L14 [IsClient] local u1 = RunService:IsClient();  -  Edit
  02:34:03.986  
OBJECT: ReplicatedStorage.Effects.VeteranAura | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.986    L927 [PlayerAdded]     Players.PlayerAdded:Connect(function(p142) -- Line: 572, Name: onPlayer  -  Edit
  02:34:03.990  
OBJECT: ReplicatedStorage.Effects.RankAura | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:03.990    L1099 [PlayerAdded]     Players.PlayerAdded:Connect(Track);  -  Edit
  02:34:04.061  
OBJECT: ReplicatedStorage.Effects.Ults.Drakaina | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.061    L89 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.089  
OBJECT: ReplicatedStorage.Effects.Ults.HLJack | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.089    L24 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.096  
OBJECT: ReplicatedStorage.Effects.Ults.HLVampire | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.096    L827 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.110  
OBJECT: ReplicatedStorage.Effects.Ults.HLPhantom | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.110    L712 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.120  
OBJECT: ReplicatedStorage.Effects.Ults.Ashborn | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:04.120    L26 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.120    L251 [IsClient]     local v47 = u45 and (u41.IsLocal and not u41.Lite) and RunService:IsClient();  -  Edit
  02:34:04.124  
OBJECT: ReplicatedStorage.Effects.Ults.DeathKnight | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.124    L33 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.143  
OBJECT: ReplicatedStorage.Effects.Ults.WitchQuerah | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.143    L717 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.149  
OBJECT: ReplicatedStorage.Effects.Ults.JackOChoi | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.150    L896 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.158  
OBJECT: ReplicatedStorage.Effects.Ults.MummyBaek | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.158    L735 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.185  
OBJECT: ReplicatedStorage.Effects.Ults.SugarWitch | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.185    L1686 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.192  
OBJECT: ReplicatedStorage.Effects.Ults.CountessWesil | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.192    L717 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.198  
OBJECT: ReplicatedStorage.Effects.Ults.Sasha | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.198    L35 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.210  
OBJECT: ReplicatedStorage.Effects.Ults.Misa | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.210    L1060 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.216  
OBJECT: ReplicatedStorage.Effects.Ults.Tsubaki | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.216    L732 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.223  
OBJECT: ReplicatedStorage.Effects.Ults.BlackStar | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.223    L930 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.231  
OBJECT: ReplicatedStorage.Effects.Ults.Crona | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.231    L1009 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.240  
OBJECT: ReplicatedStorage.Effects.Ults.DeathTheKid | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.240    L981 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.248  
OBJECT: ReplicatedStorage.Effects.Ults.Maka | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.248    L753 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.255  
OBJECT: ReplicatedStorage.Effects.Ults.KishinAsura | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.255    L939 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.260  
OBJECT: ReplicatedStorage.Effects.Ults.Chobei | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.260    L32 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.266  
OBJECT: ReplicatedStorage.Effects.Ults.Tenza | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.266    L207 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.272  
OBJECT: ReplicatedStorage.Effects.Ults.Gabimaru | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.273    L43 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.296  
OBJECT: ReplicatedStorage.Effects.Ults.VampireBaran | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.296    L299 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.303  
OBJECT: ReplicatedStorage.Effects.Ults.BloodButler | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.303    L719 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.310  
OBJECT: ReplicatedStorage.Effects.Ults.BruteWerewolfIron | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.310    L896 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.322  
OBJECT: ReplicatedStorage.Effects.Ults.Angelic_Emilia | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.323    L59 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.349  
OBJECT: ReplicatedStorage.Effects.Ults.Divine_Gabimaru | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.349    L43 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.380  
OBJECT: ReplicatedStorage.Effects.Ults.EclipseSaber | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.380    L34 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.384  
OBJECT: ReplicatedStorage.Effects.Ults.EclipseMadara | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.384    L51 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.389  
OBJECT: ReplicatedStorage.Effects.Ults.EclipseKokushibo | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:04.389    L86 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.389    L101 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.394  
OBJECT: ReplicatedStorage.Effects.Ults.EclipseAizen | CLASS: ModuleScript | MATCHES: 2  -  Edit
  02:34:04.395    L342 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.395    L673 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.399  
OBJECT: ReplicatedStorage.Effects.Ults.EclipseNatsu | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.399    L277 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.402  
OBJECT: ReplicatedStorage.Effects.Ults.EclipseMakima | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.402    L206 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.409  
OBJECT: ReplicatedStorage.Effects.Ults.NightmareMonarchV2 | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.409    L68 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.414  
OBJECT: ReplicatedStorage.Effects.Ults.HL26Chae | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.414    L82 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.420  
OBJECT: ReplicatedStorage.Effects.Ults.HL26Igris | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.420    L97 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.426  
OBJECT: ReplicatedStorage.Effects.Ults.HL26Beru | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.426    L76 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.430  
OBJECT: ReplicatedStorage.Effects.Ults.HL26Bellion | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.430    L35 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.437  
OBJECT: ReplicatedStorage.Effects.Ults.Rudo | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.437    L82 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.443  
OBJECT: ReplicatedStorage.Effects.Ults.Zanka | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.444    L74 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.449  
OBJECT: ReplicatedStorage.Effects.Ults.Riyo | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.449    L74 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.458  
OBJECT: ReplicatedStorage.Effects.Ults.Enjin | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.458    L60 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.464  
OBJECT: ReplicatedStorage.Effects.Ults.Jabber | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.464    L63 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.471  
OBJECT: ReplicatedStorage.Effects.Ults.Arkha | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.471    L75 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.477  
OBJECT: ReplicatedStorage.Effects.Ults.Architect | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.477    L15 [IsClient] local v1 = RunService:IsClient();  -  Edit
  02:34:04.484  
OBJECT: ReplicatedStorage.Effects.Ults.BloodMoonSovereign | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.484    L187 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.491  
OBJECT: ReplicatedStorage.Effects.Ults.EmberLancer | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.491    L79 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.496  
OBJECT: ReplicatedStorage.Effects.Ults.WyvernWitch | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.496    L80 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.501  
OBJECT: ReplicatedStorage.Effects.Ults.DrakeValkyrie | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.501    L67 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.509  
OBJECT: ReplicatedStorage.Effects.Ults.Umbrael | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.509    L51 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.723  
OBJECT: ReplicatedStorage.__OthersModules.FastCastRedux.ActiveCast | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.723    L497 [IsClient]     if RunService:IsClient() then  -  Edit
  02:34:04.769  
OBJECT: ReplicatedStorage.__OthersModules.SkillKit | CLASS: ModuleScript | MATCHES: 3  -  Edit
  02:34:04.769    L1767 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.770    L1812 [IsClient] if RunService:IsClient() then  -  Edit
  02:34:04.770    L2237 [IsClient]     if u386 or not RunService:IsClient() then  -  Edit
  02:34:04.771  
OBJECT: ReplicatedStorage.__OthersModules.SkillKitScreen | CLASS: ModuleScript | MATCHES: 1  -  Edit
  02:34:04.771    L558 [IsClient]     if RunService:IsClient() then  -  Edit
  02:34:04.821  
========== SCAN 13 SUMMARY ==========  -  Edit
  02:34:04.821  Objects with server indicators: 110  -  Edit
  02:34:04.821  Read-only source inspection complete.  -  Edit
