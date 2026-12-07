  02:26:47.924  > 
-- SCAN 9: SERVER BOOTSTRAP + GAMEPLAY DISPATCHER DISCOVERY
-- READ ONLY. No remote calls or script modifications.

local containers = {
	game:GetService("ServerScriptService"),
	game:GetService("ServerStorage"),
	game:GetService("Workspace")
}

local function getSource(obj)
	local ok, source = pcall(function()
		return obj.Source
	end)
	return ok and source or nil
end

local function inspectProperties(obj)
	local runContext = "N/A"
	local disabled = "N/A"

	pcall(function()
		runContext = tostring(obj.RunContext)
	end)

	pcall(function()
		disabled = tostring(obj.Disabled)
	end)

	return runContext, disabled
end

print("========== SERVER SCRIPT INVENTORY ==========")

for _, root in ipairs(containers) do
	print("\nCONTAINER:", root:GetFullName())

	for _, obj in ipairs(root:GetDescendants()) do
		if obj:IsA("Script") or obj:IsA("ModuleScript") then
			local runContext, disabled = inspectProperties(obj)
			local source = getSource(obj)

			print(
				"SCRIPT:",
				obj:GetFullName(),
				"| CLASS:", obj.ClassName,
				"| RUNCONTEXT:", runContext,
				"| DISABLED:", disabled,
				"| SOURCE:", source and #source or "UNAVAILABLE"
			)
		end
	end
end

print("\n========== GAMEPLAY DISPATCHER SEARCH ==========")

local terms = {
	'ReferenceBridge("GENERAL_EVENT")',
	'ReferenceBridge("ENEMY_EVENT")',
	'ReferenceBridge("PET_EVENT")',
	'ReferenceBridge("INVITE_EVENT")',
	'ReferenceBridge("ANALYTICS_EVENT")',
	"OnServerEvent",
	"OnServerInvoke",
	":Connect(function",
	":Connect("
}

local total = 0

for _, obj in ipairs(game:GetDescendants()) do
	if obj:IsA("Script") or obj:IsA("LocalScript")
		or obj:IsA("ModuleScript") then

		local source = getSource(obj)

		if source then
			local lines = string.split(source, "\n")
			local hits = {}

			for i, line in ipairs(lines) do
				for _, term in ipairs(terms) do
					if string.find(line, term, 1, true) then
						table.insert(hits, {
							line = i,
							term = term,
							text = line
						})
					end
				end
			end

			if #hits > 0 then
				total += 1
				print("\nSCRIPT:", obj:GetFullName())
				print("CLASS:", obj.ClassName)

				for _, hit in ipairs(hits) do
					print(
						string.format(
							"L%d [%s]: %s",
							hit.line,
							hit.term,
							hit.text
						)
					)
				end
			end
		end
	end
end

print("\n========== SCAN 9 COMPLETE ==========")
print("Scripts with matching lines:", total)
print("Read-only source inspection.")
  -  Studio
  02:26:47.932  ========== SERVER SCRIPT INVENTORY ==========  -  Edit
  02:26:47.932  
CONTAINER: ServerScriptService  -  Edit
  02:26:47.933  
CONTAINER: ServerStorage  -  Edit
  02:26:47.933  
CONTAINER: Workspace  -  Edit
  02:26:47.945  SCRIPT: Workspace.__Main.__World.GuildHall.Script | CLASS: Script | RUNCONTEXT: Enum.RunContext.Legacy | DISABLED: false | SOURCE: 40  -  Edit
  02:26:47.946  
========== GAMEPLAY DISPATCHER SEARCH ==========  -  Edit
  02:26:47.964  
SCRIPT: ReplicatedFirst.CLIntro  -  Edit
  02:26:47.964  CLASS: ModuleScript  -  Edit
  02:26:47.964  L2181 [:Connect(function]:     table.insert(u44, Skip.MouseEnter:Connect(function() -- Line: 1379  -  Edit
  02:26:47.964  L2181 [:Connect(]:     table.insert(u44, Skip.MouseEnter:Connect(function() -- Line: 1379  -  Edit
  02:26:47.964  L2188 [:Connect(function]:     table.insert(u44, Skip.MouseLeave:Connect(function() -- Line: 1382  -  Edit
  02:26:47.964  L2188 [:Connect(]:     table.insert(u44, Skip.MouseLeave:Connect(function() -- Line: 1382  -  Edit
  02:26:47.964  L2195 [:Connect(function]:     table.insert(u44, Skip.Activated:Connect(function() -- Line: 1385  -  Edit
  02:26:47.964  L2195 [:Connect(]:     table.insert(u44, Skip.Activated:Connect(function() -- Line: 1385  -  Edit
  02:26:47.964  L2292 [:Connect(]:         table.insert(u44, RunService.RenderStepped:Connect(update));  -  Edit
  02:26:47.964  L2337 [:Connect(]:         table.insert(u44, RunService.Heartbeat:Connect(update));  -  Edit
  02:26:47.971  
SCRIPT: ReplicatedStorage.BridgeNet2  -  Edit
  02:26:47.971  CLASS: ModuleScript  -  Edit
  02:26:47.971  L302 [:Connect(function]:     return u43._jolt:Connect(function(p45, p46) -- Line: 181  -  Edit
  02:26:47.971  L302 [:Connect(]:     return u43._jolt:Connect(function(p45, p46) -- Line: 181  -  Edit
  02:26:47.971  L318 [:Connect(function]:     u49 = p47:Connect(function(p50, p51) -- Line: 194  -  Edit
  02:26:47.971  L318 [:Connect(]:     u49 = p47:Connect(function(p50, p51) -- Line: 194  -  Edit
  02:26:47.971  L360 [:Connect(]:     return p63._jolt:Connect(p64);  -  Edit
  02:26:47.971  L365 [:Connect(function]:     u67 = p65._jolt:Connect(function(p68) -- Line: 238  -  Edit
  02:26:47.971  L365 [:Connect(]:     u67 = p65._jolt:Connect(function(p68) -- Line: 238  -  Edit
  02:26:47.971  L510 [:Connect(]:         script_Jolt.Server("__BN2_READY"):Connect(MarkReady);  -  Edit
  02:26:47.971  L511 [:Connect(function]:         Players.PlayerRemoving:Connect(function(p79) -- Line: 329  -  Edit
  02:26:47.971  L511 [:Connect(]:         Players.PlayerRemoving:Connect(function(p79) -- Line: 329  -  Edit
  02:26:47.971  
SCRIPT: ReplicatedStorage.BridgeNet2.Jolt.Bridge  -  Edit
  02:26:47.971  CLASS: ModuleScript  -  Edit
  02:26:47.971  L107 [:Connect(function]:         Players.PlayerRemoving:Connect(function(p29) -- Line: 108  -  Edit
  02:26:47.971  L107 [:Connect(]:         Players.PlayerRemoving:Connect(function(p29) -- Line: 108  -  Edit
  02:26:47.971  L127 [:Connect(function]:     u14 = RunService.Heartbeat:Connect(function(p32) -- Line: 123  -  Edit
  02:26:47.971  L127 [:Connect(]:     u14 = RunService.Heartbeat:Connect(function(p32) -- Line: 123  -  Edit
  02:26:47.971  
SCRIPT: ReplicatedStorage.BridgeNet2.Jolt.Client  -  Edit
  02:26:47.971  CLASS: ModuleScript  -  Edit
  02:26:47.972  L118 [:Connect(]:     u6 = u9.OnClientEvent:Connect(onEvent);  -  Edit
  02:26:47.972  L119 [:Connect(]:     u7 = u10.OnClientEvent:Connect(onEvent);  -  Edit
  02:26:47.972  L147 [:Connect(]:         error("Jolt: Client method must be called with \':\' (e.g., event:Connect(callback))", 2);  -  Edit
  02:26:47.972  L150 [:Connect(]:     return p30._signal:Connect(p31);  -  Edit
  02:26:47.972  
SCRIPT: ReplicatedStorage.BridgeNet2.Jolt.Server  -  Edit
  02:26:47.972  CLASS: ModuleScript  -  Edit
  02:26:47.972  L373 [OnServerEvent]:     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:26:47.972  L373 [:Connect(]:     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:26:47.972  L374 [OnServerEvent]:     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:26:47.972  L374 [:Connect(]:     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:26:47.972  L375 [:Connect(function]:     Players.PlayerRemoving:Connect(function(p61) -- Line: 309  -  Edit
  02:26:47.972  L375 [:Connect(]:     Players.PlayerRemoving:Connect(function(p61) -- Line: 309  -  Edit
  02:26:47.972  L411 [:Connect(]:         error("Jolt: Server method must be called with \':\' (e.g., event:Connect(callback))", 2);  -  Edit
  02:26:47.972  L414 [:Connect(]:     return p65._signal:Connect(p66);  -  Edit
  02:26:47.973  
SCRIPT: ReplicatedStorage.BridgeNet2.Jolt.Utils.Signal  -  Edit
  02:26:47.973  CLASS: ModuleScript  -  Edit
  02:26:47.973  L96 [:Connect(function]:     u16 = p14:Connect(function(...) -- Line: 116  -  Edit
  02:26:47.973  L96 [:Connect(]:     u16 = p14:Connect(function(...) -- Line: 116  -  Edit
  02:26:47.973  L130 [:Connect(function]:     u20 = p19:Connect(function(...) -- Line: 144  -  Edit
  02:26:47.973  L130 [:Connect(]:     u20 = p19:Connect(function(...) -- Line: 144  -  Edit
  02:26:48.071  
SCRIPT: ReplicatedStorage.SharedModules.BoostModule  -  Edit
  02:26:48.071  CLASS: ModuleScript  -  Edit
  02:26:48.071  L763 [:Connect(function]: Players.PlayerRemoving:Connect(function(p96) -- Line: 525  -  Edit
  02:26:48.071  L763 [:Connect(]: Players.PlayerRemoving:Connect(function(p96) -- Line: 525  -  Edit
  02:26:48.071  
SCRIPT: ReplicatedStorage.SharedModules.CooldownModule  -  Edit
  02:26:48.071  CLASS: ModuleScript  -  Edit
  02:26:48.071  L17 [:Connect(function]: Players.PlayerRemoving:Connect(function(p7) -- Line: 22  -  Edit
  02:26:48.071  L17 [:Connect(]: Players.PlayerRemoving:Connect(function(p7) -- Line: 22  -  Edit
  02:26:48.077  
SCRIPT: ReplicatedStorage.SharedModules.ExtraFunctions  -  Edit
  02:26:48.078  CLASS: ModuleScript  -  Edit
  02:26:48.078  L5003 [:Connect(function]:             u92.AncestryChanged:Connect(function(p95, p96) -- Line: 1492  -  Edit
  02:26:48.078  L5003 [:Connect(]:             u92.AncestryChanged:Connect(function(p95, p96) -- Line: 1492  -  Edit
  02:26:48.078  L5142 [:Connect(function]:     u126 = UserInputService.InputBegan:Connect(function(p129) -- Line: 1598  -  Edit
  02:26:48.078  L5142 [:Connect(]:     u126 = UserInputService.InputBegan:Connect(function(p129) -- Line: 1598  -  Edit
  02:26:48.078  L6422 [ReferenceBridge("GENERAL_EVENT")]:         BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire({  -  Edit
  02:26:48.078  L6502 [ReferenceBridge("GENERAL_EVENT")]:             BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire(v338);  -  Edit
  02:26:48.079  
SCRIPT: ReplicatedStorage.SharedModules.WarnModule  -  Edit
  02:26:48.079  CLASS: ModuleScript  -  Edit
  02:26:48.079  L899 [:Connect(function]:     LocalPlayer:GetAttributeChangedSignal("NUI_DropsFloor"):Connect(function() -- Line: 672  -  Edit
  02:26:48.079  L899 [:Connect(]:     LocalPlayer:GetAttributeChangedSignal("NUI_DropsFloor"):Connect(function() -- Line: 672  -  Edit
  02:26:48.079  L905 [:Connect(function]:     LocalPlayer:GetAttributeChangedSignal("NUI_ToastsTop"):Connect(function() -- Line: 678  -  Edit
  02:26:48.079  L905 [:Connect(]:     LocalPlayer:GetAttributeChangedSignal("NUI_ToastsTop"):Connect(function() -- Line: 678  -  Edit
  02:26:48.079  L929 [:Connect(function]:     LocalPlayer:GetAttributeChangedSignal("NUI_CoverTop"):Connect(function() -- Line: 698  -  Edit
  02:26:48.079  L929 [:Connect(]:     LocalPlayer:GetAttributeChangedSignal("NUI_CoverTop"):Connect(function() -- Line: 698  -  Edit
  02:26:48.079  L1011 [:Connect(]:         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:26:48.079  L1172 [:Connect(]:         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:26:48.080  L1274 [:Connect(function]:     toast_go.Activated:Connect(function() -- Line: 931  -  Edit
  02:26:48.080  L1274 [:Connect(]:     toast_go.Activated:Connect(function() -- Line: 931  -  Edit
  02:26:48.080  L1283 [ReferenceBridge("GENERAL_EVENT")]:             u44 = u44 or require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.080  L1294 [:Connect(]:                 u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:26:48.080  L1457 [:Connect(]:             u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:26:48.080  L1580 [:Connect(]:         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:26:48.080  L1905 [:Connect(]:         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:26:48.081  
SCRIPT: ReplicatedStorage.SharedModules.WeaponsModule  -  Edit
  02:26:48.081  CLASS: ModuleScript  -  Edit
  02:26:48.081  L20 [ReferenceBridge("ENEMY_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:26:48.081  L1017 [:Connect(function]:     u139.DrawConnection = u140:GetAttributeChangedSignal("DrawWeapon"):Connect(function() -- Line: 903  -  Edit
  02:26:48.081  L1017 [:Connect(]:     u139.DrawConnection = u140:GetAttributeChangedSignal("DrawWeapon"):Connect(function() -- Line: 903  -  Edit
  02:26:48.082  
SCRIPT: ReplicatedStorage.SharedModules.DamageFunctions  -  Edit
  02:26:48.082  CLASS: ModuleScript  -  Edit
  02:26:48.082  L2245 [:Connect(function]: Players.PlayerRemoving:Connect(function(p372) -- Line: 1362  -  Edit
  02:26:48.082  L2245 [:Connect(]: Players.PlayerRemoving:Connect(function(p372) -- Line: 1362  -  Edit
  02:26:48.082  L2258 [:Connect(function]:     v373.AttributeChanged:Connect(function() -- Line: 1375  -  Edit
  02:26:48.082  L2258 [:Connect(]:     v373.AttributeChanged:Connect(function() -- Line: 1375  -  Edit
  02:26:48.082  
SCRIPT: ReplicatedStorage.SharedModules.WaveRunClient  -  Edit
  02:26:48.082  CLASS: ModuleScript  -  Edit
  02:26:48.082  L92 [:Connect(function]:     u13.Bridge:Connect(function(p14) -- Line: 88  -  Edit
  02:26:48.083  L92 [:Connect(]:     u13.Bridge:Connect(function(p14) -- Line: 88  -  Edit
  02:26:48.083  
SCRIPT: ReplicatedStorage.SharedModules.PartyClient  -  Edit
  02:26:48.083  CLASS: ModuleScript  -  Edit
  02:26:48.083  L365 [:Connect(function]:     u34.Bridge:Connect(function(p55) -- Line: 247  -  Edit
  02:26:48.083  L365 [:Connect(]:     u34.Bridge:Connect(function(p55) -- Line: 247  -  Edit
  02:26:48.083  
SCRIPT: ReplicatedStorage.SharedModules.ClientData  -  Edit
  02:26:48.083  CLASS: ModuleScript  -  Edit
  02:26:48.083  L551 [:Connect(function]: __DataSync.OnClientEvent:Connect(function(p90, p91, p92) -- Line: 441  -  Edit
  02:26:48.083  L551 [:Connect(]: __DataSync.OnClientEvent:Connect(function(p90, p91, p92) -- Line: 441  -  Edit
  02:26:48.084  
SCRIPT: ReplicatedStorage.SharedModules.UICreation  -  Edit
  02:26:48.084  CLASS: ModuleScript  -  Edit
  02:26:48.084  L195 [:Connect(function]:     u27.Destroying:Connect(function() -- Line: 209  -  Edit
  02:26:48.084  L195 [:Connect(]:     u27.Destroying:Connect(function() -- Line: 209  -  Edit
  02:26:48.084  L243 [:Connect(function]:         u19 = RunService.RenderStepped:Connect(function(p38) -- Line: 241  -  Edit
  02:26:48.084  L243 [:Connect(]:         u19 = RunService.RenderStepped:Connect(function(p38) -- Line: 241  -  Edit
  02:26:48.085  L287 [:Connect(function]:         u19 = RunService.RenderStepped:Connect(function(p48) -- Line: 241  -  Edit
  02:26:48.085  L287 [:Connect(]:         u19 = RunService.RenderStepped:Connect(function(p48) -- Line: 241  -  Edit
  02:26:48.085  L923 [:Connect(function]:             u19 = RunService.RenderStepped:Connect(function(p120) -- Line: 241  -  Edit
  02:26:48.085  L923 [:Connect(]:             u19 = RunService.RenderStepped:Connect(function(p120) -- Line: 241  -  Edit
  02:26:48.085  L980 [:Connect(function]:             u19 = RunService.RenderStepped:Connect(function(p126) -- Line: 241  -  Edit
  02:26:48.085  L980 [:Connect(]:             u19 = RunService.RenderStepped:Connect(function(p126) -- Line: 241  -  Edit
  02:26:48.085  L1007 [:Connect(function]:                         u19 = RunService.RenderStepped:Connect(function(p129) -- Line: 241  -  Edit
  02:26:48.085  L1007 [:Connect(]:                         u19 = RunService.RenderStepped:Connect(function(p129) -- Line: 241  -  Edit
  02:26:48.085  L1085 [:Connect(function]:     table.insert(u109._connections, u110.MouseEnter:Connect(function() -- Line: 779  -  Edit
  02:26:48.085  L1085 [:Connect(]:     table.insert(u109._connections, u110.MouseEnter:Connect(function() -- Line: 779  -  Edit
  02:26:48.085  L1091 [:Connect(]:     table.insert(u109._connections, u110.MouseLeave:Connect(leave));  -  Edit
  02:26:48.085  L1092 [:Connect(]:     table.insert(u109._connections, u110.SelectionGained:Connect(enter));  -  Edit
  02:26:48.085  L1093 [:Connect(]:     table.insert(u109._connections, u110.SelectionLost:Connect(leave));  -  Edit
  02:26:48.085  L1094 [:Connect(function]:     table.insert(u109._connections, u110.MouseButton1Down:Connect(function() -- Line: 787  -  Edit
  02:26:48.085  L1094 [:Connect(]:     table.insert(u109._connections, u110.MouseButton1Down:Connect(function() -- Line: 787  -  Edit
  02:26:48.085  L1103 [:Connect(function]:     table.insert(u109._connections, u110.MouseButton1Up:Connect(function() -- Line: 794  -  Edit
  02:26:48.085  L1103 [:Connect(]:     table.insert(u109._connections, u110.MouseButton1Up:Connect(function() -- Line: 794  -  Edit
  02:26:48.085  L1133 [:Connect(function]:     table.insert(u109._connections, u110.Activated:Connect(function() -- Line: 807  -  Edit
  02:26:48.085  L1133 [:Connect(]:     table.insert(u109._connections, u110.Activated:Connect(function() -- Line: 807  -  Edit
  02:26:48.085  L1372 [:Connect(function]:                         u19 = RunService.RenderStepped:Connect(function(p163) -- Line: 241  -  Edit
  02:26:48.085  L1372 [:Connect(]:                         u19 = RunService.RenderStepped:Connect(function(p163) -- Line: 241  -  Edit
  02:26:48.085  L1402 [:Connect(function]:                         u19 = RunService.RenderStepped:Connect(function(p170) -- Line: 241  -  Edit
  02:26:48.085  L1402 [:Connect(]:                         u19 = RunService.RenderStepped:Connect(function(p170) -- Line: 241  -  Edit
  02:26:48.085  L1963 [:Connect(function]:                 u19 = RunService.RenderStepped:Connect(function(p248) -- Line: 241  -  Edit
  02:26:48.085  L1963 [:Connect(]:                 u19 = RunService.RenderStepped:Connect(function(p248) -- Line: 241  -  Edit
  02:26:48.085  L2119 [:Connect(function]:         table.insert(u262._connections, u252.DescendantAdded:Connect(function(u268) -- Line: 1433  -  Edit
  02:26:48.085  L2119 [:Connect(]:         table.insert(u262._connections, u252.DescendantAdded:Connect(function(u268) -- Line: 1433  -  Edit
  02:26:48.085  L2145 [:Connect(function]:         table.insert(_connections, PropertyChangedSignal:Connect(function() -- Line: 1454  -  Edit
  02:26:48.085  L2145 [:Connect(]:         table.insert(_connections, PropertyChangedSignal:Connect(function() -- Line: 1454  -  Edit
  02:26:48.085  L2153 [:Connect(function]:             table.insert(_connections2, PropertyChangedSignal2:Connect(function() -- Line: 1459  -  Edit
  02:26:48.085  L2153 [:Connect(]:             table.insert(_connections2, PropertyChangedSignal2:Connect(function() -- Line: 1459  -  Edit
  02:26:48.085  L2159 [:Connect(function]:         table.insert(u262._connections, UserInputService.LastInputTypeChanged:Connect(function() -- Line: 1463  -  Edit
  02:26:48.085  L2159 [:Connect(]:         table.insert(u262._connections, UserInputService.LastInputTypeChanged:Connect(function() -- Line: 1463  -  Edit
  02:26:48.089  
SCRIPT: ReplicatedStorage.SharedModules.ButtonsModule.Common  -  Edit
  02:26:48.090  CLASS: ModuleScript  -  Edit
  02:26:48.090  L32 [ReferenceBridge("GENERAL_EVENT")]:     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:26:48.090  L33 [ReferenceBridge("PET_EVENT")]:     PET_EVENT = BridgeNet2.ReferenceBridge("PET_EVENT"),  -  Edit
  02:26:48.090  L421 [:Connect(function]:     return p90.Activated:Connect(function(...) -- Line: 517  -  Edit
  02:26:48.090  L421 [:Connect(]:     return p90.Activated:Connect(function(...) -- Line: 517  -  Edit
  02:26:48.096  
SCRIPT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shop  -  Edit
  02:26:48.096  CLASS: ModuleScript  -  Edit
  02:26:48.096  L450 [:Connect(]:         p83.DescendantAdded:Connect(InvalidatePriceRules);  -  Edit
  02:26:48.096  L451 [:Connect(]:         p83.DescendantRemoving:Connect(InvalidatePriceRules);  -  Edit
  02:26:48.099  
SCRIPT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.Picker  -  Edit
  02:26:48.099  CLASS: ModuleScript  -  Edit
  02:26:48.099  L164 [:Connect(function]:         u24:GetPropertyChangedSignal("Parent"):Connect(function() -- Line: 231  -  Edit
  02:26:48.099  L164 [:Connect(]:         u24:GetPropertyChangedSignal("Parent"):Connect(function() -- Line: 231  -  Edit
  02:26:48.099  L297 [:Connect(function]:             Frame:GetPropertyChangedSignal("Parent"):Connect(function() -- Line: 231  -  Edit
  02:26:48.099  L297 [:Connect(]:             Frame:GetPropertyChangedSignal("Parent"):Connect(function() -- Line: 231  -  Edit
  02:26:48.099  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Common  -  Edit
  02:26:48.099  CLASS: ModuleScript  -  Edit
  02:26:48.099  L132 [:Connect(function]:     u27 = u24:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 189  -  Edit
  02:26:48.099  L132 [:Connect(]:     u27 = u24:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 189  -  Edit
  02:26:48.099  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Hud  -  Edit
  02:26:48.099  CLASS: ModuleScript  -  Edit
  02:26:48.099  L11 [ReferenceBridge("GENERAL_EVENT")]: local u1 = require(game:GetService("ReplicatedStorage").BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.099  L147 [:Connect(function]:     u26.InputBegan:Connect(function(p28) -- Line: 127  -  Edit
  02:26:48.100  L147 [:Connect(]:     u26.InputBegan:Connect(function(p28) -- Line: 127  -  Edit
  02:26:48.100  L208 [:Connect(function]:                     u35.InputBegan:Connect(function(p39) -- Line: 127  -  Edit
  02:26:48.100  L208 [:Connect(]:                     u35.InputBegan:Connect(function(p39) -- Line: 127  -  Edit
  02:26:48.100  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Indexer  -  Edit
  02:26:48.100  CLASS: ModuleScript  -  Edit
  02:26:48.100  L209 [:Connect(function]:     Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 180  -  Edit
  02:26:48.100  L209 [:Connect(]:     Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 180  -  Edit
  02:26:48.101  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Profile  -  Edit
  02:26:48.101  CLASS: ModuleScript  -  Edit
  02:26:48.101  L515 [:Connect(function]:     u75.Activated:Connect(function() -- Line: 358  -  Edit
  02:26:48.101  L515 [:Connect(]:     u75.Activated:Connect(function() -- Line: 358  -  Edit
  02:26:48.101  L839 [:Connect(function]:                 PresetName.Focused:Connect(function() -- Line: 580  -  Edit
  02:26:48.101  L839 [:Connect(]:                 PresetName.Focused:Connect(function() -- Line: 580  -  Edit
  02:26:48.101  L845 [:Connect(function]:                 PresetName.FocusLost:Connect(function() -- Line: 585  -  Edit
  02:26:48.101  L845 [:Connect(]:                 PresetName.FocusLost:Connect(function() -- Line: 585  -  Edit
  02:26:48.102  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Progression  -  Edit
  02:26:48.102  CLASS: ModuleScript  -  Edit
  02:26:48.102  L22 [ReferenceBridge("GENERAL_EVENT")]: local u1 = require(REPLICATED_STORAGE.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.102  L98 [:Connect(function]:     ClaimAll.Button.Activated:Connect(function() -- Line: 117  -  Edit
  02:26:48.102  L98 [:Connect(]:     ClaimAll.Button.Activated:Connect(function() -- Line: 117  -  Edit
  02:26:48.102  L290 [:Connect(function]:     u42.Destroying:Connect(function() -- Line: 250  -  Edit
  02:26:48.102  L290 [:Connect(]:     u42.Destroying:Connect(function() -- Line: 250  -  Edit
  02:26:48.102  L429 [:Connect(function]:     u68.Button.Activated:Connect(function() -- Line: 370  -  Edit
  02:26:48.102  L429 [:Connect(]:     u68.Button.Activated:Connect(function() -- Line: 370  -  Edit
  02:26:48.102  L760 [:Connect(function]:     u128.Activated:Connect(function() -- Line: 625  -  Edit
  02:26:48.102  L760 [:Connect(]:     u128.Activated:Connect(function() -- Line: 625  -  Edit
  02:26:48.102  L894 [:Connect(function]:         REPLICATED_STORAGE:GetAttributeChangedSignal("DateTime"):Connect(function() -- Line: 693  -  Edit
  02:26:48.102  L894 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal("DateTime"):Connect(function() -- Line: 693  -  Edit
  02:26:48.102  L1194 [:Connect(function]:     Main.Parent:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 910  -  Edit
  02:26:48.102  L1194 [:Connect(]:     Main.Parent:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 910  -  Edit
  02:26:48.103  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Settings  -  Edit
  02:26:48.103  CLASS: ModuleScript  -  Edit
  02:26:48.103  L527 [:Connect(function]:     u73.Frame.Main.Slider.InputBegan:Connect(function(p74) -- Line: 310  -  Edit
  02:26:48.103  L527 [:Connect(]:     u73.Frame.Main.Slider.InputBegan:Connect(function(p74) -- Line: 310  -  Edit
  02:26:48.103  L539 [:Connect(function]:         local u77 = UserInputService.InputChanged:Connect(function(p76) -- Line: 321  -  Edit
  02:26:48.103  L539 [:Connect(]:         local u77 = UserInputService.InputChanged:Connect(function(p76) -- Line: 321  -  Edit
  02:26:48.103  L545 [:Connect(function]:         u75 = UserInputService.InputEnded:Connect(function(p78) -- Line: 326  -  Edit
  02:26:48.103  L545 [:Connect(]:         u75 = UserInputService.InputEnded:Connect(function(p78) -- Line: 326  -  Edit
  02:26:48.103  L638 [:Connect(function]:         u93.Frame.Main.Slider.InputBegan:Connect(function(p94) -- Line: 310  -  Edit
  02:26:48.103  L638 [:Connect(]:         u93.Frame.Main.Slider.InputBegan:Connect(function(p94) -- Line: 310  -  Edit
  02:26:48.103  L650 [:Connect(function]:             local u97 = UserInputService.InputChanged:Connect(function(p96) -- Line: 321  -  Edit
  02:26:48.103  L650 [:Connect(]:             local u97 = UserInputService.InputChanged:Connect(function(p96) -- Line: 321  -  Edit
  02:26:48.103  L656 [:Connect(function]:             u95 = UserInputService.InputEnded:Connect(function(p98) -- Line: 326  -  Edit
  02:26:48.103  L656 [:Connect(]:             u95 = UserInputService.InputEnded:Connect(function(p98) -- Line: 326  -  Edit
  02:26:48.103  L772 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("GroupRank"):Connect(function() -- Line: 451  -  Edit
  02:26:48.103  L772 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("GroupRank"):Connect(function() -- Line: 451  -  Edit
  02:26:48.104  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Shop  -  Edit
  02:26:48.104  CLASS: ModuleScript  -  Edit
  02:26:48.104  L663 [:Connect(function]:         SeasonExchange.Activated:Connect(function() -- Line: 510  -  Edit
  02:26:48.104  L663 [:Connect(]:         SeasonExchange.Activated:Connect(function() -- Line: 510  -  Edit
  02:26:48.104  
SCRIPT: ReplicatedStorage.SharedModules.UpdateModule.Systems.VirtualGrid  -  Edit
  02:26:48.105  CLASS: ModuleScript  -  Edit
  02:26:48.105  L198 [:Connect(]:     table.insert(u8, PropertyChangedSignal:Connect(v6.Refresh));  -  Edit
  02:26:48.105  L200 [:Connect(]:     table.insert(u8, PropertyChangedSignal2:Connect(v6.Refresh));  -  Edit
  02:26:48.105  L202 [:Connect(]:     table.insert(u8, PropertyChangedSignal3:Connect(v6.Refresh));  -  Edit
  02:26:48.105  L204 [:Connect(]:     table.insert(u8, PropertyChangedSignal4:Connect(v6.Refresh));  -  Edit
  02:26:48.105  L208 [:Connect(]:         table.insert(u8, PropertyChangedSignal5:Connect(v6.Refresh));  -  Edit
  02:26:48.105  
SCRIPT: ReplicatedStorage.SharedModules.InviteClient  -  Edit
  02:26:48.105  CLASS: ModuleScript  -  Edit
  02:26:48.105  L10 [ReferenceBridge("INVITE_EVENT")]: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("INVITE_EVENT");  -  Edit
  02:26:48.106  L69 [:Connect(function]:         SocialService.GameInvitePromptClosed:Connect(function(p11, p12) -- Line: 40  -  Edit
  02:26:48.106  L69 [:Connect(]:         SocialService.GameInvitePromptClosed:Connect(function(p11, p12) -- Line: 40  -  Edit
  02:26:48.106  L83 [:Connect(]:         LocalPlayer:GetAttributeChangedSignal("InviteCount"):Connect(Update);  -  Edit
  02:26:48.106  L84 [:Connect(function]:         u1:Connect(function(p13) -- Line: 48  -  Edit
  02:26:48.106  L84 [:Connect(]:         u1:Connect(function(p13) -- Line: 48  -  Edit
  02:26:48.106  
SCRIPT: ReplicatedStorage.SharedModules.ThirdWeaponVisual  -  Edit
  02:26:48.106  CLASS: ModuleScript  -  Edit
  02:26:48.106  L540 [:Connect(]:     RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.106  L546 [:Connect(function]:     Players.PlayerRemoving:Connect(function(p93) -- Line: 424  -  Edit
  02:26:48.106  L546 [:Connect(]:     Players.PlayerRemoving:Connect(function(p93) -- Line: 424  -  Edit
  02:26:48.106  
SCRIPT: ReplicatedStorage.SharedModules.HouseAdsClient  -  Edit
  02:26:48.106  CLASS: ModuleScript  -  Edit
  02:26:48.106  L137 [:Connect(function]: u1:Connect(function(p20) -- Line: 114  -  Edit
  02:26:48.106  L137 [:Connect(]: u1:Connect(function(p20) -- Line: 114  -  Edit
  02:26:48.107  
SCRIPT: ReplicatedStorage.SharedModules.HouseAdsMedia  -  Edit
  02:26:48.107  CLASS: ModuleScript  -  Edit
  02:26:48.107  L274 [:Connect(]:             u2 = RunService.Heartbeat:Connect(Step);  -  Edit
  02:26:48.107  L329 [:Connect(function]:         table.insert(u27.Links, u23.Button.Activated:Connect(function() -- Line: 167  -  Edit
  02:26:48.107  L329 [:Connect(]:         table.insert(u27.Links, u23.Button.Activated:Connect(function() -- Line: 167  -  Edit
  02:26:48.107  
SCRIPT: ReplicatedStorage.SharedModules.SpinWheelClient  -  Edit
  02:26:48.107  CLASS: ModuleScript  -  Edit
  02:26:48.107  L8 [ReferenceBridge("GENERAL_EVENT")]: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.108  
SCRIPT: ReplicatedStorage.SharedModules.Others.GuiFunctions  -  Edit
  02:26:48.108  CLASS: ModuleScript  -  Edit
  02:26:48.108  L347 [:Connect(function]:     u40 = RunService.Heartbeat:Connect(function(p41) -- Line: 299  -  Edit
  02:26:48.108  L347 [:Connect(]:     u40 = RunService.Heartbeat:Connect(function(p41) -- Line: 299  -  Edit
  02:26:48.108  L517 [:Connect(]:         u6 = RunService.RenderStepped:Connect(UpdateDrops);  -  Edit
  02:26:48.108  L894 [:Connect(function]:         u126 = LocalPlayer:GetAttributeChangedSignal(UiMode.ATTRIBUTE):Connect(function() -- Line: 766  -  Edit
  02:26:48.108  L894 [:Connect(]:         u126 = LocalPlayer:GetAttributeChangedSignal(UiMode.ATTRIBUTE):Connect(function() -- Line: 766  -  Edit
  02:26:48.108  
SCRIPT: ReplicatedStorage.SharedModules.Others.MusicModule  -  Edit
  02:26:48.108  CLASS: ModuleScript  -  Edit
  02:26:48.108  L87 [:Connect(function]: u4.MusicLoop = Music.Ended:Connect(function() -- Line: 155  -  Edit
  02:26:48.108  L87 [:Connect(]: u4.MusicLoop = Music.Ended:Connect(function() -- Line: 155  -  Edit
  02:26:48.108  
SCRIPT: ReplicatedStorage.SharedModules.Others.SettingsModule  -  Edit
  02:26:48.108  CLASS: ModuleScript  -  Edit
  02:26:48.108  L14 [ReferenceBridge("GENERAL_EVENT")]: BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.108  L15 [ReferenceBridge("PET_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.108  L84 [:Connect(function]:         workspace.__Main.__World.DescendantAdded:Connect(function(p12) -- Line: 105  -  Edit
  02:26:48.109  L84 [:Connect(]:         workspace.__Main.__World.DescendantAdded:Connect(function(p12) -- Line: 105  -  Edit
  02:26:48.109  
SCRIPT: ReplicatedStorage.SharedModules.Others.Interactions  -  Edit
  02:26:48.109  CLASS: ModuleScript  -  Edit
  02:26:48.109  L17 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.109  L18 [ReferenceBridge("PET_EVENT")]: local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.109  L44 [:Connect(function]:             }, true):GetMarkerReachedSignal("Hit"):Connect(function() -- Line: 55  -  Edit
  02:26:48.109  L44 [:Connect(]:             }, true):GetMarkerReachedSignal("Hit"):Connect(function() -- Line: 55  -  Edit
  02:26:48.109  L177 [:Connect(function]:                 u17.Model.SpawnPrompt.Triggered:Connect(function() -- Line: 213  -  Edit
  02:26:48.109  L177 [:Connect(]:                 u17.Model.SpawnPrompt.Triggered:Connect(function() -- Line: 213  -  Edit
  02:26:48.109  L206 [:Connect(function]:             ProximityPrompt.Triggered:Connect(function() -- Line: 248  -  Edit
  02:26:48.109  L206 [:Connect(]:             ProximityPrompt.Triggered:Connect(function() -- Line: 248  -  Edit
  02:26:48.109  L250 [:Connect(function]:             ProximityPrompt.Triggered:Connect(function() -- Line: 300  -  Edit
  02:26:48.109  L250 [:Connect(]:             ProximityPrompt.Triggered:Connect(function() -- Line: 300  -  Edit
  02:26:48.109  L285 [:Connect(function]:                 ProximityPrompt.Triggered:Connect(function() -- Line: 340  -  Edit
  02:26:48.109  L285 [:Connect(]:                 ProximityPrompt.Triggered:Connect(function() -- Line: 340  -  Edit
  02:26:48.109  L329 [:Connect(function]:                 ProximityPrompt.Triggered:Connect(function() -- Line: 392  -  Edit
  02:26:48.109  L329 [:Connect(]:                 ProximityPrompt.Triggered:Connect(function() -- Line: 392  -  Edit
  02:26:48.109  L450 [:Connect(function]:     v25:GetMarkerReachedSignal("Hit"):Connect(function() -- Line: 502  -  Edit
  02:26:48.109  L450 [:Connect(]:     v25:GetMarkerReachedSignal("Hit"):Connect(function() -- Line: 502  -  Edit
  02:26:48.109  
SCRIPT: ReplicatedStorage.SharedModules.Others.AnalyticsClient  -  Edit
  02:26:48.109  CLASS: ModuleScript  -  Edit
  02:26:48.109  L4 [ReferenceBridge("ANALYTICS_EVENT")]: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("ANALYTICS_EVENT");  -  Edit
  02:26:48.111  
SCRIPT: ReplicatedStorage.SharedModules.Others.UiLayers  -  Edit
  02:26:48.111  CLASS: ModuleScript  -  Edit
  02:26:48.111  L638 [OnServerEvent]:     RemoteEvent.OnServerEvent:Connect(u11.Serve);  -  Edit
  02:26:48.111  L638 [:Connect(]:     RemoteEvent.OnServerEvent:Connect(u11.Serve);  -  Edit
  02:26:48.111  L864 [OnServerEvent]:     RemoteEvent.OnServerEvent:Connect(function(p110) -- Line: 673  -  Edit
  02:26:48.111  L864 [:Connect(function]:     RemoteEvent.OnServerEvent:Connect(function(p110) -- Line: 673  -  Edit
  02:26:48.111  L864 [:Connect(]:     RemoteEvent.OnServerEvent:Connect(function(p110) -- Line: 673  -  Edit
  02:26:48.111  L1165 [:Connect(]:                     table.insert(u143, PropertyChangedSignal:Connect(Fit));  -  Edit
  02:26:48.111  L1167 [:Connect(]:                     table.insert(u143, PropertyChangedSignal2:Connect(Fit));  -  Edit
  02:26:48.111  L1174 [:Connect(]:         u141:GetPropertyChangedSignal("Parent"):Connect(Hook);  -  Edit
  02:26:48.112  
SCRIPT: ReplicatedStorage.SharedModules.Others.GuiClassic  -  Edit
  02:26:48.112  CLASS: ModuleScript  -  Edit
  02:26:48.112  L129 [:Connect(]:             p25:GetPropertyChangedSignal("Visible"):Connect(QueueTopbar);  -  Edit
  02:26:48.112  L136 [:Connect(]:             child:GetPropertyChangedSignal("Visible"):Connect(QueueTopbar);  -  Edit
  02:26:48.112  L140 [:Connect(function]:     p24.ChildAdded:Connect(function(p26) -- Line: 148  -  Edit
  02:26:48.112  L140 [:Connect(]:     p24.ChildAdded:Connect(function(p26) -- Line: 148  -  Edit
  02:26:48.112  L144 [:Connect(]:             p26:GetPropertyChangedSignal("Visible"):Connect(QueueTopbar);  -  Edit
  02:26:48.112  L152 [:Connect(]:     p24.ChildRemoved:Connect(QueueTopbar);  -  Edit
  02:26:48.112  L398 [:Connect(function]:         u54.MouseEnter = p50.MouseEnter:Connect(function() -- Line: 330  -  Edit
  02:26:48.112  L398 [:Connect(]:         u54.MouseEnter = p50.MouseEnter:Connect(function() -- Line: 330  -  Edit
  02:26:48.112  L402 [:Connect(function]:         u54.MouseLeave = p50.MouseLeave:Connect(function() -- Line: 333  -  Edit
  02:26:48.112  L402 [:Connect(]:         u54.MouseLeave = p50.MouseLeave:Connect(function() -- Line: 333  -  Edit
  02:26:48.112  L406 [:Connect(function]:         u54.SelectionGained = p50.SelectionGained:Connect(function() -- Line: 336  -  Edit
  02:26:48.112  L406 [:Connect(]:         u54.SelectionGained = p50.SelectionGained:Connect(function() -- Line: 336  -  Edit
  02:26:48.112  L410 [:Connect(function]:         u54.SelectionLost = p50.SelectionLost:Connect(function() -- Line: 339  -  Edit
  02:26:48.112  L410 [:Connect(]:         u54.SelectionLost = p50.SelectionLost:Connect(function() -- Line: 339  -  Edit
  02:26:48.112  L414 [:Connect(function]:         u54.Destroying = p50.Destroying:Connect(function() -- Line: 342  -  Edit
  02:26:48.112  L414 [:Connect(]:         u54.Destroying = p50.Destroying:Connect(function() -- Line: 342  -  Edit
  02:26:48.112  L610 [:Connect(function]:         u79.NumberChanged = u79.NumberValue.Changed:Connect(function() -- Line: 482  -  Edit
  02:26:48.113  L610 [:Connect(]:         u79.NumberChanged = u79.NumberValue.Changed:Connect(function() -- Line: 482  -  Edit
  02:26:48.113  L1251 [:Connect(function]:                 u149.Activated = u150.Action.Activated:Connect(function() -- Line: 890  -  Edit
  02:26:48.113  L1251 [:Connect(]:                 u149.Activated = u150.Action.Activated:Connect(function() -- Line: 890  -  Edit
  02:26:48.113  L1256 [:Connect(function]:                 u149.Destroying = v.Destroying:Connect(function() -- Line: 894  -  Edit
  02:26:48.113  L1256 [:Connect(]:                 u149.Destroying = v.Destroying:Connect(function() -- Line: 894  -  Edit
  02:26:48.113  
SCRIPT: ReplicatedStorage.SharedModules.Others.AssetsByPlace  -  Edit
  02:26:48.113  CLASS: ModuleScript  -  Edit
  02:26:48.113  L303 [OnServerEvent]:         RemoteEvent.OnServerEvent:Connect(OnFetch);  -  Edit
  02:26:48.113  L303 [:Connect(]:         RemoteEvent.OnServerEvent:Connect(OnFetch);  -  Edit
  02:26:48.113  L304 [:Connect(function]:         Players.PlayerRemoving:Connect(function(p32) -- Line: 248  -  Edit
  02:26:48.113  L304 [:Connect(]:         Players.PlayerRemoving:Connect(function(p32) -- Line: 248  -  Edit
  02:26:48.114  
SCRIPT: ReplicatedStorage.SharedModules.Pets.PetClass  -  Edit
  02:26:48.114  CLASS: ModuleScript  -  Edit
  02:26:48.114  L564 [:Connect(function]:     u81.Connections = { Folder:GetAttributeChangedSignal("Target"):Connect(function() -- Line: 549  -  Edit
  02:26:48.114  L564 [:Connect(]:     u81.Connections = { Folder:GetAttributeChangedSignal("Target"):Connect(function() -- Line: 549  -  Edit
  02:26:48.114  L688 [:Connect(function]:     u88.UltConnection = u91:GetAttributeChangedSignal("InUlt"):Connect(function() -- Line: 634  -  Edit
  02:26:48.114  L688 [:Connect(]:     u88.UltConnection = u91:GetAttributeChangedSignal("InUlt"):Connect(function() -- Line: 634  -  Edit
  02:26:48.114  
SCRIPT: ReplicatedStorage.SharedModules.Pets.PetBillboardClass  -  Edit
  02:26:48.114  CLASS: ModuleScript  -  Edit
  02:26:48.114  L91 [:Connect(]:         u5 = RunService.Heartbeat:Connect(StepDriver);  -  Edit
  02:26:48.114  L208 [:Connect(]:                 u5 = RunService.Heartbeat:Connect(StepDriver);  -  Edit
  02:26:48.114  L243 [:Connect(]:             u5 = RunService.Heartbeat:Connect(StepDriver);  -  Edit
  02:26:48.116  
SCRIPT: ReplicatedStorage.SharedModules.Pets.PetsController  -  Edit
  02:26:48.116  CLASS: ModuleScript  -  Edit
  02:26:48.116  L25 [ReferenceBridge("PET_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.116  L559 [:Connect(]:         table.insert(u102.FolderConnections, v103.ChildAdded:Connect(v104));  -  Edit
  02:26:48.116  L560 [:Connect(]:         table.insert(u102.FolderConnections, v103.ChildRemoved:Connect(v104));  -  Edit
  02:26:48.116  L1644 [:Connect(function]: UserInputService.InputBegan:Connect(function(p236, p237) -- Line: 1204  -  Edit
  02:26:48.116  L1644 [:Connect(]: UserInputService.InputBegan:Connect(function(p236, p237) -- Line: 1204  -  Edit
  02:26:48.116  L1716 [:Connect(function]: UserInputService.InputEnded:Connect(function(p246, p247) -- Line: 1229  -  Edit
  02:26:48.116  L1716 [:Connect(]: UserInputService.InputEnded:Connect(function(p246, p247) -- Line: 1229  -  Edit
  02:26:48.116  L2303 [:Connect(]:     u30[u317] = { u317:GetAttributeChangedSignal("PetsArise"):Connect(v321), u317:GetAttributeChangedSignal("Loaded"):Connect(v321) };  -  Edit
  02:26:48.116  L2306 [:Connect(]: Players.PlayerAdded:Connect(WatchPlayer);  -  Edit
  02:26:48.116  L2307 [:Connect(function]: Players.PlayerRemoving:Connect(function(p322) -- Line: 1624  -  Edit
  02:26:48.116  L2307 [:Connect(]: Players.PlayerRemoving:Connect(function(p322) -- Line: 1624  -  Edit
  02:26:48.116  L2322 [:Connect(function]: __Pets.ChildAdded:Connect(function(p323) -- Line: 1635  -  Edit
  02:26:48.116  L2322 [:Connect(]: __Pets.ChildAdded:Connect(function(p323) -- Line: 1635  -  Edit
  02:26:48.116  L2330 [:Connect(function]: __Pets.ChildRemoved:Connect(function(p325) -- Line: 1641  -  Edit
  02:26:48.116  L2330 [:Connect(]: __Pets.ChildRemoved:Connect(function(p325) -- Line: 1641  -  Edit
  02:26:48.116  L2365 [:Connect(]: RunService.Heartbeat:Connect(HandleTarget);  -  Edit
  02:26:48.116  L2366 [:Connect(]: Client.ChildAdded:Connect(SweepGui);  -  Edit
  02:26:48.116  L2367 [:Connect(function]: RunService.PreRender:Connect(function() -- Line: 1668  -  Edit
  02:26:48.116  L2367 [:Connect(]: RunService.PreRender:Connect(function() -- Line: 1668  -  Edit
  02:26:48.116  L2371 [:Connect(]: RunService.Heartbeat:Connect(RenderLoop);  -  Edit
  02:26:48.118  
SCRIPT: ReplicatedStorage.SharedModules.Enemies.EnemyController  -  Edit
  02:26:48.118  CLASS: ModuleScript  -  Edit
  02:26:48.118  L22 [ReferenceBridge("ENEMY_EVENT")]: local v1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:26:48.118  L1371 [:Connect(function]: EnemyLocal.Changed:Connect(function(p169, p170, p171) -- Line: 928  -  Edit
  02:26:48.118  L1371 [:Connect(]: EnemyLocal.Changed:Connect(function(p169, p170, p171) -- Line: 928  -  Edit
  02:26:48.118  L2404 [:Connect(]: CollectionService:GetInstanceAddedSignal("EnemyServer"):Connect(OnServerAdded);  -  Edit
  02:26:48.118  L2405 [:Connect(function]: CollectionService:GetInstanceRemovedSignal("EnemyServer"):Connect(function(p285) -- Line: 602, Name: OnServerRemoved  -  Edit
  02:26:48.118  L2405 [:Connect(]: CollectionService:GetInstanceRemovedSignal("EnemyServer"):Connect(function(p285) -- Line: 602, Name: OnServerRemoved  -  Edit
  02:26:48.118  L2558 [:Connect(]: v1:Connect(OnEnemyEvent);  -  Edit
  02:26:48.118  L2559 [:Connect(]: RunService.Heartbeat:Connect(RenderLoop);  -  Edit
  02:26:48.119  
SCRIPT: ReplicatedStorage.SharedModules.Enemies.EnemyClass  -  Edit
  02:26:48.119  CLASS: ModuleScript  -  Edit
  02:26:48.119  L391 [:Connect(function]:     u53.Connection = Server.AttributeChanged:Connect(function(p61) -- Line: 380  -  Edit
  02:26:48.119  L391 [:Connect(]:     u53.Connection = Server.AttributeChanged:Connect(function(p61) -- Line: 380  -  Edit
  02:26:48.120  
SCRIPT: ReplicatedStorage.SharedModules.Enemies.EnemyLocal  -  Edit
  02:26:48.120  CLASS: ModuleScript  -  Edit
  02:26:48.120  L176 [:Connect(function]:         u35 = u33:GetAttributeChangedSignal("Arised"):Connect(function() -- Line: 148  -  Edit
  02:26:48.120  L176 [:Connect(]:         u35 = u33:GetAttributeChangedSignal("Arised"):Connect(function() -- Line: 148  -  Edit
  02:26:48.120  L188 [:Connect(function]:     local v39 = u6.Changed:Connect(function(p36, p37, p38) -- Line: 140  -  Edit
  02:26:48.120  L188 [:Connect(]:     local v39 = u6.Changed:Connect(function(p36, p37, p38) -- Line: 140  -  Edit
  02:26:48.120  
SCRIPT: ReplicatedStorage.SharedModules.Mounts.FlyingModule  -  Edit
  02:26:48.120  CLASS: ModuleScript  -  Edit
  02:26:48.120  L117 [:Connect(function]:     u21.maid:GiveTask(Model:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 121  -  Edit
  02:26:48.120  L117 [:Connect(]:     u21.maid:GiveTask(Model:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 121  -  Edit
  02:26:48.120  L121 [:Connect(function]:     u21.maid:GiveTask(Model.AncestryChanged:Connect(function(p22, p23) -- Line: 124  -  Edit
  02:26:48.120  L121 [:Connect(]:     u21.maid:GiveTask(Model.AncestryChanged:Connect(function(p22, p23) -- Line: 124  -  Edit
  02:26:48.120  L127 [:Connect(function]:     u21.maid:GiveTask(u21.Humanoid.Died:Connect(function() -- Line: 129  -  Edit
  02:26:48.120  L127 [:Connect(]:     u21.maid:GiveTask(u21.Humanoid.Died:Connect(function() -- Line: 129  -  Edit
  02:26:48.121  L131 [:Connect(function]:     u21.maid:GiveTask(u21.Humanoid.Seated:Connect(function(p24) -- Line: 132  -  Edit
  02:26:48.121  L131 [:Connect(]:     u21.maid:GiveTask(u21.Humanoid.Seated:Connect(function(p24) -- Line: 132  -  Edit
  02:26:48.121  L137 [:Connect(function]:     u21.maid:GiveTask(RunService.Heartbeat:Connect(function(p25) -- Line: 137  -  Edit
  02:26:48.121  L137 [:Connect(]:     u21.maid:GiveTask(RunService.Heartbeat:Connect(function(p25) -- Line: 137  -  Edit
  02:26:48.121  
SCRIPT: ReplicatedStorage.SharedModules.Mounts.GroundModule  -  Edit
  02:26:48.121  CLASS: ModuleScript  -  Edit
  02:26:48.121  L128 [:Connect(function]:     u23.maid:GiveTask(Model:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 116  -  Edit
  02:26:48.121  L128 [:Connect(]:     u23.maid:GiveTask(Model:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 116  -  Edit
  02:26:48.121  L132 [:Connect(function]:     u23.maid:GiveTask(Model.AncestryChanged:Connect(function(p25, p26) -- Line: 119  -  Edit
  02:26:48.121  L132 [:Connect(]:     u23.maid:GiveTask(Model.AncestryChanged:Connect(function(p25, p26) -- Line: 119  -  Edit
  02:26:48.121  L138 [:Connect(function]:     u23.maid:GiveTask(Humanoid.Died:Connect(function() -- Line: 124  -  Edit
  02:26:48.121  L138 [:Connect(]:     u23.maid:GiveTask(Humanoid.Died:Connect(function() -- Line: 124  -  Edit
  02:26:48.121  L142 [:Connect(function]:     u23.maid:GiveTask(Humanoid.Seated:Connect(function(p27) -- Line: 127  -  Edit
  02:26:48.121  L142 [:Connect(]:     u23.maid:GiveTask(Humanoid.Seated:Connect(function(p27) -- Line: 127  -  Edit
  02:26:48.121  L148 [:Connect(function]:     u23.maid:GiveTask(RunService.Heartbeat:Connect(function(p28) -- Line: 132  -  Edit
  02:26:48.121  L148 [:Connect(]:     u23.maid:GiveTask(RunService.Heartbeat:Connect(function(p28) -- Line: 132  -  Edit
  02:26:48.122  
SCRIPT: ReplicatedStorage.SharedModules.Mounts.AquaticModule  -  Edit
  02:26:48.122  CLASS: ModuleScript  -  Edit
  02:26:48.122  L480 [:Connect(function]:     u95.Maid:GiveTask(u95.Seat:GetPropertyChangedSignal("Occupant"):Connect(function() -- Line: 342  -  Edit
  02:26:48.122  L480 [:Connect(]:     u95.Maid:GiveTask(u95.Seat:GetPropertyChangedSignal("Occupant"):Connect(function() -- Line: 342  -  Edit
  02:26:48.122  L484 [:Connect(function]:     u95.Maid:GiveTask(u95.Boat:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 345  -  Edit
  02:26:48.122  L484 [:Connect(]:     u95.Maid:GiveTask(u95.Boat:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 345  -  Edit
  02:26:48.122  L807 [:Connect(function]:     u130.maid:GiveTask(RunService.Heartbeat:Connect(function(p135) -- Line: 610  -  Edit
  02:26:48.122  L807 [:Connect(]:     u130.maid:GiveTask(RunService.Heartbeat:Connect(function(p135) -- Line: 610  -  Edit
  02:26:48.124  
SCRIPT: ReplicatedStorage.Effects.GenericEffects  -  Edit
  02:26:48.124  CLASS: ModuleScript  -  Edit
  02:26:48.124  L587 [:Connect(function]:         u53.CFrameChanged = u53.CFrameValue:GetAttributeChangedSignal("Value"):Connect(function() -- Line: 625  -  Edit
  02:26:48.124  L587 [:Connect(]:         u53.CFrameChanged = u53.CFrameValue:GetAttributeChangedSignal("Value"):Connect(function() -- Line: 625  -  Edit
  02:26:48.124  L650 [:Connect(function]:                     u6[u55.Effect] = RunService.RenderStepped:Connect(function(p57) -- Line: 731  -  Edit
  02:26:48.124  L650 [:Connect(]:                     u6[u55.Effect] = RunService.RenderStepped:Connect(function(p57) -- Line: 731  -  Edit
  02:26:48.124  L668 [:Connect(function]:                 local v60 = RunService.RenderStepped:Connect(function(p59) -- Line: 699  -  Edit
  02:26:48.124  L668 [:Connect(]:                 local v60 = RunService.RenderStepped:Connect(function(p59) -- Line: 699  -  Edit
  02:26:48.125  
SCRIPT: ReplicatedStorage.Effects.UtilityEffects  -  Edit
  02:26:48.125  CLASS: ModuleScript  -  Edit
  02:26:48.125  L134 [:Connect(function]:                     u34 = (v21 and RunService2.Stepped or RunService2.RenderStepped):Connect(function() -- Line: 155  -  Edit
  02:26:48.125  L134 [:Connect(]:                     u34 = (v21 and RunService2.Stepped or RunService2.RenderStepped):Connect(function() -- Line: 155  -  Edit
  02:26:48.125  L566 [:Connect(function]:                 u126 = RunService.RenderStepped:Connect(function() -- Line: 584  -  Edit
  02:26:48.125  L566 [:Connect(]:                 u126 = RunService.RenderStepped:Connect(function() -- Line: 584  -  Edit
  02:26:48.125  L654 [:Connect(function]:                 u144 = RunService.RenderStepped:Connect(function() -- Line: 676  -  Edit
  02:26:48.125  L654 [:Connect(]:                 u144 = RunService.RenderStepped:Connect(function() -- Line: 676  -  Edit
  02:26:48.125  L874 [:Connect(function]:     u169.Destroyin = u169.PlacePart.Destroying:Connect(function() -- Line: 872  -  Edit
  02:26:48.125  L874 [:Connect(]:     u169.Destroyin = u169.PlacePart.Destroying:Connect(function() -- Line: 872  -  Edit
  02:26:48.125  L966 [:Connect(function]:     u169.UpdateVisual = RunService.RenderStepped:Connect(function(p185) -- Line: 981  -  Edit
  02:26:48.125  L966 [:Connect(]:     u169.UpdateVisual = RunService.RenderStepped:Connect(function(p185) -- Line: 981  -  Edit
  02:26:48.126  
SCRIPT: ReplicatedStorage.Effects.Bezier  -  Edit
  02:26:48.126  CLASS: ModuleScript  -  Edit
  02:26:48.126  L52 [:Connect(function]:         local u15 = p11.Changed:Connect(function(p14) -- Line: 84  -  Edit
  02:26:48.126  L52 [:Connect(]:         local u15 = p11.Changed:Connect(function(p14) -- Line: 84  -  Edit
  02:26:48.126  L58 [:Connect(function]:         local v18 = p11.AncestryChanged:Connect(function(p16, p17) -- Line: 91  -  Edit
  02:26:48.126  L58 [:Connect(]:         local v18 = p11.AncestryChanged:Connect(function(p16, p17) -- Line: 91  -  Edit
  02:26:48.126  L338 [:Connect(function]:         u60.Changed:Connect(function(p62) -- Line: 493  -  Edit
  02:26:48.126  L338 [:Connect(]:         u60.Changed:Connect(function(p62) -- Line: 493  -  Edit
  02:26:48.126  L342 [:Connect(function]:                     u61 = NumberValue.Changed:Connect(function(p63) -- Line: 497  -  Edit
  02:26:48.126  L342 [:Connect(]:                     u61 = NumberValue.Changed:Connect(function(p63) -- Line: 497  -  Edit
  02:26:48.126  L396 [:Connect(function]:         u69.Changed:Connect(function(p71) -- Line: 554  -  Edit
  02:26:48.126  L396 [:Connect(]:         u69.Changed:Connect(function(p71) -- Line: 554  -  Edit
  02:26:48.126  L400 [:Connect(function]:                     u70 = NumberValue.Changed:Connect(function(p72) -- Line: 558  -  Edit
  02:26:48.126  L400 [:Connect(]:                     u70 = NumberValue.Changed:Connect(function(p72) -- Line: 558  -  Edit
  02:26:48.127  
SCRIPT: ReplicatedStorage.Effects.HallPower  -  Edit
  02:26:48.127  CLASS: ModuleScript  -  Edit
  02:26:48.127  L212 [:Connect(function]:         u33 = RunService.RenderStepped:Connect(function(p34) -- Line: 279  -  Edit
  02:26:48.127  L212 [:Connect(]:         u33 = RunService.RenderStepped:Connect(function(p34) -- Line: 279  -  Edit
  02:26:48.127  L283 [:Connect(function]:     u44 = RunService.RenderStepped:Connect(function(p45) -- Line: 279  -  Edit
  02:26:48.127  L283 [:Connect(]:     u44 = RunService.RenderStepped:Connect(function(p45) -- Line: 279  -  Edit
  02:26:48.127  L353 [:Connect(function]:     u56 = RunService.RenderStepped:Connect(function(p57) -- Line: 279  -  Edit
  02:26:48.127  L353 [:Connect(]:     u56 = RunService.RenderStepped:Connect(function(p57) -- Line: 279  -  Edit
  02:26:48.129  
SCRIPT: ReplicatedStorage.Effects.ArchitectAura  -  Edit
  02:26:48.129  CLASS: ModuleScript  -  Edit
  02:26:48.129  L1324 [:Connect(function]:     u169:GetAttributeChangedSignal("ArchitectAura"):Connect(function() -- Line: 425  -  Edit
  02:26:48.129  L1324 [:Connect(]:     u169:GetAttributeChangedSignal("ArchitectAura"):Connect(function() -- Line: 425  -  Edit
  02:26:48.129  L1328 [:Connect(function]:     u169.AncestryChanged:Connect(function(p170, p171) -- Line: 428  -  Edit
  02:26:48.129  L1328 [:Connect(]:     u169.AncestryChanged:Connect(function(p170, p171) -- Line: 428  -  Edit
  02:26:48.129  L1392 [:Connect(function]:     Players.PlayerAdded:Connect(function(p178) -- Line: 475, Name: onPlayer  -  Edit
  02:26:48.129  L1392 [:Connect(]:     Players.PlayerAdded:Connect(function(p178) -- Line: 475, Name: onPlayer  -  Edit
  02:26:48.129  L1394 [:Connect(]:         p178.CharacterAdded:Connect(Track);  -  Edit
  02:26:48.129  L1402 [:Connect(]:         v.CharacterAdded:Connect(Track);  -  Edit
  02:26:48.130  
SCRIPT: ReplicatedStorage.Effects.TelegraphFX  -  Edit
  02:26:48.130  CLASS: ModuleScript  -  Edit
  02:26:48.131  L2133 [:Connect(]:         u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.131  
SCRIPT: ReplicatedStorage.Effects.BoatWake  -  Edit
  02:26:48.131  CLASS: ModuleScript  -  Edit
  02:26:48.131  L920 [:Connect(function]:                     table.insert(Connections, PropertyChangedSignal:Connect(function() -- Line: 472  -  Edit
  02:26:48.131  L920 [:Connect(]:                     table.insert(Connections, PropertyChangedSignal:Connect(function() -- Line: 472  -  Edit
  02:26:48.131  L976 [:Connect(function]:     table.insert(v182.Connections, u181.Destroying:Connect(function() -- Line: 514  -  Edit
  02:26:48.131  L976 [:Connect(]:     table.insert(v182.Connections, u181.Destroying:Connect(function() -- Line: 514  -  Edit
  02:26:48.131  L1174 [:Connect(function]:         u206 = u205:GetAttributeChangedSignal("BoatType"):Connect(function() -- Line: 691  -  Edit
  02:26:48.131  L1174 [:Connect(]:         u206 = u205:GetAttributeChangedSignal("BoatType"):Connect(function() -- Line: 691  -  Edit
  02:26:48.131  L1189 [:Connect(]:     __Mounts.ChildAdded:Connect(Watch);  -  Edit
  02:26:48.132  L1190 [:Connect(]:     __Mounts.ChildRemoved:Connect(u7.Detach);  -  Edit
  02:26:48.132  L1191 [:Connect(function]:     RunService.Heartbeat:Connect(function(p207) -- Line: 705  -  Edit
  02:26:48.132  L1191 [:Connect(]:     RunService.Heartbeat:Connect(function(p207) -- Line: 705  -  Edit
  02:26:48.133  
SCRIPT: ReplicatedStorage.Effects.ApexAura  -  Edit
  02:26:48.133  CLASS: ModuleScript  -  Edit
  02:26:48.133  L432 [:Connect(]:     RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.133  L473 [:Connect(]:         RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.133  L506 [:Connect(function]:     u73:GetAttributeChangedSignal("ApexRing"):Connect(function() -- Line: 403  -  Edit
  02:26:48.133  L506 [:Connect(]:     u73:GetAttributeChangedSignal("ApexRing"):Connect(function() -- Line: 403  -  Edit
  02:26:48.133  L510 [:Connect(function]:     u73:GetAttributeChangedSignal("ApexTitle"):Connect(function() -- Line: 406  -  Edit
  02:26:48.133  L510 [:Connect(]:     u73:GetAttributeChangedSignal("ApexTitle"):Connect(function() -- Line: 406  -  Edit
  02:26:48.133  L514 [:Connect(function]:     u73.AncestryChanged:Connect(function(p74, p75) -- Line: 409  -  Edit
  02:26:48.133  L514 [:Connect(]:     u73.AncestryChanged:Connect(function(p74, p75) -- Line: 409  -  Edit
  02:26:48.133  L634 [:Connect(]:         RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.133  L645 [:Connect(function]:     Players.PlayerAdded:Connect(function(p92) -- Line: 488, Name: onPlayer  -  Edit
  02:26:48.133  L645 [:Connect(]:     Players.PlayerAdded:Connect(function(p92) -- Line: 488, Name: onPlayer  -  Edit
  02:26:48.133  L647 [:Connect(]:         p92.CharacterAdded:Connect(Track);  -  Edit
  02:26:48.133  L655 [:Connect(]:         v.CharacterAdded:Connect(Track);  -  Edit
  02:26:48.134  
SCRIPT: ReplicatedStorage.Effects.VeteranAura  -  Edit
  02:26:48.134  CLASS: ModuleScript  -  Edit
  02:26:48.134  L660 [:Connect(]:     RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.134  L710 [:Connect(]:         RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.134  L783 [:Connect(function]:     u123:GetAttributeChangedSignal(TIER_ATTRIBUTE):Connect(function() -- Line: 505  -  Edit
  02:26:48.134  L783 [:Connect(]:     u123:GetAttributeChangedSignal(TIER_ATTRIBUTE):Connect(function() -- Line: 505  -  Edit
  02:26:48.134  L787 [:Connect(function]:     u123:GetAttributeChangedSignal(CREATOR_ATTRIBUTE):Connect(function() -- Line: 508  -  Edit
  02:26:48.134  L787 [:Connect(]:     u123:GetAttributeChangedSignal(CREATOR_ATTRIBUTE):Connect(function() -- Line: 508  -  Edit
  02:26:48.134  L791 [:Connect(function]:     u123.AncestryChanged:Connect(function(p124, p125) -- Line: 511  -  Edit
  02:26:48.134  L791 [:Connect(]:     u123.AncestryChanged:Connect(function(p124, p125) -- Line: 511  -  Edit
  02:26:48.134  L916 [:Connect(]:         RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.134  L927 [:Connect(function]:     Players.PlayerAdded:Connect(function(p142) -- Line: 572, Name: onPlayer  -  Edit
  02:26:48.134  L927 [:Connect(]:     Players.PlayerAdded:Connect(function(p142) -- Line: 572, Name: onPlayer  -  Edit
  02:26:48.134  L929 [:Connect(]:         p142.CharacterAdded:Connect(Track);  -  Edit
  02:26:48.134  L937 [:Connect(]:         v.CharacterAdded:Connect(Track);  -  Edit
  02:26:48.135  
SCRIPT: ReplicatedStorage.Effects.RankAura  -  Edit
  02:26:48.135  CLASS: ModuleScript  -  Edit
  02:26:48.135  L772 [:Connect(]:     RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.135  L810 [:Connect(]:         RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.135  L866 [:Connect(function]:         u135:GetAttributeChangedSignal(v):Connect(function() -- Line: 570  -  Edit
  02:26:48.135  L866 [:Connect(]:         u135:GetAttributeChangedSignal(v):Connect(function() -- Line: 570  -  Edit
  02:26:48.135  L911 [:Connect(function]:     u135.CharacterAdded:Connect(function(u142) -- Line: 574, Name: onCharacter  -  Edit
  02:26:48.135  L911 [:Connect(]:     u135.CharacterAdded:Connect(function(u142) -- Line: 574, Name: onCharacter  -  Edit
  02:26:48.135  L913 [:Connect(function]:         u142.AncestryChanged:Connect(function(p143, p144) -- Line: 575  -  Edit
  02:26:48.135  L913 [:Connect(]:         u142.AncestryChanged:Connect(function(p143, p144) -- Line: 575  -  Edit
  02:26:48.135  L932 [:Connect(function]:         Character.AncestryChanged:Connect(function(p147, p148) -- Line: 575  -  Edit
  02:26:48.135  L932 [:Connect(]:         Character.AncestryChanged:Connect(function(p147, p148) -- Line: 575  -  Edit
  02:26:48.135  L1088 [:Connect(]:         RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.135  L1099 [:Connect(]:     Players.PlayerAdded:Connect(Track);  -  Edit
  02:26:48.135  
SCRIPT: ReplicatedStorage.Effects.Ults.Freeza  -  Edit
  02:26:48.135  CLASS: ModuleScript  -  Edit
  02:26:48.136  L37 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 43  -  Edit
  02:26:48.136  L37 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 43  -  Edit
  02:26:48.136  L58 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 71  -  Edit
  02:26:48.136  L58 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 71  -  Edit
  02:26:48.136  L101 [:Connect(function]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 121  -  Edit
  02:26:48.136  L101 [:Connect(]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 121  -  Edit
  02:26:48.137  
SCRIPT: ReplicatedStorage.Effects.Ults.Jolyne  -  Edit
  02:26:48.137  CLASS: ModuleScript  -  Edit
  02:26:48.137  L63 [:Connect(function]:     u12 = v13.Completed:Connect(function() -- Line: 79  -  Edit
  02:26:48.137  L63 [:Connect(]:     u12 = v13.Completed:Connect(function() -- Line: 79  -  Edit
  02:26:48.137  
SCRIPT: ReplicatedStorage.Effects.Ults.Josuke  -  Edit
  02:26:48.137  CLASS: ModuleScript  -  Edit
  02:26:48.137  L63 [:Connect(function]:     u12 = v13.Completed:Connect(function() -- Line: 78  -  Edit
  02:26:48.137  L63 [:Connect(]:     u12 = v13.Completed:Connect(function() -- Line: 78  -  Edit
  02:26:48.137  
SCRIPT: ReplicatedStorage.Effects.Ults.Jotaro  -  Edit
  02:26:48.137  CLASS: ModuleScript  -  Edit
  02:26:48.137  L63 [:Connect(function]:     u12 = v13.Completed:Connect(function() -- Line: 80  -  Edit
  02:26:48.137  L63 [:Connect(]:     u12 = v13.Completed:Connect(function() -- Line: 80  -  Edit
  02:26:48.138  
SCRIPT: ReplicatedStorage.Effects.Ults.Pucci  -  Edit
  02:26:48.138  CLASS: ModuleScript  -  Edit
  02:26:48.138  L63 [:Connect(function]:     u12 = v13.Completed:Connect(function() -- Line: 78  -  Edit
  02:26:48.138  L63 [:Connect(]:     u12 = v13.Completed:Connect(function() -- Line: 78  -  Edit
  02:26:48.138  
SCRIPT: ReplicatedStorage.Effects.Ults.Diavolo  -  Edit
  02:26:48.138  CLASS: ModuleScript  -  Edit
  02:26:48.138  L63 [:Connect(function]:     u12 = v13.Completed:Connect(function() -- Line: 79  -  Edit
  02:26:48.138  L63 [:Connect(]:     u12 = v13.Completed:Connect(function() -- Line: 79  -  Edit
  02:26:48.138  
SCRIPT: ReplicatedStorage.Effects.Ults.Naruto  -  Edit
  02:26:48.138  CLASS: ModuleScript  -  Edit
  02:26:48.138  L72 [:Connect(function]:     u12 = RunService.Heartbeat:Connect(function(p13) -- Line: 80  -  Edit
  02:26:48.138  L72 [:Connect(]:     u12 = RunService.Heartbeat:Connect(function(p13) -- Line: 80  -  Edit
  02:26:48.138  
SCRIPT: ReplicatedStorage.Effects.Ults.AntQueen  -  Edit
  02:26:48.138  CLASS: ModuleScript  -  Edit
  02:26:48.138  L50 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p12) -- Line: 54  -  Edit
  02:26:48.139  L50 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p12) -- Line: 54  -  Edit
  02:26:48.139  
SCRIPT: ReplicatedStorage.Effects.Ults.Beru  -  Edit
  02:26:48.139  CLASS: ModuleScript  -  Edit
  02:26:48.139  L50 [:Connect(function]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.139  L50 [:Connect(]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.139  L137 [:Connect(function]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.139  L137 [:Connect(]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.139  
SCRIPT: ReplicatedStorage.Effects.Ults.Denji  -  Edit
  02:26:48.139  CLASS: ModuleScript  -  Edit
  02:26:48.139  L94 [:Connect(function]:         u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.139  L94 [:Connect(]:         u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.139  
SCRIPT: ReplicatedStorage.Effects.Ults.Tornado  -  Edit
  02:26:48.139  CLASS: ModuleScript  -  Edit
  02:26:48.139  L58 [:Connect(function]:         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:26:48.139  L58 [:Connect(]:         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:26:48.140  
SCRIPT: ReplicatedStorage.Effects.Ults.Aira  -  Edit
  02:26:48.140  CLASS: ModuleScript  -  Edit
  02:26:48.140  L90 [:Connect(function]:             u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.140  L90 [:Connect(]:             u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.140  
SCRIPT: ReplicatedStorage.Effects.Ults.Asta  -  Edit
  02:26:48.140  CLASS: ModuleScript  -  Edit
  02:26:48.140  L54 [:Connect(function]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:26:48.140  L54 [:Connect(]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:26:48.140  
SCRIPT: ReplicatedStorage.Effects.Ults.Goto  -  Edit
  02:26:48.140  CLASS: ModuleScript  -  Edit
  02:26:48.140  L87 [:Connect(function]:     u7 = RunService.RenderStepped:Connect(function(p12) -- Line: 87  -  Edit
  02:26:48.140  L87 [:Connect(]:     u7 = RunService.RenderStepped:Connect(function(p12) -- Line: 87  -  Edit
  02:26:48.141  
SCRIPT: ReplicatedStorage.Effects.Ults.Shion  -  Edit
  02:26:48.141  CLASS: ModuleScript  -  Edit
  02:26:48.141  L49 [:Connect(function]:     local u12 = RunService.RenderStepped:Connect(function(p11) -- Line: 61  -  Edit
  02:26:48.141  L49 [:Connect(]:     local u12 = RunService.RenderStepped:Connect(function(p11) -- Line: 61  -  Edit
  02:26:48.141  
SCRIPT: ReplicatedStorage.Effects.Ults.Benimaru  -  Edit
  02:26:48.141  CLASS: ModuleScript  -  Edit
  02:26:48.141  L31 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.141  L31 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.141  L52 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.141  L52 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.141  
SCRIPT: ReplicatedStorage.Effects.Ults.SummerBeru  -  Edit
  02:26:48.141  CLASS: ModuleScript  -  Edit
  02:26:48.142  L50 [:Connect(function]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.142  L50 [:Connect(]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.142  L137 [:Connect(function]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.142  L137 [:Connect(]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.143  
SCRIPT: ReplicatedStorage.Effects.Ults.Mikasa  -  Edit
  02:26:48.143  CLASS: ModuleScript  -  Edit
  02:26:48.143  L54 [:Connect(function]:                 v8.Completed:Connect(function() -- Line: 60  -  Edit
  02:26:48.143  L54 [:Connect(]:                 v8.Completed:Connect(function() -- Line: 60  -  Edit
  02:26:48.143  
SCRIPT: ReplicatedStorage.Effects.Ults.ABeast  -  Edit
  02:26:48.143  CLASS: ModuleScript  -  Edit
  02:26:48.143  L75 [:Connect(function]:     local v12 = NumberValue.Changed:Connect(function(p10) -- Line: 82  -  Edit
  02:26:48.143  L75 [:Connect(]:     local v12 = NumberValue.Changed:Connect(function(p10) -- Line: 82  -  Edit
  02:26:48.143  
SCRIPT: ReplicatedStorage.Effects.Ults.Stark  -  Edit
  02:26:48.143  CLASS: ModuleScript  -  Edit
  02:26:48.143  L54 [:Connect(function]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.143  L54 [:Connect(]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.143  
SCRIPT: ReplicatedStorage.Effects.Ults.Ubel  -  Edit
  02:26:48.143  CLASS: ModuleScript  -  Edit
  02:26:48.143  L49 [:Connect(function]:     u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 55  -  Edit
  02:26:48.143  L49 [:Connect(]:     u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 55  -  Edit
  02:26:48.143  
SCRIPT: ReplicatedStorage.Effects.Ults.Himmel  -  Edit
  02:26:48.144  CLASS: ModuleScript  -  Edit
  02:26:48.144  L46 [:Connect(function]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.144  L46 [:Connect(]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.144  
SCRIPT: ReplicatedStorage.Effects.Ults.StoneStark  -  Edit
  02:26:48.144  CLASS: ModuleScript  -  Edit
  02:26:48.144  L54 [:Connect(function]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.144  L54 [:Connect(]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.144  
SCRIPT: ReplicatedStorage.Effects.Ults.Raphtalia  -  Edit
  02:26:48.144  CLASS: ModuleScript  -  Edit
  02:26:48.144  L54 [:Connect(function]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.144  L54 [:Connect(]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.144  L94 [:Connect(function]:         u14 = RunService.RenderStepped:Connect(function(p15) -- Line: 98  -  Edit
  02:26:48.144  L94 [:Connect(]:         u14 = RunService.RenderStepped:Connect(function(p15) -- Line: 98  -  Edit
  02:26:48.145  
SCRIPT: ReplicatedStorage.Effects.Ults.Arima  -  Edit
  02:26:48.145  CLASS: ModuleScript  -  Edit
  02:26:48.145  L31 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.145  L31 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.145  L52 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.145  L52 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.145  
SCRIPT: ReplicatedStorage.Effects.Ults.Beerus  -  Edit
  02:26:48.145  CLASS: ModuleScript  -  Edit
  02:26:48.145  L41 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:26:48.145  L41 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:26:48.145  L62 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:26:48.145  L62 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:26:48.145  L105 [:Connect(function]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:26:48.145  L105 [:Connect(]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:26:48.145  
SCRIPT: ReplicatedStorage.Effects.Ults.Amon  -  Edit
  02:26:48.145  CLASS: ModuleScript  -  Edit
  02:26:48.145  L46 [:Connect(function]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.145  L46 [:Connect(]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.146  
SCRIPT: ReplicatedStorage.Effects.Ults.Delta  -  Edit
  02:26:48.146  CLASS: ModuleScript  -  Edit
  02:26:48.146  L46 [:Connect(function]:     v11:GetMarkerReachedSignal("Punch"):Connect(function() -- Line: 50  -  Edit
  02:26:48.146  L46 [:Connect(]:     v11:GetMarkerReachedSignal("Punch"):Connect(function() -- Line: 50  -  Edit
  02:26:48.146  L50 [:Connect(function]:     v11:GetMarkerReachedSignal("Kick"):Connect(function() -- Line: 53  -  Edit
  02:26:48.146  L50 [:Connect(]:     v11:GetMarkerReachedSignal("Kick"):Connect(function() -- Line: 53  -  Edit
  02:26:48.146  
SCRIPT: ReplicatedStorage.Effects.Ults.HLGunhee  -  Edit
  02:26:48.146  CLASS: ModuleScript  -  Edit
  02:26:48.146  L58 [:Connect(function]:     u17 = RunService.RenderStepped:Connect(function(p18) -- Line: 66  -  Edit
  02:26:48.146  L58 [:Connect(]:     u17 = RunService.RenderStepped:Connect(function(p18) -- Line: 66  -  Edit
  02:26:48.146  L138 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p26) -- Line: 143  -  Edit
  02:26:48.146  L138 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p26) -- Line: 143  -  Edit
  02:26:48.146  
SCRIPT: ReplicatedStorage.Effects.Ults.HLIgris  -  Edit
  02:26:48.146  CLASS: ModuleScript  -  Edit
  02:26:48.146  L52 [:Connect(function]:     u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 58  -  Edit
  02:26:48.146  L52 [:Connect(]:     u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 58  -  Edit
  02:26:48.146  
SCRIPT: ReplicatedStorage.Effects.Ults.HLAndre  -  Edit
  02:26:48.146  CLASS: ModuleScript  -  Edit
  02:26:48.146  L76 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 71  -  Edit
  02:26:48.146  L76 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 71  -  Edit
  02:26:48.146  
SCRIPT: ReplicatedStorage.Effects.Ults.Kei  -  Edit
  02:26:48.146  CLASS: ModuleScript  -  Edit
  02:26:48.146  L58 [:Connect(function]:         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:26:48.146  L58 [:Connect(]:         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:26:48.147  
SCRIPT: ReplicatedStorage.Effects.Ults.Gowther  -  Edit
  02:26:48.147  CLASS: ModuleScript  -  Edit
  02:26:48.147  L59 [:Connect(function]:             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:26:48.147  L59 [:Connect(]:             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:26:48.147  
SCRIPT: ReplicatedStorage.Effects.Ults.Klein  -  Edit
  02:26:48.147  CLASS: ModuleScript  -  Edit
  02:26:48.147  L46 [:Connect(function]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.147  L46 [:Connect(]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.148  
SCRIPT: ReplicatedStorage.Effects.Ults.Yuuki  -  Edit
  02:26:48.148  CLASS: ModuleScript  -  Edit
  02:26:48.148  L54 [:Connect(function]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.148  L54 [:Connect(]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.149  
SCRIPT: ReplicatedStorage.Effects.Ults.Querah  -  Edit
  02:26:48.149  CLASS: ModuleScript  -  Edit
  02:26:48.149  L55 [:Connect(function]:             u10 = RunService.RenderStepped:Connect(function(p13) -- Line: 65  -  Edit
  02:26:48.149  L55 [:Connect(]:             u10 = RunService.RenderStepped:Connect(function(p13) -- Line: 65  -  Edit
  02:26:48.149  
SCRIPT: ReplicatedStorage.Effects.Ults.Ram  -  Edit
  02:26:48.149  CLASS: ModuleScript  -  Edit
  02:26:48.149  L54 [:Connect(function]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:26:48.149  L54 [:Connect(]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:26:48.149  
SCRIPT: ReplicatedStorage.Effects.Ults.Rem  -  Edit
  02:26:48.149  CLASS: ModuleScript  -  Edit
  02:26:48.149  L94 [:Connect(function]:         u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.149  L94 [:Connect(]:         u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.149  
SCRIPT: ReplicatedStorage.Effects.Ults.Beatriz  -  Edit
  02:26:48.150  CLASS: ModuleScript  -  Edit
  02:26:48.150  L59 [:Connect(function]:             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:26:48.150  L59 [:Connect(]:             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:26:48.150  
SCRIPT: ReplicatedStorage.Effects.Ults.Reinhard  -  Edit
  02:26:48.150  CLASS: ModuleScript  -  Edit
  02:26:48.150  L54 [:Connect(function]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.150  L54 [:Connect(]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:26:48.150  
SCRIPT: ReplicatedStorage.Effects.Ults.Echidna  -  Edit
  02:26:48.150  CLASS: ModuleScript  -  Edit
  02:26:48.150  L59 [:Connect(function]:             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:26:48.150  L59 [:Connect(]:             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:26:48.151  
SCRIPT: ReplicatedStorage.Effects.Ults.Beerus_Frozen  -  Edit
  02:26:48.151  CLASS: ModuleScript  -  Edit
  02:26:48.151  L41 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:26:48.151  L41 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:26:48.151  L62 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:26:48.151  L62 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:26:48.151  L105 [:Connect(function]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:26:48.151  L105 [:Connect(]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:26:48.151  
SCRIPT: ReplicatedStorage.Effects.Ults.Jotaro_Frozen  -  Edit
  02:26:48.151  CLASS: ModuleScript  -  Edit
  02:26:48.151  L63 [:Connect(function]:     u12 = v13.Completed:Connect(function() -- Line: 80  -  Edit
  02:26:48.151  L63 [:Connect(]:     u12 = v13.Completed:Connect(function() -- Line: 80  -  Edit
  02:26:48.152  
SCRIPT: ReplicatedStorage.Effects.Ults.Mirajane  -  Edit
  02:26:48.152  CLASS: ModuleScript  -  Edit
  02:26:48.152  L90 [:Connect(function]:             u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.152  L90 [:Connect(]:             u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:26:48.152  
SCRIPT: ReplicatedStorage.Effects.Ults.XBeru  -  Edit
  02:26:48.152  CLASS: ModuleScript  -  Edit
  02:26:48.152  L50 [:Connect(function]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.152  L50 [:Connect(]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.152  L137 [:Connect(function]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.152  L137 [:Connect(]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.153  
SCRIPT: ReplicatedStorage.Effects.Ults.Iskandar  -  Edit
  02:26:48.153  CLASS: ModuleScript  -  Edit
  02:26:48.153  L46 [:Connect(function]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.153  L46 [:Connect(]:     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:26:48.153  
SCRIPT: ReplicatedStorage.Effects.Ults.Rin  -  Edit
  02:26:48.153  CLASS: ModuleScript  -  Edit
  02:26:48.153  L31 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.153  L31 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.153  L52 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.153  L52 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.153  
SCRIPT: ReplicatedStorage.Effects.Ults.Iris  -  Edit
  02:26:48.153  CLASS: ModuleScript  -  Edit
  02:26:48.154  L31 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.154  L31 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:26:48.154  L52 [:Connect(function]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.154  L52 [:Connect(]:     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:26:48.154  
SCRIPT: ReplicatedStorage.Effects.Ults.GGBeru  -  Edit
  02:26:48.154  CLASS: ModuleScript  -  Edit
  02:26:48.154  L50 [:Connect(function]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.154  L50 [:Connect(]:         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:26:48.154  L137 [:Connect(function]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.154  L137 [:Connect(]:     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:26:48.191  
SCRIPT: ReplicatedStorage.Effects.Ults.Divine_Beerus  -  Edit
  02:26:48.191  CLASS: ModuleScript  -  Edit
  02:26:48.191  L41 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:26:48.191  L41 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:26:48.192  L62 [:Connect(function]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:26:48.192  L62 [:Connect(]:     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:26:48.192  L105 [:Connect(function]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:26:48.192  L105 [:Connect(]:     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:26:48.226  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.BeruSpawn  -  Edit
  02:26:48.226  CLASS: ModuleScript  -  Edit
  02:26:48.226  L48 [:Connect(function]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 55  -  Edit
  02:26:48.226  L48 [:Connect(]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 55  -  Edit
  02:26:48.226  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.QueenDeath  -  Edit
  02:26:48.226  CLASS: ModuleScript  -  Edit
  02:26:48.226  L48 [:Connect(function]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 53  -  Edit
  02:26:48.226  L48 [:Connect(]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 53  -  Edit
  02:26:48.227  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.Arise  -  Edit
  02:26:48.227  CLASS: ModuleScript  -  Edit
  02:26:48.227  L301 [:Connect(function]:     local u40 = RunService.Heartbeat:Connect(function(p37) -- Line: 283  -  Edit
  02:26:48.227  L301 [:Connect(]:     local u40 = RunService.Heartbeat:Connect(function(p37) -- Line: 283  -  Edit
  02:26:48.227  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.BossRoom  -  Edit
  02:26:48.227  CLASS: ModuleScript  -  Edit
  02:26:48.227  L164 [:Connect(function]:     local u18 = RunService.Heartbeat:Connect(function(p17) -- Line: 202  -  Edit
  02:26:48.227  L164 [:Connect(]:     local u18 = RunService.Heartbeat:Connect(function(p17) -- Line: 202  -  Edit
  02:26:48.227  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.SnowSpawn  -  Edit
  02:26:48.227  CLASS: ModuleScript  -  Edit
  02:26:48.227  L106 [:Connect(function]:             u13 = RunService2.RenderStepped:Connect(function(p14: number) -- Line: 95  -  Edit
  02:26:48.227  L106 [:Connect(]:             u13 = RunService2.RenderStepped:Connect(function(p14: number) -- Line: 95  -  Edit
  02:26:48.227  L144 [:Connect(function]:         u17 = RunService2.RenderStepped:Connect(function(p18: number) -- Line: 124  -  Edit
  02:26:48.227  L144 [:Connect(]:         u17 = RunService2.RenderStepped:Connect(function(p18: number) -- Line: 124  -  Edit
  02:26:48.227  L226 [:Connect(function]:     local v30 = RunService.Heartbeat:Connect(function(p29) -- Line: 213  -  Edit
  02:26:48.227  L226 [:Connect(]:     local v30 = RunService.Heartbeat:Connect(function(p29) -- Line: 213  -  Edit
  02:26:48.227  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.UpgradePet  -  Edit
  02:26:48.227  CLASS: ModuleScript  -  Edit
  02:26:48.227  L107 [:Connect(function]:             u13 = RunService2.RenderStepped:Connect(function(p14: number) -- Line: 96  -  Edit
  02:26:48.227  L107 [:Connect(]:             u13 = RunService2.RenderStepped:Connect(function(p14: number) -- Line: 96  -  Edit
  02:26:48.227  L145 [:Connect(function]:         u17 = RunService2.RenderStepped:Connect(function(p18: number) -- Line: 125  -  Edit
  02:26:48.227  L145 [:Connect(]:         u17 = RunService2.RenderStepped:Connect(function(p18: number) -- Line: 125  -  Edit
  02:26:48.227  L264 [:Connect(function]:     local v33 = RunService.Heartbeat:Connect(function(p32) -- Line: 252  -  Edit
  02:26:48.227  L264 [:Connect(]:     local v33 = RunService.Heartbeat:Connect(function(p32) -- Line: 252  -  Edit
  02:26:48.228  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.GateEnter  -  Edit
  02:26:48.228  CLASS: ModuleScript  -  Edit
  02:26:48.228  L106 [:Connect(function]:             u15 = RunService2.RenderStepped:Connect(function(p16: number) -- Line: 95  -  Edit
  02:26:48.228  L106 [:Connect(]:             u15 = RunService2.RenderStepped:Connect(function(p16: number) -- Line: 95  -  Edit
  02:26:48.228  L144 [:Connect(function]:         u19 = RunService2.RenderStepped:Connect(function(p20: number) -- Line: 124  -  Edit
  02:26:48.228  L144 [:Connect(]:         u19 = RunService2.RenderStepped:Connect(function(p20: number) -- Line: 124  -  Edit
  02:26:48.228  L271 [:Connect(function]:     local v36 = RunService.Heartbeat:Connect(function(p35) -- Line: 280  -  Edit
  02:26:48.228  L271 [:Connect(]:     local v36 = RunService.Heartbeat:Connect(function(p35) -- Line: 280  -  Edit
  02:26:48.228  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.QueenDeath2  -  Edit
  02:26:48.228  CLASS: ModuleScript  -  Edit
  02:26:48.228  L49 [:Connect(function]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 54  -  Edit
  02:26:48.228  L49 [:Connect(]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 54  -  Edit
  02:26:48.228  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.BeruSpawn2  -  Edit
  02:26:48.228  CLASS: ModuleScript  -  Edit
  02:26:48.228  L47 [:Connect(function]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 55  -  Edit
  02:26:48.228  L47 [:Connect(]:     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 55  -  Edit
  02:26:48.228  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.Arise2  -  Edit
  02:26:48.228  CLASS: ModuleScript  -  Edit
  02:26:48.228  L178 [:Connect(function]:     local u18 = RunService.Heartbeat:Connect(function(p17) -- Line: 223  -  Edit
  02:26:48.228  L178 [:Connect(]:     local u18 = RunService.Heartbeat:Connect(function(p17) -- Line: 223  -  Edit
  02:26:48.228  
SCRIPT: ReplicatedStorage.Effects.Cutscenes.StatueAwaken  -  Edit
  02:26:48.229  CLASS: ModuleScript  -  Edit
  02:26:48.229  L54 [:Connect(function]:     local v12 = RunService.RenderStepped:Connect(function() -- Line: 68  -  Edit
  02:26:48.229  L54 [:Connect(]:     local v12 = RunService.RenderStepped:Connect(function() -- Line: 68  -  Edit
  02:26:48.230  
SCRIPT: ReplicatedStorage.Effects.Arts.AxeRift  -  Edit
  02:26:48.230  CLASS: ModuleScript  -  Edit
  02:26:48.230  L46 [:Connect(function]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 55  -  Edit
  02:26:48.230  L46 [:Connect(]:         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 55  -  Edit
  02:26:48.230  
SCRIPT: ReplicatedStorage.Effects.Arts.AstaBlackCrimson  -  Edit
  02:26:48.230  CLASS: ModuleScript  -  Edit
  02:26:48.230  L49 [:Connect(function]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:26:48.230  L49 [:Connect(]:         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:26:48.230  
SCRIPT: ReplicatedStorage.Effects.Arts.TornadoEarthWrath  -  Edit
  02:26:48.230  CLASS: ModuleScript  -  Edit
  02:26:48.230  L58 [:Connect(function]:         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:26:48.231  L58 [:Connect(]:         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:26:48.241  
SCRIPT: ReplicatedStorage.Effects.TalentFX.Sword  -  Edit
  02:26:48.241  CLASS: ModuleScript  -  Edit
  02:26:48.241  L2239 [:Connect(function]: RunService.Heartbeat:Connect(function() -- Line: 996  -  Edit
  02:26:48.241  L2239 [:Connect(]: RunService.Heartbeat:Connect(function() -- Line: 996  -  Edit
  02:26:48.244  
SCRIPT: ReplicatedStorage.Effects.TalentFX.Utility  -  Edit
  02:26:48.244  CLASS: ModuleScript  -  Edit
  02:26:48.244  L2903 [:Connect(function]:     u193 = RunService.RenderStepped:Connect(function(p277) -- Line: 1109  -  Edit
  02:26:48.244  L2903 [:Connect(]:     u193 = RunService.RenderStepped:Connect(function(p277) -- Line: 1109  -  Edit
  02:26:48.244  L3048 [:Connect(function]:         u193 = RunService.RenderStepped:Connect(function(p291) -- Line: 1109  -  Edit
  02:26:48.244  L3048 [:Connect(]:         u193 = RunService.RenderStepped:Connect(function(p291) -- Line: 1109  -  Edit
  02:26:48.248  
SCRIPT: ReplicatedStorage.Effects.TalentFX.Tree  -  Edit
  02:26:48.248  CLASS: ModuleScript  -  Edit
  02:26:48.248  L6051 [:Connect(function]: local u1254 = RunService.PreRender:Connect(function(p1253) -- Line: 2030  -  Edit
  02:26:48.248  L6051 [:Connect(]: local u1254 = RunService.PreRender:Connect(function(p1253) -- Line: 2030  -  Edit
  02:26:48.248  
SCRIPT: ReplicatedStorage.__OthersModules.FastCastRedux.ActiveCast  -  Edit
  02:26:48.248  CLASS: ModuleScript  -  Edit
  02:26:48.248  L504 [:Connect(function]:     u70.StateInfo.UpdateConnection = v73:Connect(function(p74) -- Line: 535  -  Edit
  02:26:48.248  L504 [:Connect(]:     u70.StateInfo.UpdateConnection = v73:Connect(function(p74) -- Line: 535  -  Edit
  02:26:48.249  
SCRIPT: ReplicatedStorage.__OthersModules.Signal  -  Edit
  02:26:48.249  CLASS: ModuleScript  -  Edit
  02:26:48.249  L77 [:Connect(function]:     u15._proxyHandler = p12:Connect(function(...) -- Line: 177  -  Edit
  02:26:48.249  L77 [:Connect(]:     u15._proxyHandler = p12:Connect(function(...) -- Line: 177  -  Edit
  02:26:48.249  L126 [:Connect(function]:     u25 = p23:Connect(function(...) -- Line: 253  -  Edit
  02:26:48.249  L126 [:Connect(]:     u25 = p23:Connect(function(...) -- Line: 253  -  Edit
  02:26:48.249  
SCRIPT: ReplicatedStorage.__OthersModules.Janitor  -  Edit
  02:26:48.249  CLASS: ModuleScript  -  Edit
  02:26:48.249  L357 [:Connect(function]:     return u58:Add(p59.Destroying:Connect(function() -- Line: 742  -  Edit
  02:26:48.249  L357 [:Connect(]:     return u58:Add(p59.Destroying:Connect(function() -- Line: 742  -  Edit
  02:26:48.250  
SCRIPT: ReplicatedStorage.__OthersModules.LightningBolt  -  Edit
  02:26:48.250  CLASS: ModuleScript  -  Edit
  02:26:48.250  L120 [:Connect(function]: game:GetService("RunService").Heartbeat:Connect(function() -- Line: 130  -  Edit
  02:26:48.250  L120 [:Connect(]: game:GetService("RunService").Heartbeat:Connect(function() -- Line: 130  -  Edit
  02:26:48.250  
SCRIPT: ReplicatedStorage.__OthersModules.LightningBolt.LightningSparks  -  Edit
  02:26:48.250  CLASS: ModuleScript  -  Edit
  02:26:48.250  L49 [:Connect(function]: game:GetService("RunService").Heartbeat:Connect(function() -- Line: 50  -  Edit
  02:26:48.250  L49 [:Connect(]: game:GetService("RunService").Heartbeat:Connect(function() -- Line: 50  -  Edit
  02:26:48.250  
SCRIPT: ReplicatedStorage.__OthersModules.LightningBolt.LightningExplosion  -  Edit
  02:26:48.250  CLASS: ModuleScript  -  Edit
  02:26:48.250  L134 [:Connect(function]: game:GetService("RunService").Heartbeat:Connect(function() -- Line: 133  -  Edit
  02:26:48.250  L134 [:Connect(]: game:GetService("RunService").Heartbeat:Connect(function() -- Line: 133  -  Edit
  02:26:48.258  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon  -  Edit
  02:26:48.258  CLASS: ModuleScript  -  Edit
  02:26:48.258  L239 [:Connect(function]:     Instance.MouseButton1Click:Connect(function() -- Line: 296  -  Edit
  02:26:48.258  L239 [:Connect(]:     Instance.MouseButton1Click:Connect(function() -- Line: 296  -  Edit
  02:26:48.258  L263 [:Connect(function]:     Instance.TouchTap:Connect(function() -- Line: 301  -  Edit
  02:26:48.258  L263 [:Connect(]:     Instance.TouchTap:Connect(function() -- Line: 301  -  Edit
  02:26:48.258  L287 [:Connect(function]:     v15:add(UserInputService.InputBegan:Connect(function(p23, p24) -- Line: 314  -  Edit
  02:26:48.258  L287 [:Connect(]:     v15:add(UserInputService.InputBegan:Connect(function(p23, p24) -- Line: 314  -  Edit
  02:26:48.258  L327 [:Connect(function]:     u14.joinedParent:Connect(function() -- Line: 344  -  Edit
  02:26:48.258  L327 [:Connect(]:     u14.joinedParent:Connect(function() -- Line: 344  -  Edit
  02:26:48.258  L339 [:Connect(function]:     Instance.MouseEnter:Connect(function() -- Line: 349  -  Edit
  02:26:48.258  L339 [:Connect(]:     Instance.MouseEnter:Connect(function() -- Line: 349  -  Edit
  02:26:48.258  L355 [:Connect(]:     v15:add(UserInputService.TouchEnded:Connect(viewingEnded));  -  Edit
  02:26:48.258  L356 [:Connect(]:     Instance.MouseLeave:Connect(viewingEnded);  -  Edit
  02:26:48.258  L357 [:Connect(function]:     Instance.SelectionGained:Connect(function(p28) -- Line: 326, Name: viewingStarted  -  Edit
  02:26:48.258  L357 [:Connect(]:     Instance.SelectionGained:Connect(function(p28) -- Line: 326, Name: viewingStarted  -  Edit
  02:26:48.258  L370 [:Connect(]:     Instance.SelectionLost:Connect(viewingEnded);  -  Edit
  02:26:48.258  L371 [:Connect(function]:     Instance.MouseButton1Down:Connect(function() -- Line: 358  -  Edit
  02:26:48.258  L371 [:Connect(]:     Instance.MouseButton1Down:Connect(function() -- Line: 358  -  Edit
  02:26:48.259  L390 [:Connect(function]:     Instance.MouseButton1Up:Connect(function() -- Line: 369  -  Edit
  02:26:48.259  L390 [:Connect(]:     Instance.MouseButton1Up:Connect(function() -- Line: 369  -  Edit
  02:26:48.259  L395 [:Connect(function]:     u14.viewingStarted:Connect(function() -- Line: 375  -  Edit
  02:26:48.259  L395 [:Connect(]:     u14.viewingStarted:Connect(function() -- Line: 375  -  Edit
  02:26:48.259  L399 [:Connect(function]:     u14.viewingEnded:Connect(function() -- Line: 378  -  Edit
  02:26:48.259  L399 [:Connect(]:     u14.viewingEnded:Connect(function() -- Line: 378  -  Edit
  02:26:48.259  L403 [:Connect(function]:     v15:add(u4:Connect(function(p30) -- Line: 383  -  Edit
  02:26:48.259  L403 [:Connect(]:     v15:add(u4:Connect(function(p30) -- Line: 383  -  Edit
  02:26:48.259  L434 [:Connect(function]:     u14.toggled:Connect(function(p32) -- Line: 415  -  Edit
  02:26:48.259  L434 [:Connect(]:     u14.toggled:Connect(function(p32) -- Line: 415  -  Edit
  02:26:48.259  L449 [:Connect(function]:     u14.selected:Connect(function() -- Line: 438  -  Edit
  02:26:48.259  L449 [:Connect(]:     u14.selected:Connect(function() -- Line: 438  -  Edit
  02:26:48.259  L463 [:Connect(function]:     u14.deselected:Connect(function() -- Line: 451  -  Edit
  02:26:48.259  L463 [:Connect(]:     u14.deselected:Connect(function() -- Line: 451  -  Edit
  02:26:48.259  L1022 [:Connect(function]:     u157.bindedEvents[p158] = v160:Connect(function(...) -- Line: 912  -  Edit
  02:26:48.259  L1022 [:Connect(]:     u157.bindedEvents[p158] = v160:Connect(function(...) -- Line: 912  -  Edit
  02:26:48.259  L1108 [:Connect(function]:         singleClickJanitor:add(u184.selected:Connect(function() -- Line: 992  -  Edit
  02:26:48.259  L1108 [:Connect(]:         singleClickJanitor:add(u184.selected:Connect(function() -- Line: 992  -  Edit
  02:26:48.259  L1249 [:Connect(function]:             u211:addToJanitor(Instance:GetPropertyChangedSignal(v):Connect(function() -- Line: 1129  -  Edit
  02:26:48.259  L1249 [:Connect(]:             u211:addToJanitor(Instance:GetPropertyChangedSignal(v):Connect(function() -- Line: 1129  -  Edit
  02:26:48.259  L1368 [:Connect(]:         u211:addToJanitor(u212.Frame.ChildAdded:Connect(adjustSize));  -  Edit
  02:26:48.259  L1369 [:Connect(]:         u211:addToJanitor(u212.Frame.ChildRemoved:Connect(adjustSize));  -  Edit
  02:26:48.259  L1370 [:Connect(function]:         u211:addToJanitor(u211.iconAdded:Connect(function() -- Line: 1208  -  Edit
  02:26:48.259  L1370 [:Connect(]:         u211:addToJanitor(u211.iconAdded:Connect(function() -- Line: 1208  -  Edit
  02:26:48.260  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Utility  -  Edit
  02:26:48.260  CLASS: ModuleScript  -  Edit
  02:26:48.260  L127 [:Connect(]:     LocalPlayer.CharacterRemoving:Connect(p25);  -  Edit
  02:26:48.260  L189 [:Connect(]:     u29:add(u27.alignmentChanged:Connect(updateScreenGui));  -  Edit
  02:26:48.260  L217 [:Connect(]:     u29:add(widget:GetPropertyChangedSignal("Visible"):Connect(updateVisibility));  -  Edit
  02:26:48.260  L296 [:Connect(function]:                 u29:add(v36:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:26:48.260  L296 [:Connect(]:                 u29:add(v36:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:26:48.260  L410 [:Connect(function]:                         u29:add(v45:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:26:48.260  L410 [:Connect(]:                         u29:add(v45:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:26:48.260  L422 [:Connect(]:         u29:add(u30:GetPropertyChangedSignal(u42):Connect(u49));  -  Edit
  02:26:48.260  L423 [:Connect(function]:         u29:add(u30:GetAttributeChangedSignal("ForceUpdate"):Connect(function() -- Line: 317  -  Edit
  02:26:48.260  L423 [:Connect(]:         u29:add(u30:GetAttributeChangedSignal("ForceUpdate"):Connect(function() -- Line: 317  -  Edit
  02:26:48.260  L428 [:Connect(]:         u29:add(u30:GetPropertyChangedSignal(u42):Connect(v50));  -  Edit
  02:26:48.260  L431 [:Connect(function]:             u29:add(u32:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 336  -  Edit
  02:26:48.260  L431 [:Connect(]:             u29:add(u32:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 336  -  Edit
  02:26:48.260  L513 [:Connect(function]:             u29:add(v51:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:26:48.260  L513 [:Connect(]:             u29:add(v51:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:26:48.260  L531 [:Connect(function]:     u29:add(u28:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 348  -  Edit
  02:26:48.260  L531 [:Connect(]:     u29:add(u28:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 348  -  Edit
  02:26:48.260  L537 [:Connect(function]:         u29:add(u28:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 358  -  Edit
  02:26:48.260  L537 [:Connect(]:         u29:add(u28:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 358  -  Edit
  02:26:48.260  L559 [:Connect(function]:     joinJanitor:add(u56.alignmentChanged:Connect(function() -- Line: 378, Name: updateAlignent  -  Edit
  02:26:48.260  L559 [:Connect(]:     joinJanitor:add(u56.alignmentChanged:Connect(function() -- Line: 378, Name: updateAlignent  -  Edit
  02:26:48.260  L583 [:Connect(]:     joinJanitor:add(u56.toggled:Connect(makeSelectable));  -  Edit
  02:26:48.260  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Caption  -  Edit
  02:26:48.260  CLASS: ModuleScript  -  Edit
  02:26:48.260  L125 [:Connect(function]:     Frame:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 145  -  Edit
  02:26:48.260  L125 [:Connect(]:     Frame:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 145  -  Edit
  02:26:48.260  L132 [:Connect(function]:     captionJanitor:add(CanvasGroup:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 155, Name: matchSize  -  Edit
  02:26:48.260  L132 [:Connect(]:     captionJanitor:add(CanvasGroup:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 155, Name: matchSize  -  Edit
  02:26:48.260  L168 [:Connect(]:     CanvasGroup:GetAttributeChangedSignal("CaptionText"):Connect(updateHotkey);  -  Edit
  02:26:48.261  L243 [:Connect(]:         local u14 = RunService.Heartbeat:Connect(updateCaret);  -  Edit
  02:26:48.261  L251 [:Connect(function]:     captionJanitor:add(Instance2:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 258  -  Edit
  02:26:48.261  L251 [:Connect(]:     captionJanitor:add(Instance2:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 258  -  Edit
  02:26:48.261  L256 [:Connect(]:     captionJanitor:add(u1.toggleKeyAdded:Connect(updateHotkey));  -  Edit
  02:26:48.261  L282 [:Connect(]:     captionJanitor:add(u1.fakeToggleKeyChanged:Connect(updateHotkey));  -  Edit
  02:26:48.261  L348 [:Connect(function]:     captionJanitor:add(u1.stateChanged:Connect(function(p22) -- Line: 299  -  Edit
  02:26:48.261  L348 [:Connect(]:     captionJanitor:add(u1.stateChanged:Connect(function(p22) -- Line: 299  -  Edit
  02:26:48.261  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Container  -  Edit
  02:26:48.261  CLASS: ModuleScript  -  Edit
  02:26:48.261  L65 [:Connect(]:                 GuiService:GetPropertyChangedSignal("MenuIsOpen"):Connect(decideToHideTopbar);  -  Edit
  02:26:48.261  L104 [:Connect(]:     GuiService:GetPropertyChangedSignal("TopbarInset"):Connect(checkInset);  -  Edit
  02:26:48.261  L107 [:Connect(function]:     u5:Connect(function() -- Line: 98  -  Edit
  02:26:48.261  L107 [:Connect(]:     u5:Connect(function() -- Line: 98  -  Edit
  02:26:48.261  L119 [:Connect(function]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 109  -  Edit
  02:26:48.261  L119 [:Connect(]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 109  -  Edit
  02:26:48.261  L126 [:Connect(function]:     u5:Connect(function() -- Line: 116  -  Edit
  02:26:48.261  L126 [:Connect(]:     u5:Connect(function() -- Line: 116  -  Edit
  02:26:48.261  L154 [:Connect(function]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 134  -  Edit
  02:26:48.261  L154 [:Connect(]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 134  -  Edit
  02:26:48.261  L159 [:Connect(]:     u5:Connect(updateCenteredHoldersHeight);  -  Edit
  02:26:48.261  L164 [:Connect(function]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 145  -  Edit
  02:26:48.261  L164 [:Connect(]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 145  -  Edit
  02:26:48.261  L172 [:Connect(function]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 153  -  Edit
  02:26:48.261  L172 [:Connect(]:     u3.baseDisplayOrderChanged:Connect(function() -- Line: 153  -  Edit
  02:26:48.261  L180 [:Connect(function]:     u5:Connect(function() -- Line: 162  -  Edit
  02:26:48.261  L180 [:Connect(]:     u5:Connect(function() -- Line: 162  -  Edit
  02:26:48.261  L201 [:Connect(function]:     u5:Connect(function() -- Line: 183  -  Edit
  02:26:48.261  L201 [:Connect(]:     u5:Connect(function() -- Line: 183  -  Edit
  02:26:48.261  L211 [:Connect(function]:     u5:Connect(function() -- Line: 193  -  Edit
  02:26:48.261  L211 [:Connect(]:     u5:Connect(function() -- Line: 193  -  Edit
  02:26:48.261  L220 [:Connect(function]:     u5:Connect(function() -- Line: 202  -  Edit
  02:26:48.261  L220 [:Connect(]:     u5:Connect(function() -- Line: 202  -  Edit
  02:26:48.261  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Indicator  -  Edit
  02:26:48.261  CLASS: ModuleScript  -  Edit
  02:26:48.261  L43 [:Connect(]:     u1.janitor:add(GuiService:GetPropertyChangedSignal("SelectedObject"):Connect(selectionChanged));  -  Edit
  02:26:48.261  L79 [:Connect(]:     u1.janitor:add(GamepadService:GetPropertyChangedSignal("GamepadCursorEnabled"):Connect(setIndicatorVisible));  -  Edit
  02:26:48.262  L80 [:Connect(function]:     u1.indicatorSet:Connect(function(p4) -- Line: 74  -  Edit
  02:26:48.262  L80 [:Connect(]:     u1.indicatorSet:Connect(function(p4) -- Line: 74  -  Edit
  02:26:48.262  L93 [:Connect(function]:     widget:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 83, Name: updateSize  -  Edit
  02:26:48.262  L93 [:Connect(]:     widget:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 83, Name: updateSize  -  Edit
  02:26:48.262  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Menu  -  Edit
  02:26:48.262  CLASS: ModuleScript  -  Edit
  02:26:48.262  L37 [:Connect(function]:     u1.menuChildAdded:Connect(function() -- Line: 39, Name: totalChildrenChanged  -  Edit
  02:26:48.262  L37 [:Connect(]:     u1.menuChildAdded:Connect(function() -- Line: 39, Name: totalChildrenChanged  -  Edit
  02:26:48.262  L52 [:Connect(function]:         menuJanitor:add(u1.toggled:Connect(function() -- Line: 53  -  Edit
  02:26:48.262  L52 [:Connect(]:         menuJanitor:add(u1.toggled:Connect(function() -- Line: 53  -  Edit
  02:26:48.262  L78 [:Connect(]:         menuJanitor:add(u1.selected:Connect(rightAlignCanvas));  -  Edit
  02:26:48.262  L79 [:Connect(]:         menuJanitor:add(ScrollingFrame:GetPropertyChangedSignal("AbsoluteCanvasSize"):Connect(rightAlignCanvas));  -  Edit
  02:26:48.262  L101 [:Connect(function]:         menuJanitor:add(u1.alignmentChanged:Connect(function() -- Line: 104, Name: updateAlignent  -  Edit
  02:26:48.262  L101 [:Connect(]:         menuJanitor:add(u1.alignmentChanged:Connect(function() -- Line: 104, Name: updateAlignent  -  Edit
  02:26:48.262  L128 [:Connect(function]:         ScrollingFrame:GetAttributeChangedSignal("MenuCanvasWidth"):Connect(function() -- Line: 120  -  Edit
  02:26:48.262  L128 [:Connect(]:         ScrollingFrame:GetAttributeChangedSignal("MenuCanvasWidth"):Connect(function() -- Line: 120  -  Edit
  02:26:48.262  L134 [:Connect(function]:         menuJanitor:add(u1.updateMenu:Connect(function() -- Line: 125  -  Edit
  02:26:48.262  L134 [:Connect(]:         menuJanitor:add(u1.updateMenu:Connect(function() -- Line: 125  -  Edit
  02:26:48.262  L177 [:Connect(]:         menuJanitor:add(ScrollingFrame.ChildAdded:Connect(startMenuUpdate));  -  Edit
  02:26:48.262  L178 [:Connect(]:         menuJanitor:add(ScrollingFrame.ChildRemoved:Connect(startMenuUpdate));  -  Edit
  02:26:48.262  L179 [:Connect(]:         menuJanitor:add(ScrollingFrame:GetAttributeChangedSignal("MaxIcons"):Connect(startMenuUpdate));  -  Edit
  02:26:48.262  L180 [:Connect(]:         menuJanitor:add(ScrollingFrame:GetAttributeChangedSignal("MaxWidth"):Connect(startMenuUpdate));  -  Edit
  02:26:48.262  L186 [:Connect(function]:     u1.menuSet:Connect(function(p16) -- Line: 165  -  Edit
  02:26:48.262  L186 [:Connect(]:     u1.menuSet:Connect(function(p16) -- Line: 165  -  Edit
  02:26:48.262  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Notice  -  Edit
  02:26:48.262  CLASS: ModuleScript  -  Edit
  02:26:48.262  L39 [:Connect(function]:     u1.noticeChanged:Connect(function(p3) -- Line: 43  -  Edit
  02:26:48.262  L39 [:Connect(]:     u1.noticeChanged:Connect(function(p3) -- Line: 43  -  Edit
  02:26:48.262  L63 [:Connect(function]:     u1.noticeStarted:Connect(function(p6, p7) -- Line: 71  -  Edit
  02:26:48.262  L63 [:Connect(]:     u1.noticeStarted:Connect(function(p6, p7) -- Line: 71  -  Edit
  02:26:48.262  L74 [:Connect(function]:         u9:add(u1.endNotices:Connect(function() -- Line: 83  -  Edit
  02:26:48.262  L74 [:Connect(]:         u9:add(u1.endNotices:Connect(function() -- Line: 83  -  Edit
  02:26:48.262  L78 [:Connect(function]:         u9:add(v8:Connect(function() -- Line: 86  -  Edit
  02:26:48.262  L78 [:Connect(]:         u9:add(v8:Connect(function() -- Line: 86  -  Edit
  02:26:48.263  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Selection  -  Edit
  02:26:48.263  CLASS: ModuleScript  -  Edit
  02:26:48.263  L31 [:Connect(function]:     Frame2:GetAttributeChangedSignal("RotationSpeed"):Connect(function() -- Line: 37  -  Edit
  02:26:48.263  L31 [:Connect(]:     Frame2:GetAttributeChangedSignal("RotationSpeed"):Connect(function() -- Line: 37  -  Edit
  02:26:48.263  L35 [:Connect(function]:     RunService.Heartbeat:Connect(function() -- Line: 40  -  Edit
  02:26:48.263  L35 [:Connect(]:     RunService.Heartbeat:Connect(function() -- Line: 40  -  Edit
  02:26:48.263  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Widget  -  Edit
  02:26:48.263  CLASS: ModuleScript  -  Edit
  02:26:48.263  L20 [:Connect(function]:     u1.deselected:Connect(function() -- Line: 25  -  Edit
  02:26:48.263  L20 [:Connect(]:     u1.deselected:Connect(function() -- Line: 25  -  Edit
  02:26:48.263  L39 [:Connect(function]:     u1.janitor:add(GuiService:GetPropertyChangedSignal("PreferredTransparency"):Connect(function() -- Line: 44  -  Edit
  02:26:48.263  L39 [:Connect(]:     u1.janitor:add(GuiService:GetPropertyChangedSignal("PreferredTransparency"):Connect(function() -- Line: 44  -  Edit
  02:26:48.263  L396 [:Connect(]:     u1.startMenuUpdate:Connect(u21);  -  Edit
  02:26:48.263  L397 [:Connect(]:     u1.updateSize:Connect(u21);  -  Edit
  02:26:48.263  L415 [:Connect(function]:     u1.alignmentChanged:Connect(function(p27) -- Line: 392  -  Edit
  02:26:48.263  L415 [:Connect(]:     u1.alignmentChanged:Connect(function(p27) -- Line: 392  -  Edit
  02:26:48.263  L440 [:Connect(function]:     u1.janitor:add(LocalPlayer:GetPropertyChangedSignal("LocaleId"):Connect(function() -- Line: 404  -  Edit
  02:26:48.263  L440 [:Connect(]:     u1.janitor:add(LocalPlayer:GetPropertyChangedSignal("LocaleId"):Connect(function() -- Line: 404  -  Edit
  02:26:48.263  L457 [:Connect(function]:     NumberValue:GetPropertyChangedSignal("Value"):Connect(function() -- Line: 419  -  Edit
  02:26:48.263  L457 [:Connect(]:     NumberValue:GetPropertyChangedSignal("Value"):Connect(function() -- Line: 419  -  Edit
  02:26:48.264  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Dropdown  -  Edit
  02:26:48.264  CLASS: ModuleScript  -  Edit
  02:26:48.264  L28 [:Connect(function]:     u1.janitor:add(GuiService:GetPropertyChangedSignal("PreferredTransparency"):Connect(function() -- Line: 28  -  Edit
  02:26:48.264  L28 [:Connect(]:     u1.janitor:add(GuiService:GetPropertyChangedSignal("PreferredTransparency"):Connect(function() -- Line: 28  -  Edit
  02:26:48.264  L76 [:Connect(function]:     u1.dropdownChildAdded:Connect(function(u3) -- Line: 81  -  Edit
  02:26:48.264  L76 [:Connect(]:     u1.dropdownChildAdded:Connect(function(u3) -- Line: 81  -  Edit
  02:26:48.264  L98 [:Connect(function]:     u1.dropdownSet:Connect(function(p5) -- Line: 101  -  Edit
  02:26:48.264  L98 [:Connect(]:     u1.dropdownSet:Connect(function(p5) -- Line: 101  -  Edit
  02:26:48.264  L208 [:Connect(function]:             u13.Completed:Connect(function() -- Line: 187  -  Edit
  02:26:48.264  L208 [:Connect(]:             u13.Completed:Connect(function() -- Line: 187  -  Edit
  02:26:48.264  L224 [:Connect(function]:         u12.Completed:Connect(function() -- Line: 180  -  Edit
  02:26:48.264  L224 [:Connect(]:         u12.Completed:Connect(function() -- Line: 180  -  Edit
  02:26:48.264  L230 [:Connect(]:     dropdownJanitor:add(u1.toggled:Connect(updateVisibility));  -  Edit
  02:26:48.264  L266 [:Connect(function]:         u12.Completed:Connect(function() -- Line: 215  -  Edit
  02:26:48.264  L266 [:Connect(]:         u12.Completed:Connect(function() -- Line: 215  -  Edit
  02:26:48.264  L272 [:Connect(]:     dropdownJanitor:add(u1.toggled:Connect(updateVisibility));  -  Edit
  02:26:48.264  L369 [:Connect(]:     dropdownJanitor:add(ScrollingFrame:GetPropertyChangedSignal("AbsoluteCanvasSize"):Connect(updateMaxIconsListener));  -  Edit
  02:26:48.264  L370 [:Connect(]:     dropdownJanitor:add(ScrollingFrame.ChildAdded:Connect(updateMaxIconsListener));  -  Edit
  02:26:48.264  L371 [:Connect(]:     dropdownJanitor:add(ScrollingFrame.ChildRemoved:Connect(updateChildSize));  -  Edit
  02:26:48.264  L372 [:Connect(]:     dropdownJanitor:add(ScrollingFrame.ChildRemoved:Connect(updateMaxIconsListener));  -  Edit
  02:26:48.264  L373 [:Connect(]:     dropdownJanitor:add(Frame:GetAttributeChangedSignal("MaxIcons"):Connect(updateMaxIconsListener));  -  Edit
  02:26:48.264  L374 [:Connect(]:     dropdownJanitor:add(Frame:GetAttributeChangedSignal("MaxIcons"):Connect(updateChildSize));  -  Edit
  02:26:48.264  L375 [:Connect(]:     dropdownJanitor:add(u1.childThemeModified:Connect(updateMaxIconsListener));  -  Edit
  02:26:48.264  L381 [:Connect(]:             p36:GetPropertyChangedSignal("Visible"):Connect(updateChildSize);  -  Edit
  02:26:48.264  L382 [:Connect(]:             p36:GetPropertyChangedSignal("Size"):Connect(updateChildSize);  -  Edit
  02:26:48.264  L388 [:Connect(]:             child:GetPropertyChangedSignal("Visible"):Connect(updateChildSize);  -  Edit
  02:26:48.264  L389 [:Connect(]:             child:GetPropertyChangedSignal("Size"):Connect(updateChildSize);  -  Edit
  02:26:48.264  L393 [:Connect(function]:     ScrollingFrame.ChildAdded:Connect(function(p37) -- Line: 305  -  Edit
  02:26:48.264  L393 [:Connect(]:     ScrollingFrame.ChildAdded:Connect(function(p37) -- Line: 305  -  Edit
  02:26:48.264  L398 [:Connect(]:             p37:GetPropertyChangedSignal("Visible"):Connect(updateChildSize);  -  Edit
  02:26:48.264  L399 [:Connect(]:             p37:GetPropertyChangedSignal("Size"):Connect(updateChildSize);  -  Edit
  02:26:48.264  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Gamepad  -  Edit
  02:26:48.264  CLASS: ModuleScript  -  Edit
  02:26:48.264  L118 [:Connect(]:         GuiService:GetPropertyChangedSignal("SelectedObject"):Connect(updateSelectedObject);  -  Edit
  02:26:48.264  L130 [:Connect(]:         UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(preferredInputChanged);  -  Edit
  02:26:48.264  L138 [:Connect(function]:         UserInputService.InputBegan:Connect(function(p11, p12) -- Line: 109  -  Edit
  02:26:48.264  L138 [:Connect(]:         UserInputService.InputBegan:Connect(function(p11, p12) -- Line: 109  -  Edit
  02:26:48.264  L198 [:Connect(function]:     u15.InputBegan:Connect(function(p17) -- Line: 164  -  Edit
  02:26:48.264  L198 [:Connect(]:     u15.InputBegan:Connect(function(p17) -- Line: 164  -  Edit
  02:26:48.264  L205 [:Connect(function]:     local u20 = UserInputService.InputBegan:Connect(function(p18) -- Line: 173  -  Edit
  02:26:48.264  L205 [:Connect(]:     local u20 = UserInputService.InputBegan:Connect(function(p18) -- Line: 173  -  Edit
  02:26:48.265  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Overflow  -  Edit
  02:26:48.265  CLASS: ModuleScript  -  Edit
  02:26:48.265  L59 [:Connect(]:     u9.iconAdded:Connect(u14);  -  Edit
  02:26:48.265  L60 [:Connect(]:     u9.iconRemoved:Connect(u14);  -  Edit
  02:26:48.265  L61 [:Connect(]:     u9.iconChanged:Connect(u14);  -  Edit
  02:26:48.265  L62 [:Connect(function]:     workspace_CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 67  -  Edit
  02:26:48.265  L62 [:Connect(]:     workspace_CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 67  -  Edit
  02:26:48.265  L66 [:Connect(function]:     v11:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 70  -  Edit
  02:26:48.265  L66 [:Connect(]:     v11:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 70  -  Edit
  02:26:48.265  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Themes  -  Edit
  02:26:48.265  CLASS: ModuleScript  -  Edit
  02:26:48.265  L292 [:Connect(function]:     themesJanitor:add(u62.stateChanged:Connect(function() -- Line: 265  -  Edit
  02:26:48.265  L292 [:Connect(]:     themesJanitor:add(u62.stateChanged:Connect(function() -- Line: 265  -  Edit
  02:26:48.265  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Packages.GoodSignal  -  Edit
  02:26:48.265  CLASS: ModuleScript  -  Edit
  02:26:48.265  L116 [:Connect(function]:     u20 = p19:Connect(function(...) -- Line: 152  -  Edit
  02:26:48.265  L116 [:Connect(]:     u20 = p19:Connect(function(...) -- Line: 152  -  Edit
  02:26:48.265  L127 [:Connect(function]:     u23 = p21:Connect(function(...) -- Line: 163  -  Edit
  02:26:48.265  L127 [:Connect(]:     u23 = p21:Connect(function(...) -- Line: 163  -  Edit
  02:26:48.266  
SCRIPT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Packages.Janitor  -  Edit
  02:26:48.266  CLASS: ModuleScript  -  Edit
  02:26:48.266  L279 [:Connect(function]:     u51 = p49.AncestryChanged:Connect(function(p55, p56) -- Line: 271, Name: ChangedFunction  -  Edit
  02:26:48.266  L279 [:Connect(]:     u51 = p49.AncestryChanged:Connect(function(p55, p56) -- Line: 271, Name: ChangedFunction  -  Edit
  02:26:48.266  
SCRIPT: ReplicatedStorage.__Assets.__Templates.Freecam.FreecamScript  -  Edit
  02:26:48.266  CLASS: LocalScript  -  Edit
  02:26:48.266  L25 [:Connect(function]: Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 32  -  Edit
  02:26:48.266  L25 [:Connect(]: Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 32  -  Edit
  02:26:48.266  L452 [:Connect(function]:     script:GetAttributeChangedSignal("FreecamEnabled"):Connect(function() -- Line: 482  -  Edit
  02:26:48.266  L452 [:Connect(]:     script:GetAttributeChangedSignal("FreecamEnabled"):Connect(function() -- Line: 482  -  Edit
  02:26:48.273  
SCRIPT: StarterPlayer.StarterPlayerScripts.WindShakeController.WindShake  -  Edit
  02:26:48.273  CLASS: ModuleScript  -  Edit
  02:26:48.273  L102 [:Connect(]:         p18.UpdateConnection = p18:Connect("Update", RunService.Heartbeat);  -  Edit
  02:26:48.273  L120 [:Connect(function]:     return p22:Connect(function(...) -- Line: 166  -  Edit
  02:26:48.273  L120 [:Connect(]:     return p22:Connect(function(...) -- Line: 166  -  Edit
  02:26:48.273  L168 [:Connect(]:         p25.UpdateConnection = p25:Connect("Update", RunService.Heartbeat);  -  Edit
  02:26:48.273  L370 [:Connect(]:         p55.UpdateConnection = p55:Connect("Update", RunService.Heartbeat);  -  Edit
  02:26:48.273  L397 [:Connect(]:     u56.AddedConnection = u56:Connect("AddObjectShake", (CollectionService:GetInstanceAddedSignal("WindShake")));  -  Edit
  02:26:48.273  L398 [:Connect(]:     u56.RemovedConnection = u56:Connect("RemoveObjectShake", (CollectionService:GetInstanceRemovedSignal("WindShake")));  -  Edit
  02:26:48.273  L406 [:Connect(function]:         u56.WorkspaceWindConnection = workspace:GetPropertyChangedSignal("GlobalWind"):Connect(function() -- Line: 407  -  Edit
  02:26:48.273  L406 [:Connect(]:         u56.WorkspaceWindConnection = workspace:GetPropertyChangedSignal("GlobalWind"):Connect(function() -- Line: 407  -  Edit
  02:26:48.273  
SCRIPT: StarterPlayer.StarterPlayerScripts.WindShakeController.WindLines  -  Edit
  02:26:48.273  CLASS: ModuleScript  -  Edit
  02:26:48.273  L208 [:Connect(]:     table.insert(u4, PropertyChangedSignal:Connect(ReadWind));  -  Edit
  02:26:48.273  L209 [:Connect(]:     table.insert(u4, RunService.Heartbeat:Connect(Update));  -  Edit
  02:26:48.274  
SCRIPT: StarterPlayer.StarterPlayerScripts.WindShakeController.Foliage  -  Edit
  02:26:48.274  CLASS: ModuleScript  -  Edit
  02:26:48.274  L216 [:Connect(]:         table.insert(u7, __Main.DescendantAdded:Connect(Consider));  -  Edit
  02:26:48.274  
SCRIPT: StarterPlayer.StarterPlayerScripts.UIScaleRuntime  -  Edit
  02:26:48.274  CLASS: LocalScript  -  Edit
  02:26:48.274  L67 [:Connect(function]:             signal = v10:GetPropertyChangedSignal(v10:IsA("Camera") and "ViewportSize" or "AbsoluteSize"):Connect(function() -- Line: 90  -  Edit
  02:26:48.274  L67 [:Connect(]:             signal = v10:GetPropertyChangedSignal(v10:IsA("Camera") and "ViewportSize" or "AbsoluteSize"):Connect(function() -- Line: 90  -  Edit
  02:26:48.274  L93 [:Connect(function]:                 u15 = u14.AncestryChanged:Connect(function() -- Line: 117  -  Edit
  02:26:48.274  L93 [:Connect(]:                 u15 = u14.AncestryChanged:Connect(function() -- Line: 117  -  Edit
  02:26:48.274  L121 [:Connect(function]:                     u16 = descendant.AncestryChanged:Connect(function() -- Line: 117  -  Edit
  02:26:48.274  L121 [:Connect(]:                     u16 = descendant.AncestryChanged:Connect(function() -- Line: 117  -  Edit
  02:26:48.274  L145 [:Connect(function]:             table.insert(u13.signals, u8.DescendantAdded:Connect(function(u17) -- Line: 143  -  Edit
  02:26:48.274  L145 [:Connect(]:             table.insert(u13.signals, u8.DescendantAdded:Connect(function(u17) -- Line: 143  -  Edit
  02:26:48.274  L160 [:Connect(function]:                 u18 = u17.AncestryChanged:Connect(function() -- Line: 117  -  Edit
  02:26:48.274  L160 [:Connect(]:                 u18 = u17.AncestryChanged:Connect(function() -- Line: 117  -  Edit
  02:26:48.274  L209 [:Connect(]: CollectionService:GetInstanceAddedSignal("UIScaleRuntimeObject"):Connect(update);  -  Edit
  02:26:48.274  L210 [:Connect(function]: CollectionService:GetInstanceRemovedSignal("UIScaleRuntimeObject"):Connect(function(p21: userdata) -- Line: 199, Name: cleanupScale  -  Edit
  02:26:48.274  L210 [:Connect(]: CollectionService:GetInstanceRemovedSignal("UIScaleRuntimeObject"):Connect(function(p21: userdata) -- Line: 199, Name: cleanupScale  -  Edit
  02:26:48.275  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule  -  Edit
  02:26:48.275  CLASS: ModuleScript  -  Edit
  02:26:48.275  L65 [:Connect(function]:     Players.LocalPlayer.CharacterAdded:Connect(function(p6) -- Line: 117  -  Edit
  02:26:48.275  L65 [:Connect(]:     Players.LocalPlayer.CharacterAdded:Connect(function(p6) -- Line: 117  -  Edit
  02:26:48.275  L69 [:Connect(function]:     Players.LocalPlayer.CharacterRemoving:Connect(function(p7) -- Line: 118  -  Edit
  02:26:48.275  L69 [:Connect(]:     Players.LocalPlayer.CharacterRemoving:Connect(function(p7) -- Line: 118  -  Edit
  02:26:48.275  L82 [:Connect(function]:     UserGameSettings:GetPropertyChangedSignal("TouchMovementMode"):Connect(function() -- Line: 127  -  Edit
  02:26:48.275  L82 [:Connect(]:     UserGameSettings:GetPropertyChangedSignal("TouchMovementMode"):Connect(function() -- Line: 127  -  Edit
  02:26:48.275  L86 [:Connect(function]:     Players.LocalPlayer:GetPropertyChangedSignal("DevTouchMovementMode"):Connect(function() -- Line: 130  -  Edit
  02:26:48.275  L86 [:Connect(]:     Players.LocalPlayer:GetPropertyChangedSignal("DevTouchMovementMode"):Connect(function() -- Line: 130  -  Edit
  02:26:48.275  L90 [:Connect(function]:     UserGameSettings:GetPropertyChangedSignal("ComputerMovementMode"):Connect(function() -- Line: 134  -  Edit
  02:26:48.275  L90 [:Connect(]:     UserGameSettings:GetPropertyChangedSignal("ComputerMovementMode"):Connect(function() -- Line: 134  -  Edit
  02:26:48.275  L94 [:Connect(function]:     Players.LocalPlayer:GetPropertyChangedSignal("DevComputerMovementMode"):Connect(function() -- Line: 137  -  Edit
  02:26:48.275  L94 [:Connect(]:     Players.LocalPlayer:GetPropertyChangedSignal("DevComputerMovementMode"):Connect(function() -- Line: 137  -  Edit
  02:26:48.275  L101 [:Connect(function]:     GuiService:GetPropertyChangedSignal("TouchControlsEnabled"):Connect(function() -- Line: 146  -  Edit
  02:26:48.275  L101 [:Connect(]:     GuiService:GetPropertyChangedSignal("TouchControlsEnabled"):Connect(function() -- Line: 146  -  Edit
  02:26:48.275  L106 [:Connect(function]:     UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 151  -  Edit
  02:26:48.275  L106 [:Connect(]:     UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 151  -  Edit
  02:26:48.275  L113 [:Connect(function]:         u5.playerGuiAddedConn = Players.LocalPlayer.ChildAdded:Connect(function(p9) -- Line: 157  -  Edit
  02:26:48.275  L113 [:Connect(]:         u5.playerGuiAddedConn = Players.LocalPlayer.ChildAdded:Connect(function(p9) -- Line: 157  -  Edit
  02:26:48.275  L536 [:Connect(function]:     u61.humanoidSeatedConn = u61.humanoid.Seated:Connect(function(p63, p64) -- Line: 567  -  Edit
  02:26:48.275  L536 [:Connect(]:     u61.humanoidSeatedConn = u61.humanoid.Seated:Connect(function(p63, p64) -- Line: 567  -  Edit
  02:26:48.275  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.AvatarAbilitiesInterface  -  Edit
  02:26:48.275  CLASS: ModuleScript  -  Edit
  02:26:48.275  L34 [:Connect(function]:             u4 = u3:GetPropertyChangedSignal("EvaluateStateMachine"):Connect(function() -- Line: 33  -  Edit
  02:26:48.275  L34 [:Connect(]:             u4 = u3:GetPropertyChangedSignal("EvaluateStateMachine"):Connect(function() -- Line: 33  -  Edit
  02:26:48.275  L51 [:Connect(]:             LocalPlayer.characterAdded:Connect(characterAdded);  -  Edit
  02:26:48.275  L66 [:Connect(]:                 LocalPlayer.characterAdded:Connect(characterAdded);  -  Edit
  02:26:48.275  L92 [:Connect(]:                 LocalPlayer.characterAdded:Connect(characterAdded);  -  Edit
  02:26:48.276  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.VRNavigation  -  Edit
  02:26:48.276  CLASS: ModuleScript  -  Edit
  02:26:48.276  L512 [:Connect(function]:         u60.navigationRequestedConn = VRService.NavigationRequested:Connect(function(p62, p63) -- Line: 442  -  Edit
  02:26:48.276  L512 [:Connect(]:         u60.navigationRequestedConn = VRService.NavigationRequested:Connect(function(p62, p63) -- Line: 442  -  Edit
  02:26:48.276  L516 [:Connect(function]:         u60.heartbeatConn = RunService.Heartbeat:Connect(function(p64) -- Line: 443  -  Edit
  02:26:48.276  L516 [:Connect(]:         u60.heartbeatConn = RunService.Heartbeat:Connect(function(p64) -- Line: 443  -  Edit
  02:26:48.276  L525 [:Connect(function]:         u60.userCFrameEnabledConn = VRService.UserCFrameEnabled:Connect(function() -- Line: 449  -  Edit
  02:26:48.276  L525 [:Connect(]:         u60.userCFrameEnabledConn = VRService.UserCFrameEnabled:Connect(function() -- Line: 449  -  Edit
  02:26:48.276  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.Gamepad  -  Edit
  02:26:48.276  CLASS: ModuleScript  -  Edit
  02:26:48.276  L233 [:Connect(function]:     u27.gamepadConnectedConn = UserInputService.GamepadConnected:Connect(function(p28) -- Line: 244  -  Edit
  02:26:48.276  L233 [:Connect(]:     u27.gamepadConnectedConn = UserInputService.GamepadConnected:Connect(function(p28) -- Line: 244  -  Edit
  02:26:48.276  L237 [:Connect(function]:     u27.gamepadDisconnectedConn = UserInputService.GamepadDisconnected:Connect(function(p29) -- Line: 248  -  Edit
  02:26:48.276  L237 [:Connect(]:     u27.gamepadDisconnectedConn = UserInputService.GamepadDisconnected:Connect(function(p29) -- Line: 248  -  Edit
  02:26:48.276  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.TouchJump  -  Edit
  02:26:48.277  CLASS: ModuleScript  -  Edit
  02:26:48.277  L64 [:Connect(function]:         u7._connectionUtil:trackConnection("JUMP_INPUT_ENDED", u7.jumpButton.InputEnded:Connect(function(p9) -- Line: 105  -  Edit
  02:26:48.277  L64 [:Connect(]:         u7._connectionUtil:trackConnection("JUMP_INPUT_ENDED", u7.jumpButton.InputEnded:Connect(function(p9) -- Line: 105  -  Edit
  02:26:48.277  L70 [:Connect(function]:         u7._connectionUtil:trackConnection("MENU_OPENED", GuiService.MenuOpened:Connect(function() -- Line: 115  -  Edit
  02:26:48.277  L70 [:Connect(]:         u7._connectionUtil:trackConnection("MENU_OPENED", GuiService.MenuOpened:Connect(function() -- Line: 115  -  Edit
  02:26:48.277  L113 [:Connect(]:         u11._connectionUtil:trackConnection("HUMANOID_JUMP_POWER", p12:GetPropertyChangedSignal("JumpPower"):Connect(update));  -  Edit
  02:26:48.277  L114 [:Connect(]:         u11._connectionUtil:trackConnection("HUMANOID_JUMP_HEIGHT", p12:GetPropertyChangedSignal("JumpHeight"):Connect(update));  -  Edit
  02:26:48.277  L115 [:Connect(function]:         u11._connectionUtil:trackConnection("HUMANOID_STATE_ENABLED_CHANGED", p12.StateEnabledChanged:Connect(function(p13, p14) -- Line: 160  -  Edit
  02:26:48.277  L115 [:Connect(]:         u11._connectionUtil:trackConnection("HUMANOID_STATE_ENABLED_CHANGED", p12.StateEnabledChanged:Connect(function(p13, p14) -- Line: 160  -  Edit
  02:26:48.277  L208 [:Connect(]:     u19.absoluteSizeChangedConn = u19.parentUIFrame:GetPropertyChangedSignal("AbsoluteSize"):Connect(ResizeJumpButton);  -  Edit
  02:26:48.277  L211 [:Connect(]:         u19.avatarAbilitiesEnabledChangedConn = u1.GetEnabledChangedSignal():Connect(ResizeJumpButton);  -  Edit
  02:26:48.278  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.ClickToMoveController  -  Edit
  02:26:48.278  CLASS: ModuleScript  -  Edit
  02:26:48.278  L160 [:Connect(function]:         u29 = CollectionService:GetInstanceAddedSignal(u28):Connect(function(p33) -- Line: 147  -  Edit
  02:26:48.278  L160 [:Connect(]:         u29 = CollectionService:GetInstanceAddedSignal(u28):Connect(function(p33) -- Line: 147  -  Edit
  02:26:48.278  L164 [:Connect(function]:         u30 = CollectionService:GetInstanceRemovedSignal(u28):Connect(function(p34) -- Line: 151  -  Edit
  02:26:48.278  L164 [:Connect(]:         u30 = CollectionService:GetInstanceRemovedSignal(u28):Connect(function(p34) -- Line: 151  -  Edit
  02:26:48.278  L456 [:Connect(function]:                     u50.BlockedConn = u50.pathResult.Blocked:Connect(function(p67) -- Line: 390  -  Edit
  02:26:48.278  L456 [:Connect(]:                     u50.BlockedConn = u50.pathResult.Blocked:Connect(function(p67) -- Line: 390  -  Edit
  02:26:48.278  L681 [:Connect(function]:         u50.SeatedConn = u50.Humanoid.Seated:Connect(function(p95, p96) -- Line: 626  -  Edit
  02:26:48.278  L681 [:Connect(]:         u50.SeatedConn = u50.Humanoid.Seated:Connect(function(p95, p96) -- Line: 626  -  Edit
  02:26:48.278  L685 [:Connect(function]:         u50.DiedConn = u50.Humanoid.Died:Connect(function() -- Line: 627  -  Edit
  02:26:48.278  L685 [:Connect(]:         u50.DiedConn = u50.Humanoid.Died:Connect(function() -- Line: 627  -  Edit
  02:26:48.278  L689 [:Connect(function]:         u50.TeleportedConn = u50.Humanoid.RootPart:GetPropertyChangedSignal("CFrame"):Connect(function() -- Line: 628  -  Edit
  02:26:48.278  L689 [:Connect(]:         u50.TeleportedConn = u50.Humanoid.RootPart:GetPropertyChangedSignal("CFrame"):Connect(function() -- Line: 628  -  Edit
  02:26:48.278  L834 [:Connect(function]:     u109 = p111.Finished.Event:Connect(function() -- Line: 709  -  Edit
  02:26:48.278  L834 [:Connect(]:     u109 = p111.Finished.Event:Connect(function() -- Line: 709  -  Edit
  02:26:48.278  L857 [:Connect(function]:     u110 = p111.PathFailed.Event:Connect(function() -- Line: 718  -  Edit
  02:26:48.278  L857 [:Connect(]:     u110 = p111.PathFailed.Event:Connect(function() -- Line: 718  -  Edit
  02:26:48.278  L1337 [:Connect(function]:     u161.inputBeganConn = UserInputService.InputBegan:Connect(function(p163, p164) -- Line: 944  -  Edit
  02:26:48.278  L1337 [:Connect(]:     u161.inputBeganConn = UserInputService.InputBegan:Connect(function(p163, p164) -- Line: 944  -  Edit
  02:26:48.278  L1367 [:Connect(function]:     u161.inputChangedConn = UserInputService.InputChanged:Connect(function(p165, p166) -- Line: 961  -  Edit
  02:26:48.278  L1367 [:Connect(]:     u161.inputChangedConn = UserInputService.InputChanged:Connect(function(p165, p166) -- Line: 961  -  Edit
  02:26:48.278  L1373 [:Connect(function]:     u161.inputEndedConn = UserInputService.InputEnded:Connect(function(p167, p168) -- Line: 967  -  Edit
  02:26:48.278  L1373 [:Connect(]:     u161.inputEndedConn = UserInputService.InputEnded:Connect(function(p167, p168) -- Line: 967  -  Edit
  02:26:48.278  L1388 [:Connect(function]:     u161.tapConn = UserInputService.TouchTap:Connect(function(p169, p170) -- Line: 984  -  Edit
  02:26:48.278  L1388 [:Connect(]:     u161.tapConn = UserInputService.TouchTap:Connect(function(p169, p170) -- Line: 984  -  Edit
  02:26:48.278  L1393 [:Connect(function]:     u161.menuOpenedConnection = GuiService.MenuOpened:Connect(function() -- Line: 990  -  Edit
  02:26:48.278  L1393 [:Connect(]:     u161.menuOpenedConnection = GuiService.MenuOpened:Connect(function() -- Line: 990  -  Edit
  02:26:48.278  L1424 [:Connect(function]:             u161.humanoidDiedConn = p171.Died:Connect(function() -- Line: 1002  -  Edit
  02:26:48.278  L1424 [:Connect(]:             u161.humanoidDiedConn = p171.Died:Connect(function() -- Line: 1002  -  Edit
  02:26:48.278  L1429 [:Connect(function]:     u161.characterChildAddedConn = p162.ChildAdded:Connect(function(p172) -- Line: 1010  -  Edit
  02:26:48.278  L1429 [:Connect(]:     u161.characterChildAddedConn = p162.ChildAdded:Connect(function(p172) -- Line: 1010  -  Edit
  02:26:48.278  L1433 [:Connect(function]:     u161.characterChildRemovedConn = p162.ChildRemoved:Connect(function(p173) -- Line: 1013  -  Edit
  02:26:48.278  L1433 [:Connect(]:     u161.characterChildRemovedConn = p162.ChildRemoved:Connect(function(p173) -- Line: 1013  -  Edit
  02:26:48.278  L1444 [:Connect(function]:     u161.preferredInputChangedConnection = UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 1024  -  Edit
  02:26:48.278  L1444 [:Connect(]:     u161.preferredInputChangedConnection = UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 1024  -  Edit
  02:26:48.278  L1484 [:Connect(function]:             u177.onCharacterAddedConn = LocalPlayer.CharacterAdded:Connect(function(p181) -- Line: 1047  -  Edit
  02:26:48.278  L1484 [:Connect(]:             u177.onCharacterAddedConn = LocalPlayer.CharacterAdded:Connect(function(p181) -- Line: 1047  -  Edit
  02:26:48.279  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.DynamicThumbstick  -  Edit
  02:26:48.279  CLASS: ModuleScript  -  Edit
  02:26:48.279  L367 [:Connect(function]:     u44.TouchMovedCon = UserInputService.TouchMoved:Connect(function(p51: userdata, p52: boolean) -- Line: 376  -  Edit
  02:26:48.279  L367 [:Connect(]:     u44.TouchMovedCon = UserInputService.TouchMoved:Connect(function(p51: userdata, p52: boolean) -- Line: 376  -  Edit
  02:26:48.279  L512 [:Connect(]:     u54.absoluteSizeChangedConn = u55:GetPropertyChangedSignal("AbsoluteSize"):Connect(ResizeThumbstick);  -  Edit
  02:26:48.279  L515 [:Connect(]:         u54.avatarAbilitiesEnabledChangedConn = u4.GetEnabledChangedSignal():Connect(ResizeThumbstick);  -  Edit
  02:26:48.279  L536 [:Connect(]:             u61 = workspace_CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(onViewportSizeChanged);  -  Edit
  02:26:48.279  L542 [:Connect(]:     workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(onCurrentCameraChanged);  -  Edit
  02:26:48.279  L552 [:Connect(function]:     u54.onRenderSteppedConn = RunService.RenderStepped:Connect(function() -- Line: 561  -  Edit
  02:26:48.279  L552 [:Connect(]:     u54.onRenderSteppedConn = RunService.RenderStepped:Connect(function() -- Line: 561  -  Edit
  02:26:48.279  L604 [:Connect(function]:     u68 = u67:GetPropertyChangedSignal("CurrentScreenOrientation"):Connect(function() -- Line: 608  -  Edit
  02:26:48.279  L604 [:Connect(]:     u68 = u67:GetPropertyChangedSignal("CurrentScreenOrientation"):Connect(function() -- Line: 608  -  Edit
  02:26:48.279  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.TouchThumbstick  -  Edit
  02:26:48.279  CLASS: ModuleScript  -  Edit
  02:26:48.279  L141 [:Connect(]:     u10.absoluteSizeChangedConn = u11:GetPropertyChangedSignal("AbsoluteSize"):Connect(ResizeThumbstick);  -  Edit
  02:26:48.279  L144 [:Connect(]:         u10.avatarAbilitiesEnabledChangedConn = u1.GetEnabledChangedSignal():Connect(ResizeThumbstick);  -  Edit
  02:26:48.279  L184 [:Connect(function]:     u10.thumbstickFrame.InputBegan:Connect(function(p21: userdata) -- Line: 189  -  Edit
  02:26:48.279  L184 [:Connect(]:     u10.thumbstickFrame.InputBegan:Connect(function(p21: userdata) -- Line: 189  -  Edit
  02:26:48.279  L195 [:Connect(function]:     u10.onTouchMovedConn = UserInputService.TouchMoved:Connect(function(p22: userdata, p23: boolean) -- Line: 204  -  Edit
  02:26:48.279  L195 [:Connect(]:     u10.onTouchMovedConn = UserInputService.TouchMoved:Connect(function(p22: userdata, p23: boolean) -- Line: 204  -  Edit
  02:26:48.279  L214 [:Connect(function]:     u10.onTouchEndedConn = UserInputService.TouchEnded:Connect(function(p27, p28) -- Line: 214  -  Edit
  02:26:48.279  L214 [:Connect(]:     u10.onTouchEndedConn = UserInputService.TouchEnded:Connect(function(p27, p28) -- Line: 214  -  Edit
  02:26:48.279  L220 [:Connect(function]:     GuiService.MenuOpened:Connect(function() -- Line: 220  -  Edit
  02:26:48.279  L220 [:Connect(]:     GuiService.MenuOpened:Connect(function() -- Line: 220  -  Edit
  02:26:48.280  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.ControlModule.Keyboard  -  Edit
  02:26:48.280  CLASS: ModuleScript  -  Edit
  02:26:48.280  L138 [:Connect(]:     u26._connectionUtil:trackConnection("textBoxFocusReleased", UserInputService.TextBoxFocusReleased:Connect(onFocusReleased));  -  Edit
  02:26:48.280  L139 [:Connect(function]:     u26._connectionUtil:trackConnection("textBoxFocused", UserInputService.TextBoxFocused:Connect(function(p27) -- Line: 143, Name: onTextFocusGained  -  Edit
  02:26:48.280  L139 [:Connect(]:     u26._connectionUtil:trackConnection("textBoxFocused", UserInputService.TextBoxFocused:Connect(function(p27) -- Line: 143, Name: onTextFocusGained  -  Edit
  02:26:48.280  L144 [:Connect(]:     u26._connectionUtil:trackConnection("windowFocusReleased", UserInputService.WindowFocused:Connect(onFocusReleased));  -  Edit
  02:26:48.280  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule  -  Edit
  02:26:48.280  CLASS: ModuleScript  -  Edit
  02:26:48.280  L72 [:Connect(function]:     Players.PlayerAdded:Connect(function(p9) -- Line: 167  -  Edit
  02:26:48.280  L72 [:Connect(]:     Players.PlayerAdded:Connect(function(p9) -- Line: 167  -  Edit
  02:26:48.280  L78 [:Connect(function]:         Players.PlayerRemoving:Connect(function(p10) -- Line: 172  -  Edit
  02:26:48.280  L78 [:Connect(]:         Players.PlayerRemoving:Connect(function(p10) -- Line: 172  -  Edit
  02:26:48.280  L90 [:Connect(function]:         BindableToggleEvent:Connect(function() -- Line: 184  -  Edit
  02:26:48.280  L90 [:Connect(]:         BindableToggleEvent:Connect(function() -- Line: 184  -  Edit
  02:26:48.280  L105 [:Connect(function]:         Players.LocalPlayer:GetPropertyChangedSignal(v):Connect(function() -- Line: 196  -  Edit
  02:26:48.280  L105 [:Connect(]:         Players.LocalPlayer:GetPropertyChangedSignal(v):Connect(function() -- Line: 196  -  Edit
  02:26:48.280  L112 [:Connect(function]:         UserGameSettings:GetPropertyChangedSignal(v):Connect(function() -- Line: 202  -  Edit
  02:26:48.280  L112 [:Connect(]:         UserGameSettings:GetPropertyChangedSignal(v):Connect(function() -- Line: 202  -  Edit
  02:26:48.280  L118 [:Connect(function]:     game.Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 206  -  Edit
  02:26:48.280  L118 [:Connect(]:     game.Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 206  -  Edit
  02:26:48.280  L122 [:Connect(function]:     UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 209  -  Edit
  02:26:48.280  L122 [:Connect(]:     UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 209  -  Edit
  02:26:48.280  L386 [:Connect(function]:     u29.cameraSubjectChangedConn = CurrentCamera:GetPropertyChangedSignal("CameraSubject"):Connect(function() -- Line: 484  -  Edit
  02:26:48.280  L386 [:Connect(]:     u29.cameraSubjectChangedConn = CurrentCamera:GetPropertyChangedSignal("CameraSubject"):Connect(function() -- Line: 484  -  Edit
  02:26:48.280  L390 [:Connect(function]:     u29.cameraTypeChangedConn = CurrentCamera:GetPropertyChangedSignal("CameraType"):Connect(function() -- Line: 488  -  Edit
  02:26:48.280  L390 [:Connect(]:     u29.cameraTypeChangedConn = CurrentCamera:GetPropertyChangedSignal("CameraType"):Connect(function() -- Line: 488  -  Edit
  02:26:48.280  L501 [:Connect(function]:             u45.connectionUtil:trackConnection(`{u46.UserId}CharacterAdded`, u46.CharacterAdded:Connect(function(p47) -- Line: 596  -  Edit
  02:26:48.280  L501 [:Connect(]:             u45.connectionUtil:trackConnection(`{u46.UserId}CharacterAdded`, u46.CharacterAdded:Connect(function(p47) -- Line: 596  -  Edit
  02:26:48.280  L505 [:Connect(function]:             u45.connectionUtil:trackConnection(`{u46.UserId}CharacterRemoving`, u46.CharacterRemoving:Connect(function(p48) -- Line: 599  -  Edit
  02:26:48.280  L505 [:Connect(]:             u45.connectionUtil:trackConnection(`{u46.UserId}CharacterRemoving`, u46.CharacterRemoving:Connect(function(p48) -- Line: 599  -  Edit
  02:26:48.280  L511 [:Connect(function]:         u46.CharacterAdded:Connect(function(p49) -- Line: 604  -  Edit
  02:26:48.281  L511 [:Connect(]:         u46.CharacterAdded:Connect(function(p49) -- Line: 604  -  Edit
  02:26:48.281  L515 [:Connect(function]:         u46.CharacterRemoving:Connect(function(p50) -- Line: 607  -  Edit
  02:26:48.281  L515 [:Connect(]:         u46.CharacterRemoving:Connect(function(p50) -- Line: 607  -  Edit
  02:26:48.281  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.ZoomController  -  Edit
  02:26:48.281  CLASS: ModuleScript  -  Edit
  02:26:48.281  L21 [:Connect(]: LocalPlayer:GetPropertyChangedSignal("CameraMinZoomDistance"):Connect(updateBounds);  -  Edit
  02:26:48.281  L22 [:Connect(]: LocalPlayer:GetPropertyChangedSignal("CameraMaxZoomDistance"):Connect(updateBounds);  -  Edit
  02:26:48.281  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.ZoomController.Popper  -  Edit
  02:26:48.281  CLASS: ModuleScript  -  Edit
  02:26:48.281  L76 [:Connect(]:     u1:Connect("FieldOfView", updateProjection);  -  Edit
  02:26:48.281  L77 [:Connect(]:     u1:Connect("ViewportSize", updateProjection);  -  Edit
  02:26:48.281  L85 [:Connect(]:     u1:Connect("NearPlaneZ", function() -- Line: 73  -  Edit
  02:26:48.281  L99 [:Connect(]:     u2:GetPropertyChangedSignal("FieldOfView"):Connect(v16);  -  Edit
  02:26:48.281  L100 [:Connect(]:     u2:GetPropertyChangedSignal("ViewportSize"):Connect(v16);  -  Edit
  02:26:48.281  L107 [:Connect(function]:     u2:GetPropertyChangedSignal("NearPlaneZ"):Connect(function() -- Line: 93  -  Edit
  02:26:48.281  L107 [:Connect(]:     u2:GetPropertyChangedSignal("NearPlaneZ"):Connect(function() -- Line: 93  -  Edit
  02:26:48.281  L154 [:Connect(]:         u3:trackConnection(`{u22.UserId}CharacterAdded`, u22.CharacterAdded:Connect(characterAdded));  -  Edit
  02:26:48.281  L155 [:Connect(]:         u3:trackConnection(`{u22.UserId}CharacterRemoving`, u22.CharacterRemoving:Connect(characterRemoving));  -  Edit
  02:26:48.281  L157 [:Connect(]:         u22.CharacterAdded:Connect(characterAdded);  -  Edit
  02:26:48.281  L158 [:Connect(]:         u22.CharacterRemoving:Connect(characterRemoving);  -  Edit
  02:26:48.281  L190 [:Connect(]: Players.PlayerAdded:Connect(playerAdded);  -  Edit
  02:26:48.281  L191 [:Connect(]: Players.PlayerRemoving:Connect(playerRemoving);  -  Edit
  02:26:48.281  L209 [:Connect(]:     u1:Connect("CameraSubject", function() -- Line: 174  -  Edit
  02:26:48.281  L228 [:Connect(function]:     u2:GetPropertyChangedSignal("CameraSubject"):Connect(function() -- Line: 185  -  Edit
  02:26:48.281  L228 [:Connect(]:     u2:GetPropertyChangedSignal("CameraSubject"):Connect(function() -- Line: 185  -  Edit
  02:26:48.282  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.TransparencyController  -  Edit
  02:26:48.282  CLASS: ModuleScript  -  Edit
  02:26:48.282  L95 [:Connect(function]:     u11.descendantAddedConn = u12.DescendantAdded:Connect(function(p13) -- Line: 103  -  Edit
  02:26:48.282  L95 [:Connect(]:     u11.descendantAddedConn = u12.DescendantAdded:Connect(function(p13) -- Line: 103  -  Edit
  02:26:48.282  L103 [:Connect(function]:                 u11.toolDescendantAddedConns[p13] = p13.DescendantAdded:Connect(function(p14) -- Line: 111  -  Edit
  02:26:48.282  L103 [:Connect(]:                 u11.toolDescendantAddedConns[p13] = p13.DescendantAdded:Connect(function(p14) -- Line: 111  -  Edit
  02:26:48.282  L116 [:Connect(function]:                 u11.toolDescendantRemovingConns[p13] = p13.DescendantRemoving:Connect(function(p15) -- Line: 119  -  Edit
  02:26:48.282  L116 [:Connect(]:                 u11.toolDescendantRemovingConns[p13] = p13.DescendantRemoving:Connect(function(p15) -- Line: 119  -  Edit
  02:26:48.282  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.OrbitalCamera  -  Edit
  02:26:48.282  CLASS: ModuleScript  -  Edit
  02:26:48.282  L68 [:Connect(function]:         u4.changedSignalConnections[u5] = v8.Changed:Connect(function(p9) -- Line: 105  -  Edit
  02:26:48.282  L68 [:Connect(]:         u4.changedSignalConnections[u5] = v8.Changed:Connect(function(p9) -- Line: 105  -  Edit
  02:26:48.283  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.VRVehicleCamera  -  Edit
  02:26:48.283  CLASS: ModuleScript  -  Edit
  02:26:48.283  L149 [:Connect(function]:     RunService.Stepped:Connect(function(p32: number, p33: number) -- Line: 143  -  Edit
  02:26:48.283  L149 [:Connect(]:     RunService.Stepped:Connect(function(p32: number, p33: number) -- Line: 143  -  Edit
  02:26:48.283  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.VehicleCamera  -  Edit
  02:26:48.283  CLASS: ModuleScript  -  Edit
  02:26:48.283  L31 [:Connect(function]: RunService.Stepped:Connect(function(p9, p10) -- Line: 42  -  Edit
  02:26:48.283  L31 [:Connect(]: RunService.Stepped:Connect(function(p9, p10) -- Line: 42  -  Edit
  02:26:48.283  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.VRBaseCamera  -  Edit
  02:26:48.283  CLASS: ModuleScript  -  Edit
  02:26:48.283  L64 [:Connect(function]:         u9.gamepadResetConnection = CameraInput.gamepadReset:Connect(function() -- Line: 88  -  Edit
  02:26:48.283  L64 [:Connect(]:         u9.gamepadResetConnection = CameraInput.gamepadReset:Connect(function() -- Line: 88  -  Edit
  02:26:48.283  L68 [:Connect(function]:         u9.thirdPersonOptionChanged = VRService:GetPropertyChangedSignal("ThirdPersonFollowCamEnabled"):Connect(function() -- Line: 93  -  Edit
  02:26:48.283  L68 [:Connect(]:         u9.thirdPersonOptionChanged = VRService:GetPropertyChangedSignal("ThirdPersonFollowCamEnabled"):Connect(function() -- Line: 93  -  Edit
  02:26:48.283  L72 [:Connect(function]:         u9.vrRecentered = VRService.UserCFrameChanged:Connect(function(p10, p11) -- Line: 97  -  Edit
  02:26:48.284  L72 [:Connect(]:         u9.vrRecentered = VRService.UserCFrameChanged:Connect(function(p10, p11) -- Line: 97  -  Edit
  02:26:48.284  L125 [:Connect(function]:         u12.cameraHeadScaleChangedConn = workspace_CurrentCamera:GetPropertyChangedSignal("HeadScale"):Connect(function() -- Line: 149  -  Edit
  02:26:48.284  L125 [:Connect(]:         u12.cameraHeadScaleChangedConn = workspace_CurrentCamera:GetPropertyChangedSignal("HeadScale"):Connect(function() -- Line: 149  -  Edit
  02:26:48.284  L208 [:Connect(function]:         RunService.RenderStepped:Connect(function(p24) -- Line: 237  -  Edit
  02:26:48.284  L208 [:Connect(]:         RunService.RenderStepped:Connect(function(p24) -- Line: 237  -  Edit
  02:26:48.284  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.VRCamera  -  Edit
  02:26:48.284  CLASS: ModuleScript  -  Edit
  02:26:48.284  L372 [:Connect(function]:             u52.avatarGesturesChangedConn = VRService:GetPropertyChangedSignal("AvatarGestures"):Connect(function() -- Line: 476  -  Edit
  02:26:48.284  L372 [:Connect(]:             u52.avatarGesturesChangedConn = VRService:GetPropertyChangedSignal("AvatarGestures"):Connect(function() -- Line: 476  -  Edit
  02:26:48.284  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.MouseLockController  -  Edit
  02:26:48.284  CLASS: ModuleScript  -  Edit
  02:26:48.284  L37 [:Connect(function]:         BoundKeys.Changed:Connect(function(p3) -- Line: 58  -  Edit
  02:26:48.284  L37 [:Connect(]:         BoundKeys.Changed:Connect(function(p3) -- Line: 58  -  Edit
  02:26:48.284  L44 [:Connect(function]:     GameSettings.Changed:Connect(function(p4) -- Line: 65  -  Edit
  02:26:48.284  L44 [:Connect(]:     GameSettings.Changed:Connect(function(p4) -- Line: 65  -  Edit
  02:26:48.284  L50 [:Connect(function]:     Players.LocalPlayer:GetPropertyChangedSignal("DevEnableMouseLock"):Connect(function() -- Line: 72  -  Edit
  02:26:48.284  L50 [:Connect(]:     Players.LocalPlayer:GetPropertyChangedSignal("DevEnableMouseLock"):Connect(function() -- Line: 72  -  Edit
  02:26:48.284  L54 [:Connect(function]:     Players.LocalPlayer:GetPropertyChangedSignal("DevComputerMovementMode"):Connect(function() -- Line: 77  -  Edit
  02:26:48.284  L54 [:Connect(]:     Players.LocalPlayer:GetPropertyChangedSignal("DevComputerMovementMode"):Connect(function() -- Line: 77  -  Edit
  02:26:48.284  L58 [:Connect(function]:     UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 81  -  Edit
  02:26:48.284  L58 [:Connect(]:     UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(function() -- Line: 81  -  Edit
  02:26:48.285  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.Invisicam  -  Edit
  02:26:48.285  CLASS: ModuleScript  -  Edit
  02:26:48.285  L377 [:Connect(function]:     u88.childAddedConn = p89.ChildAdded:Connect(function(p91) -- Line: 433, Name: childAdded  -  Edit
  02:26:48.285  L377 [:Connect(]:     u88.childAddedConn = p89.ChildAdded:Connect(function(p91) -- Line: 433, Name: childAdded  -  Edit
  02:26:48.285  L393 [:Connect(function]:     u88.childRemovedConn = p89.ChildRemoved:Connect(function(p92) -- Line: 449, Name: childRemoved  -  Edit
  02:26:48.285  L393 [:Connect(]:     u88.childRemovedConn = p89.ChildRemoved:Connect(function(p92) -- Line: 449, Name: childRemoved  -  Edit
  02:26:48.285  L463 [:Connect(function]:         u102 = u97.humanoidRootPart.AncestryChanged:Connect(function(p103, p104) -- Line: 511  -  Edit
  02:26:48.285  L463 [:Connect(]:         u102 = u97.humanoidRootPart.AncestryChanged:Connect(function(p103, p104) -- Line: 511  -  Edit
  02:26:48.285  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.BaseCamera  -  Edit
  02:26:48.285  CLASS: ModuleScript  -  Edit
  02:26:48.285  L65 [:Connect(function]:     u4._connections:trackConnection("CHARACTER_ADDED", LocalPlayer.CharacterAdded:Connect(function(p5) -- Line: 135  -  Edit
  02:26:48.285  L65 [:Connect(]:     u4._connections:trackConnection("CHARACTER_ADDED", LocalPlayer.CharacterAdded:Connect(function(p5) -- Line: 135  -  Edit
  02:26:48.285  L70 [:Connect(function]:     u4._connections:trackConnection("CAMERA_MODE_CHANGED", LocalPlayer:GetPropertyChangedSignal("CameraMode"):Connect(function() -- Line: 140  -  Edit
  02:26:48.285  L70 [:Connect(]:     u4._connections:trackConnection("CAMERA_MODE_CHANGED", LocalPlayer:GetPropertyChangedSignal("CameraMode"):Connect(function() -- Line: 140  -  Edit
  02:26:48.285  L74 [:Connect(function]:     u4._connections:trackConnection("CAMERA_MIN_DISTANCE_CHANGED", LocalPlayer:GetPropertyChangedSignal("CameraMinZoomDistance"):Connect(function() -- Line: 143  -  Edit
  02:26:48.285  L74 [:Connect(]:     u4._connections:trackConnection("CAMERA_MIN_DISTANCE_CHANGED", LocalPlayer:GetPropertyChangedSignal("CameraMinZoomDistance"):Connect(function() -- Line: 143  -  Edit
  02:26:48.285  L78 [:Connect(function]:     u4._connections:trackConnection("CAMERA_MAX_DISTANCE_CHANGED", LocalPlayer:GetPropertyChangedSignal("CameraMaxZoomDistance"):Connect(function() -- Line: 146  -  Edit
  02:26:48.285  L78 [:Connect(]:     u4._connections:trackConnection("CAMERA_MAX_DISTANCE_CHANGED", LocalPlayer:GetPropertyChangedSignal("CameraMaxZoomDistance"):Connect(function() -- Line: 146  -  Edit
  02:26:48.285  L334 [:Connect(function]:         u25.cameraSubjectChangedConn = CurrentCamera:GetPropertyChangedSignal("CameraSubject"):Connect(function() -- Line: 427  -  Edit
  02:26:48.285  L334 [:Connect(]:         u25.cameraSubjectChangedConn = CurrentCamera:GetPropertyChangedSignal("CameraSubject"):Connect(function() -- Line: 427  -  Edit
  02:26:48.285  L409 [:Connect(function]:     u35.gamepadZoomPressConnection = CameraInput.gamepadZoomPress:Connect(function() -- Line: 496  -  Edit
  02:26:48.285  L409 [:Connect(]:     u35.gamepadZoomPressConnection = CameraInput.gamepadZoomPress:Connect(function() -- Line: 496  -  Edit
  02:26:48.285  L427 [:Connect(function]:     u35.cameraChangedConn = workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 508  -  Edit
  02:26:48.285  L427 [:Connect(]:     u35.cameraChangedConn = workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 508  -  Edit
  02:26:48.286  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CameraModule.CameraInput  -  Edit
  02:26:48.286  CLASS: ModuleScript  -  Edit
  02:26:48.286  L26 [:Connect(function]: UserInputService.InputBegan:Connect(function(p5, p6) -- Line: 46  -  Edit
  02:26:48.286  L26 [:Connect(]: UserInputService.InputBegan:Connect(function(p5, p6) -- Line: 46  -  Edit
  02:26:48.286  L32 [:Connect(function]: UserInputService.InputEnded:Connect(function(p7, p8) -- Line: 52  -  Edit
  02:26:48.286  L32 [:Connect(]: UserInputService.InputEnded:Connect(function(p7, p8) -- Line: 52  -  Edit
  02:26:48.286  L464 [:Connect(]:     table.insert(u21, UserInputService.InputBegan:Connect(inputBegan));  -  Edit
  02:26:48.286  L465 [:Connect(]:     table.insert(u21, UserInputService.InputChanged:Connect(inputChanged));  -  Edit
  02:26:48.286  L466 [:Connect(]:     table.insert(u21, UserInputService.InputEnded:Connect(inputEnded));  -  Edit
  02:26:48.286  L467 [:Connect(]:     table.insert(u21, UserInputService.PointerAction:Connect(pointerAction));  -  Edit
  02:26:48.286  L486 [:Connect(]: UserInputService.WindowFocused:Connect(resetInputDevices);  -  Edit
  02:26:48.286  L487 [:Connect(]: UserInputService.WindowFocusReleased:Connect(resetInputDevices);  -  Edit
  02:26:48.286  L490 [:Connect(]:     UserInputService.TextBoxFocusReleased:Connect(resetInputDevices);  -  Edit
  02:26:48.286  L539 [:Connect(function]:     u82 = Event:Connect(function() -- Line: 578  -  Edit
  02:26:48.286  L539 [:Connect(]:     u82 = Event:Connect(function() -- Line: 578  -  Edit
  02:26:48.286  L544 [:Connect(function]:     u83 = Event2:Connect(function() -- Line: 583  -  Edit
  02:26:48.286  L544 [:Connect(]:     u83 = Event2:Connect(function() -- Line: 583  -  Edit
  02:26:48.286  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CommonUtils.CameraWrapper  -  Edit
  02:26:48.286  CLASS: ModuleScript  -  Edit
  02:26:48.286  L27 [:Connect(]:         p3._connectionUtil:trackConnection(i, p3._camera:GetPropertyChangedSignal(i):Connect(v));  -  Edit
  02:26:48.286  L38 [:Connect(function]:     u4._cameraChangedConnection = game.Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 72  -  Edit
  02:26:48.286  L38 [:Connect(]:     u4._cameraChangedConnection = game.Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 72  -  Edit
  02:26:48.286  L67 [:Connect(]:     p6._connectionUtil:trackConnection(p7, p6._camera:GetPropertyChangedSignal(p7):Connect(p8));  -  Edit
  02:26:48.286  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerModule.CommonUtils.CharacterUtil  -  Edit
  02:26:48.286  CLASS: ModuleScript  -  Edit
  02:26:48.286  L22 [:Connect(function]:     u1._connectionUtil:trackConnection("LOCAL_PLAYER", Players:GetPropertyChangedSignal("LocalPlayer"):Connect(function() -- Line: 66  -  Edit
  02:26:48.286  L22 [:Connect(]:     u1._connectionUtil:trackConnection("LOCAL_PLAYER", Players:GetPropertyChangedSignal("LocalPlayer"):Connect(function() -- Line: 66  -  Edit
  02:26:48.286  L29 [:Connect(]:     return u1._getOrCreateBoundEvent("LOCAL_PLAYER").Event:Connect(p2);  -  Edit
  02:26:48.286  L53 [:Connect(function]:         u1._connectionUtil:trackConnection("CHARACTER_ADDED", p4.CharacterAdded:Connect(function(p5) -- Line: 98  -  Edit
  02:26:48.286  L53 [:Connect(]:         u1._connectionUtil:trackConnection("CHARACTER_ADDED", p4.CharacterAdded:Connect(function(p5) -- Line: 98  -  Edit
  02:26:48.287  L60 [:Connect(]:     return u1._getOrCreateBoundEvent("CHARACTER_ADDED").Event:Connect(u3);  -  Edit
  02:26:48.287  L90 [:Connect(function]:         u1._connectionUtil:trackConnection("CHARACTER_CHILD_ADDED", p12.ChildAdded:Connect(function(p13) -- Line: 135  -  Edit
  02:26:48.287  L90 [:Connect(]:         u1._connectionUtil:trackConnection("CHARACTER_CHILD_ADDED", p12.ChildAdded:Connect(function(p13) -- Line: 135  -  Edit
  02:26:48.287  L98 [:Connect(]:     return u1._getOrCreateBoundEvent("CHARACTER_CHILD_ADDED" .. u9 .. u10).Event:Connect(u11);  -  Edit
  02:26:48.287  
SCRIPT: StarterPlayer.StarterPlayerScripts.RbxCharacterSounds  -  Edit
  02:26:48.287  CLASS: LocalScript  -  Edit
  02:26:48.287  L560 [:Connect(function]:     local u64 = humanoid.StateChanged:Connect(function(p60, p61) -- Line: 369  -  Edit
  02:26:48.287  L560 [:Connect(]:     local u64 = humanoid.StateChanged:Connect(function(p60, p61) -- Line: 369  -  Edit
  02:26:48.287  L574 [:Connect(function]:     local u68 = RunService.Stepped:Connect(function(p65: any, p66: number) -- Line: 377  -  Edit
  02:26:48.287  L574 [:Connect(]:     local u68 = RunService.Stepped:Connect(function(p65: any, p66: number) -- Line: 377  -  Edit
  02:26:48.287  L626 [:Connect(]:     table.insert(v74, p73.CharacterAdded:Connect(characterAdded));  -  Edit
  02:26:48.287  L627 [:Connect(]:     table.insert(v74, p73.CharacterRemoving:Connect(characterRemoving));  -  Edit
  02:26:48.287  L651 [:Connect(]: Players.PlayerAdded:Connect(playerAdded);  -  Edit
  02:26:48.287  L652 [:Connect(]: Players.PlayerRemoving:Connect(playerRemoving);  -  Edit
  02:26:48.287  
SCRIPT: StarterPlayer.StarterPlayerScripts.RbxCharacterSounds.AtomicBinding  -  Edit
  02:26:48.287  CLASS: ModuleScript  -  Edit
  02:26:48.287  L232 [:Connect(]:             table.insert(p33.connections, u34.ChildAdded:Connect(processAddChild));  -  Edit
  02:26:48.287  L233 [:Connect(]:             table.insert(p33.connections, u34.ChildRemoved:Connect(processDeleteChild));  -  Edit
  02:26:48.288  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ChatTags  -  Edit
  02:26:48.288  CLASS: LocalScript  -  Edit
  02:26:48.288  L789 [:Connect(]: Players.PlayerAdded:Connect(AnnounceTop);  -  Edit
  02:26:48.288  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.WorldDetails  -  Edit
  02:26:48.288  CLASS: LocalScript  -  Edit
  02:26:48.288  L228 [:Connect(function]:     u32.Added = p31.DescendantAdded:Connect(function(p33) -- Line: 141  -  Edit
  02:26:48.288  L228 [:Connect(]:     u32.Added = p31.DescendantAdded:Connect(function(p33) -- Line: 141  -  Edit
  02:26:48.288  L232 [:Connect(function]:     u32.Removing = p31.DescendantRemoving:Connect(function(p34) -- Line: 144  -  Edit
  02:26:48.288  L232 [:Connect(]:     u32.Removing = p31.DescendantRemoving:Connect(function(p34) -- Line: 144  -  Edit
  02:26:48.288  L288 [:Connect(function]:     u39.Added = p38.ChildAdded:Connect(function(p40) -- Line: 170  -  Edit
  02:26:48.288  L288 [:Connect(]:     u39.Added = p38.ChildAdded:Connect(function(p40) -- Line: 170  -  Edit
  02:26:48.288  L292 [:Connect(function]:     u39.Removing = p38.ChildRemoved:Connect(function(p41) -- Line: 171  -  Edit
  02:26:48.288  L292 [:Connect(]:     u39.Removing = p38.ChildRemoved:Connect(function(p41) -- Line: 171  -  Edit
  02:26:48.288  L442 [:Connect(]:     p53.ChildAdded:Connect(WatchIsland);  -  Edit
  02:26:48.288  L443 [:Connect(]:     p53.ChildRemoved:Connect(UnwatchIsland);  -  Edit
  02:26:48.288  L455 [:Connect(function]:     u54 = __World.ChildAdded:Connect(function(p55) -- Line: 276  -  Edit
  02:26:48.288  L455 [:Connect(]:     u54 = __World.ChildAdded:Connect(function(p55) -- Line: 276  -  Edit
  02:26:48.288  L466 [:Connect(function]: RunService.Heartbeat:Connect(function() -- Line: 284  -  Edit
  02:26:48.288  L466 [:Connect(]: RunService.Heartbeat:Connect(function() -- Line: 284  -  Edit
  02:26:48.289  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.MovimentController  -  Edit
  02:26:48.289  CLASS: LocalScript  -  Edit
  02:26:48.289  L780 [:Connect(]:     table.insert(u14, Humanoid.StateChanged:Connect(OnStateChanged));  -  Edit
  02:26:48.289  L837 [:Connect(]: LocalPlayer.CharacterAdded:Connect(SetupCharacter);  -  Edit
  02:26:48.289  L843 [:Connect(]: MovimentEvent.Event:Connect(BindEvent);  -  Edit
  02:26:48.289  L846 [:Connect(]: UserInputService.JumpRequest:Connect(DoubleJump);  -  Edit
  02:26:48.289  L847 [:Connect(]: RunService.Heartbeat:Connect(Update);  -  Edit
  02:26:48.289  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.MusicLoop  -  Edit
  02:26:48.289  CLASS: LocalScript  -  Edit
  02:26:48.289  L35 [:Connect(]:     ReplicatedStorage:GetAttributeChangedSignal(v):Connect(Refresh);  -  Edit
  02:26:48.289  L39 [:Connect(]:     workspace:GetAttributeChangedSignal(v):Connect(Refresh);  -  Edit
  02:26:48.289  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.TopBarHandler  -  Edit
  02:26:48.289  CLASS: LocalScript  -  Edit
  02:26:48.289  L15 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.289  L329 [:Connect(]:     v:getInstance("IconLabel"):GetPropertyChangedSignal("TextBounds"):Connect(EqualizeDropdown);  -  Edit
  02:26:48.289  L330 [:Connect(]:     v:getInstance("IconImage"):GetPropertyChangedSignal("AbsoluteSize"):Connect(EqualizeDropdown);  -  Edit
  02:26:48.289  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.MobileShiftLock  -  Edit
  02:26:48.289  CLASS: LocalScript  -  Edit
  02:26:48.289  L262 [:Connect(function]:     u3.Activated:Connect(function() -- Line: 150  -  Edit
  02:26:48.290  L262 [:Connect(]:     u3.Activated:Connect(function() -- Line: 150  -  Edit
  02:26:48.290  L425 [:Connect(function]:     LocalPlayer.CharacterAdded:Connect(function() -- Line: 184  -  Edit
  02:26:48.290  L425 [:Connect(]:     LocalPlayer.CharacterAdded:Connect(function() -- Line: 184  -  Edit
  02:26:48.290  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.WarnHandler  -  Edit
  02:26:48.290  CLASS: LocalScript  -  Edit
  02:26:48.290  L17 [:Connect(function]: v1:Connect(function(p3) -- Line: 21  -  Edit
  02:26:48.290  L17 [:Connect(]: v1:Connect(function(p3) -- Line: 21  -  Edit
  02:26:48.290  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.EnemyClient  -  Edit
  02:26:48.290  CLASS: LocalScript  -  Edit
  02:26:48.290  L20 [ReferenceBridge("ENEMY_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:26:48.290  L211 [:Connect(function]:     u24.Connections = { v26.Triggered:Connect(function() -- Line: 235  -  Edit
  02:26:48.290  L211 [:Connect(]:     u24.Connections = { v26.Triggered:Connect(function() -- Line: 235  -  Edit
  02:26:48.290  L214 [:Connect(function]:         end), v27.Triggered:Connect(function() -- Line: 238  -  Edit
  02:26:48.290  L214 [:Connect(]:         end), v27.Triggered:Connect(function() -- Line: 238  -  Edit
  02:26:48.290  L1199 [:Connect(function]: u1:Connect(function(p106) -- Line: 746  -  Edit
  02:26:48.290  L1199 [:Connect(]: u1:Connect(function(p106) -- Line: 746  -  Edit
  02:26:48.291  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.PetClient  -  Edit
  02:26:48.291  CLASS: LocalScript  -  Edit
  02:26:48.291  L13 [ReferenceBridge("PET_EVENT")]: local v1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.291  L72 [:Connect(function]: v1:Connect(function(p11) -- Line: 80  -  Edit
  02:26:48.291  L72 [:Connect(]: v1:Connect(function(p11) -- Line: 80  -  Edit
  02:26:48.291  L91 [:Connect(function]: Players.PlayerAdded:Connect(function(p14) -- Line: 99  -  Edit
  02:26:48.291  L91 [:Connect(]: Players.PlayerAdded:Connect(function(p14) -- Line: 99  -  Edit
  02:26:48.292  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.SkillTester  -  Edit
  02:26:48.292  CLASS: LocalScript  -  Edit
  02:26:48.292  L885 [:Connect(function]:         v110.Activated:Connect(function() -- Line: 630  -  Edit
  02:26:48.292  L885 [:Connect(]:         v110.Activated:Connect(function() -- Line: 630  -  Edit
  02:26:48.292  L1081 [:Connect(function]:         v128.Activated:Connect(function() -- Line: 712  -  Edit
  02:26:48.292  L1081 [:Connect(]:         v128.Activated:Connect(function() -- Line: 712  -  Edit
  02:26:48.292  L1357 [:Connect(function]:     Panel.Header.Collapse.Activated:Connect(function() -- Line: 825  -  Edit
  02:26:48.292  L1357 [:Connect(]:     Panel.Header.Collapse.Activated:Connect(function() -- Line: 825  -  Edit
  02:26:48.292  L1373 [:Connect(function]:     u20.Mini.Activated:Connect(function() -- Line: 828  -  Edit
  02:26:48.292  L1373 [:Connect(]:     u20.Mini.Activated:Connect(function() -- Line: 828  -  Edit
  02:26:48.292  L1380 [:Connect(function]:     u20.TabUlts.Activated:Connect(function() -- Line: 831  -  Edit
  02:26:48.292  L1380 [:Connect(]:     u20.TabUlts.Activated:Connect(function() -- Line: 831  -  Edit
  02:26:48.292  L1393 [:Connect(function]:     u20.TabArts.Activated:Connect(function() -- Line: 834  -  Edit
  02:26:48.292  L1393 [:Connect(]:     u20.TabArts.Activated:Connect(function() -- Line: 834  -  Edit
  02:26:48.292  L1406 [:Connect(function]:     u20.Filter.Activated:Connect(function() -- Line: 837  -  Edit
  02:26:48.292  L1406 [:Connect(]:     u20.Filter.Activated:Connect(function() -- Line: 837  -  Edit
  02:26:48.292  L1420 [:Connect(function]:     u20.Look.Activated:Connect(function() -- Line: 840  -  Edit
  02:26:48.292  L1420 [:Connect(]:     u20.Look.Activated:Connect(function() -- Line: 840  -  Edit
  02:26:48.292  L1455 [:Connect(function]:     u20.GridButton.Activated:Connect(function() -- Line: 843  -  Edit
  02:26:48.292  L1455 [:Connect(]:     u20.GridButton.Activated:Connect(function() -- Line: 843  -  Edit
  02:26:48.292  L1471 [:Connect(function]:     Buttons.Prev.Activated:Connect(function() -- Line: 846  -  Edit
  02:26:48.292  L1471 [:Connect(]:     Buttons.Prev.Activated:Connect(function() -- Line: 846  -  Edit
  02:26:48.292  L1505 [:Connect(]:     Buttons.Replay.Activated:Connect(Play);  -  Edit
  02:26:48.292  L1506 [:Connect(function]:     Buttons.Next.Activated:Connect(function() -- Line: 850  -  Edit
  02:26:48.292  L1506 [:Connect(]:     Buttons.Next.Activated:Connect(function() -- Line: 850  -  Edit
  02:26:48.292  L1540 [:Connect(function]:     Buttons.Ok.Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.292  L1540 [:Connect(]:     Buttons.Ok.Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.292  L1584 [:Connect(]:     Buttons.Bad.Activated:Connect(AskReason);  -  Edit
  02:26:48.292  L1585 [:Connect(function]:     u20.Reason.FocusLost:Connect(function(p166) -- Line: 857  -  Edit
  02:26:48.292  L1585 [:Connect(]:     u20.Reason.FocusLost:Connect(function(p166) -- Line: 857  -  Edit
  02:26:48.292  L1599 [:Connect(]:     u20.Search:GetPropertyChangedSignal("Text"):Connect(FillResults);  -  Edit
  02:26:48.292  L1600 [:Connect(function]:     u20.Search.FocusLost:Connect(function(p167) -- Line: 868  -  Edit
  02:26:48.292  L1600 [:Connect(]:     u20.Search.FocusLost:Connect(function(p167) -- Line: 868  -  Edit
  02:26:48.292  L1739 [:Connect(function]: u20.Gui:GetAttributeChangedSignal("Cmd"):Connect(function() -- Line: 887  -  Edit
  02:26:48.292  L1739 [:Connect(]: u20.Gui:GetAttributeChangedSignal("Cmd"):Connect(function() -- Line: 887  -  Edit
  02:26:48.293  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ZoneControllers  -  Edit
  02:26:48.293  CLASS: LocalScript  -  Edit
  02:26:48.293  L162 [:Connect(function]:             u4[u14].Connection = RunService.RenderStepped:Connect(function(p21) -- Line: 144  -  Edit
  02:26:48.293  L162 [:Connect(]:             u4[u14].Connection = RunService.RenderStepped:Connect(function(p21) -- Line: 144  -  Edit
  02:26:48.293  L200 [:Connect(function]:             u23 = RunService.RenderStepped:Connect(function() -- Line: 167  -  Edit
  02:26:48.293  L200 [:Connect(]:             u23 = RunService.RenderStepped:Connect(function() -- Line: 167  -  Edit
  02:26:48.293  L240 [:Connect(function]:                 u24 = Color3Value.Changed:Connect(function(p25) -- Line: 199  -  Edit
  02:26:48.293  L240 [:Connect(]:                 u24 = Color3Value.Changed:Connect(function(p25) -- Line: 199  -  Edit
  02:26:48.293  L296 [:Connect(function]:             u28 = RunService.RenderStepped:Connect(function() -- Line: 233  -  Edit
  02:26:48.293  L296 [:Connect(]:             u28 = RunService.RenderStepped:Connect(function() -- Line: 233  -  Edit
  02:26:48.293  L527 [:Connect(]:                 u3[p44] = p44.Triggered:Connect(Open);  -  Edit
  02:26:48.293  L554 [:Connect(function]: ProximityPromptService.PromptShown:Connect(function(p52, p53) -- Line: 428  -  Edit
  02:26:48.293  L554 [:Connect(]: ProximityPromptService.PromptShown:Connect(function(p52, p53) -- Line: 428  -  Edit
  02:26:48.293  L586 [:Connect(function]: ProximityPromptService.PromptHidden:Connect(function(p56) -- Line: 434  -  Edit
  02:26:48.293  L586 [:Connect(]: ProximityPromptService.PromptHidden:Connect(function(p56) -- Line: 434  -  Edit
  02:26:48.293  L594 [:Connect(function]: ZoneEvent.Event:Connect(function(p58) -- Line: 439  -  Edit
  02:26:48.293  L594 [:Connect(]: ZoneEvent.Event:Connect(function(p58) -- Line: 439  -  Edit
  02:26:48.293  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.CustomPrompt  -  Edit
  02:26:48.293  CLASS: LocalScript  -  Edit
  02:26:48.293  L313 [:Connect(function]:         table.insert(u21, u11.PromptButtonHoldBegan:Connect(function() -- Line: 267  -  Edit
  02:26:48.293  L313 [:Connect(]:         table.insert(u21, u11.PromptButtonHoldBegan:Connect(function() -- Line: 267  -  Edit
  02:26:48.293  L324 [:Connect(function]:                 u23 = RunService.RenderStepped:Connect(function() -- Line: 273  -  Edit
  02:26:48.293  L324 [:Connect(]:                 u23 = RunService.RenderStepped:Connect(function() -- Line: 273  -  Edit
  02:26:48.293  L339 [:Connect(function]:         table.insert(u21, u11.PromptButtonHoldEnded:Connect(function() -- Line: 281  -  Edit
  02:26:48.293  L339 [:Connect(]:         table.insert(u21, u11.PromptButtonHoldEnded:Connect(function() -- Line: 281  -  Edit
  02:26:48.293  L360 [:Connect(function]:     table.insert(u21, u11.Triggered:Connect(function() -- Line: 290  -  Edit
  02:26:48.293  L360 [:Connect(]:     table.insert(u21, u11.Triggered:Connect(function() -- Line: 290  -  Edit
  02:26:48.293  L391 [:Connect(function]:     table.insert(u21, u11.TriggerEnded:Connect(function() -- Line: 304  -  Edit
  02:26:48.293  L391 [:Connect(]:     table.insert(u21, u11.TriggerEnded:Connect(function() -- Line: 304  -  Edit
  02:26:48.293  L404 [:Connect(function]:         table.insert(u21, Button.InputBegan:Connect(function(p37) -- Line: 314  -  Edit
  02:26:48.293  L404 [:Connect(]:         table.insert(u21, Button.InputBegan:Connect(function(p37) -- Line: 314  -  Edit
  02:26:48.293  L411 [:Connect(function]:         table.insert(u21, Button.InputEnded:Connect(function(p38) -- Line: 321  -  Edit
  02:26:48.293  L411 [:Connect(]:         table.insert(u21, Button.InputEnded:Connect(function(p38) -- Line: 321  -  Edit
  02:26:48.293  L424 [:Connect(]:     table.insert(u21, u11.Changed:Connect(Refresh));  -  Edit
  02:26:48.293  L426 [:Connect(]:     table.insert(u21, PropertyChangedSignal:Connect(Resize));  -  Edit
  02:26:48.293  L428 [:Connect(]:     table.insert(u21, PropertyChangedSignal2:Connect(Resize));  -  Edit
  02:26:48.294  L477 [:Connect(function]: ProximityPromptService.PromptShown:Connect(function(p42, p43) -- Line: 360  -  Edit
  02:26:48.294  L477 [:Connect(]: ProximityPromptService.PromptShown:Connect(function(p42, p43) -- Line: 360  -  Edit
  02:26:48.294  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.WeaponHandler  -  Edit
  02:26:48.294  CLASS: LocalScript  -  Edit
  02:26:48.294  L71 [:Connect(]: UserInputService.InputBegan:Connect(WeaponsModule.Click);  -  Edit
  02:26:48.294  L72 [:Connect(]: v1:Connect(EventHandler);  -  Edit
  02:26:48.294  L73 [:Connect(]: Players.PlayerAdded:Connect(PlayerJoined);  -  Edit
  02:26:48.294  L74 [:Connect(]: Players.PlayerRemoving:Connect(WeaponsModule.ClearCache);  -  Edit
  02:26:48.294  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.DayCycle  -  Edit
  02:26:48.294  CLASS: LocalScript  -  Edit
  02:26:48.294  L145 [:Connect(function]: workspace:GetAttributeChangedSignal("DayTime"):Connect(function() -- Line: 200  -  Edit
  02:26:48.294  L145 [:Connect(]: workspace:GetAttributeChangedSignal("DayTime"):Connect(function() -- Line: 200  -  Edit
  02:26:48.294  L149 [:Connect(function]: workspace:GetAttributeChangedSignal("HalloweenNight"):Connect(function() -- Line: 204  -  Edit
  02:26:48.294  L149 [:Connect(]: workspace:GetAttributeChangedSignal("HalloweenNight"):Connect(function() -- Line: 204  -  Edit
  02:26:48.294  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.DungeonHandler  -  Edit
  02:26:48.294  CLASS: LocalScript  -  Edit
  02:26:48.294  L151 [:Connect(function]:     u19:GetMarkerReachedSignal("IdleStart"):Connect(function() -- Line: 94  -  Edit
  02:26:48.294  L151 [:Connect(]:     u19:GetMarkerReachedSignal("IdleStart"):Connect(function() -- Line: 94  -  Edit
  02:26:48.294  L188 [:Connect(function]: v1:Connect(function(p22) -- Line: 122  -  Edit
  02:26:48.294  L188 [:Connect(]: v1:Connect(function(p22) -- Line: 122  -  Edit
  02:26:48.294  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.DeviceHandler  -  Edit
  02:26:48.294  CLASS: LocalScript  -  Edit
  02:26:48.294  L17 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.294  L18 [ReferenceBridge("PET_EVENT")]: local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.294  L357 [:Connect(function]: WepetEvent.Event:Connect(function(p36) -- Line: 402  -  Edit
  02:26:48.294  L357 [:Connect(]: WepetEvent.Event:Connect(function(p36) -- Line: 402  -  Edit
  02:26:48.294  L383 [:Connect(]: LocalPlayer:GetAttributeChangedSignal("Mounted"):Connect(Mounted);  -  Edit
  02:26:48.295  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.Interactions  -  Edit
  02:26:48.295  CLASS: LocalScript  -  Edit
  02:26:48.295  L35 [:Connect(function]:     u3 = u1.ChildAdded:Connect(function(p4) -- Line: 28  -  Edit
  02:26:48.295  L35 [:Connect(]:     u3 = u1.ChildAdded:Connect(function(p4) -- Line: 28  -  Edit
  02:26:48.295  L53 [:Connect(]:     p6.ChildAdded:Connect(InteractionAdded);  -  Edit
  02:26:48.295  L67 [:Connect(]: __Interactions.ChildAdded:Connect(HookGroup);  -  Edit
  02:26:48.295  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.FreeCC  -  Edit
  02:26:48.295  CLASS: LocalScript  -  Edit
  02:26:48.295  L19 [:Connect(]: LocalPlayer:GetAttributeChangedSignal("GroupRank"):Connect(Check);  -  Edit
  02:26:48.295  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ManorClient  -  Edit
  02:26:48.295  CLASS: LocalScript  -  Edit
  02:26:48.295  L311 [:Connect(function]:     u18 = RunService.RenderStepped:Connect(function(p35) -- Line: 226  -  Edit
  02:26:48.295  L311 [:Connect(]:     u18 = RunService.RenderStepped:Connect(function(p35) -- Line: 226  -  Edit
  02:26:48.295  L1048 [:Connect(function]: v1:Connect(function(p86) -- Line: 529  -  Edit
  02:26:48.295  L1048 [:Connect(]: v1:Connect(function(p86) -- Line: 529  -  Edit
  02:26:48.295  L1064 [:Connect(function]: ProximityPromptService.PromptShown:Connect(function(u87) -- Line: 539  -  Edit
  02:26:48.296  L1064 [:Connect(]: ProximityPromptService.PromptShown:Connect(function(u87) -- Line: 539  -  Edit
  02:26:48.296  L1077 [:Connect(]: UserInputService.JumpRequest:Connect(LeaveByJump);  -  Edit
  02:26:48.296  L1078 [:Connect(]: ReplicatedStorage:GetAttributeChangedSignal("ManorDark"):Connect(DarkChanged);  -  Edit
  02:26:48.296  L1079 [:Connect(function]: ReplicatedStorage:GetAttributeChangedSignal("RaidDark"):Connect(function() -- Line: 551  -  Edit
  02:26:48.296  L1079 [:Connect(]: ReplicatedStorage:GetAttributeChangedSignal("RaidDark"):Connect(function() -- Line: 551  -  Edit
  02:26:48.296  L1104 [:Connect(]: LocalPlayer:GetAttributeChangedSignal("ManorHidden"):Connect(HiddenChanged);  -  Edit
  02:26:48.296  L1105 [:Connect(function]: LocalPlayer.CharacterAdded:Connect(function() -- Line: 557  -  Edit
  02:26:48.296  L1105 [:Connect(]: LocalPlayer.CharacterAdded:Connect(function() -- Line: 557  -  Edit
  02:26:48.296  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.Elevator  -  Edit
  02:26:48.296  CLASS: LocalScript  -  Edit
  02:26:48.296  L13 [:Connect(function]: ProximityPromptService.PromptShown:Connect(function(p1, p2) -- Line: 16  -  Edit
  02:26:48.296  L13 [:Connect(]: ProximityPromptService.PromptShown:Connect(function(p1, p2) -- Line: 16  -  Edit
  02:26:48.296  L50 [:Connect(function]: ProximityPromptService.PromptHidden:Connect(function(p3, p4) -- Line: 56  -  Edit
  02:26:48.296  L50 [:Connect(]: ProximityPromptService.PromptHidden:Connect(function(p3, p4) -- Line: 56  -  Edit
  02:26:48.296  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.CutsceneHandler  -  Edit
  02:26:48.296  CLASS: LocalScript  -  Edit
  02:26:48.296  L17 [ReferenceBridge("GENERAL_EVENT")]: local u2 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.296  L79 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 81, Name: Skip  -  Edit
  02:26:48.296  L79 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 81, Name: Skip  -  Edit
  02:26:48.296  L126 [:Connect(function]: v1:Connect(function(u9) -- Line: 103, Name: CutsceneEvent  -  Edit
  02:26:48.296  L126 [:Connect(]: v1:Connect(function(u9) -- Line: 103, Name: CutsceneEvent  -  Edit
  02:26:48.296  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.GuildTP  -  Edit
  02:26:48.296  CLASS: LocalScript  -  Edit
  02:26:48.296  L12 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.296  L13 [ReferenceBridge("PET_EVENT")]: local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.296  L118 [:Connect(function]:     child.Touched:Connect(function(p8) -- Line: 114  -  Edit
  02:26:48.296  L118 [:Connect(]:     child.Touched:Connect(function(p8) -- Line: 114  -  Edit
  02:26:48.296  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.StrokeFix  -  Edit
  02:26:48.296  CLASS: LocalScript  -  Edit
  02:26:48.296  L138 [:Connect(]:     Parent:GetPropertyChangedSignal("TextFits"):Connect(Update);  -  Edit
  02:26:48.296  L139 [:Connect(function]:     Parent:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 118  -  Edit
  02:26:48.296  L139 [:Connect(]:     Parent:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 118  -  Edit
  02:26:48.296  L145 [:Connect(]:     Parent:GetPropertyChangedSignal("AbsoluteSize"):Connect(Resized);  -  Edit
  02:26:48.296  L146 [:Connect(]:     Parent:GetPropertyChangedSignal("TextSize"):Connect(Resized);  -  Edit
  02:26:48.297  L155 [:Connect(]:     Parent.ChildAdded:Connect(ContentChanged);  -  Edit
  02:26:48.297  L156 [:Connect(]:     Parent.ChildRemoved:Connect(ContentChanged);  -  Edit
  02:26:48.297  L229 [:Connect(]:     CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(UpdateAll);  -  Edit
  02:26:48.297  L232 [:Connect(function]: PlayerGui.DescendantAdded:Connect(function(p23) -- Line: 174  -  Edit
  02:26:48.297  L232 [:Connect(]: PlayerGui.DescendantAdded:Connect(function(p23) -- Line: 174  -  Edit
  02:26:48.297  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ClientEvents  -  Edit
  02:26:48.297  CLASS: LocalScript  -  Edit
  02:26:48.297  L8 [ReferenceBridge("GENERAL_EVENT")]: require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT"):Connect(function(p1) -- Line: 22, Name: GeneralEvents  -  Edit
  02:26:48.297  L8 [:Connect(function]: require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT"):Connect(function(p1) -- Line: 22, Name: GeneralEvents  -  Edit
  02:26:48.297  L8 [:Connect(]: require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT"):Connect(function(p1) -- Line: 22, Name: GeneralEvents  -  Edit
  02:26:48.297  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.TeamKeys  -  Edit
  02:26:48.297  CLASS: LocalScript  -  Edit
  02:26:48.297  L14 [ReferenceBridge("GENERAL_EVENT")]: local u2 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.297  L33 [:Connect(function]: v1:Connect(function(u4) -- Line: 31  -  Edit
  02:26:48.297  L33 [:Connect(]: v1:Connect(function(u4) -- Line: 31  -  Edit
  02:26:48.297  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.InfiniteLabyrinthHandler  -  Edit
  02:26:48.297  CLASS: LocalScript  -  Edit
  02:26:48.297  L45 [:Connect(]: ReplicatedStorage:GetAttributeChangedSignal("LabyrinthTheme"):Connect(ApplyTheme);  -  Edit
  02:26:48.297  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.MountController  -  Edit
  02:26:48.297  CLASS: LocalScript  -  Edit
  02:26:48.297  L57 [:Connect(function]:     u3 = Humanoid:GetPropertyChangedSignal("SeatPart"):Connect(function() -- Line: 56  -  Edit
  02:26:48.297  L57 [:Connect(]:     u3 = Humanoid:GetPropertyChangedSignal("SeatPart"):Connect(function() -- Line: 56  -  Edit
  02:26:48.297  L67 [:Connect(function]: MountEvent.Event:Connect(function(p6, p7) -- Line: 64  -  Edit
  02:26:48.297  L67 [:Connect(]: MountEvent.Event:Connect(function(p6, p7) -- Line: 64  -  Edit
  02:26:48.297  L75 [:Connect(]: LocalPlayer.CharacterAdded:Connect(OnCharacter);  -  Edit
  02:26:48.297  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.WeaponArtHandler  -  Edit
  02:26:48.297  CLASS: LocalScript  -  Edit
  02:26:48.297  L97 [:Connect(function]: v1:Connect(function(p12) -- Line: 72  -  Edit
  02:26:48.297  L97 [:Connect(]: v1:Connect(function(p12) -- Line: 72  -  Edit
  02:26:48.298  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.AnalyticsHandler  -  Edit
  02:26:48.298  CLASS: LocalScript  -  Edit
  02:26:48.298  L53 [:Connect(function]:     local v4 = RunService.RenderStepped:Connect(function() -- Line: 65  -  Edit
  02:26:48.298  L53 [:Connect(]:     local v4 = RunService.RenderStepped:Connect(function() -- Line: 65  -  Edit
  02:26:48.298  L94 [:Connect(function]:     u7 = GuiFunctions.Changed:Connect(function(p8, p9) -- Line: 95  -  Edit
  02:26:48.298  L94 [:Connect(]:     u7 = GuiFunctions.Changed:Connect(function(p8, p9) -- Line: 95  -  Edit
  02:26:48.298  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.TeleportHandler  -  Edit
  02:26:48.298  CLASS: LocalScript  -  Edit
  02:26:48.298  L34 [:Connect(function]: require(ReplicatedStorage.BridgeNet2).ReferenceBridge("TELEPORT_EVENT"):Connect(function(p4) -- Line: 50  -  Edit
  02:26:48.298  L34 [:Connect(]: require(ReplicatedStorage.BridgeNet2).ReferenceBridge("TELEPORT_EVENT"):Connect(function(p4) -- Line: 50  -  Edit
  02:26:48.298  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.AfkRejoin  -  Edit
  02:26:48.298  CLASS: LocalScript  -  Edit
  02:26:48.298  L9 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.298  L19 [:Connect(]: UserInputService.InputBegan:Connect(Touched);  -  Edit
  02:26:48.298  L20 [:Connect(]: UserInputService.InputChanged:Connect(Touched);  -  Edit
  02:26:48.298  L21 [:Connect(function]: LocalPlayer.Idled:Connect(function(p3) -- Line: 35  -  Edit
  02:26:48.298  L21 [:Connect(]: LocalPlayer.Idled:Connect(function(p3) -- Line: 35  -  Edit
  02:26:48.298  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI  -  Edit
  02:26:48.298  CLASS: LocalScript  -  Edit
  02:26:48.298  L37 [:Connect(function]:     LocalPlayer.CharacterAdded:Connect(function() -- Line: 98  -  Edit
  02:26:48.298  L37 [:Connect(]:     LocalPlayer.CharacterAdded:Connect(function() -- Line: 98  -  Edit
  02:26:48.298  L41 [:Connect(function]:     PlayerGui:GetPropertyChangedSignal("ScreenOrientation"):Connect(function() -- Line: 101  -  Edit
  02:26:48.298  L41 [:Connect(]:     PlayerGui:GetPropertyChangedSignal("ScreenOrientation"):Connect(function() -- Line: 101  -  Edit
  02:26:48.298  L645 [:Connect(function]:     ReplicatedStorage:GetAttributeChangedSignal("Dungeon"):Connect(function() -- Line: 534  -  Edit
  02:26:48.298  L645 [:Connect(]:     ReplicatedStorage:GetAttributeChangedSignal("Dungeon"):Connect(function() -- Line: 534  -  Edit
  02:26:48.300  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Common  -  Edit
  02:26:48.300  CLASS: ModuleScript  -  Edit
  02:26:48.300  L30 [ReferenceBridge("GENERAL_EVENT")]:     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:26:48.300  L31 [ReferenceBridge("PET_EVENT")]:     PET_EVENT = BridgeNet2.ReferenceBridge("PET_EVENT"),  -  Edit
  02:26:48.300  L804 [:Connect(]:     Localize.TranslatorChanged:Connect(Apply);  -  Edit
  02:26:48.300  L808 [:Connect(]:             child:GetPropertyChangedSignal("Visible"):Connect(Apply);  -  Edit
  02:26:48.300  L812 [:Connect(]:     u86:GetPropertyChangedSignal("Visible"):Connect(Apply);  -  Edit
  02:26:48.300  L813 [:Connect(]:     u86:GetPropertyChangedSignal("Position"):Connect(Apply);  -  Edit
  02:26:48.300  L814 [:Connect(]:     u86:GetPropertyChangedSignal("AbsoluteSize"):Connect(Apply);  -  Edit
  02:26:48.300  L3000 [:Connect(function]:     p423:GetPropertyChangedSignal("CanvasPosition"):Connect(function() -- Line: 2208  -  Edit
  02:26:48.300  L3000 [:Connect(]:     p423:GetPropertyChangedSignal("CanvasPosition"):Connect(function() -- Line: 2208  -  Edit
  02:26:48.300  L3004 [:Connect(function]:     p423:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 2213  -  Edit
  02:26:48.300  L3004 [:Connect(]:     p423:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 2213  -  Edit
  02:26:48.301  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Windows  -  Edit
  02:26:48.301  CLASS: ModuleScript  -  Edit
  02:26:48.301  L269 [:Connect(function]:     Gui:GetAttributeChangedSignal("UIC_CurrentScale"):Connect(function() -- Line: 317  -  Edit
  02:26:48.301  L269 [:Connect(]:     Gui:GetAttributeChangedSignal("UIC_CurrentScale"):Connect(function() -- Line: 317  -  Edit
  02:26:48.301  L273 [:Connect(function]:     Gui:GetAttributeChangedSignal("NUI_ClassicExtraX"):Connect(function() -- Line: 320  -  Edit
  02:26:48.301  L273 [:Connect(]:     Gui:GetAttributeChangedSignal("NUI_ClassicExtraX"):Connect(function() -- Line: 320  -  Edit
  02:26:48.301  L277 [:Connect(function]:     Root:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 323  -  Edit
  02:26:48.301  L277 [:Connect(]:     Root:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 323  -  Edit
  02:26:48.301  L336 [:Connect(function]:     v61.Completed:Connect(function(p62) -- Line: 354  -  Edit
  02:26:48.301  L336 [:Connect(]:     v61.Completed:Connect(function(p62) -- Line: 354  -  Edit
  02:26:48.301  L415 [:Connect(function]:         u69.Closed:Connect(function() -- Line: 410  -  Edit
  02:26:48.301  L415 [:Connect(]:         u69.Closed:Connect(function() -- Line: 410  -  Edit
  02:26:48.301  L438 [:Connect(function]:     u69.Closed:Connect(function() -- Line: 424  -  Edit
  02:26:48.301  L438 [:Connect(]:     u69.Closed:Connect(function() -- Line: 424  -  Edit
  02:26:48.302  L449 [:Connect(function]:         u70.Dim.Activated:Connect(function(p77) -- Line: 434  -  Edit
  02:26:48.302  L449 [:Connect(]:         u70.Dim.Activated:Connect(function(p77) -- Line: 434  -  Edit
  02:26:48.302  L473 [:Connect(function]:     u69.Closed:Connect(function() -- Line: 440  -  Edit
  02:26:48.302  L473 [:Connect(]:     u69.Closed:Connect(function() -- Line: 440  -  Edit
  02:26:48.302  L1204 [:Connect(function]:             v170.Activated:Connect(function() -- Line: 891  -  Edit
  02:26:48.302  L1204 [:Connect(]:             v170.Activated:Connect(function() -- Line: 891  -  Edit
  02:26:48.304  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Hud  -  Edit
  02:26:48.304  CLASS: ModuleScript  -  Edit
  02:26:48.304  L287 [:Connect(function]:             v35.Completed:Connect(function(p36) -- Line: 251  -  Edit
  02:26:48.304  L287 [:Connect(]:             v35.Completed:Connect(function(p36) -- Line: 251  -  Edit
  02:26:48.304  L327 [:Connect(function]:         v37.Completed:Connect(function(p38) -- Line: 251  -  Edit
  02:26:48.304  L327 [:Connect(]:         v37.Completed:Connect(function(p38) -- Line: 251  -  Edit
  02:26:48.304  L399 [:Connect(function]:             v45.Completed:Connect(function(p46) -- Line: 251  -  Edit
  02:26:48.304  L399 [:Connect(]:             v45.Completed:Connect(function(p46) -- Line: 251  -  Edit
  02:26:48.304  L1016 [:Connect(function]:     RunService.RenderStepped:Connect(function(p149) -- Line: 742  -  Edit
  02:26:48.304  L1016 [:Connect(]:     RunService.RenderStepped:Connect(function(p149) -- Line: 742  -  Edit
  02:26:48.304  L1350 [:Connect(function]:         v190.Completed:Connect(function(p191) -- Line: 251  -  Edit
  02:26:48.304  L1350 [:Connect(]:         v190.Completed:Connect(function(p191) -- Line: 251  -  Edit
  02:26:48.304  L1577 [:Connect(function]:                 u212.Activated:Connect(function() -- Line: 1088  -  Edit
  02:26:48.304  L1577 [:Connect(]:                 u212.Activated:Connect(function() -- Line: 1088  -  Edit
  02:26:48.305  L1593 [:Connect(function]:                         v214.Completed:Connect(function(p215) -- Line: 251  -  Edit
  02:26:48.305  L1593 [:Connect(]:                         v214.Completed:Connect(function(p215) -- Line: 251  -  Edit
  02:26:48.305  L1605 [:Connect(function]:                 u212.Activated:Connect(function() -- Line: 1093  -  Edit
  02:26:48.305  L1605 [:Connect(]:                 u212.Activated:Connect(function() -- Line: 1093  -  Edit
  02:26:48.305  L1621 [:Connect(function]:                         v216.Completed:Connect(function(p217) -- Line: 251  -  Edit
  02:26:48.305  L1621 [:Connect(]:                         v216.Completed:Connect(function(p217) -- Line: 251  -  Edit
  02:26:48.305  L1633 [:Connect(function]:                 u212.Activated:Connect(function() -- Line: 1098  -  Edit
  02:26:48.305  L1633 [:Connect(]:                 u212.Activated:Connect(function() -- Line: 1098  -  Edit
  02:26:48.305  L1649 [:Connect(function]:                         v218.Completed:Connect(function(p219) -- Line: 251  -  Edit
  02:26:48.305  L1649 [:Connect(]:                         v218.Completed:Connect(function(p219) -- Line: 251  -  Edit
  02:26:48.305  L1667 [:Connect(function]:                 u212.Activated:Connect(function() -- Line: 1107  -  Edit
  02:26:48.305  L1667 [:Connect(]:                 u212.Activated:Connect(function() -- Line: 1107  -  Edit
  02:26:48.305  L1804 [:Connect(function]:     p232.Activated:Connect(function() -- Line: 1189  -  Edit
  02:26:48.305  L1804 [:Connect(]:     p232.Activated:Connect(function() -- Line: 1189  -  Edit
  02:26:48.305  L1820 [:Connect(function]:             v233.Completed:Connect(function(p234) -- Line: 251  -  Edit
  02:26:48.305  L1820 [:Connect(]:             v233.Completed:Connect(function(p234) -- Line: 251  -  Edit
  02:26:48.305  L2001 [:Connect(function]:                 v261.Completed:Connect(function(p262) -- Line: 251  -  Edit
  02:26:48.305  L2001 [:Connect(]:                 v261.Completed:Connect(function(p262) -- Line: 251  -  Edit
  02:26:48.305  L2054 [:Connect(function]:         u20.menu.Activated:Connect(function() -- Line: 1327  -  Edit
  02:26:48.305  L2054 [:Connect(]:         u20.menu.Activated:Connect(function() -- Line: 1327  -  Edit
  02:26:48.305  L2060 [:Connect(function]:     u17.BuffAll.Activated:Connect(function() -- Line: 1331  -  Edit
  02:26:48.305  L2060 [:Connect(]:     u17.BuffAll.Activated:Connect(function() -- Line: 1331  -  Edit
  02:26:48.305  L2089 [:Connect(]:     u17.Shield.Activated:Connect(ClosePanels);  -  Edit
  02:26:48.305  L2090 [:Connect(function]:     GUI_FUNCTIONS.Changed:Connect(function(p266, p267, p268) -- Line: 1359  -  Edit
  02:26:48.305  L2090 [:Connect(]:     GUI_FUNCTIONS.Changed:Connect(function(p266, p267, p268) -- Line: 1359  -  Edit
  02:26:48.305  L2326 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("VipServerOwner"):Connect(RefreshExtras);  -  Edit
  02:26:48.305  L2327 [:Connect(]:     REPLICATED_STORAGE:GetAttributeChangedSignal("Dungeon"):Connect(RefreshExtras);  -  Edit
  02:26:48.305  L3036 [:Connect(function]:             v373.Activated:Connect(function() -- Line: 1778  -  Edit
  02:26:48.305  L3036 [:Connect(]:             v373.Activated:Connect(function() -- Line: 1778  -  Edit
  02:26:48.305  L3065 [:Connect(function]:     GUI_FUNCTIONS.Changed:Connect(function(p379, p380, p381) -- Line: 1802  -  Edit
  02:26:48.305  L3065 [:Connect(]:     GUI_FUNCTIONS.Changed:Connect(function(p379, p380, p381) -- Line: 1802  -  Edit
  02:26:48.305  L3101 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("PetsArise"):Connect(function() -- Line: 1819  -  Edit
  02:26:48.305  L3101 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("PetsArise"):Connect(function() -- Line: 1819  -  Edit
  02:26:48.305  L3174 [:Connect(function]:         v390.Activated:Connect(function() -- Line: 1836  -  Edit
  02:26:48.305  L3174 [:Connect(]:         v390.Activated:Connect(function() -- Line: 1836  -  Edit
  02:26:48.305  L3532 [:Connect(function]:     NUI_Click.Activated:Connect(function() -- Line: 2083  -  Edit
  02:26:48.305  L3532 [:Connect(]:     NUI_Click.Activated:Connect(function() -- Line: 2083  -  Edit
  02:26:48.305  L3554 [:Connect(function]:         lb_q_fold.Activated:Connect(function() -- Line: 2097  -  Edit
  02:26:48.305  L3554 [:Connect(]:         lb_q_fold.Activated:Connect(function() -- Line: 2097  -  Edit
  02:26:48.305  L3561 [:Connect(function]:         u17.QuestTab.Activated:Connect(function() -- Line: 2102  -  Edit
  02:26:48.305  L3561 [:Connect(]:         u17.QuestTab.Activated:Connect(function() -- Line: 2102  -  Edit
  02:26:48.305  L3567 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("NUI_QuestFolded"):Connect(ApplyQuestFold);  -  Edit
  02:26:48.305  L3735 [:Connect(function]:     u454.InputBegan:Connect(function(p456) -- Line: 2210  -  Edit
  02:26:48.305  L3735 [:Connect(]:     u454.InputBegan:Connect(function(p456) -- Line: 2210  -  Edit
  02:26:48.305  L3743 [:Connect(function]:         u454.Activated:Connect(function(p457) -- Line: 2216  -  Edit
  02:26:48.305  L3743 [:Connect(]:         u454.Activated:Connect(function(p457) -- Line: 2216  -  Edit
  02:26:48.306  L3752 [:Connect(function]:         u454.InputEnded:Connect(function(p458) -- Line: 2223  -  Edit
  02:26:48.306  L3752 [:Connect(]:         u454.InputEnded:Connect(function(p458) -- Line: 2223  -  Edit
  02:26:48.306  L4340 [:Connect(function]:             p569:GetAttributeChangedSignal(i):Connect(function() -- Line: 2518  -  Edit
  02:26:48.306  L4340 [:Connect(]:             p569:GetAttributeChangedSignal(i):Connect(function() -- Line: 2518  -  Edit
  02:26:48.306  L4351 [:Connect(]:     LOCAL_PLAYER.CharacterAdded:Connect(WatchTalents);  -  Edit
  02:26:48.306  L4657 [:Connect(function]:     RunService.Heartbeat:Connect(function(p615) -- Line: 2761  -  Edit
  02:26:48.306  L4657 [:Connect(]:     RunService.Heartbeat:Connect(function(p615) -- Line: 2761  -  Edit
  02:26:48.306  L4845 [:Connect(function]:     u17.Split.Activated:Connect(function() -- Line: 2864  -  Edit
  02:26:48.306  L4845 [:Connect(]:     u17.Split.Activated:Connect(function() -- Line: 2864  -  Edit
  02:26:48.306  L4849 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("SArmy"):Connect(RefreshSplit);  -  Edit
  02:26:48.306  L5015 [:Connect(function]:         v660.Completed:Connect(function(p661) -- Line: 251  -  Edit
  02:26:48.306  L5015 [:Connect(]:         v660.Completed:Connect(function(p661) -- Line: 251  -  Edit
  02:26:48.306  L5225 [:Connect(function]:             v677.Completed:Connect(function(p678) -- Line: 251  -  Edit
  02:26:48.306  L5225 [:Connect(]:             v677.Completed:Connect(function(p678) -- Line: 251  -  Edit
  02:26:48.306  L5342 [:Connect(function]:     u680:GetAttributeChangedSignal("UIC_CurrentScale"):Connect(function() -- Line: 3176  -  Edit
  02:26:48.306  L5342 [:Connect(]:     u680:GetAttributeChangedSignal("UIC_CurrentScale"):Connect(function() -- Line: 3176  -  Edit
  02:26:48.306  L5419 [:Connect(]:     GUI_FUNCTIONS.Changed:Connect(OnHudChanged);  -  Edit
  02:26:48.306  L5425 [:Connect(function]:     UserInputService.LastInputTypeChanged:Connect(function() -- Line: 3221  -  Edit
  02:26:48.306  L5425 [:Connect(]:     UserInputService.LastInputTypeChanged:Connect(function() -- Line: 3221  -  Edit
  02:26:48.306  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.ModelView  -  Edit
  02:26:48.306  CLASS: ModuleScript  -  Edit
  02:26:48.306  L17 [:Connect(function]: __Pets.ChildRemoved:Connect(function(p7) -- Line: 63  -  Edit
  02:26:48.306  L17 [:Connect(]: __Pets.ChildRemoved:Connect(function(p7) -- Line: 63  -  Edit
  02:26:48.306  L21 [:Connect(function]: __Weapons.ChildRemoved:Connect(function(p8) -- Line: 66  -  Edit
  02:26:48.306  L21 [:Connect(]: __Weapons.ChildRemoved:Connect(function(p8) -- Line: 66  -  Edit
  02:26:48.306  L28 [:Connect(function]:     p9.ChildRemoved:Connect(function(p10) -- Line: 70  -  Edit
  02:26:48.306  L28 [:Connect(]:     p9.ChildRemoved:Connect(function(p10) -- Line: 70  -  Edit
  02:26:48.306  L35 [:Connect(function]:     __Assets.__MountViews.ChildRemoved:Connect(function(p11) -- Line: 70  -  Edit
  02:26:48.307  L35 [:Connect(]:     __Assets.__MountViews.ChildRemoved:Connect(function(p11) -- Line: 70  -  Edit
  02:26:48.307  L41 [:Connect(function]:     u12 = __Assets.ChildAdded:Connect(function(p13) -- Line: 78  -  Edit
  02:26:48.307  L41 [:Connect(]:     u12 = __Assets.ChildAdded:Connect(function(p13) -- Line: 78  -  Edit
  02:26:48.307  L45 [:Connect(function]:             p13.ChildRemoved:Connect(function(p14) -- Line: 70  -  Edit
  02:26:48.307  L45 [:Connect(]:             p13.ChildRemoved:Connect(function(p14) -- Line: 70  -  Edit
  02:26:48.307  L368 [:Connect(]:     u53.Resize = u53.Viewport:GetPropertyChangedSignal("AbsoluteSize"):Connect(Apply);  -  Edit
  02:26:48.307  L505 [:Connect(function]:     u84.Spin = RunService.RenderStepped:Connect(function() -- Line: 438  -  Edit
  02:26:48.307  L505 [:Connect(]:     u84.Spin = RunService.RenderStepped:Connect(function() -- Line: 438  -  Edit
  02:26:48.307  L596 [:Connect(function]:     u102.Spin = RunService.RenderStepped:Connect(function() -- Line: 500  -  Edit
  02:26:48.307  L596 [:Connect(]:     u102.Spin = RunService.RenderStepped:Connect(function() -- Line: 500  -  Edit
  02:26:48.307  L645 [:Connect(function]:     u125.Waiting = __Weapons.ChildAdded:Connect(function(u129) -- Line: 529  -  Edit
  02:26:48.307  L645 [:Connect(]:     u125.Waiting = __Weapons.ChildAdded:Connect(function(u129) -- Line: 529  -  Edit
  02:26:48.307  L943 [:Connect(function]:     u161.Waiting = __Pets.ChildAdded:Connect(function(u167) -- Line: 702  -  Edit
  02:26:48.307  L943 [:Connect(]:     u161.Waiting = __Pets.ChildAdded:Connect(function(u167) -- Line: 702  -  Edit
  02:26:48.308  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Kit  -  Edit
  02:26:48.308  CLASS: ModuleScript  -  Edit
  02:26:48.308  L106 [:Connect(function]:     u15:GetPropertyChangedSignal("BackgroundColor3"):Connect(function() -- Line: 109  -  Edit
  02:26:48.308  L106 [:Connect(]:     u15:GetPropertyChangedSignal("BackgroundColor3"):Connect(function() -- Line: 109  -  Edit
  02:26:48.308  L127 [:Connect(function]:     u15:GetPropertyChangedSignal("BackgroundTransparency"):Connect(function() -- Line: 123  -  Edit
  02:26:48.308  L127 [:Connect(]:     u15:GetPropertyChangedSignal("BackgroundTransparency"):Connect(function() -- Line: 123  -  Edit
  02:26:48.308  L148 [:Connect(function]:     u17:GetPropertyChangedSignal("Color"):Connect(function() -- Line: 134  -  Edit
  02:26:48.308  L148 [:Connect(]:     u17:GetPropertyChangedSignal("Color"):Connect(function() -- Line: 134  -  Edit
  02:26:48.308  L164 [:Connect(function]:     u17:GetPropertyChangedSignal("Transparency"):Connect(function() -- Line: 141  -  Edit
  02:26:48.308  L164 [:Connect(]:     u17:GetPropertyChangedSignal("Transparency"):Connect(function() -- Line: 141  -  Edit
  02:26:48.308  L176 [:Connect(function]:     u17:GetPropertyChangedSignal("Enabled"):Connect(function() -- Line: 144  -  Edit
  02:26:48.308  L176 [:Connect(]:     u17:GetPropertyChangedSignal("Enabled"):Connect(function() -- Line: 144  -  Edit
  02:26:48.308  L593 [:Connect(function]:             v.Activated:Connect(function() -- Line: 512  -  Edit
  02:26:48.308  L593 [:Connect(]:             v.Activated:Connect(function() -- Line: 512  -  Edit
  02:26:48.308  L650 [:Connect(function]:         u104.Activated:Connect(function() -- Line: 547  -  Edit
  02:26:48.308  L650 [:Connect(]:         u104.Activated:Connect(function() -- Line: 547  -  Edit
  02:26:48.308  L747 [:Connect(function]:         v120.Activated:Connect(function() -- Line: 621  -  Edit
  02:26:48.308  L747 [:Connect(]:         v120.Activated:Connect(function() -- Line: 621  -  Edit
  02:26:48.308  L983 [:Connect(function]:     v148.Activated:Connect(function() -- Line: 786  -  Edit
  02:26:48.308  L983 [:Connect(]:     v148.Activated:Connect(function() -- Line: 786  -  Edit
  02:26:48.308  L1002 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 789  -  Edit
  02:26:48.308  L1002 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 789  -  Edit
  02:26:48.308  L1006 [:Connect(function]:     TextBox.FocusLost:Connect(function() -- Line: 792  -  Edit
  02:26:48.308  L1006 [:Connect(]:     TextBox.FocusLost:Connect(function() -- Line: 792  -  Edit
  02:26:48.308  L1107 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 862  -  Edit
  02:26:48.308  L1107 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 862  -  Edit
  02:26:48.308  L1215 [:Connect(]:         u177:GetPropertyChangedSignal(v):Connect(Update);  -  Edit
  02:26:48.308  L1218 [:Connect(function]:     u174:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 939  -  Edit
  02:26:48.308  L1218 [:Connect(]:     u174:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 939  -  Edit
  02:26:48.308  L1270 [:Connect(]:         u183:GetPropertyChangedSignal("Visible"):Connect(SyncShown);  -  Edit
  02:26:48.308  L1313 [:Connect(]:     CollectionService:GetInstanceAddedSignal("NUI_SelectMark"):Connect(TrackMark);  -  Edit
  02:26:48.308  L1314 [:Connect(function]:     CollectionService:GetInstanceRemovedSignal("NUI_SelectMark"):Connect(function(p190) -- Line: 995  -  Edit
  02:26:48.308  L1314 [:Connect(]:     CollectionService:GetInstanceRemovedSignal("NUI_SelectMark"):Connect(function(p190) -- Line: 995  -  Edit
  02:26:48.308  L1319 [:Connect(function]:     u170 = game:GetService("RunService").Heartbeat:Connect(function() -- Line: 1001  -  Edit
  02:26:48.308  L1319 [:Connect(]:     u170 = game:GetService("RunService").Heartbeat:Connect(function() -- Line: 1001  -  Edit
  02:26:48.308  L1509 [:Connect(function]:         v209.Activated:Connect(function() -- Line: 1160  -  Edit
  02:26:48.308  L1509 [:Connect(]:         v209.Activated:Connect(function() -- Line: 1160  -  Edit
  02:26:48.308  L1544 [:Connect(function]:     Button.Activated:Connect(function() -- Line: 1191  -  Edit
  02:26:48.308  L1544 [:Connect(]:     Button.Activated:Connect(function() -- Line: 1191  -  Edit
  02:26:48.308  L1548 [:Connect(function]:     game:GetService("UserInputService").InputBegan:Connect(function(p212) -- Line: 1194  -  Edit
  02:26:48.308  L1548 [:Connect(]:     game:GetService("UserInputService").InputBegan:Connect(function(p212) -- Line: 1194  -  Edit
  02:26:48.310  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Dungeon  -  Edit
  02:26:48.310  CLASS: ModuleScript  -  Edit
  02:26:48.310  L1727 [:Connect(function]:     u194:GetAttributeChangedSignal("OnFire"):Connect(function() -- Line: 1099  -  Edit
  02:26:48.310  L1727 [:Connect(]:     u194:GetAttributeChangedSignal("OnFire"):Connect(function() -- Line: 1099  -  Edit
  02:26:48.310  L2152 [:Connect(function]:         v223.Activated:Connect(function() -- Line: 1386  -  Edit
  02:26:48.310  L2152 [:Connect(]:         v223.Activated:Connect(function() -- Line: 1386  -  Edit
  02:26:48.310  L2281 [:Connect(function]:     WaveRunClient.SpeedShown:Connect(function(p236, p237) -- Line: 1483  -  Edit
  02:26:48.310  L2281 [:Connect(]:     WaveRunClient.SpeedShown:Connect(function(p236, p237) -- Line: 1483  -  Edit
  02:26:48.310  L2287 [:Connect(]:     LOCAL_PLAYER.CharacterAdded:Connect(WatchFire);  -  Edit
  02:26:48.310  L2291 [:Connect(function]:         Character:GetAttributeChangedSignal("OnFire"):Connect(function() -- Line: 1099  -  Edit
  02:26:48.310  L2291 [:Connect(]:         Character:GetAttributeChangedSignal("OnFire"):Connect(function() -- Line: 1099  -  Edit
  02:26:48.310  L2339 [:Connect(function]:     u1:Connect(function(p241) -- Line: 1493  -  Edit
  02:26:48.310  L2339 [:Connect(]:     u1:Connect(function(p241) -- Line: 1493  -  Edit
  02:26:48.310  L2355 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal(v):Connect(Refresh);  -  Edit
  02:26:48.310  L2358 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("GauntletPowers"):Connect(FillPowers);  -  Edit
  02:26:48.310  L2359 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("GauntletPacts"):Connect(FillInfo);  -  Edit
  02:26:48.310  L2363 [:Connect(function]:         __Infos.ChildAdded:Connect(function(p243) -- Line: 1506  -  Edit
  02:26:48.310  L2363 [:Connect(]:         __Infos.ChildAdded:Connect(function(p243) -- Line: 1506  -  Edit
  02:26:48.310  L2372 [:Connect(]:     u234:GetAttributeChangedSignal("UIC_CurrentScale"):Connect(Arrange);  -  Edit
  02:26:48.312  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Tips  -  Edit
  02:26:48.312  CLASS: ModuleScript  -  Edit
  02:26:48.312  L458 [:Connect(function]:         Text:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 408  -  Edit
  02:26:48.312  L458 [:Connect(]:         Text:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 408  -  Edit
  02:26:48.312  L1422 [:Connect(function]:         v214.Activated:Connect(function() -- Line: 915  -  Edit
  02:26:48.312  L1422 [:Connect(]:         v214.Activated:Connect(function() -- Line: 915  -  Edit
  02:26:48.312  L1631 [:Connect(function]:         v227.Close.Activated:Connect(function() -- Line: 1085  -  Edit
  02:26:48.312  L1631 [:Connect(]:         v227.Close.Activated:Connect(function() -- Line: 1085  -  Edit
  02:26:48.312  L1971 [:Connect(function]:     v297.Completed:Connect(function() -- Line: 1293  -  Edit
  02:26:48.312  L1971 [:Connect(]:     v297.Completed:Connect(function() -- Line: 1293  -  Edit
  02:26:48.313  L2214 [:Connect(function]:     table.insert(u322, u318.MouseEnter:Connect(function() -- Line: 1427  -  Edit
  02:26:48.313  L2214 [:Connect(]:     table.insert(u322, u318.MouseEnter:Connect(function() -- Line: 1427  -  Edit
  02:26:48.313  L2243 [:Connect(function]:     table.insert(u322, u318.MouseLeave:Connect(function() -- Line: 1440  -  Edit
  02:26:48.313  L2243 [:Connect(]:     table.insert(u322, u318.MouseLeave:Connect(function() -- Line: 1440  -  Edit
  02:26:48.313  L2252 [:Connect(function]:     table.insert(u322, u318.InputBegan:Connect(function(p336) -- Line: 1447  -  Edit
  02:26:48.313  L2252 [:Connect(]:     table.insert(u322, u318.InputBegan:Connect(function(p336) -- Line: 1447  -  Edit
  02:26:48.313  L2269 [:Connect(function]:     table.insert(u322, u318.InputEnded:Connect(function(p338) -- Line: 1461  -  Edit
  02:26:48.313  L2269 [:Connect(]:     table.insert(u322, u318.InputEnded:Connect(function(p338) -- Line: 1461  -  Edit
  02:26:48.313  L2325 [:Connect(]:         table.insert(u322, u318.Activated:Connect(Click));  -  Edit
  02:26:48.313  L2327 [:Connect(function]:         table.insert(u322, u318.InputBegan:Connect(function(p341) -- Line: 1496  -  Edit
  02:26:48.313  L2327 [:Connect(]:         table.insert(u322, u318.InputBegan:Connect(function(p341) -- Line: 1496  -  Edit
  02:26:48.313  L2335 [:Connect(function]:     table.insert(u322, u318.SelectionGained:Connect(function() -- Line: 1502  -  Edit
  02:26:48.313  L2335 [:Connect(]:     table.insert(u322, u318.SelectionGained:Connect(function() -- Line: 1502  -  Edit
  02:26:48.313  L2339 [:Connect(function]:     table.insert(u322, u318.SelectionLost:Connect(function() -- Line: 1505  -  Edit
  02:26:48.313  L2339 [:Connect(]:     table.insert(u322, u318.SelectionLost:Connect(function() -- Line: 1505  -  Edit
  02:26:48.313  L2511 [:Connect(function]:     UserInputService.InputBegan:Connect(function(p350) -- Line: 1638  -  Edit
  02:26:48.313  L2511 [:Connect(]:     UserInputService.InputBegan:Connect(function(p350) -- Line: 1638  -  Edit
  02:26:48.313  L2534 [:Connect(function]:     RunService.Heartbeat:Connect(function(p353) -- Line: 1657  -  Edit
  02:26:48.313  L2534 [:Connect(]:     RunService.Heartbeat:Connect(function(p353) -- Line: 1657  -  Edit
  02:26:48.314  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.TextFloor  -  Edit
  02:26:48.314  CLASS: ModuleScript  -  Edit
  02:26:48.314  L518 [:Connect(]:     u65:GetPropertyChangedSignal("Text"):Connect(Changed);  -  Edit
  02:26:48.314  L519 [:Connect(]:     u65:GetPropertyChangedSignal("TextSize"):Connect(Changed);  -  Edit
  02:26:48.314  L575 [:Connect(function]:     u76.Window.DescendantAdded:Connect(function(p77) -- Line: 338  -  Edit
  02:26:48.314  L575 [:Connect(]:     u76.Window.DescendantAdded:Connect(function(p77) -- Line: 338  -  Edit
  02:26:48.314  L601 [:Connect(function]: Localize.TranslatorChanged:Connect(function() -- Line: 360  -  Edit
  02:26:48.314  L601 [:Connect(]: Localize.TranslatorChanged:Connect(function() -- Line: 360  -  Edit
  02:26:48.315  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Tilt  -  Edit
  02:26:48.315  CLASS: ModuleScript  -  Edit
  02:26:48.315  L257 [:Connect(]:             u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.315  L393 [:Connect(]:                 u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.315  L397 [:Connect(function]:     UserInputService.LastInputTypeChanged:Connect(function(p43) -- Line: 193  -  Edit
  02:26:48.315  L397 [:Connect(]:     UserInputService.LastInputTypeChanged:Connect(function(p43) -- Line: 193  -  Edit
  02:26:48.315  L427 [:Connect(]:                 u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.315  L431 [:Connect(function]:     UserInputService.InputChanged:Connect(function(p46) -- Line: 198  -  Edit
  02:26:48.315  L431 [:Connect(]:     UserInputService.InputChanged:Connect(function(p46) -- Line: 198  -  Edit
  02:26:48.315  L450 [:Connect(]:                 u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.315  L494 [:Connect(]:                 u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.316  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Cut  -  Edit
  02:26:48.316  CLASS: ModuleScript  -  Edit
  02:26:48.316  L345 [:Connect(function]:         u47 = u44:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 257  -  Edit
  02:26:48.316  L345 [:Connect(]:         u47 = u44:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 257  -  Edit
  02:26:48.316  L407 [:Connect(function]:     u44:GetPropertyChangedSignal("BackgroundColor3"):Connect(function() -- Line: 316  -  Edit
  02:26:48.316  L407 [:Connect(]:     u44:GetPropertyChangedSignal("BackgroundColor3"):Connect(function() -- Line: 316  -  Edit
  02:26:48.316  L411 [:Connect(function]:     u44:GetPropertyChangedSignal("BackgroundTransparency"):Connect(function() -- Line: 319  -  Edit
  02:26:48.316  L411 [:Connect(]:     u44:GetPropertyChangedSignal("BackgroundTransparency"):Connect(function() -- Line: 319  -  Edit
  02:26:48.316  L418 [:Connect(function]:             u54:GetPropertyChangedSignal(v):Connect(function() -- Line: 324  -  Edit
  02:26:48.316  L418 [:Connect(]:             u54:GetPropertyChangedSignal(v):Connect(function() -- Line: 324  -  Edit
  02:26:48.316  L481 [:Connect(function]:         u55:GetPropertyChangedSignal("Color"):Connect(function() -- Line: 369  -  Edit
  02:26:48.316  L481 [:Connect(]:         u55:GetPropertyChangedSignal("Color"):Connect(function() -- Line: 369  -  Edit
  02:26:48.316  L485 [:Connect(function]:         u55:GetPropertyChangedSignal("Transparency"):Connect(function() -- Line: 372  -  Edit
  02:26:48.316  L485 [:Connect(]:         u55:GetPropertyChangedSignal("Transparency"):Connect(function() -- Line: 372  -  Edit
  02:26:48.316  L489 [:Connect(]:         u55:GetPropertyChangedSignal("Thickness"):Connect(PlaceRing);  -  Edit
  02:26:48.316  L490 [:Connect(function]:         u55:GetPropertyChangedSignal("Enabled"):Connect(function() -- Line: 376  -  Edit
  02:26:48.316  L490 [:Connect(]:         u55:GetPropertyChangedSignal("Enabled"):Connect(function() -- Line: 376  -  Edit
  02:26:48.316  L500 [:Connect(function]:             u61:GetPropertyChangedSignal("Rotation"):Connect(function() -- Line: 385  -  Edit
  02:26:48.316  L500 [:Connect(]:             u61:GetPropertyChangedSignal("Rotation"):Connect(function() -- Line: 385  -  Edit
  02:26:48.316  L551 [:Connect(function]:     u44:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 415  -  Edit
  02:26:48.316  L551 [:Connect(]:     u44:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 415  -  Edit
  02:26:48.316  L602 [:Connect(function]:     p68.DescendantAdded:Connect(function(p69) -- Line: 453  -  Edit
  02:26:48.316  L602 [:Connect(]:     p68.DescendantAdded:Connect(function(p69) -- Line: 453  -  Edit
  02:26:48.316  L608 [:Connect(function]:     RunService.Heartbeat:Connect(function() -- Line: 458  -  Edit
  02:26:48.316  L608 [:Connect(]:     RunService.Heartbeat:Connect(function() -- Line: 458  -  Edit
  02:26:48.317  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.TopbarStyle  -  Edit
  02:26:48.317  CLASS: ModuleScript  -  Edit
  02:26:48.317  L88 [:Connect(function]:     u14.joinedParent:Connect(function(p15) -- Line: 87  -  Edit
  02:26:48.317  L88 [:Connect(]:     u14.joinedParent:Connect(function(p15) -- Line: 87  -  Edit
  02:26:48.317  L111 [:Connect(]:     u14.toggled:Connect(CompactAll);  -  Edit
  02:26:48.317  L115 [:Connect(function]:         Instance2:GetPropertyChangedSignal("Image"):Connect(function() -- Line: 95  -  Edit
  02:26:48.317  L115 [:Connect(]:         Instance2:GetPropertyChangedSignal("Image"):Connect(function() -- Line: 95  -  Edit
  02:26:48.317  L334 [:Connect(function]:     result.iconAdded:Connect(function(p47) -- Line: 200  -  Edit
  02:26:48.317  L334 [:Connect(]:     result.iconAdded:Connect(function(p47) -- Line: 200  -  Edit
  02:26:48.317  L341 [:Connect(]:         UserInputService:GetPropertyChangedSignal(v):Connect(CompactAll);  -  Edit
  02:26:48.317  L344 [:Connect(]:     workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(CompactAll);  -  Edit
  02:26:48.317  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.WarnTop  -  Edit
  02:26:48.317  CLASS: ModuleScript  -  Edit
  02:26:48.317  L155 [:Connect(function]:     u21:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 96  -  Edit
  02:26:48.317  L155 [:Connect(]:     u21:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 96  -  Edit
  02:26:48.317  L168 [:Connect(function]:         u21:GetPropertyChangedSignal(v):Connect(function() -- Line: 102  -  Edit
  02:26:48.317  L168 [:Connect(]:         u21:GetPropertyChangedSignal(v):Connect(function() -- Line: 102  -  Edit
  02:26:48.317  L192 [:Connect(]:     p25.DescendantAdded:Connect(Bind);  -  Edit
  02:26:48.318  L193 [:Connect(]:     CollectionService:GetInstanceAddedSignal(u1.TAG):Connect(Bind);  -  Edit
  02:26:48.318  L199 [:Connect(function]:     RunService.Heartbeat:Connect(function() -- Line: 122  -  Edit
  02:26:48.318  L199 [:Connect(]:     RunService.Heartbeat:Connect(function() -- Line: 122  -  Edit
  02:26:48.318  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Localize  -  Edit
  02:26:48.318  CLASS: ModuleScript  -  Edit
  02:26:48.318  L700 [:Connect(function]:         u97:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 529  -  Edit
  02:26:48.318  L700 [:Connect(]:         u97:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 529  -  Edit
  02:26:48.318  L723 [:Connect(function]:         u97:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 536  -  Edit
  02:26:48.318  L723 [:Connect(]:         u97:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 536  -  Edit
  02:26:48.318  L805 [:Connect(function]:             u113:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 587  -  Edit
  02:26:48.318  L805 [:Connect(]:             u113:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 587  -  Edit
  02:26:48.318  L810 [:Connect(function]:             u113:GetPropertyChangedSignal("TextSize"):Connect(function() -- Line: 591  -  Edit
  02:26:48.318  L810 [:Connect(]:             u113:GetPropertyChangedSignal("TextSize"):Connect(function() -- Line: 591  -  Edit
  02:26:48.318  L814 [:Connect(function]:             u113:GetPropertyChangedSignal("Size"):Connect(function() -- Line: 594  -  Edit
  02:26:48.318  L814 [:Connect(]:             u113:GetPropertyChangedSignal("Size"):Connect(function() -- Line: 594  -  Edit
  02:26:48.318  L933 [:Connect(]:     Players.PlayerAdded:Connect(AddPlayer);  -  Edit
  02:26:48.318  L934 [:Connect(]:     PlayerGui.DescendantAdded:Connect(Register);  -  Edit
  02:26:48.319  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.HudClassic  -  Edit
  02:26:48.319  CLASS: ModuleScript  -  Edit
  02:26:48.319  L145 [:Connect(function]:     p20.MouseEnter:Connect(function() -- Line: 132  -  Edit
  02:26:48.319  L145 [:Connect(]:     p20.MouseEnter:Connect(function() -- Line: 132  -  Edit
  02:26:48.319  L159 [:Connect(function]:     p20.MouseLeave:Connect(function() -- Line: 140  -  Edit
  02:26:48.319  L159 [:Connect(]:     p20.MouseLeave:Connect(function() -- Line: 140  -  Edit
  02:26:48.319  L170 [:Connect(function]:     p20.MouseButton1Down:Connect(function() -- Line: 147  -  Edit
  02:26:48.319  L170 [:Connect(]:     p20.MouseButton1Down:Connect(function() -- Line: 147  -  Edit
  02:26:48.319  L176 [:Connect(]:     p20.MouseButton1Up:Connect(Rest);  -  Edit
  02:26:48.319  L177 [:Connect(function]:     p20.Activated:Connect(function() -- Line: 151  -  Edit
  02:26:48.319  L177 [:Connect(]:     p20.Activated:Connect(function() -- Line: 151  -  Edit
  02:26:48.319  L240 [:Connect(]:     u29:GetPropertyChangedSignal("Visible"):Connect(Copy);  -  Edit
  02:26:48.319  L243 [:Connect(]:         Text:GetPropertyChangedSignal("Text"):Connect(Copy);  -  Edit
  02:26:48.319  L268 [:Connect(function]:     p31.Activated:Connect(function() -- Line: 204  -  Edit
  02:26:48.319  L268 [:Connect(]:     p31.Activated:Connect(function() -- Line: 204  -  Edit
  02:26:48.319  L328 [:Connect(function]:         Leave.Activated:Connect(function() -- Line: 249  -  Edit
  02:26:48.319  L328 [:Connect(]:         Leave.Activated:Connect(function() -- Line: 249  -  Edit
  02:26:48.319  L338 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal("Dungeon"):Connect(RefreshLeave);  -  Edit
  02:26:48.319  L392 [:Connect(]:         LOCAL_PLAYER:GetAttributeChangedSignal("VipServerOwner"):Connect(RefreshVip);  -  Edit
  02:26:48.319  L557 [:Connect(function]:             child.Activated:Connect(function() -- Line: 378  -  Edit
  02:26:48.319  L557 [:Connect(]:             child.Activated:Connect(function() -- Line: 378  -  Edit
  02:26:48.319  L564 [:Connect(function]:     GUI_FUNCTIONS.Changed:Connect(function(p54, p55, p56) -- Line: 384  -  Edit
  02:26:48.319  L564 [:Connect(]:     GUI_FUNCTIONS.Changed:Connect(function(p54, p55, p56) -- Line: 384  -  Edit
  02:26:48.320  L682 [:Connect(]:         LOCAL_PLAYER:GetAttributeChangedSignal("PetsArise"):Connect(RefreshSummon);  -  Edit
  02:26:48.320  L706 [:Connect(]:     game:GetService("UserInputService").LastInputTypeChanged:Connect(RefreshKeys);  -  Edit
  02:26:48.320  L711 [:Connect(]:         ChangeActionBar.Activated:Connect(u10.ToggleBar);  -  Edit
  02:26:48.320  L714 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("ActionBar"):Connect(ApplyBar);  -  Edit
  02:26:48.320  L968 [:Connect(function]:         TextButton.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.320  L968 [:Connect(]:         TextButton.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.320  L980 [:Connect(function]:     RunService.Heartbeat:Connect(function(p107) -- Line: 614  -  Edit
  02:26:48.320  L980 [:Connect(]:     RunService.Heartbeat:Connect(function(p107) -- Line: 614  -  Edit
  02:26:48.320  L1038 [:Connect(function]:         Close.Activated:Connect(function() -- Line: 642  -  Edit
  02:26:48.320  L1038 [:Connect(]:         Close.Activated:Connect(function() -- Line: 642  -  Edit
  02:26:48.320  L1062 [:Connect(function]:         ShadowGeneral.Button.Activated:Connect(function() -- Line: 659  -  Edit
  02:26:48.320  L1062 [:Connect(]:         ShadowGeneral.Button.Activated:Connect(function() -- Line: 659  -  Edit
  02:26:48.320  L1066 [:Connect(]:         LOCAL_PLAYER:GetAttributeChangedSignal("SArmy"):Connect(Refresh);  -  Edit
  02:26:48.320  L1321 [:Connect(]:     GUI_FUNCTIONS.Changed:Connect(OnHudChanged);  -  Edit
  02:26:48.320  L1333 [:Connect(function]:     PLAYER_GUI:GetAttributeChangedSignal("IsVanishing"):Connect(function() -- Line: 818  -  Edit
  02:26:48.320  L1333 [:Connect(]:     PLAYER_GUI:GetAttributeChangedSignal("IsVanishing"):Connect(function() -- Line: 818  -  Edit
  02:26:48.320  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.ClassicFrame  -  Edit
  02:26:48.320  CLASS: ModuleScript  -  Edit
  02:26:48.320  L69 [:Connect(function]:         u17:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 84  -  Edit
  02:26:48.321  L69 [:Connect(]:         u17:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 84  -  Edit
  02:26:48.321  L331 [:Connect(function]:         NUI_PickBar:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 265  -  Edit
  02:26:48.321  L331 [:Connect(]:         NUI_PickBar:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 265  -  Edit
  02:26:48.321  L415 [:Connect(function]:         u76:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 324, Name: Copy  -  Edit
  02:26:48.321  L415 [:Connect(]:         u76:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 324, Name: Copy  -  Edit
  02:26:48.321  L436 [:Connect(]:         u80:GetPropertyChangedSignal("Image"):Connect(Copy);  -  Edit
  02:26:48.321  L542 [:Connect(function]:         Text:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 408, Name: Copy  -  Edit
  02:26:48.321  L542 [:Connect(]:         Text:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 408, Name: Copy  -  Edit
  02:26:48.321  L597 [:Connect(]:     u98:GetPropertyChangedSignal("Visible"):Connect(v101);  -  Edit
  02:26:48.321  L600 [:Connect(]:         Text:GetPropertyChangedSignal("Text"):Connect(v101);  -  Edit
  02:26:48.321  L718 [:Connect(]:             u117:GetPropertyChangedSignal("Visible"):Connect(QueueCompact);  -  Edit
  02:26:48.321  L737 [:Connect(]:                         p118:GetPropertyChangedSignal(v):Connect(Queue);  -  Edit
  02:26:48.321  L744 [:Connect(]:                     p118:GetPropertyChangedSignal("TextColor3"):Connect(Queue);  -  Edit
  02:26:48.321  L752 [:Connect(function]:             u117.DescendantAdded:Connect(function(p119) -- Line: 554  -  Edit
  02:26:48.321  L752 [:Connect(]:             u117.DescendantAdded:Connect(function(p119) -- Line: 554  -  Edit
  02:26:48.321  L777 [:Connect(function]:                 UICScale:GetPropertyChangedSignal("Scale"):Connect(function() -- Line: 565  -  Edit
  02:26:48.321  L777 [:Connect(]:                 UICScale:GetPropertyChangedSignal("Scale"):Connect(function() -- Line: 565  -  Edit
  02:26:48.321  L787 [:Connect(function]:                 u120 = u117.ChildAdded:Connect(function(p121) -- Line: 574  -  Edit
  02:26:48.321  L787 [:Connect(]:                 u120 = u117.ChildAdded:Connect(function(p121) -- Line: 574  -  Edit
  02:26:48.321  L814 [:Connect(function]:     u114:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 590  -  Edit
  02:26:48.321  L814 [:Connect(]:     u114:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 590  -  Edit
  02:26:48.321  L1094 [:Connect(function]:     v144.win_body.DescendantAdded:Connect(function(u148) -- Line: 782  -  Edit
  02:26:48.321  L1094 [:Connect(]:     v144.win_body.DescendantAdded:Connect(function(u148) -- Line: 782  -  Edit
  02:26:48.321  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.AwayChip  -  Edit
  02:26:48.321  CLASS: ModuleScript  -  Edit
  02:26:48.321  L96 [:Connect(function]:     lb_away.stop.NUI_Click.Activated:Connect(function() -- Line: 75  -  Edit
  02:26:48.321  L96 [:Connect(]:     lb_away.stop.NUI_Click.Activated:Connect(function() -- Line: 75  -  Edit
  02:26:48.321  L107 [:Connect(function]:     lb_away.NUI_Click.Activated:Connect(function() -- Line: 80  -  Edit
  02:26:48.321  L107 [:Connect(]:     lb_away.NUI_Click.Activated:Connect(function() -- Line: 80  -  Edit
  02:26:48.321  L115 [:Connect(function]:     GENERAL_EVENT:Connect(function(p11) -- Line: 86  -  Edit
  02:26:48.321  L115 [:Connect(]:     GENERAL_EVENT:Connect(function(p11) -- Line: 86  -  Edit
  02:26:48.322  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.ClassicReal  -  Edit
  02:26:48.322  CLASS: ModuleScript  -  Edit
  02:26:48.322  L8 [ReferenceBridge("GENERAL_EVENT")]: local u1 = require(ReplicatedStorage:WaitForChild("BridgeNet2")).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.322  L252 [:Connect(function]:             u24.Activated:Connect(function() -- Line: 218  -  Edit
  02:26:48.322  L252 [:Connect(]:             u24.Activated:Connect(function() -- Line: 218  -  Edit
  02:26:48.322  L385 [:Connect(]:             Apex:GetPropertyChangedSignal("Visible"):Connect(PlaceDrops);  -  Edit
  02:26:48.322  L450 [:Connect(]:     u40:GetPropertyChangedSignal("Visible"):Connect(Apply);  -  Edit
  02:26:48.323  L587 [:Connect(function]:     v57.Activated:Connect(function() -- Line: 400  -  Edit
  02:26:48.323  L587 [:Connect(]:     v57.Activated:Connect(function() -- Line: 400  -  Edit
  02:26:48.323  L624 [:Connect(]:     game:GetService("UserInputService").LastInputTypeChanged:Connect(Keys);  -  Edit
  02:26:48.323  L634 [:Connect(function]:     u59:GetPropertyChangedSignal("Position"):Connect(function() -- Line: 444  -  Edit
  02:26:48.323  L634 [:Connect(]:     u59:GetPropertyChangedSignal("Position"):Connect(function() -- Line: 444  -  Edit
  02:26:48.323  L663 [:Connect(function]:             u62:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 467  -  Edit
  02:26:48.323  L663 [:Connect(]:             u62:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 467  -  Edit
  02:26:48.323  L689 [:Connect(function]:         LeftContainer:GetPropertyChangedSignal("Position"):Connect(function() -- Line: 444  -  Edit
  02:26:48.323  L689 [:Connect(]:         LeftContainer:GetPropertyChangedSignal("Position"):Connect(function() -- Line: 444  -  Edit
  02:26:48.323  L881 [:Connect(function]:         u76:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 619  -  Edit
  02:26:48.323  L881 [:Connect(]:         u76:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 619  -  Edit
  02:26:48.323  L1019 [:Connect(]:     u86:GetPropertyChangedSignal("Visible"):Connect(Sync);  -  Edit
  02:26:48.323  L1020 [:Connect(]:     u86:GetAttributeChangedSignal("CurrentPet"):Connect(Sync);  -  Edit
  02:26:48.323  L1025 [:Connect(]:     GuiFunctions.Changed:Connect(OnHudChanged);  -  Edit
  02:26:48.323  L1028 [:Connect(]:     u1:Connect(OnSpin);  -  Edit
  02:26:48.323  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Bake  -  Edit
  02:26:48.323  CLASS: ModuleScript  -  Edit
  02:26:48.324  L523 [:Connect(function]:         table.insert(v91.Conns, v.Changed:Connect(function(p92) -- Line: 364  -  Edit
  02:26:48.324  L523 [:Connect(]:         table.insert(v91.Conns, v.Changed:Connect(function(p92) -- Line: 364  -  Edit
  02:26:48.324  L534 [:Connect(]:             table.insert(v91.Conns, v93.Changed:Connect(Changed));  -  Edit
  02:26:48.324  L538 [:Connect(function]:     table.insert(v91.Conns, u84.ChildAdded:Connect(function(p94) -- Line: 375  -  Edit
  02:26:48.324  L538 [:Connect(]:     table.insert(v91.Conns, u84.ChildAdded:Connect(function(p94) -- Line: 375  -  Edit
  02:26:48.324  L544 [:Connect(function]:     table.insert(v91.Conns, u84.ChildRemoved:Connect(function(p95) -- Line: 380  -  Edit
  02:26:48.324  L544 [:Connect(]:     table.insert(v91.Conns, u84.ChildRemoved:Connect(function(p95) -- Line: 380  -  Edit
  02:26:48.324  L552 [:Connect(function]:     table.insert(Conns, PropertyChangedSignal:Connect(function() -- Line: 387  -  Edit
  02:26:48.324  L552 [:Connect(]:     table.insert(Conns, PropertyChangedSignal:Connect(function() -- Line: 387  -  Edit
  02:26:48.324  L793 [:Connect(function]:         u5[p121] = p121.DescendantAdded:Connect(function(p122) -- Line: 561  -  Edit
  02:26:48.324  L793 [:Connect(]:         u5[p121] = p121.DescendantAdded:Connect(function(p122) -- Line: 561  -  Edit
  02:26:48.324  L898 [:Connect(function]:     ReplicatedStorage:GetAttributeChangedSignal("UiBake"):Connect(function() -- Line: 622  -  Edit
  02:26:48.324  L898 [:Connect(]:     ReplicatedStorage:GetAttributeChangedSignal("UiBake"):Connect(function() -- Line: 622  -  Edit
  02:26:48.324  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.OfferChip  -  Edit
  02:26:48.324  CLASS: ModuleScript  -  Edit
  02:26:48.324  L331 [:Connect(function]:     lb_offer.Activated:Connect(function() -- Line: 252  -  Edit
  02:26:48.324  L331 [:Connect(]:     lb_offer.Activated:Connect(function() -- Line: 252  -  Edit
  02:26:48.324  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.HudTouch  -  Edit
  02:26:48.324  CLASS: ModuleScript  -  Edit
  02:26:48.324  L167 [:Connect(function]:     p25:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 103  -  Edit
  02:26:48.324  L167 [:Connect(]:     p25:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 103  -  Edit
  02:26:48.324  L173 [:Connect(function]:         workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 107  -  Edit
  02:26:48.324  L173 [:Connect(]:         workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 107  -  Edit
  02:26:48.325  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.HudReveal  -  Edit
  02:26:48.325  CLASS: ModuleScript  -  Edit
  02:26:48.325  L276 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("NoviceHud"):Connect(function() -- Line: 175  -  Edit
  02:26:48.325  L276 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("NoviceHud"):Connect(function() -- Line: 175  -  Edit
  02:26:48.325  L280 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("NoviceIsland"):Connect(function() -- Line: 178  -  Edit
  02:26:48.325  L280 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("NoviceIsland"):Connect(function() -- Line: 178  -  Edit
  02:26:48.325  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.AdButton  -  Edit
  02:26:48.325  CLASS: ModuleScript  -  Edit
  02:26:48.325  L292 [:Connect(function]:     u18.Activated:Connect(function() -- Line: 179  -  Edit
  02:26:48.325  L292 [:Connect(]:     u18.Activated:Connect(function() -- Line: 179  -  Edit
  02:26:48.325  L433 [:Connect(]: LOCAL_PLAYER:GetAttributeChangedSignal("AdsDone"):Connect(Done);  -  Edit
  02:26:48.325  L440 [:Connect(function]: LOCAL_PLAYER:GetAttributeChangedSignal(AdsInfo.Attribute):Connect(function() -- Line: 238  -  Edit
  02:26:48.325  L440 [:Connect(]: LOCAL_PLAYER:GetAttributeChangedSignal(AdsInfo.Attribute):Connect(function() -- Line: 238  -  Edit
  02:26:48.326  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.QuickEquip  -  Edit
  02:26:48.326  CLASS: ModuleScript  -  Edit
  02:26:48.326  L40 [:Connect(function]: game:GetService("RunService").Heartbeat:Connect(function(p8) -- Line: 17  -  Edit
  02:26:48.326  L40 [:Connect(]: game:GetService("RunService").Heartbeat:Connect(function(p8) -- Line: 17  -  Edit
  02:26:48.326  L133 [:Connect(function]:             v18.Activated:Connect(function() -- Line: 82  -  Edit
  02:26:48.326  L133 [:Connect(]:             v18.Activated:Connect(function() -- Line: 82  -  Edit
  02:26:48.326  L151 [:Connect(]:         qe_dim.Activated:Connect(u16);  -  Edit
  02:26:48.326  L221 [:Connect(function]:     quick_equip.Activated:Connect(function() -- Line: 146  -  Edit
  02:26:48.326  L221 [:Connect(]:     quick_equip.Activated:Connect(function() -- Line: 146  -  Edit
  02:26:48.326  L235 [:Connect(function]:             v26.Activated:Connect(function() -- Line: 154  -  Edit
  02:26:48.326  L235 [:Connect(]:             v26.Activated:Connect(function() -- Line: 154  -  Edit
  02:26:48.326  L244 [:Connect(function]:     u24:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 159  -  Edit
  02:26:48.326  L244 [:Connect(]:     u24:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 159  -  Edit
  02:26:48.326  L248 [:Connect(function]:     Common.REPLICATED_STORAGE.AttributeChanged:Connect(function() -- Line: 160  -  Edit
  02:26:48.326  L248 [:Connect(]:     Common.REPLICATED_STORAGE.AttributeChanged:Connect(function() -- Line: 160  -  Edit
  02:26:48.326  L255 [:Connect(function]: Common.GENERAL_EVENT:Connect(function(p27) -- Line: 164  -  Edit
  02:26:48.326  L255 [:Connect(]: Common.GENERAL_EVENT:Connect(function(p27) -- Line: 164  -  Edit
  02:26:48.326  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.QuestGuide  -  Edit
  02:26:48.326  CLASS: ModuleScript  -  Edit
  02:26:48.326  L385 [:Connect(function]:     u2.Activated:Connect(function() -- Line: 254  -  Edit
  02:26:48.327  L385 [:Connect(]:     u2.Activated:Connect(function() -- Line: 254  -  Edit
  02:26:48.327  L413 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("QuestGuide"):Connect(Paint);  -  Edit
  02:26:48.327  L414 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("QuestGuideAim"):Connect(OnAim);  -  Edit
  02:26:48.327  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.ToastRoom  -  Edit
  02:26:48.327  CLASS: ModuleScript  -  Edit
  02:26:48.327  L144 [:Connect(function]:         p20:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 110  -  Edit
  02:26:48.327  L144 [:Connect(]:         p20:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 110  -  Edit
  02:26:48.327  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.QuestQuick  -  Edit
  02:26:48.327  CLASS: ModuleScript  -  Edit
  02:26:48.327  L383 [:Connect(function]:     v36.Activated:Connect(function() -- Line: 279  -  Edit
  02:26:48.327  L383 [:Connect(]:     v36.Activated:Connect(function() -- Line: 279  -  Edit
  02:26:48.327  L503 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("NUI_QuestFolded"):Connect(u3.Refresh);  -  Edit
  02:26:48.327  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.GuildHall  -  Edit
  02:26:48.327  CLASS: ModuleScript  -  Edit
  02:26:48.327  L11 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.327  L12 [ReferenceBridge("PET_EVENT")]: local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:26:48.328  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Stats  -  Edit
  02:26:48.328  CLASS: ModuleScript  -  Edit
  02:26:48.328  L600 [:Connect(function]:             v82.Activated:Connect(function() -- Line: 494  -  Edit
  02:26:48.328  L600 [:Connect(]:             v82.Activated:Connect(function() -- Line: 494  -  Edit
  02:26:48.328  L644 [:Connect(]:     ScrollingFrame2:GetPropertyChangedSignal("CanvasPosition"):Connect(Highlight);  -  Edit
  02:26:48.328  L821 [:Connect(function]:         v99.Activated:Connect(function() -- Line: 634  -  Edit
  02:26:48.328  L821 [:Connect(]:         v99.Activated:Connect(function() -- Line: 634  -  Edit
  02:26:48.328  L828 [:Connect(function]:         v100.Activated:Connect(function() -- Line: 638  -  Edit
  02:26:48.328  L828 [:Connect(]:         v100.Activated:Connect(function() -- Line: 638  -  Edit
  02:26:48.328  L1028 [:Connect(function]:     v125.Activated:Connect(function() -- Line: 795  -  Edit
  02:26:48.328  L1028 [:Connect(]:     v125.Activated:Connect(function() -- Line: 795  -  Edit
  02:26:48.328  L1033 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 800  -  Edit
  02:26:48.329  L1033 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 800  -  Edit
  02:26:48.329  L1041 [:Connect(function]:     TextBox.FocusLost:Connect(function() -- Line: 806  -  Edit
  02:26:48.329  L1041 [:Connect(]:     TextBox.FocusLost:Connect(function() -- Line: 806  -  Edit
  02:26:48.329  L1139 [:Connect(function]:     Level.Activated:Connect(function() -- Line: 876  -  Edit
  02:26:48.329  L1139 [:Connect(]:     Level.Activated:Connect(function() -- Line: 876  -  Edit
  02:26:48.329  L1164 [:Connect(function]:     Stats.Activated:Connect(function() -- Line: 879  -  Edit
  02:26:48.329  L1164 [:Connect(]:     Stats.Activated:Connect(function() -- Line: 879  -  Edit
  02:26:48.329  L1168 [:Connect(function]:     Talents.Activated:Connect(function() -- Line: 882  -  Edit
  02:26:48.329  L1168 [:Connect(]:     Talents.Activated:Connect(function() -- Line: 882  -  Edit
  02:26:48.329  L1176 [:Connect(function]:         Profile.Activated:Connect(function() -- Line: 889  -  Edit
  02:26:48.329  L1176 [:Connect(]:         Profile.Activated:Connect(function() -- Line: 889  -  Edit
  02:26:48.329  L1267 [:Connect(function]:         u144.sa_act.btn.Activated:Connect(function() -- Line: 951  -  Edit
  02:26:48.329  L1267 [:Connect(]:         u144.sa_act.btn.Activated:Connect(function() -- Line: 951  -  Edit
  02:26:48.329  L1289 [:Connect(function]:             child.Activated:Connect(function() -- Line: 973  -  Edit
  02:26:48.329  L1289 [:Connect(]:             child.Activated:Connect(function() -- Line: 973  -  Edit
  02:26:48.329  L1312 [:Connect(]:     btn.Activated:Connect(ResetStats);  -  Edit
  02:26:48.329  L1346 [:Connect(]:     u10.Extras.Rebirth.Activated:Connect(OpenConfirm);  -  Edit
  02:26:48.329  L1347 [:Connect(function]:     u10.Extras.General.Activated:Connect(function() -- Line: 1010  -  Edit
  02:26:48.329  L1347 [:Connect(]:     u10.Extras.General.Activated:Connect(function() -- Line: 1010  -  Edit
  02:26:48.330  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Modes  -  Edit
  02:26:48.330  CLASS: ModuleScript  -  Edit
  02:26:48.330  L1758 [:Connect(function]:             v245.Activated:Connect(function() -- Line: 1095  -  Edit
  02:26:48.330  L1758 [:Connect(]:             v245.Activated:Connect(function() -- Line: 1095  -  Edit
  02:26:48.330  L1924 [:Connect(function]:             u274.Activated:Connect(function() -- Line: 1212  -  Edit
  02:26:48.330  L1924 [:Connect(]:             u274.Activated:Connect(function() -- Line: 1212  -  Edit
  02:26:48.330  L2456 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 1548  -  Edit
  02:26:48.330  L2456 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 1548  -  Edit
  02:26:48.331  L2509 [:Connect(function]:     md_row_side.md_row_go.btn.Activated:Connect(function() -- Line: 1574  -  Edit
  02:26:48.331  L2509 [:Connect(]:     md_row_side.md_row_go.btn.Activated:Connect(function() -- Line: 1574  -  Edit
  02:26:48.331  L2658 [:Connect(function]:     u16.BigGo.Activated:Connect(function() -- Line: 1683  -  Edit
  02:26:48.331  L2658 [:Connect(]:     u16.BigGo.Activated:Connect(function() -- Line: 1683  -  Edit
  02:26:48.331  L2716 [:Connect(function]:         v341.Activated:Connect(function() -- Line: 1728  -  Edit
  02:26:48.331  L2716 [:Connect(]:         v341.Activated:Connect(function() -- Line: 1728  -  Edit
  02:26:48.331  L2780 [:Connect(function]:             v.Activated:Connect(function() -- Line: 1771  -  Edit
  02:26:48.331  L2780 [:Connect(]:             v.Activated:Connect(function() -- Line: 1771  -  Edit
  02:26:48.331  L2792 [:Connect(function]:         tabs.worlds.Activated:Connect(function() -- Line: 1781  -  Edit
  02:26:48.331  L2792 [:Connect(]:         tabs.worlds.Activated:Connect(function() -- Line: 1781  -  Edit
  02:26:48.331  L2805 [:Connect(]:     u16.Scroll:GetPropertyChangedSignal("CanvasPosition"):Connect(scrolled);  -  Edit
  02:26:48.331  L2806 [:Connect(]:     u16.Scroll:GetPropertyChangedSignal("AbsoluteSize"):Connect(scrolled);  -  Edit
  02:26:48.331  L2839 [:Connect(function]:     u2:Connect(function(p353) -- Line: 1821  -  Edit
  02:26:48.331  L2839 [:Connect(]:     u2:Connect(function(p353) -- Line: 1821  -  Edit
  02:26:48.331  L2845 [:Connect(function]:     u1:Connect(function(p354) -- Line: 1827  -  Edit
  02:26:48.331  L2845 [:Connect(]:     u1:Connect(function(p354) -- Line: 1827  -  Edit
  02:26:48.333  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Worlds  -  Edit
  02:26:48.333  CLASS: ModuleScript  -  Edit
  02:26:48.333  L769 [:Connect(function]:         v103.Activated:Connect(function() -- Line: 529  -  Edit
  02:26:48.333  L769 [:Connect(]:         v103.Activated:Connect(function() -- Line: 529  -  Edit
  02:26:48.333  L821 [:Connect(function]:         u113.md_isle_go.btn.Activated:Connect(function() -- Line: 561  -  Edit
  02:26:48.333  L821 [:Connect(]:         u113.md_isle_go.btn.Activated:Connect(function() -- Line: 561  -  Edit
  02:26:48.333  L832 [:Connect(function]:             btn_mark.Activated:Connect(function() -- Line: 569  -  Edit
  02:26:48.333  L832 [:Connect(]:             btn_mark.Activated:Connect(function() -- Line: 569  -  Edit
  02:26:48.333  L847 [:Connect(function]:             btn_pass.Activated:Connect(function() -- Line: 578  -  Edit
  02:26:48.333  L847 [:Connect(]:             btn_pass.Activated:Connect(function() -- Line: 578  -  Edit
  02:26:48.333  L859 [:Connect(function]:         win_body.tabs.modes.Activated:Connect(function() -- Line: 586  -  Edit
  02:26:48.333  L859 [:Connect(]:         win_body.tabs.modes.Activated:Connect(function() -- Line: 586  -  Edit
  02:26:48.334  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Quests  -  Edit
  02:26:48.334  CLASS: ModuleScript  -  Edit
  02:26:48.334  L601 [:Connect(function]:     p129.InputBegan:Connect(function(p132) -- Line: 388  -  Edit
  02:26:48.334  L601 [:Connect(]:     p129.InputBegan:Connect(function(p132) -- Line: 388  -  Edit
  02:26:48.334  L607 [:Connect(function]:     p129.InputEnded:Connect(function(p133) -- Line: 393  -  Edit
  02:26:48.334  L607 [:Connect(]:     p129.InputEnded:Connect(function(p133) -- Line: 393  -  Edit
  02:26:48.334  L1371 [:Connect(function]:         u225.qs_act.btn.Activated:Connect(function() -- Line: 824  -  Edit
  02:26:48.334  L1371 [:Connect(]:         u225.qs_act.btn.Activated:Connect(function() -- Line: 824  -  Edit
  02:26:48.334  L1380 [:Connect(function]:         u227.Activated:Connect(function() -- Line: 832  -  Edit
  02:26:48.334  L1380 [:Connect(]:         u227.Activated:Connect(function() -- Line: 832  -  Edit
  02:26:48.334  L1443 [:Connect(function]:     qs_head.btn.Activated:Connect(function() -- Line: 895  -  Edit
  02:26:48.334  L1443 [:Connect(]:     qs_head.btn.Activated:Connect(function() -- Line: 895  -  Edit
  02:26:48.334  L1471 [:Connect(function]:             v.Activated:Connect(function() -- Line: 913  -  Edit
  02:26:48.334  L1471 [:Connect(]:             v.Activated:Connect(function() -- Line: 913  -  Edit
  02:26:48.334  L1495 [:Connect(function]:     u8.Pass.Button.Activated:Connect(function() -- Line: 931  -  Edit
  02:26:48.334  L1495 [:Connect(]:     u8.Pass.Button.Activated:Connect(function() -- Line: 931  -  Edit
  02:26:48.334  L1512 [:Connect(function]:             v230.Activated:Connect(function() -- Line: 942  -  Edit
  02:26:48.334  L1512 [:Connect(]:             v230.Activated:Connect(function() -- Line: 942  -  Edit
  02:26:48.335  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Shop.Featured  -  Edit
  02:26:48.335  CLASS: ModuleScript  -  Edit
  02:26:48.335  L916 [:Connect(function]:         ImageButton.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.335  L916 [:Connect(]:         ImageButton.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.335  L989 [:Connect(function]:     st_vip.MouseEnter:Connect(function() -- Line: 662  -  Edit
  02:26:48.335  L989 [:Connect(]:     st_vip.MouseEnter:Connect(function() -- Line: 662  -  Edit
  02:26:48.335  L993 [:Connect(function]:     st_vip.MouseLeave:Connect(function() -- Line: 665  -  Edit
  02:26:48.335  L993 [:Connect(]:     st_vip.MouseLeave:Connect(function() -- Line: 665  -  Edit
  02:26:48.335  L1000 [:Connect(function]:     u3.Hero.Buy.Activated:Connect(function() -- Line: 672  -  Edit
  02:26:48.336  L1000 [:Connect(]:     u3.Hero.Buy.Activated:Connect(function() -- Line: 672  -  Edit
  02:26:48.336  L1057 [:Connect(function]:     u3.BundleBuy.Activated:Connect(function() -- Line: 719  -  Edit
  02:26:48.336  L1057 [:Connect(]:     u3.BundleBuy.Activated:Connect(function() -- Line: 719  -  Edit
  02:26:48.336  L1094 [:Connect(function]:         u142.Buy.Activated:Connect(function() -- Line: 751  -  Edit
  02:26:48.336  L1094 [:Connect(]:         u142.Buy.Activated:Connect(function() -- Line: 751  -  Edit
  02:26:48.336  L1124 [:Connect(function]:     Common.LOCAL_PLAYER:GetAttributeChangedSignal("PaidRandom"):Connect(function() -- Line: 773  -  Edit
  02:26:48.336  L1124 [:Connect(]:     Common.LOCAL_PLAYER:GetAttributeChangedSignal("PaidRandom"):Connect(function() -- Line: 773  -  Edit
  02:26:48.336  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Shop.Passes  -  Edit
  02:26:48.336  CLASS: ModuleScript  -  Edit
  02:26:48.336  L475 [:Connect(function]:     u60.Buy.Activated:Connect(function() -- Line: 338  -  Edit
  02:26:48.336  L475 [:Connect(]:     u60.Buy.Activated:Connect(function() -- Line: 338  -  Edit
  02:26:48.336  L510 [:Connect(function]:     v64.Buy.Activated:Connect(function() -- Line: 361  -  Edit
  02:26:48.336  L510 [:Connect(]:     v64.Buy.Activated:Connect(function() -- Line: 361  -  Edit
  02:26:48.336  L541 [:Connect(function]:         u67.Buy.Activated:Connect(function() -- Line: 386  -  Edit
  02:26:48.336  L541 [:Connect(]:         u67.Buy.Activated:Connect(function() -- Line: 386  -  Edit
  02:26:48.336  L634 [:Connect(function]:         u74.price_row.price_btn.Activated:Connect(function() -- Line: 458  -  Edit
  02:26:48.336  L634 [:Connect(]:         u74.price_row.price_btn.Activated:Connect(function() -- Line: 458  -  Edit
  02:26:48.336  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Shop.Gems  -  Edit
  02:26:48.336  CLASS: ModuleScript  -  Edit
  02:26:48.336  L146 [:Connect(function]:         v.price_row.price_btn.Activated:Connect(function() -- Line: 126  -  Edit
  02:26:48.336  L146 [:Connect(]:         v.price_row.price_btn.Activated:Connect(function() -- Line: 126  -  Edit
  02:26:48.337  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Shop.Boosts  -  Edit
  02:26:48.337  CLASS: ModuleScript  -  Edit
  02:26:48.337  L232 [:Connect(function]:         v.price_row.price_btn.Activated:Connect(function() -- Line: 155  -  Edit
  02:26:48.337  L232 [:Connect(]:         v.price_row.price_btn.Activated:Connect(function() -- Line: 155  -  Edit
  02:26:48.337  L287 [:Connect(function]:         TextButton.Activated:Connect(function() -- Line: 199  -  Edit
  02:26:48.337  L287 [:Connect(]:         TextButton.Activated:Connect(function() -- Line: 199  -  Edit
  02:26:48.337  L291 [:Connect(function]:         v.price_btn.Activated:Connect(function() -- Line: 202  -  Edit
  02:26:48.337  L291 [:Connect(]:         v.price_btn.Activated:Connect(function() -- Line: 202  -  Edit
  02:26:48.337  L311 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 218  -  Edit
  02:26:48.337  L311 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 218  -  Edit
  02:26:48.337  L337 [:Connect(function]:     Common.LOCAL_PLAYER:GetAttributeChangedSignal(PaidRandom.ATTRIBUTE):Connect(function() -- Line: 239  -  Edit
  02:26:48.337  L337 [:Connect(]:     Common.LOCAL_PLAYER:GetAttributeChangedSignal(PaidRandom.ATTRIBUTE):Connect(function() -- Line: 239  -  Edit
  02:26:48.338  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Shop.Modes  -  Edit
  02:26:48.338  CLASS: ModuleScript  -  Edit
  02:26:48.338  L989 [:Connect(function]:             u121.Activated:Connect(function() -- Line: 639  -  Edit
  02:26:48.338  L989 [:Connect(]:             u121.Activated:Connect(function() -- Line: 639  -  Edit
  02:26:48.338  L1069 [:Connect(function]:     v130.Activated:Connect(function() -- Line: 674  -  Edit
  02:26:48.338  L1069 [:Connect(]:     v130.Activated:Connect(function() -- Line: 674  -  Edit
  02:26:48.338  L1123 [:Connect(function]:     v136.Activated:Connect(function() -- Line: 722  -  Edit
  02:26:48.338  L1123 [:Connect(]:     v136.Activated:Connect(function() -- Line: 722  -  Edit
  02:26:48.338  L1203 [:Connect(function]:     mode_bar.mode_tickets.Activated:Connect(function() -- Line: 775  -  Edit
  02:26:48.338  L1203 [:Connect(]:     mode_bar.mode_tickets.Activated:Connect(function() -- Line: 775  -  Edit
  02:26:48.338  L1207 [:Connect(function]:     mode_bar.mode_gift.Activated:Connect(function() -- Line: 778  -  Edit
  02:26:48.338  L1207 [:Connect(]:     mode_bar.mode_gift.Activated:Connect(function() -- Line: 778  -  Edit
  02:26:48.338  L1221 [:Connect(function]:     mode_info.act.Activated:Connect(function() -- Line: 788  -  Edit
  02:26:48.338  L1221 [:Connect(]:     mode_info.act.Activated:Connect(function() -- Line: 788  -  Edit
  02:26:48.338  L1327 [:Connect(]: Players.PlayerAdded:Connect(RefreshPickers);  -  Edit
  02:26:48.338  L1328 [:Connect(function]: Players.PlayerRemoving:Connect(function(u149) -- Line: 865  -  Edit
  02:26:48.338  L1328 [:Connect(]: Players.PlayerRemoving:Connect(function(u149) -- Line: 865  -  Edit
  02:26:48.339  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Daily  -  Edit
  02:26:48.339  CLASS: ModuleScript  -  Edit
  02:26:48.339  L753 [:Connect(function]:         v101.Button.Activated:Connect(function() -- Line: 405  -  Edit
  02:26:48.339  L753 [:Connect(]:         v101.Button.Activated:Connect(function() -- Line: 405  -  Edit
  02:26:48.339  L787 [:Connect(function]:         NUI_Hit.Activated:Connect(function() -- Line: 421  -  Edit
  02:26:48.339  L787 [:Connect(]:         NUI_Hit.Activated:Connect(function() -- Line: 421  -  Edit
  02:26:48.340  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Settings  -  Edit
  02:26:48.340  CLASS: ModuleScript  -  Edit
  02:26:48.340  L490 [:Connect(function]:         v62.se_toggle.Activated:Connect(function() -- Line: 264  -  Edit
  02:26:48.340  L490 [:Connect(]:         v62.se_toggle.Activated:Connect(function() -- Line: 264  -  Edit
  02:26:48.340  L519 [:Connect(function]:             v64.Activated:Connect(function() -- Line: 289  -  Edit
  02:26:48.340  L519 [:Connect(]:             v64.Activated:Connect(function() -- Line: 289  -  Edit
  02:26:48.340  L526 [:Connect(function]:         v67[1].Activated:Connect(function() -- Line: 295  -  Edit
  02:26:48.340  L526 [:Connect(]:         v67[1].Activated:Connect(function() -- Line: 295  -  Edit
  02:26:48.340  L530 [:Connect(function]:         v67[2].Activated:Connect(function() -- Line: 298  -  Edit
  02:26:48.340  L530 [:Connect(]:         v67[2].Activated:Connect(function() -- Line: 298  -  Edit
  02:26:48.340  L763 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 475  -  Edit
  02:26:48.340  L763 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 475  -  Edit
  02:26:48.340  L802 [:Connect(function]:         v91.Activated:Connect(function() -- Line: 507  -  Edit
  02:26:48.340  L802 [:Connect(]:         v91.Activated:Connect(function() -- Line: 507  -  Edit
  02:26:48.340  L834 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("GroupRank"):Connect(function() -- Line: 531  -  Edit
  02:26:48.340  L834 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("GroupRank"):Connect(function() -- Line: 531  -  Edit
  02:26:48.342  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Shadows  -  Edit
  02:26:48.342  CLASS: ModuleScript  -  Edit
  02:26:48.342  L356 [:Connect(function]:     u57.MouseEnter:Connect(function() -- Line: 270  -  Edit
  02:26:48.342  L356 [:Connect(]:     u57.MouseEnter:Connect(function() -- Line: 270  -  Edit
  02:26:48.342  L369 [:Connect(function]:     u57.MouseLeave:Connect(function() -- Line: 273  -  Edit
  02:26:48.342  L369 [:Connect(]:     u57.MouseLeave:Connect(function() -- Line: 273  -  Edit
  02:26:48.342  L2051 [:Connect(function]:         u276.Activated:Connect(function() -- Line: 1096  -  Edit
  02:26:48.342  L2051 [:Connect(]:         u276.Activated:Connect(function() -- Line: 1096  -  Edit
  02:26:48.342  L2076 [:Connect(function]:     u278:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1113  -  Edit
  02:26:48.342  L2076 [:Connect(]:     u278:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1113  -  Edit
  02:26:48.342  L2089 [:Connect(function]:     u281.Activated:Connect(function() -- Line: 1124  -  Edit
  02:26:48.342  L2089 [:Connect(]:     u281.Activated:Connect(function() -- Line: 1124  -  Edit
  02:26:48.342  L2186 [:Connect(]:     ScrollingFrame:GetPropertyChangedSignal("CanvasPosition"):Connect(LayoutEquipBar);  -  Edit
  02:26:48.342  L2189 [:Connect(function]:         HitButton(v).Activated:Connect(function() -- Line: 1182  -  Edit
  02:26:48.342  L2189 [:Connect(]:         HitButton(v).Activated:Connect(function() -- Line: 1182  -  Edit
  02:26:48.342  L2295 [:Connect(]:     v306.Activated:Connect(Reroll);  -  Edit
  02:26:48.342  L2317 [:Connect(function]:         v312.Activated:Connect(function() -- Line: 1288  -  Edit
  02:26:48.342  L2317 [:Connect(]:         v312.Activated:Connect(function() -- Line: 1288  -  Edit
  02:26:48.342  L2354 [:Connect(function]:     TextBox.FocusLost:Connect(function(p314) -- Line: 1317  -  Edit
  02:26:48.342  L2354 [:Connect(]:     TextBox.FocusLost:Connect(function(p314) -- Line: 1317  -  Edit
  02:26:48.342  L2445 [:Connect(function]:             u322.Activated:Connect(function() -- Line: 1399  -  Edit
  02:26:48.342  L2445 [:Connect(]:             u322.Activated:Connect(function() -- Line: 1399  -  Edit
  02:26:48.342  L2528 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1467  -  Edit
  02:26:48.342  L2528 [:Connect(]:         v.Activated:Connect(function() -- Line: 1467  -  Edit
  02:26:48.342  L2560 [:Connect(]:             v327.Activated:Connect(Picker.Cancel);  -  Edit
  02:26:48.342  L2591 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("SavePetCap"):Connect(RefreshSoon);  -  Edit
  02:26:48.343  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Inventory.Shared  -  Edit
  02:26:48.343  CLASS: ModuleScript  -  Edit
  02:26:48.343  L77 [:Connect(]:                 v12.Activated:Connect(Picker.Cancel);  -  Edit
  02:26:48.344  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Inventory.Weapons  -  Edit
  02:26:48.344  CLASS: ModuleScript  -  Edit
  02:26:48.344  L785 [:Connect(function]:         u123.Activated:Connect(function() -- Line: 506  -  Edit
  02:26:48.344  L785 [:Connect(]:         u123.Activated:Connect(function() -- Line: 506  -  Edit
  02:26:48.344  L2120 [:Connect(function]:         v277.Activated:Connect(function() -- Line: 1145  -  Edit
  02:26:48.344  L2120 [:Connect(]:         v277.Activated:Connect(function() -- Line: 1145  -  Edit
  02:26:48.344  L2284 [:Connect(function]:     Kit.Hit(iv_gems_head.iv_i, 5).Activated:Connect(function() -- Line: 1258  -  Edit
  02:26:48.344  L2284 [:Connect(]:     Kit.Hit(iv_gems_head.iv_i, 5).Activated:Connect(function() -- Line: 1258  -  Edit
  02:26:48.344  L2342 [:Connect(function]:             u300.Activated:Connect(function() -- Line: 1314  -  Edit
  02:26:48.344  L2342 [:Connect(]:             u300.Activated:Connect(function() -- Line: 1314  -  Edit
  02:26:48.344  L2491 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1422  -  Edit
  02:26:48.344  L2491 [:Connect(]:         v.Activated:Connect(function() -- Line: 1422  -  Edit
  02:26:48.344  L2526 [:Connect(]:     WEAPON_LIST.Changed:Connect(RefreshSoon);  -  Edit
  02:26:48.346  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Inventory.Relics  -  Edit
  02:26:48.346  CLASS: ModuleScript  -  Edit
  02:26:48.346  L637 [:Connect(function]:         u105.Activated:Connect(function() -- Line: 422  -  Edit
  02:26:48.346  L637 [:Connect(]:         u105.Activated:Connect(function() -- Line: 422  -  Edit
  02:26:48.346  L2241 [:Connect(]:     ScrollingFrame:GetPropertyChangedSignal("CanvasPosition"):Connect(LayoutEquipBar);  -  Edit
  02:26:48.346  L2443 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1311  -  Edit
  02:26:48.346  L2443 [:Connect(]:         v.Activated:Connect(function() -- Line: 1311  -  Edit
  02:26:48.346  L2457 [:Connect(function]:     u320:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1323  -  Edit
  02:26:48.346  L2457 [:Connect(]:     u320:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1323  -  Edit
  02:26:48.346  L2552 [:Connect(function]:     u336:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1323  -  Edit
  02:26:48.346  L2552 [:Connect(]:     u336:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1323  -  Edit
  02:26:48.346  L2704 [:Connect(function]:     List:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1323  -  Edit
  02:26:48.346  L2704 [:Connect(]:     List:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1323  -  Edit
  02:26:48.346  L2734 [:Connect(function]:             u365.Activated:Connect(function() -- Line: 1500  -  Edit
  02:26:48.346  L2734 [:Connect(]:             u365.Activated:Connect(function() -- Line: 1500  -  Edit
  02:26:48.347  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Inventory.Gear  -  Edit
  02:26:48.347  CLASS: ModuleScript  -  Edit
  02:26:48.347  L496 [:Connect(function]:         u79.Activated:Connect(function() -- Line: 414  -  Edit
  02:26:48.347  L496 [:Connect(]:         u79.Activated:Connect(function() -- Line: 414  -  Edit
  02:26:48.347  L1075 [:Connect(]:     btn.Activated:Connect(OpenSets);  -  Edit
  02:26:48.347  L1153 [:Connect(]:     v188.Activated:Connect(CloseSets);  -  Edit
  02:26:48.347  L1581 [:Connect(function]:             u223.slot.Activated:Connect(function() -- Line: 1108  -  Edit
  02:26:48.347  L1581 [:Connect(]:             u223.slot.Activated:Connect(function() -- Line: 1108  -  Edit
  02:26:48.347  L1851 [:Connect(function]:     u256:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1320  -  Edit
  02:26:48.347  L1851 [:Connect(]:     u256:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1320  -  Edit
  02:26:48.347  L1929 [:Connect(function]:     List:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1369  -  Edit
  02:26:48.347  L1929 [:Connect(]:     List:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1369  -  Edit
  02:26:48.347  L1957 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1397  -  Edit
  02:26:48.347  L1957 [:Connect(]:         v.Activated:Connect(function() -- Line: 1397  -  Edit
  02:26:48.347  L2014 [:Connect(]:     LOCAL_PLAYER.CharacterAdded:Connect(DollChanged);  -  Edit
  02:26:48.348  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Inventory.Potions  -  Edit
  02:26:48.348  CLASS: ModuleScript  -  Edit
  02:26:48.348  L562 [:Connect(function]:     v81.Activated:Connect(function() -- Line: 395  -  Edit
  02:26:48.348  L562 [:Connect(]:     v81.Activated:Connect(function() -- Line: 395  -  Edit
  02:26:48.348  L566 [:Connect(function]:     v83.Activated:Connect(function() -- Line: 398  -  Edit
  02:26:48.348  L566 [:Connect(]:     v83.Activated:Connect(function() -- Line: 398  -  Edit
  02:26:48.348  L570 [:Connect(function]:     v82.Activated:Connect(function() -- Line: 401  -  Edit
  02:26:48.348  L570 [:Connect(]:     v82.Activated:Connect(function() -- Line: 401  -  Edit
  02:26:48.348  L802 [:Connect(function]:             u115.Activated:Connect(function() -- Line: 568  -  Edit
  02:26:48.348  L802 [:Connect(]:             u115.Activated:Connect(function() -- Line: 568  -  Edit
  02:26:48.348  L940 [:Connect(function]:         v.Activated:Connect(function() -- Line: 665  -  Edit
  02:26:48.348  L940 [:Connect(]:         v.Activated:Connect(function() -- Line: 665  -  Edit
  02:26:48.349  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Inventory.Mounts  -  Edit
  02:26:48.349  CLASS: ModuleScript  -  Edit
  02:26:48.349  L979 [:Connect(function]:         Kit.Hit(v, 10).Activated:Connect(function() -- Line: 545  -  Edit
  02:26:48.349  L979 [:Connect(]:         Kit.Hit(v, 10).Activated:Connect(function() -- Line: 545  -  Edit
  02:26:48.349  L1025 [:Connect(function]:     Kit.Hit(iv_mpass.btn, 10).Activated:Connect(function() -- Line: 569  -  Edit
  02:26:48.349  L1025 [:Connect(]:     Kit.Hit(iv_mpass.btn, 10).Activated:Connect(function() -- Line: 569  -  Edit
  02:26:48.349  L1085 [:Connect(function]:         v.Activated:Connect(function() -- Line: 616  -  Edit
  02:26:48.349  L1085 [:Connect(]:         v.Activated:Connect(function() -- Line: 616  -  Edit
  02:26:48.349  L1124 [:Connect(function]:             u143.Activated:Connect(function() -- Line: 652  -  Edit
  02:26:48.349  L1124 [:Connect(]:             u143.Activated:Connect(function() -- Line: 652  -  Edit
  02:26:48.349  L1203 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("ActiveMount"):Connect(function() -- Line: 701  -  Edit
  02:26:48.349  L1203 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("ActiveMount"):Connect(function() -- Line: 701  -  Edit
  02:26:48.349  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Vip  -  Edit
  02:26:48.349  CLASS: ModuleScript  -  Edit
  02:26:48.349  L353 [:Connect(function]:         v51[1].Activated:Connect(function() -- Line: 302  -  Edit
  02:26:48.349  L353 [:Connect(]:         v51[1].Activated:Connect(function() -- Line: 302  -  Edit
  02:26:48.349  L361 [:Connect(function]:         v51[2].Activated:Connect(function() -- Line: 305  -  Edit
  02:26:48.349  L361 [:Connect(]:         v51[2].Activated:Connect(function() -- Line: 305  -  Edit
  02:26:48.349  L408 [:Connect(]:     PLAYERS.PlayerAdded:Connect(RefreshOpen);  -  Edit
  02:26:48.349  L409 [:Connect(function]:     PLAYERS.PlayerRemoving:Connect(function(p54) -- Line: 347  -  Edit
  02:26:48.349  L409 [:Connect(]:     PLAYERS.PlayerRemoving:Connect(function(p54) -- Line: 347  -  Edit
  02:26:48.349  L415 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("VipServerOwner"):Connect(function() -- Line: 353  -  Edit
  02:26:48.349  L415 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("VipServerOwner"):Connect(function() -- Line: 353  -  Edit
  02:26:48.349  L421 [:Connect(function]:     REPLICATED_STORAGE:GetAttributeChangedSignal("World"):Connect(function() -- Line: 358  -  Edit
  02:26:48.349  L421 [:Connect(]:     REPLICATED_STORAGE:GetAttributeChangedSignal("World"):Connect(function() -- Line: 358  -  Edit
  02:26:48.350  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Tutorials  -  Edit
  02:26:48.350  CLASS: ModuleScript  -  Edit
  02:26:48.350  L501 [:Connect(function]:                     v64.Activated:Connect(function() -- Line: 541  -  Edit
  02:26:48.350  L501 [:Connect(]:                     v64.Activated:Connect(function() -- Line: 541  -  Edit
  02:26:48.350  L589 [:Connect(function]:         u76.tu_step_act.btn.Activated:Connect(function() -- Line: 608  -  Edit
  02:26:48.350  L589 [:Connect(]:         u76.tu_step_act.btn.Activated:Connect(function() -- Line: 608  -  Edit
  02:26:48.351  L1010 [:Connect(function]:         v.Activated:Connect(function() -- Line: 811  -  Edit
  02:26:48.351  L1010 [:Connect(]:         v.Activated:Connect(function() -- Line: 811  -  Edit
  02:26:48.351  L1158 [:Connect(function]:         v.Activated:Connect(function() -- Line: 897  -  Edit
  02:26:48.351  L1158 [:Connect(]:         v.Activated:Connect(function() -- Line: 897  -  Edit
  02:26:48.351  L1699 [:Connect(function]:     VideoFrame.DidLoop:Connect(function() -- Line: 1214  -  Edit
  02:26:48.351  L1699 [:Connect(]:     VideoFrame.DidLoop:Connect(function() -- Line: 1214  -  Edit
  02:26:48.351  L1712 [:Connect(function]:     window:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1222  -  Edit
  02:26:48.351  L1712 [:Connect(]:     window:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 1222  -  Edit
  02:26:48.351  L1768 [:Connect(]:     tu_info.btn.Activated:Connect(Back);  -  Edit
  02:26:48.351  L1771 [:Connect(]:     btn_x.Activated:Connect(Back);  -  Edit
  02:26:48.352  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Teams  -  Edit
  02:26:48.352  CLASS: ModuleScript  -  Edit
  02:26:48.352  L1961 [:Connect(function]:         u254.Activated:Connect(function() -- Line: 1077  -  Edit
  02:26:48.352  L1961 [:Connect(]:         u254.Activated:Connect(function() -- Line: 1077  -  Edit
  02:26:48.352  L1999 [:Connect(function]:         tm_up.Activated:Connect(function() -- Line: 1090  -  Edit
  02:26:48.352  L1999 [:Connect(]:         tm_up.Activated:Connect(function() -- Line: 1090  -  Edit
  02:26:48.352  L2003 [:Connect(function]:         tm_down.Activated:Connect(function() -- Line: 1093  -  Edit
  02:26:48.352  L2003 [:Connect(]:         tm_down.Activated:Connect(function() -- Line: 1093  -  Edit
  02:26:48.352  L2018 [:Connect(]:     btn.Activated:Connect(OnNewButton);  -  Edit
  02:26:48.352  L2020 [:Connect(function]:     code_in:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1111  -  Edit
  02:26:48.352  L2020 [:Connect(]:     code_in:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1111  -  Edit
  02:26:48.352  L2029 [:Connect(function]:     code_in.FocusLost:Connect(function(p255) -- Line: 1117  -  Edit
  02:26:48.352  L2029 [:Connect(]:     code_in.FocusLost:Connect(function(p255) -- Line: 1117  -  Edit
  02:26:48.352  L2035 [:Connect(]:     p249.tm_new.imp.Activated:Connect(Import);  -  Edit
  02:26:48.352  L2123 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1190  -  Edit
  02:26:48.352  L2123 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1190  -  Edit
  02:26:48.352  L2137 [:Connect(function]:     TextBox.FocusLost:Connect(function() -- Line: 1195  -  Edit
  02:26:48.352  L2137 [:Connect(]:     TextBox.FocusLost:Connect(function() -- Line: 1195  -  Edit
  02:26:48.352  L2163 [:Connect(]:     tm_key.btn.Activated:Connect(OnKeyButton);  -  Edit
  02:26:48.352  L2195 [:Connect(function]:         v280.Activated:Connect(function() -- Line: 1238  -  Edit
  02:26:48.352  L2195 [:Connect(]:         v280.Activated:Connect(function() -- Line: 1238  -  Edit
  02:26:48.353  L2449 [:Connect(function]:         v316.btn.Activated:Connect(function() -- Line: 1417  -  Edit
  02:26:48.353  L2449 [:Connect(]:         v316.btn.Activated:Connect(function() -- Line: 1417  -  Edit
  02:26:48.353  L2521 [:Connect(function]:     tm_opt.Activated:Connect(function() -- Line: 1453  -  Edit
  02:26:48.353  L2521 [:Connect(]:     tm_opt.Activated:Connect(function() -- Line: 1453  -  Edit
  02:26:48.353  L2598 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("TeamWorn"):Connect(RefreshSoon);  -  Edit
  02:26:48.353  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.State  -  Edit
  02:26:48.353  CLASS: ModuleScript  -  Edit
  02:26:48.354  L1564 [:Connect(function]: v1:Connect(function(p190) -- Line: 978  -  Edit
  02:26:48.354  L1564 [:Connect(]: v1:Connect(function(p190) -- Line: 978  -  Edit
  02:26:48.354  L1582 [:Connect(function]: PLAYERS.PlayerAdded:Connect(function() -- Line: 988  -  Edit
  02:26:48.354  L1582 [:Connect(]: PLAYERS.PlayerAdded:Connect(function() -- Line: 988  -  Edit
  02:26:48.354  L1586 [:Connect(function]: PLAYERS.PlayerRemoving:Connect(function() -- Line: 991  -  Edit
  02:26:48.354  L1586 [:Connect(]: PLAYERS.PlayerRemoving:Connect(function() -- Line: 991  -  Edit
  02:26:48.354  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Shared  -  Edit
  02:26:48.354  CLASS: ModuleScript  -  Edit
  02:26:48.354  L313 [:Connect(function]:             v37.Activated:Connect(function() -- Line: 261  -  Edit
  02:26:48.354  L313 [:Connect(]:             v37.Activated:Connect(function() -- Line: 261  -  Edit
  02:26:48.354  L411 [:Connect(function]:             v50.Activated:Connect(function() -- Line: 336  -  Edit
  02:26:48.354  L411 [:Connect(]:             v50.Activated:Connect(function() -- Line: 336  -  Edit
  02:26:48.354  L931 [:Connect(function]:         u160.Activated:Connect(function() -- Line: 761  -  Edit
  02:26:48.354  L931 [:Connect(]:         u160.Activated:Connect(function() -- Line: 761  -  Edit
  02:26:48.355  L1027 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 857  -  Edit
  02:26:48.355  L1027 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 857  -  Edit
  02:26:48.355  L1031 [:Connect(function]:     v174.Activated:Connect(function() -- Line: 860  -  Edit
  02:26:48.355  L1031 [:Connect(]:     v174.Activated:Connect(function() -- Line: 860  -  Edit
  02:26:48.355  L1079 [:Connect(function]:     Kit.Hit(u189, u189.ZIndex + 2).Activated:Connect(function() -- Line: 907  -  Edit
  02:26:48.355  L1079 [:Connect(]:     Kit.Hit(u189, u189.ZIndex + 2).Activated:Connect(function() -- Line: 907  -  Edit
  02:26:48.355  L1246 [:Connect(function]:     u204:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1012  -  Edit
  02:26:48.355  L1246 [:Connect(]:     u204:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1012  -  Edit
  02:26:48.355  L1256 [:Connect(function]:     v205.Activated:Connect(function() -- Line: 1020  -  Edit
  02:26:48.355  L1256 [:Connect(]:     v205.Activated:Connect(function() -- Line: 1020  -  Edit
  02:26:48.355  L1335 [:Connect(function]:     u204.FocusLost:Connect(function(p215) -- Line: 1054  -  Edit
  02:26:48.355  L1335 [:Connect(]:     u204.FocusLost:Connect(function(p215) -- Line: 1054  -  Edit
  02:26:48.355  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Hall  -  Edit
  02:26:48.355  CLASS: ModuleScript  -  Edit
  02:26:48.355  L757 [:Connect(function]:     u98:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 530  -  Edit
  02:26:48.355  L757 [:Connect(]:     u98:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 530  -  Edit
  02:26:48.355  L1088 [:Connect(]:     u5.Chat.Box:GetPropertyChangedSignal("Text"):Connect(UpdateCounter);  -  Edit
  02:26:48.355  L1089 [:Connect(function]:     u5.Chat.Box.FocusLost:Connect(function(p151) -- Line: 776  -  Edit
  02:26:48.355  L1089 [:Connect(]:     u5.Chat.Box.FocusLost:Connect(function(p151) -- Line: 776  -  Edit
  02:26:48.356  L1095 [:Connect(]:     u5.Chat.Send.Activated:Connect(SendChat);  -  Edit
  02:26:48.356  L1125 [:Connect(function]:     u5.Chat.Quick.Activated:Connect(function() -- Line: 806  -  Edit
  02:26:48.356  L1125 [:Connect(]:     u5.Chat.Quick.Activated:Connect(function() -- Line: 806  -  Edit
  02:26:48.356  L1135 [:Connect(]:     v143[1].Activated:Connect(u152.Open);  -  Edit
  02:26:48.356  L1136 [:Connect(function]:     v143[2].Activated:Connect(function() -- Line: 815  -  Edit
  02:26:48.356  L1136 [:Connect(]:     v143[2].Activated:Connect(function() -- Line: 815  -  Edit
  02:26:48.356  L1146 [:Connect(]:     v143[3].Activated:Connect(v155);  -  Edit
  02:26:48.356  L1147 [:Connect(function]:     u5.Wall.Button.Activated:Connect(function() -- Line: 823  -  Edit
  02:26:48.356  L1147 [:Connect(]:     u5.Wall.Button.Activated:Connect(function() -- Line: 823  -  Edit
  02:26:48.356  L1157 [:Connect(function]:     u5.Goal.Button.Activated:Connect(function() -- Line: 830  -  Edit
  02:26:48.356  L1157 [:Connect(]:     u5.Goal.Button.Activated:Connect(function() -- Line: 830  -  Edit
  02:26:48.356  L1167 [:Connect(function]:     gd_card.gd_rankline.Activated:Connect(function() -- Line: 837  -  Edit
  02:26:48.356  L1167 [:Connect(]:     gd_card.gd_rankline.Activated:Connect(function() -- Line: 837  -  Edit
  02:26:48.356  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Members  -  Edit
  02:26:48.356  CLASS: ModuleScript  -  Edit
  02:26:48.356  L483 [:Connect(function]:     u73.Activated:Connect(function() -- Line: 370  -  Edit
  02:26:48.356  L483 [:Connect(]:     u73.Activated:Connect(function() -- Line: 370  -  Edit
  02:26:48.356  L789 [:Connect(function]:             v122.Activated:Connect(function() -- Line: 586  -  Edit
  02:26:48.356  L789 [:Connect(]:             v122.Activated:Connect(function() -- Line: 586  -  Edit
  02:26:48.356  L822 [:Connect(function]:         gd_msearch:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 602  -  Edit
  02:26:48.356  L822 [:Connect(]:         gd_msearch:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 602  -  Edit
  02:26:48.356  L863 [:Connect(function]:     u5.Invite.Activated:Connect(function() -- Line: 624  -  Edit
  02:26:48.356  L863 [:Connect(]:     u5.Invite.Activated:Connect(function() -- Line: 624  -  Edit
  02:26:48.357  L943 [:Connect(function]:         v134[1].Activated:Connect(function() -- Line: 697  -  Edit
  02:26:48.357  L943 [:Connect(]:         v134[1].Activated:Connect(function() -- Line: 697  -  Edit
  02:26:48.357  L951 [:Connect(function]:         v134[2].Activated:Connect(function() -- Line: 703  -  Edit
  02:26:48.357  L951 [:Connect(]:         v134[2].Activated:Connect(function() -- Line: 703  -  Edit
  02:26:48.357  L959 [:Connect(function]:         v134[3].Activated:Connect(function() -- Line: 709  -  Edit
  02:26:48.357  L959 [:Connect(]:         v134[3].Activated:Connect(function() -- Line: 709  -  Edit
  02:26:48.357  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Upgrades  -  Edit
  02:26:48.357  CLASS: ModuleScript  -  Edit
  02:26:48.357  L366 [:Connect(function]:         v58[1].Activated:Connect(function() -- Line: 264  -  Edit
  02:26:48.357  L366 [:Connect(]:         v58[1].Activated:Connect(function() -- Line: 264  -  Edit
  02:26:48.357  L370 [:Connect(function]:         v58[2].Activated:Connect(function() -- Line: 267  -  Edit
  02:26:48.357  L370 [:Connect(]:         v58[2].Activated:Connect(function() -- Line: 267  -  Edit
  02:26:48.357  L379 [:Connect(function]:         v59[2].Activated:Connect(function() -- Line: 275  -  Edit
  02:26:48.357  L379 [:Connect(]:         v59[2].Activated:Connect(function() -- Line: 275  -  Edit
  02:26:48.357  L386 [:Connect(function]:         v59[3].Activated:Connect(function() -- Line: 280  -  Edit
  02:26:48.357  L386 [:Connect(]:         v59[3].Activated:Connect(function() -- Line: 280  -  Edit
  02:26:48.357  L398 [:Connect(]:     gd_uh.btn.Activated:Connect(u2.Donate.Open);  -  Edit
  02:26:48.357  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Colors  -  Edit
  02:26:48.357  CLASS: ModuleScript  -  Edit
  02:26:48.357  L288 [:Connect(function]:         u36.btn.Activated:Connect(function() -- Line: 193  -  Edit
  02:26:48.357  L288 [:Connect(]:         u36.btn.Activated:Connect(function() -- Line: 193  -  Edit
  02:26:48.357  L316 [:Connect(function]:         u36.gd_cbuy.Activated:Connect(function() -- Line: 196  -  Edit
  02:26:48.357  L316 [:Connect(]:         u36.gd_cbuy.Activated:Connect(function() -- Line: 196  -  Edit
  02:26:48.357  L325 [:Connect(function]:         v39[1].Activated:Connect(function() -- Line: 204  -  Edit
  02:26:48.357  L325 [:Connect(]:         v39[1].Activated:Connect(function() -- Line: 204  -  Edit
  02:26:48.357  L332 [:Connect(function]:         v39[3].Activated:Connect(function() -- Line: 209  -  Edit
  02:26:48.357  L332 [:Connect(]:         v39[3].Activated:Connect(function() -- Line: 209  -  Edit
  02:26:48.358  L344 [:Connect(]:     gd_uh.btn.Activated:Connect(u2.Donate.Open);  -  Edit
  02:26:48.358  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Ranking  -  Edit
  02:26:48.358  CLASS: ModuleScript  -  Edit
  02:26:48.358  L530 [:Connect(function]:         NUI_Join.Activated:Connect(function() -- Line: 382  -  Edit
  02:26:48.358  L530 [:Connect(]:         NUI_Join.Activated:Connect(function() -- Line: 382  -  Edit
  02:26:48.358  L900 [:Connect(function]:         u7.PeriodButtons[i].Activated:Connect(function() -- Line: 631  -  Edit
  02:26:48.358  L900 [:Connect(]:         u7.PeriodButtons[i].Activated:Connect(function() -- Line: 631  -  Edit
  02:26:48.358  L922 [:Connect(function]:         v.Activated:Connect(function() -- Line: 636  -  Edit
  02:26:48.358  L922 [:Connect(]:         v.Activated:Connect(function() -- Line: 636  -  Edit
  02:26:48.358  L990 [:Connect(]:                 v136.ChildAdded:Connect(RefreshSoon);  -  Edit
  02:26:48.358  L991 [:Connect(]:                 v136.ChildRemoved:Connect(RefreshSoon);  -  Edit
  02:26:48.358  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Join  -  Edit
  02:26:48.358  CLASS: ModuleScript  -  Edit
  02:26:48.359  L354 [:Connect(]:         v46:GetPropertyChangedSignal("Text"):Connect(RefreshForm);  -  Edit
  02:26:48.359  L372 [:Connect(]:     gd_create_foot.btn.Activated:Connect(Create);  -  Edit
  02:26:48.359  L424 [:Connect(function]:     gd_join_r.gd_perks.gd_perk_foot.btn.Activated:Connect(function() -- Line: 309  -  Edit
  02:26:48.359  L424 [:Connect(]:     gd_join_r.gd_perks.gd_perk_foot.btn.Activated:Connect(function() -- Line: 309  -  Edit
  02:26:48.359  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Milestones  -  Edit
  02:26:48.359  CLASS: ModuleScript  -  Edit
  02:26:48.359  L424 [:Connect(function]:         u57.gd_uc_side.gd_uc_buy.btn.Activated:Connect(function() -- Line: 273  -  Edit
  02:26:48.359  L424 [:Connect(]:         u57.gd_uc_side.gd_uc_buy.btn.Activated:Connect(function() -- Line: 273  -  Edit
  02:26:48.359  L433 [:Connect(function]:         v58[1].Activated:Connect(function() -- Line: 281  -  Edit
  02:26:48.359  L433 [:Connect(]:         v58[1].Activated:Connect(function() -- Line: 281  -  Edit
  02:26:48.359  L440 [:Connect(function]:         v58[2].Activated:Connect(function() -- Line: 286  -  Edit
  02:26:48.359  L440 [:Connect(]:         v58[2].Activated:Connect(function() -- Line: 286  -  Edit
  02:26:48.359  L452 [:Connect(]:     gd_uh.btn.Activated:Connect(u2.Donate.Open);  -  Edit
  02:26:48.359  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Requests  -  Edit
  02:26:48.359  CLASS: ModuleScript  -  Edit
  02:26:48.359  L324 [:Connect(function]:     u2.NameBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 270  -  Edit
  02:26:48.359  L324 [:Connect(]:     u2.NameBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 270  -  Edit
  02:26:48.359  L338 [:Connect(function]:     u2.NameBox.FocusLost:Connect(function(p39) -- Line: 275  -  Edit
  02:26:48.359  L338 [:Connect(]:     u2.NameBox.FocusLost:Connect(function(p39) -- Line: 275  -  Edit
  02:26:48.359  L344 [:Connect(]:     u2.InviteBar.btn.Activated:Connect(InviteByName);  -  Edit
  02:26:48.359  L390 [:Connect(function]:         v45[1].Activated:Connect(function() -- Line: 313  -  Edit
  02:26:48.359  L390 [:Connect(]:         v45[1].Activated:Connect(function() -- Line: 313  -  Edit
  02:26:48.359  L401 [:Connect(function]:         v45[2].Activated:Connect(function() -- Line: 319  -  Edit
  02:26:48.359  L401 [:Connect(]:         v45[2].Activated:Connect(function() -- Line: 319  -  Edit
  02:26:48.359  L416 [:Connect(function]:         u48.gd_qbtns.btn.Activated:Connect(function() -- Line: 327  -  Edit
  02:26:48.360  L416 [:Connect(]:         u48.gd_qbtns.btn.Activated:Connect(function() -- Line: 327  -  Edit
  02:26:48.360  L430 [:Connect(function]:         u50.gd_qbtns.btn.Activated:Connect(function() -- Line: 335  -  Edit
  02:26:48.360  L430 [:Connect(]:         u50.gd_qbtns.btn.Activated:Connect(function() -- Line: 335  -  Edit
  02:26:48.360  L464 [:Connect(function]:     PLAYERS.PlayerAdded:Connect(function() -- Line: 357  -  Edit
  02:26:48.360  L464 [:Connect(]:     PLAYERS.PlayerAdded:Connect(function() -- Line: 357  -  Edit
  02:26:48.360  L468 [:Connect(function]:     PLAYERS.PlayerRemoving:Connect(function() -- Line: 360  -  Edit
  02:26:48.360  L468 [:Connect(]:     PLAYERS.PlayerRemoving:Connect(function() -- Line: 360  -  Edit
  02:26:48.360  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Settings  -  Edit
  02:26:48.360  CLASS: ModuleScript  -  Edit
  02:26:48.360  L353 [:Connect(function]:         v.Activated:Connect(function() -- Line: 275  -  Edit
  02:26:48.360  L353 [:Connect(]:         v.Activated:Connect(function() -- Line: 275  -  Edit
  02:26:48.360  L367 [:Connect(function]:     u5.RankDown.Activated:Connect(function() -- Line: 287  -  Edit
  02:26:48.360  L367 [:Connect(]:     u5.RankDown.Activated:Connect(function() -- Line: 287  -  Edit
  02:26:48.360  L371 [:Connect(function]:     u5.RankUp.Activated:Connect(function() -- Line: 290  -  Edit
  02:26:48.360  L371 [:Connect(]:     u5.RankUp.Activated:Connect(function() -- Line: 290  -  Edit
  02:26:48.360  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Log  -  Edit
  02:26:48.360  CLASS: ModuleScript  -  Edit
  02:26:48.360  L556 [:Connect(function]:     u8.Prev.Activated:Connect(function() -- Line: 329  -  Edit
  02:26:48.361  L556 [:Connect(]:     u8.Prev.Activated:Connect(function() -- Line: 329  -  Edit
  02:26:48.361  L569 [:Connect(function]:     u8.Next.Activated:Connect(function() -- Line: 332  -  Edit
  02:26:48.361  L569 [:Connect(]:     u8.Next.Activated:Connect(function() -- Line: 332  -  Edit
  02:26:48.361  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Search  -  Edit
  02:26:48.361  CLASS: ModuleScript  -  Edit
  02:26:48.361  L323 [:Connect(function]:     u5.Box:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 246  -  Edit
  02:26:48.361  L323 [:Connect(]:     u5.Box:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 246  -  Edit
  02:26:48.361  L338 [:Connect(function]:     u5.Box.FocusLost:Connect(function(p48) -- Line: 256  -  Edit
  02:26:48.361  L338 [:Connect(]:     u5.Box.FocusLost:Connect(function(p48) -- Line: 256  -  Edit
  02:26:48.361  L345 [:Connect(]:     gd_s_h.btn.Activated:Connect(RunSearch);  -  Edit
  02:26:48.361  L350 [:Connect(function]:     gd_tog.Activated:Connect(function() -- Line: 266  -  Edit
  02:26:48.361  L350 [:Connect(]:     gd_tog.Activated:Connect(function() -- Line: 266  -  Edit
  02:26:48.361  L374 [:Connect(function]:     gd_s_foot.btn.Activated:Connect(function() -- Line: 288  -  Edit
  02:26:48.361  L374 [:Connect(]:     gd_s_foot.btn.Activated:Connect(function() -- Line: 288  -  Edit
  02:26:48.361  L433 [:Connect(function]:         u57.gd_gact.btn.Activated:Connect(function() -- Line: 320  -  Edit
  02:26:48.361  L433 [:Connect(]:         u57.gd_gact.btn.Activated:Connect(function() -- Line: 320  -  Edit
  02:26:48.361  L454 [:Connect(function]:         u59.btn.Activated:Connect(function() -- Line: 336  -  Edit
  02:26:48.361  L454 [:Connect(]:         u59.btn.Activated:Connect(function() -- Line: 336  -  Edit
  02:26:48.361  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Missions  -  Edit
  02:26:48.361  CLASS: ModuleScript  -  Edit
  02:26:48.361  L280 [:Connect(function]:         v40[2].Activated:Connect(function() -- Line: 212  -  Edit
  02:26:48.361  L280 [:Connect(]:         v40[2].Activated:Connect(function() -- Line: 212  -  Edit
  02:26:48.361  L286 [:Connect(function]:     gd_msh.btn.Activated:Connect(function() -- Line: 216  -  Edit
  02:26:48.361  L286 [:Connect(]:     gd_msh.btn.Activated:Connect(function() -- Line: 216  -  Edit
  02:26:48.361  L340 [:Connect(function]:         u46.gd_mc_b.btn.Activated:Connect(function() -- Line: 249  -  Edit
  02:26:48.361  L340 [:Connect(]:         u46.gd_mc_b.btn.Activated:Connect(function() -- Line: 249  -  Edit
  02:26:48.362  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.Boss  -  Edit
  02:26:48.362  CLASS: ModuleScript  -  Edit
  02:26:48.362  L451 [:Connect(function]:         v79[1].Activated:Connect(function() -- Line: 340  -  Edit
  02:26:48.362  L451 [:Connect(]:         v79[1].Activated:Connect(function() -- Line: 340  -  Edit
  02:26:48.362  L497 [:Connect(function]:         u84.gd_mc_b.btn.Activated:Connect(function() -- Line: 375  -  Edit
  02:26:48.362  L497 [:Connect(]:         u84.gd_mc_b.btn.Activated:Connect(function() -- Line: 375  -  Edit
  02:26:48.362  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Guilds.HallPanels  -  Edit
  02:26:48.362  CLASS: ModuleScript  -  Edit
  02:26:48.362  L53 [:Connect(function]:     u9:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 67  -  Edit
  02:26:48.362  L53 [:Connect(]:     u9:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 67  -  Edit
  02:26:48.362  L223 [:Connect(]:     u24:GetPropertyChangedSignal("Text"):Connect(Update);  -  Edit
  02:26:48.362  L275 [:Connect(function]:     u24.FocusLost:Connect(function(p35) -- Line: 181  -  Edit
  02:26:48.362  L275 [:Connect(]:     u24.FocusLost:Connect(function(p35) -- Line: 181  -  Edit
  02:26:48.363  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrades.Shared  -  Edit
  02:26:48.363  CLASS: ModuleScript  -  Edit
  02:26:48.363  L725 [:Connect(function]:     Kit.Hit(p102, 20).Activated:Connect(function() -- Line: 523  -  Edit
  02:26:48.363  L725 [:Connect(]:     Kit.Hit(p102, 20).Activated:Connect(function() -- Line: 523  -  Edit
  02:26:48.363  L998 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 783  -  Edit
  02:26:48.363  L998 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 783  -  Edit
  02:26:48.363  L1002 [:Connect(function]:     v165.Activated:Connect(function() -- Line: 786  -  Edit
  02:26:48.363  L1002 [:Connect(]:     v165.Activated:Connect(function() -- Line: 786  -  Edit
  02:26:48.363  L1092 [:Connect(]:     Kit.Hit(v189, p187 + 2).Activated:Connect(p188);  -  Edit
  02:26:48.364  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrades.Enchanter  -  Edit
  02:26:48.364  CLASS: ModuleScript  -  Edit
  02:26:48.364  L954 [:Connect(function]:         v123.Activated:Connect(function() -- Line: 612  -  Edit
  02:26:48.364  L954 [:Connect(]:         v123.Activated:Connect(function() -- Line: 612  -  Edit
  02:26:48.364  L958 [:Connect(function]:         v125.Activated:Connect(function() -- Line: 615  -  Edit
  02:26:48.364  L958 [:Connect(]:         v125.Activated:Connect(function() -- Line: 615  -  Edit
  02:26:48.364  L979 [:Connect(function]:     v132.Activated:Connect(function() -- Line: 632  -  Edit
  02:26:48.364  L979 [:Connect(]:     v132.Activated:Connect(function() -- Line: 632  -  Edit
  02:26:48.364  L1216 [:Connect(]:     Kit.Hit(card, 30).Activated:Connect(OpenPicker);  -  Edit
  02:26:48.364  L1217 [:Connect(]:     v160[1].Activated:Connect(OpenPicker);  -  Edit
  02:26:48.364  L1218 [:Connect(]:     v160[2].Activated:Connect(Clear);  -  Edit
  02:26:48.364  L1276 [:Connect(function]:         u167.ug_lock.Activated:Connect(function() -- Line: 808  -  Edit
  02:26:48.364  L1276 [:Connect(]:         u167.ug_lock.Activated:Connect(function() -- Line: 808  -  Edit
  02:26:48.364  L1290 [:Connect(]:         btn.Activated:Connect(OpenHelp);  -  Edit
  02:26:48.364  L1293 [:Connect(]:     ug_erules.btn.Activated:Connect(OpenAuto);  -  Edit
  02:26:48.364  L1373 [:Connect(function]:     v170[1].ug_paybox.price_btn.Activated:Connect(function() -- Line: 874  -  Edit
  02:26:48.364  L1373 [:Connect(]:     v170[1].ug_paybox.price_btn.Activated:Connect(function() -- Line: 874  -  Edit
  02:26:48.364  L1377 [:Connect(function]:     v170[2].ug_paybox.price_btn.Activated:Connect(function() -- Line: 877  -  Edit
  02:26:48.364  L1377 [:Connect(]:     v170[2].ug_paybox.price_btn.Activated:Connect(function() -- Line: 877  -  Edit
  02:26:48.364  L1383 [:Connect(]:     u1:Connect(OnEnchanted);  -  Edit
  02:26:48.365  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrades.WUpgrader  -  Edit
  02:26:48.365  CLASS: ModuleScript  -  Edit
  02:26:48.365  L652 [:Connect(function]:         Kit.Hit(v, 30).Activated:Connect(function() -- Line: 418  -  Edit
  02:26:48.365  L652 [:Connect(]:         Kit.Hit(v, 30).Activated:Connect(function() -- Line: 418  -  Edit
  02:26:48.365  L670 [:Connect(function]:     v112[1].Activated:Connect(function() -- Line: 434  -  Edit
  02:26:48.365  L670 [:Connect(]:     v112[1].Activated:Connect(function() -- Line: 434  -  Edit
  02:26:48.365  L682 [:Connect(]:     v112[2].Activated:Connect(Clear);  -  Edit
  02:26:48.365  L683 [:Connect(function]:     v112[3].Activated:Connect(function() -- Line: 439  -  Edit
  02:26:48.365  L683 [:Connect(]:     v112[3].Activated:Connect(function() -- Line: 439  -  Edit
  02:26:48.365  L832 [:Connect(function]:         v.price_btn.Activated:Connect(function() -- Line: 537  -  Edit
  02:26:48.365  L832 [:Connect(]:         v.price_btn.Activated:Connect(function() -- Line: 537  -  Edit
  02:26:48.366  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrades.RUpgrader  -  Edit
  02:26:48.366  CLASS: ModuleScript  -  Edit
  02:26:48.366  L1043 [:Connect(]:     Kit.Hit(ug_rbig, 30).Activated:Connect(OpenPicker);  -  Edit
  02:26:48.366  L1044 [:Connect(]:     v153[1].Activated:Connect(OpenPicker);  -  Edit
  02:26:48.366  L1045 [:Connect(function]:     v153[2].Activated:Connect(function() -- Line: 632  -  Edit
  02:26:48.366  L1045 [:Connect(]:     v153[2].Activated:Connect(function() -- Line: 632  -  Edit
  02:26:48.366  L1195 [:Connect(function]:     v168[1].price_btn.Activated:Connect(function() -- Line: 775  -  Edit
  02:26:48.366  L1195 [:Connect(]:     v168[1].price_btn.Activated:Connect(function() -- Line: 775  -  Edit
  02:26:48.366  L1199 [:Connect(function]:     v168[2].price_btn.Activated:Connect(function() -- Line: 778  -  Edit
  02:26:48.366  L1199 [:Connect(]:     v168[2].price_btn.Activated:Connect(function() -- Line: 778  -  Edit
  02:26:48.366  L1203 [:Connect(function]:     btn.Activated:Connect(function() -- Line: 781  -  Edit
  02:26:48.366  L1203 [:Connect(]:     btn.Activated:Connect(function() -- Line: 781  -  Edit
  02:26:48.366  L1209 [:Connect(function]:     GENERAL_EVENT:Connect(function(p174) -- Line: 788  -  Edit
  02:26:48.366  L1209 [:Connect(]:     GENERAL_EVENT:Connect(function(p174) -- Line: 788  -  Edit
  02:26:48.368  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrades.WeaponStats  -  Edit
  02:26:48.368  CLASS: ModuleScript  -  Edit
  02:26:48.368  L505 [:Connect(function]:         u91.Activated:Connect(function() -- Line: 362  -  Edit
  02:26:48.368  L505 [:Connect(]:         u91.Activated:Connect(function() -- Line: 362  -  Edit
  02:26:48.368  L1332 [:Connect(function]:     v216.Activated:Connect(function() -- Line: 868  -  Edit
  02:26:48.368  L1332 [:Connect(]:     v216.Activated:Connect(function() -- Line: 868  -  Edit
  02:26:48.368  L1348 [:Connect(function]:     v217.Activated:Connect(function() -- Line: 875  -  Edit
  02:26:48.368  L1348 [:Connect(]:     v217.Activated:Connect(function() -- Line: 875  -  Edit
  02:26:48.368  L2884 [:Connect(function]:     v431.Activated:Connect(function() -- Line: 1682  -  Edit
  02:26:48.368  L2884 [:Connect(]:     v431.Activated:Connect(function() -- Line: 1682  -  Edit
  02:26:48.368  L2891 [:Connect(function]:     v429.btn.Activated:Connect(function() -- Line: 1685  -  Edit
  02:26:48.368  L2891 [:Connect(]:     v429.btn.Activated:Connect(function() -- Line: 1685  -  Edit
  02:26:48.368  L3029 [:Connect(function]:     ug_lvrank.btn.Activated:Connect(function() -- Line: 1755  -  Edit
  02:26:48.368  L3029 [:Connect(]:     ug_lvrank.btn.Activated:Connect(function() -- Line: 1755  -  Edit
  02:26:48.368  L3035 [:Connect(function]:         v.price_btn.Activated:Connect(function() -- Line: 1759  -  Edit
  02:26:48.368  L3035 [:Connect(]:         v.price_btn.Activated:Connect(function() -- Line: 1759  -  Edit
  02:26:48.368  L3155 [:Connect(function]:     v458.Next.btn.Activated:Connect(function() -- Line: 1865  -  Edit
  02:26:48.368  L3155 [:Connect(]:     v458.Next.btn.Activated:Connect(function() -- Line: 1865  -  Edit
  02:26:48.368  L3360 [:Connect(function]:         u477.Activated:Connect(function() -- Line: 2031  -  Edit
  02:26:48.368  L3360 [:Connect(]:         u477.Activated:Connect(function() -- Line: 2031  -  Edit
  02:26:48.368  L3372 [:Connect(function]:     ug_art_cur.btn.Activated:Connect(function() -- Line: 2040  -  Edit
  02:26:48.368  L3372 [:Connect(]:     ug_art_cur.btn.Activated:Connect(function() -- Line: 2040  -  Edit
  02:26:48.368  L3431 [:Connect(function]:     v476.Tip.Button.Activated:Connect(function() -- Line: 2046  -  Edit
  02:26:48.368  L3431 [:Connect(]:     v476.Tip.Button.Activated:Connect(function() -- Line: 2046  -  Edit
  02:26:48.368  L3546 [:Connect(function]:         v.Activated:Connect(function() -- Line: 2130  -  Edit
  02:26:48.368  L3546 [:Connect(]:         v.Activated:Connect(function() -- Line: 2130  -  Edit
  02:26:48.368  L3568 [:Connect(function]:         u493.Activated:Connect(function() -- Line: 2146  -  Edit
  02:26:48.368  L3568 [:Connect(]:         u493.Activated:Connect(function() -- Line: 2146  -  Edit
  02:26:48.368  L3580 [:Connect(function]:     ug_art_cur.btn.Activated:Connect(function() -- Line: 2155  -  Edit
  02:26:48.368  L3580 [:Connect(]:     ug_art_cur.btn.Activated:Connect(function() -- Line: 2155  -  Edit
  02:26:48.368  L3584 [:Connect(function]:     u491.Tip.Button.Activated:Connect(function() -- Line: 2158  -  Edit
  02:26:48.368  L3584 [:Connect(]:     u491.Tip.Button.Activated:Connect(function() -- Line: 2158  -  Edit
  02:26:48.368  L3634 [:Connect(function]: GENERAL_EVENT:Connect(function(u499) -- Line: 2191  -  Edit
  02:26:48.368  L3634 [:Connect(]: GENERAL_EVENT:Connect(function(u499) -- Line: 2191  -  Edit
  02:26:48.369  L3658 [:Connect(]: Common.LOCAL_PLAYER:GetAttributeChangedSignal("PaidRandom"):Connect(u418);  -  Edit
  02:26:48.370  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Pass.Levels  -  Edit
  02:26:48.370  CLASS: ModuleScript  -  Edit
  02:26:48.370  L779 [:Connect(function]:     u133.MouseButton1Down:Connect(function() -- Line: 505  -  Edit
  02:26:48.370  L779 [:Connect(]:     u133.MouseButton1Down:Connect(function() -- Line: 505  -  Edit
  02:26:48.370  L783 [:Connect(function]:     u133.Activated:Connect(function(p136) -- Line: 508  -  Edit
  02:26:48.370  L783 [:Connect(]:     u133.Activated:Connect(function(p136) -- Line: 508  -  Edit
  02:26:48.370  L1282 [:Connect(function]:     ScrollingFrame:GetPropertyChangedSignal("CanvasPosition"):Connect(function() -- Line: 823  -  Edit
  02:26:48.370  L1282 [:Connect(]:     ScrollingFrame:GetPropertyChangedSignal("CanvasPosition"):Connect(function() -- Line: 823  -  Edit
  02:26:48.370  L1330 [:Connect(function]:             v.Activated:Connect(function() -- Line: 865  -  Edit
  02:26:48.370  L1330 [:Connect(]:             v.Activated:Connect(function() -- Line: 865  -  Edit
  02:26:48.370  L1353 [:Connect(function]:         v.Activated:Connect(function() -- Line: 878  -  Edit
  02:26:48.370  L1353 [:Connect(]:         v.Activated:Connect(function() -- Line: 878  -  Edit
  02:26:48.370  L1395 [:Connect(]:     u7.PremBtn.Activated:Connect(BuyPremium);  -  Edit
  02:26:48.370  L1435 [:Connect(function]:             u206.Button.Activated:Connect(function() -- Line: 944  -  Edit
  02:26:48.370  L1435 [:Connect(]:             u206.Button.Activated:Connect(function() -- Line: 944  -  Edit
  02:26:48.370  L1507 [:Connect(function]:         Kit.Hit(u213, 5).Activated:Connect(function() -- Line: 986  -  Edit
  02:26:48.370  L1507 [:Connect(]:         Kit.Hit(u213, 5).Activated:Connect(function() -- Line: 986  -  Edit
  02:26:48.370  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Pass.Exclusives  -  Edit
  02:26:48.370  CLASS: ModuleScript  -  Edit
  02:26:48.370  L317 [:Connect(function]:         Kit.Hit(v, 20).Activated:Connect(function() -- Line: 228  -  Edit
  02:26:48.370  L317 [:Connect(]:         Kit.Hit(v, 20).Activated:Connect(function() -- Line: 228  -  Edit
  02:26:48.371  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Event.Shared  -  Edit
  02:26:48.371  CLASS: ModuleScript  -  Edit
  02:26:48.371  L620 [:Connect(]:         Common.REPLICATED_STORAGE:GetAttributeChangedSignal(v):Connect(u7.RefreshBadges);  -  Edit
  02:26:48.371  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Event.Road  -  Edit
  02:26:48.371  CLASS: ModuleScript  -  Edit
  02:26:48.371  L778 [:Connect(function]:         v.Activated:Connect(function() -- Line: 542  -  Edit
  02:26:48.371  L778 [:Connect(]:         v.Activated:Connect(function() -- Line: 542  -  Edit
  02:26:48.371  L790 [:Connect(]:     p97.btn.Activated:Connect(ClaimAll);  -  Edit
  02:26:48.371  L815 [:Connect(]:     v107.Activated:Connect(ClaimAll);  -  Edit
  02:26:48.371  L932 [:Connect(function]:         slot.Activated:Connect(function() -- Line: 679  -  Edit
  02:26:48.372  L932 [:Connect(]:         slot.Activated:Connect(function() -- Line: 679  -  Edit
  02:26:48.372  L936 [:Connect(function]:         v125.Button.Activated:Connect(function() -- Line: 682  -  Edit
  02:26:48.372  L936 [:Connect(]:         v125.Button.Activated:Connect(function() -- Line: 682  -  Edit
  02:26:48.372  L977 [:Connect(function]:     v127.Activated:Connect(function() -- Line: 718  -  Edit
  02:26:48.372  L977 [:Connect(]:     v127.Activated:Connect(function() -- Line: 718  -  Edit
  02:26:48.372  L989 [:Connect(function]:     Kit.Hit(card, 1).Activated:Connect(function() -- Line: 728  -  Edit
  02:26:48.372  L989 [:Connect(]:     Kit.Hit(card, 1).Activated:Connect(function() -- Line: 728  -  Edit
  02:26:48.372  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Event.Shop  -  Edit
  02:26:48.372  CLASS: ModuleScript  -  Edit
  02:26:48.372  L522 [:Connect(function]:         u77.price_btn.Activated:Connect(function() -- Line: 387  -  Edit
  02:26:48.372  L522 [:Connect(]:         u77.price_btn.Activated:Connect(function() -- Line: 387  -  Edit
  02:26:48.372  L536 [:Connect(function]:         Kit.Hit(u77.card, 1).Activated:Connect(function() -- Line: 393  -  Edit
  02:26:48.372  L536 [:Connect(]:         Kit.Hit(u77.card, 1).Activated:Connect(function() -- Line: 393  -  Edit
  02:26:48.373  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Event.Collection  -  Edit
  02:26:48.373  CLASS: ModuleScript  -  Edit
  02:26:48.373  L904 [:Connect(function]:                 v147.Activated:Connect(function() -- Line: 467  -  Edit
  02:26:48.373  L904 [:Connect(]:                 v147.Activated:Connect(function() -- Line: 467  -  Edit
  02:26:48.373  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Event.Schedule  -  Edit
  02:26:48.373  CLASS: ModuleScript  -  Edit
  02:26:48.373  L607 [:Connect(]:         u6 = RunService.RenderStepped:Connect(Animate);  -  Edit
  02:26:48.373  L644 [:Connect(function]:     p102.MouseEnter:Connect(function() -- Line: 394  -  Edit
  02:26:48.373  L644 [:Connect(]:     p102.MouseEnter:Connect(function() -- Line: 394  -  Edit
  02:26:48.373  L658 [:Connect(function]:     p102.MouseLeave:Connect(function() -- Line: 402  -  Edit
  02:26:48.373  L658 [:Connect(]:     p102.MouseLeave:Connect(function() -- Line: 402  -  Edit
  02:26:48.373  L735 [:Connect(function]:         v107.code.Activated:Connect(function() -- Line: 455  -  Edit
  02:26:48.373  L735 [:Connect(]:         v107.code.Activated:Connect(function() -- Line: 455  -  Edit
  02:26:48.373  L813 [:Connect(]:         u6 = RunService.RenderStepped:Connect(Animate);  -  Edit
  02:26:48.374  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Event.Cauldron  -  Edit
  02:26:48.374  CLASS: ModuleScript  -  Edit
  02:26:48.374  L660 [:Connect(]:     p105.btn.Activated:Connect(ClaimAll);  -  Edit
  02:26:48.374  L685 [:Connect(]:     v107.Activated:Connect(ClaimAll);  -  Edit
  02:26:48.374  L787 [:Connect(function]:         v123.Activated:Connect(function() -- Line: 583  -  Edit
  02:26:48.374  L787 [:Connect(]:         v123.Activated:Connect(function() -- Line: 583  -  Edit
  02:26:48.374  L796 [:Connect(function]:         Kit.Hit(card, 1).Activated:Connect(function() -- Line: 591  -  Edit
  02:26:48.374  L796 [:Connect(]:         Kit.Hit(card, 1).Activated:Connect(function() -- Line: 591  -  Edit
  02:26:48.374  L1001 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal(v):Connect(RefreshSoon);  -  Edit
  02:26:48.375  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Skins.Shared  -  Edit
  02:26:48.375  CLASS: ModuleScript  -  Edit
  02:26:48.375  L470 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 327  -  Edit
  02:26:48.375  L470 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 327  -  Edit
  02:26:48.375  L487 [:Connect(function]:         v.Activated:Connect(function() -- Line: 344  -  Edit
  02:26:48.375  L487 [:Connect(]:         v.Activated:Connect(function() -- Line: 344  -  Edit
  02:26:48.375  L829 [:Connect(]:         p125.ChildAdded:Connect(Changed);  -  Edit
  02:26:48.375  L830 [:Connect(]:         p125.ChildRemoved:Connect(Changed);  -  Edit
  02:26:48.375  L850 [:Connect(]:         Character.ChildAdded:Connect(Changed);  -  Edit
  02:26:48.375  L851 [:Connect(]:         Character.ChildRemoved:Connect(Changed);  -  Edit
  02:26:48.375  L854 [:Connect(]:     LOCAL_PLAYER.CharacterAdded:Connect(Watch);  -  Edit
  02:26:48.376  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Skins.Picker  -  Edit
  02:26:48.376  CLASS: ModuleScript  -  Edit
  02:26:48.376  L429 [:Connect(function]:             u52.Activated:Connect(function() -- Line: 270  -  Edit
  02:26:48.376  L429 [:Connect(]:             u52.Activated:Connect(function() -- Line: 270  -  Edit
  02:26:48.376  L505 [:Connect(]:     u2.Foot.Main.Activated:Connect(OnMain);  -  Edit
  02:26:48.376  L506 [:Connect(function]:     u2.Foot.Restore.Activated:Connect(function() -- Line: 332  -  Edit
  02:26:48.376  L506 [:Connect(]:     u2.Foot.Restore.Activated:Connect(function() -- Line: 332  -  Edit
  02:26:48.376  L551 [:Connect(]:     u2.Foot.Cancel.Activated:Connect(u1.Close);  -  Edit
  02:26:48.376  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Skins.Pets  -  Edit
  02:26:48.377  CLASS: ModuleScript  -  Edit
  02:26:48.377  L650 [:Connect(function]:             u83.Activated:Connect(function() -- Line: 440  -  Edit
  02:26:48.377  L650 [:Connect(]:             u83.Activated:Connect(function() -- Line: 440  -  Edit
  02:26:48.377  L942 [:Connect(]:     sk_plate.Activated:Connect(SelectWorn);  -  Edit
  02:26:48.377  L943 [:Connect(]:     sk_plate.slot.Activated:Connect(SelectWorn);  -  Edit
  02:26:48.377  L949 [:Connect(]:     sk_more.btn.Activated:Connect(OpenBundles);  -  Edit
  02:26:48.377  L1028 [:Connect(]:     v113[1].Activated:Connect(OnWear);  -  Edit
  02:26:48.377  L1029 [:Connect(]:     v113[2].Activated:Connect(OnShadow);  -  Edit
  02:26:48.377  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Skins.Weapons  -  Edit
  02:26:48.377  CLASS: ModuleScript  -  Edit
  02:26:48.377  L683 [:Connect(]:             u85.Activated:Connect(Pick);  -  Edit
  02:26:48.377  L684 [:Connect(]:             u85.slot.Activated:Connect(Pick);  -  Edit
  02:26:48.377  L914 [:Connect(]:     sk_plate.Activated:Connect(SelectWorn);  -  Edit
  02:26:48.377  L915 [:Connect(]:     sk_plate.slot.Activated:Connect(SelectWorn);  -  Edit
  02:26:48.377  L916 [:Connect(function]:     sk_more.btn.Activated:Connect(function() -- Line: 481  -  Edit
  02:26:48.377  L916 [:Connect(]:     sk_more.btn.Activated:Connect(function() -- Line: 481  -  Edit
  02:26:48.377  L964 [:Connect(]:     btn.Activated:Connect(OnButton);  -  Edit
  02:26:48.378  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ShadowUp.Shared  -  Edit
  02:26:48.378  CLASS: ModuleScript  -  Edit
  02:26:48.378  L851 [:Connect(function]:         TextButton.Activated:Connect(function() -- Line: 659  -  Edit
  02:26:48.378  L851 [:Connect(]:         TextButton.Activated:Connect(function() -- Line: 659  -  Edit
  02:26:48.379  L862 [:Connect(]:     Kit.Hit(p139, 20).Activated:Connect(p140);  -  Edit
  02:26:48.379  L866 [:Connect(]:         btn_change.Activated:Connect(p140);  -  Edit
  02:26:48.379  L875 [:Connect(function]:         btn_x.Activated:Connect(function() -- Line: 680  -  Edit
  02:26:48.379  L875 [:Connect(]:         btn_x.Activated:Connect(function() -- Line: 680  -  Edit
  02:26:48.379  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ShadowUp.Stats  -  Edit
  02:26:48.379  CLASS: ModuleScript  -  Edit
  02:26:48.379  L901 [:Connect(]:     TextButton.Activated:Connect(HideConfirm);  -  Edit
  02:26:48.379  L935 [:Connect(]:     v117.Activated:Connect(HideConfirm);  -  Edit
  02:26:48.379  L936 [:Connect(function]:     v118.Activated:Connect(function() -- Line: 689  -  Edit
  02:26:48.379  L936 [:Connect(]:     v118.Activated:Connect(function() -- Line: 689  -  Edit
  02:26:48.379  L981 [:Connect(function]:             btn.Activated:Connect(function() -- Line: 727  -  Edit
  02:26:48.379  L981 [:Connect(]:             btn.Activated:Connect(function() -- Line: 727  -  Edit
  02:26:48.379  L1070 [:Connect(]:         v121.QueueBtn.Activated:Connect(OpenQueue);  -  Edit
  02:26:48.380  L1075 [:Connect(function]:     v121.All.Activated:Connect(function() -- Line: 787  -  Edit
  02:26:48.380  L1075 [:Connect(]:     v121.All.Activated:Connect(function() -- Line: 787  -  Edit
  02:26:48.380  L1097 [:Connect(function]:     v121.AutoBtn.Activated:Connect(function() -- Line: 794  -  Edit
  02:26:48.380  L1097 [:Connect(]:     v121.AutoBtn.Activated:Connect(function() -- Line: 794  -  Edit
  02:26:48.380  L1307 [:Connect(]:     GENERAL_EVENT:Connect(OnServer);  -  Edit
  02:26:48.380  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ShadowUp.Infuse  -  Edit
  02:26:48.380  CLASS: ModuleScript  -  Edit
  02:26:48.380  L1189 [:Connect(function]:             v135.Activated:Connect(function() -- Line: 725  -  Edit
  02:26:48.380  L1189 [:Connect(]:             v135.Activated:Connect(function() -- Line: 725  -  Edit
  02:26:48.380  L1293 [:Connect(function]:     u11.TransferBtn.Activated:Connect(function() -- Line: 796  -  Edit
  02:26:48.380  L1293 [:Connect(]:     u11.TransferBtn.Activated:Connect(function() -- Line: 796  -  Edit
  02:26:48.380  L1323 [:Connect(function]:         v.Activated:Connect(function() -- Line: 823  -  Edit
  02:26:48.380  L1323 [:Connect(]:         v.Activated:Connect(function() -- Line: 823  -  Edit
  02:26:48.380  L1343 [:Connect(]:     GENERAL_EVENT:Connect(OnServer);  -  Edit
  02:26:48.381  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ShadowUp.Transfer  -  Edit
  02:26:48.381  CLASS: ModuleScript  -  Edit
  02:26:48.381  L493 [:Connect(function]:         Kit.Hit(v.Card, 20).Activated:Connect(function() -- Line: 318  -  Edit
  02:26:48.381  L493 [:Connect(]:         Kit.Hit(v.Card, 20).Activated:Connect(function() -- Line: 318  -  Edit
  02:26:48.381  L497 [:Connect(function]:         v.Empty.Activated:Connect(function() -- Line: 321  -  Edit
  02:26:48.381  L497 [:Connect(]:         v.Empty.Activated:Connect(function() -- Line: 321  -  Edit
  02:26:48.381  L544 [:Connect(]:     u5.ClearBtn.Activated:Connect(Clear);  -  Edit
  02:26:48.381  L545 [:Connect(]:     u5.TransferBtn.Activated:Connect(Run);  -  Edit
  02:26:48.382  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ShadowUp.RankUp  -  Edit
  02:26:48.382  CLASS: ModuleScript  -  Edit
  02:26:48.382  L1208 [:Connect(function]:         v189.Activated:Connect(function() -- Line: 704  -  Edit
  02:26:48.382  L1208 [:Connect(]:         v189.Activated:Connect(function() -- Line: 704  -  Edit
  02:26:48.382  L1351 [:Connect(]:     su_toggle.Activated:Connect(Flip);  -  Edit
  02:26:48.382  L1355 [:Connect(]:         sw.Activated:Connect(Flip);  -  Edit
  02:26:48.382  L1368 [:Connect(]:     v202.Buttons[1].Activated:Connect(SelectAll);  -  Edit
  02:26:48.382  L1369 [:Connect(function]:     v202.Buttons[2].Activated:Connect(function() -- Line: 783  -  Edit
  02:26:48.382  L1369 [:Connect(]:     v202.Buttons[2].Activated:Connect(function() -- Line: 783  -  Edit
  02:26:48.382  L1381 [:Connect(]:     v202.Buttons[3].Activated:Connect(Upgrade);  -  Edit
  02:26:48.382  L1457 [:Connect(function]:     v213.Buttons[1].Activated:Connect(function() -- Line: 850  -  Edit
  02:26:48.382  L1457 [:Connect(]:     v213.Buttons[1].Activated:Connect(function() -- Line: 850  -  Edit
  02:26:48.382  L1461 [:Connect(function]:     v213.Buttons[2].Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.382  L1461 [:Connect(]:     v213.Buttons[2].Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.382  L1465 [:Connect(function]:     v213.Buttons[3].Activated:Connect(function() -- Line: 856  -  Edit
  02:26:48.382  L1465 [:Connect(]:     v213.Buttons[3].Activated:Connect(function() -- Line: 856  -  Edit
  02:26:48.382  L1512 [:Connect(function]:                 v.Activated:Connect(function() -- Line: 912  -  Edit
  02:26:48.382  L1512 [:Connect(]:                 v.Activated:Connect(function() -- Line: 912  -  Edit
  02:26:48.384  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Wheel  -  Edit
  02:26:48.384  CLASS: ModuleScript  -  Edit
  02:26:48.384  L821 [:Connect(function]:         u7.ScaleHook = workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 660  -  Edit
  02:26:48.384  L821 [:Connect(]:         u7.ScaleHook = workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 660  -  Edit
  02:26:48.384  L1045 [:Connect(function]:     u134.Completed:Connect(function(p135) -- Line: 804  -  Edit
  02:26:48.384  L1045 [:Connect(]:     u134.Completed:Connect(function(p135) -- Line: 804  -  Edit
  02:26:48.384  L1055 [:Connect(function]:         u136.Completed:Connect(function() -- Line: 810  -  Edit
  02:26:48.384  L1055 [:Connect(]:         u136.Completed:Connect(function() -- Line: 810  -  Edit
  02:26:48.384  L1260 [:Connect(function]:         v148.Completed:Connect(function() -- Line: 960  -  Edit
  02:26:48.384  L1260 [:Connect(]:         v148.Completed:Connect(function() -- Line: 960  -  Edit
  02:26:48.385  L1341 [:Connect(function]:     local u158 = RunService.RenderStepped:Connect(function() -- Line: 1007  -  Edit
  02:26:48.385  L1341 [:Connect(]:     local u158 = RunService.RenderStepped:Connect(function() -- Line: 1007  -  Edit
  02:26:48.385  L1362 [:Connect(function]:     u159.Completed:Connect(function(p160) -- Line: 1019  -  Edit
  02:26:48.385  L1362 [:Connect(]:     u159.Completed:Connect(function(p160) -- Line: 1019  -  Edit
  02:26:48.385  L1401 [:Connect(]:     TextButton.Activated:Connect(HideMany);  -  Edit
  02:26:48.385  L1590 [OnServerEvent]: local function OnServerEvent(p176) -- Line: 1201  -  Edit
  02:26:48.385  L1642 [OnServerEvent]:     -- upvalues: BuildSlices (copy), GENERAL_EVENT (copy), OnServerEvent (copy), LOCAL_PLAYER (copy)  -  Edit
  02:26:48.385  L1644 [OnServerEvent]:     GENERAL_EVENT:Connect(OnServerEvent);  -  Edit
  02:26:48.385  L1644 [:Connect(]:     GENERAL_EVENT:Connect(OnServerEvent);  -  Edit
  02:26:48.385  L1754 [:Connect(function]:     Localize.TranslatorChanged:Connect(function() -- Line: 1354  -  Edit
  02:26:48.385  L1754 [:Connect(]:     Localize.TranslatorChanged:Connect(function() -- Line: 1354  -  Edit
  02:26:48.385  L1789 [:Connect(]:     wh_hub.Activated:Connect(SpinClick);  -  Edit
  02:26:48.385  L1793 [:Connect(]:         u7.Fast.on.Activated:Connect(ToggleFast);  -  Edit
  02:26:48.385  L1794 [:Connect(]:         u7.Fast.off.Activated:Connect(ToggleFast);  -  Edit
  02:26:48.385  L1857 [:Connect(function]:                 v202.Activated:Connect(function() -- Line: 1410  -  Edit
  02:26:48.385  L1857 [:Connect(]:                 v202.Activated:Connect(function() -- Line: 1410  -  Edit
  02:26:48.385  L1898 [:Connect(function]:                     v205.Activated:Connect(function() -- Line: 1434  -  Edit
  02:26:48.385  L1898 [:Connect(]:                     v205.Activated:Connect(function() -- Line: 1434  -  Edit
  02:26:48.385  L1916 [:Connect(]:     u7.SpinButton.Activated:Connect(SpinClick);  -  Edit
  02:26:48.385  L1929 [:Connect(]:         u7.ManyButton.Activated:Connect(ManyClick);  -  Edit
  02:26:48.385  L1975 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal(PaidRandom.ATTRIBUTE):Connect(function() -- Line: 1493  -  Edit
  02:26:48.385  L1975 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal(PaidRandom.ATTRIBUTE):Connect(function() -- Line: 1493  -  Edit
  02:26:48.385  L1982 [:Connect(function]:     REPLICATED_STORAGE:GetAttributeChangedSignal("DailyTimer"):Connect(function() -- Line: 1500  -  Edit
  02:26:48.385  L1982 [:Connect(]:     REPLICATED_STORAGE:GetAttributeChangedSignal("DailyTimer"):Connect(function() -- Line: 1500  -  Edit
  02:26:48.387  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Progress.Achievements  -  Edit
  02:26:48.387  CLASS: ModuleScript  -  Edit
  02:26:48.387  L1611 [:Connect(function]:         v300.Activated:Connect(function() -- Line: 966  -  Edit
  02:26:48.387  L1611 [:Connect(]:         v300.Activated:Connect(function() -- Line: 966  -  Edit
  02:26:48.387  L1659 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 998  -  Edit
  02:26:48.387  L1659 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 998  -  Edit
  02:26:48.387  L1676 [:Connect(function]:     pg_chip.Activated:Connect(function() -- Line: 1006  -  Edit
  02:26:48.387  L1676 [:Connect(]:     pg_chip.Activated:Connect(function() -- Line: 1006  -  Edit
  02:26:48.387  L1696 [:Connect(function]:         apx_open.Activated:Connect(function() -- Line: 1017  -  Edit
  02:26:48.387  L1696 [:Connect(]:         apx_open.Activated:Connect(function() -- Line: 1017  -  Edit
  02:26:48.387  L1716 [:Connect(function]:     ach_all.btn.Activated:Connect(function() -- Line: 1036  -  Edit
  02:26:48.387  L1716 [:Connect(]:     ach_all.btn.Activated:Connect(function() -- Line: 1036  -  Edit
  02:26:48.387  L1791 [:Connect(function]:     ach_d_rw.btn.Activated:Connect(function() -- Line: 1102  -  Edit
  02:26:48.387  L1791 [:Connect(]:     ach_d_rw.btn.Activated:Connect(function() -- Line: 1102  -  Edit
  02:26:48.387  L1957 [:Connect(function]:             v344.Activated:Connect(function() -- Line: 1222  -  Edit
  02:26:48.387  L1957 [:Connect(]:             v344.Activated:Connect(function() -- Line: 1222  -  Edit
  02:26:48.389  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Progress.Titles  -  Edit
  02:26:48.389  CLASS: ModuleScript  -  Edit
  02:26:48.389  L863 [:Connect(function]:                 u124.Activated:Connect(function() -- Line: 492  -  Edit
  02:26:48.389  L863 [:Connect(]:                 u124.Activated:Connect(function() -- Line: 492  -  Edit
  02:26:48.389  L2457 [:Connect(function]:     tl_list:GetPropertyChangedSignal("CanvasPosition"):Connect(function() -- Line: 1254  -  Edit
  02:26:48.389  L2457 [:Connect(]:     tl_list:GetPropertyChangedSignal("CanvasPosition"):Connect(function() -- Line: 1254  -  Edit
  02:26:48.389  L2496 [:Connect(function]:         v355.Activated:Connect(function() -- Line: 1275  -  Edit
  02:26:48.389  L2496 [:Connect(]:         v355.Activated:Connect(function() -- Line: 1275  -  Edit
  02:26:48.389  L2540 [:Connect(function]:         tl_slot.Activated:Connect(function() -- Line: 1305  -  Edit
  02:26:48.389  L2540 [:Connect(]:         tl_slot.Activated:Connect(function() -- Line: 1305  -  Edit
  02:26:48.389  L2665 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1410  -  Edit
  02:26:48.389  L2665 [:Connect(]:         v.Activated:Connect(function() -- Line: 1410  -  Edit
  02:26:48.389  L2723 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1462  -  Edit
  02:26:48.389  L2723 [:Connect(]:         v.Activated:Connect(function() -- Line: 1462  -  Edit
  02:26:48.390  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Progress.Apex  -  Edit
  02:26:48.391  CLASS: ModuleScript  -  Edit
  02:26:48.391  L1316 [:Connect(function]:     v215.Activated:Connect(function() -- Line: 712  -  Edit
  02:26:48.391  L1316 [:Connect(]:     v215.Activated:Connect(function() -- Line: 712  -  Edit
  02:26:48.391  L1320 [:Connect(function]:     v223.Claim.Activated:Connect(function() -- Line: 715  -  Edit
  02:26:48.391  L1320 [:Connect(]:     v223.Claim.Activated:Connect(function() -- Line: 715  -  Edit
  02:26:48.391  L2141 [:Connect(function]:         v346.Activated:Connect(function() -- Line: 1234  -  Edit
  02:26:48.391  L2141 [:Connect(]:         v346.Activated:Connect(function() -- Line: 1234  -  Edit
  02:26:48.391  L2204 [:Connect(function]:         v355.Activated:Connect(function() -- Line: 1287  -  Edit
  02:26:48.391  L2204 [:Connect(]:         v355.Activated:Connect(function() -- Line: 1287  -  Edit
  02:26:48.391  L2288 [:Connect(function]:     v375.Activated:Connect(function() -- Line: 1336  -  Edit
  02:26:48.391  L2288 [:Connect(]:     v375.Activated:Connect(function() -- Line: 1336  -  Edit
  02:26:48.393  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Shared  -  Edit
  02:26:48.393  CLASS: ModuleScript  -  Edit
  02:26:48.393  L1210 [:Connect(function]:                 u165.MouseEnter:Connect(function() -- Line: 743  -  Edit
  02:26:48.393  L1210 [:Connect(]:                 u165.MouseEnter:Connect(function() -- Line: 743  -  Edit
  02:26:48.393  L1219 [:Connect(function]:                 u165.MouseLeave:Connect(function() -- Line: 750  -  Edit
  02:26:48.393  L1219 [:Connect(]:                 u165.MouseLeave:Connect(function() -- Line: 750  -  Edit
  02:26:48.393  L1226 [:Connect(function]:                     u165.Activated:Connect(function() -- Line: 756  -  Edit
  02:26:48.393  L1226 [:Connect(]:                     u165.Activated:Connect(function() -- Line: 756  -  Edit
  02:26:48.393  L1898 [:Connect(function]:                 v261[1].Activated:Connect(function() -- Line: 1206  -  Edit
  02:26:48.393  L1898 [:Connect(]:                 v261[1].Activated:Connect(function() -- Line: 1206  -  Edit
  02:26:48.393  L1911 [:Connect(function]:                 v261[2].Activated:Connect(function() -- Line: 1211  -  Edit
  02:26:48.393  L1911 [:Connect(]:                 v261[2].Activated:Connect(function() -- Line: 1211  -  Edit
  02:26:48.393  L2106 [:Connect(]:             u276.Close.Activated:Connect(u4.LeaveIfIn);  -  Edit
  02:26:48.393  L2208 [:Connect(function]:     u1:Connect(function(p286) -- Line: 1423  -  Edit
  02:26:48.393  L2208 [:Connect(]:     u1:Connect(function(p286) -- Line: 1423  -  Edit
  02:26:48.393  L2235 [:Connect(]:     REPLICATED_STORAGE:GetAttributeChangedSignal("CastleCheck"):Connect(u4.RefreshOpen);  -  Edit
  02:26:48.395  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Rooms  -  Edit
  02:26:48.395  CLASS: ModuleScript  -  Edit
  02:26:48.395  L249 [:Connect(function]:         btn.Activated:Connect(function() -- Line: 185  -  Edit
  02:26:48.395  L249 [:Connect(]:         btn.Activated:Connect(function() -- Line: 185  -  Edit
  02:26:48.395  L395 [:Connect(function]:             slot.MouseEnter:Connect(function() -- Line: 272  -  Edit
  02:26:48.395  L395 [:Connect(]:             slot.MouseEnter:Connect(function() -- Line: 272  -  Edit
  02:26:48.395  L401 [:Connect(function]:             slot.MouseLeave:Connect(function() -- Line: 277  -  Edit
  02:26:48.395  L401 [:Connect(]:             slot.MouseLeave:Connect(function() -- Line: 277  -  Edit
  02:26:48.395  L407 [:Connect(function]:             slot.Activated:Connect(function() -- Line: 282  -  Edit
  02:26:48.395  L407 [:Connect(]:             slot.Activated:Connect(function() -- Line: 282  -  Edit
  02:26:48.395  L513 [:Connect(function]:         u82.btn.Activated:Connect(function() -- Line: 418  -  Edit
  02:26:48.395  L513 [:Connect(]:         u82.btn.Activated:Connect(function() -- Line: 418  -  Edit
  02:26:48.395  L645 [:Connect(function]:         pa_foot.btn.Activated:Connect(function() -- Line: 399  -  Edit
  02:26:48.395  L645 [:Connect(]:         pa_foot.btn.Activated:Connect(function() -- Line: 399  -  Edit
  02:26:48.395  L853 [:Connect(function]:         p119.Go.Button.Activated:Connect(function() -- Line: 602  -  Edit
  02:26:48.395  L853 [:Connect(]:         p119.Go.Button.Activated:Connect(function() -- Line: 602  -  Edit
  02:26:48.395  L859 [:Connect(function]:             p119.StartHead.Equip.Activated:Connect(function() -- Line: 607  -  Edit
  02:26:48.395  L859 [:Connect(]:             p119.StartHead.Equip.Activated:Connect(function() -- Line: 607  -  Edit
  02:26:48.395  L924 [:Connect(function]:         p126.Go.Button.Activated:Connect(function() -- Line: 648  -  Edit
  02:26:48.395  L924 [:Connect(]:         p126.Go.Button.Activated:Connect(function() -- Line: 648  -  Edit
  02:26:48.395  L1005 [:Connect(function]:         p132.Go.Button.Activated:Connect(function() -- Line: 704  -  Edit
  02:26:48.395  L1005 [:Connect(]:         p132.Go.Button.Activated:Connect(function() -- Line: 704  -  Edit
  02:26:48.395  L1024 [:Connect(function]:             p132.StartHead.Weekly.Activated:Connect(function() -- Line: 710  -  Edit
  02:26:48.395  L1024 [:Connect(]:             p132.StartHead.Weekly.Activated:Connect(function() -- Line: 710  -  Edit
  02:26:48.396  L1090 [:Connect(function]:                 u145.Activated:Connect(function() -- Line: 750  -  Edit
  02:26:48.396  L1090 [:Connect(]:                 u145.Activated:Connect(function() -- Line: 750  -  Edit
  02:26:48.396  L1303 [:Connect(function]:             v171.Activated:Connect(function() -- Line: 873  -  Edit
  02:26:48.396  L1303 [:Connect(]:             v171.Activated:Connect(function() -- Line: 873  -  Edit
  02:26:48.396  L1581 [:Connect(function]:             u210.Activated:Connect(function() -- Line: 1022  -  Edit
  02:26:48.396  L1581 [:Connect(]:             u210.Activated:Connect(function() -- Line: 1022  -  Edit
  02:26:48.396  L1617 [:Connect(function]:             btn_mastery.Activated:Connect(function() -- Line: 1041  -  Edit
  02:26:48.396  L1617 [:Connect(]:             btn_mastery.Activated:Connect(function() -- Line: 1041  -  Edit
  02:26:48.396  L1842 [:Connect(function]:             u250.Activated:Connect(function() -- Line: 1163  -  Edit
  02:26:48.396  L1842 [:Connect(]:             u250.Activated:Connect(function() -- Line: 1163  -  Edit
  02:26:48.396  L1892 [:Connect(function]:             btn_upgrades.Activated:Connect(function() -- Line: 1183  -  Edit
  02:26:48.396  L1892 [:Connect(]:             btn_upgrades.Activated:Connect(function() -- Line: 1183  -  Edit
  02:26:48.396  L2066 [:Connect(function]:             p276.StartHead.Weekly.Activated:Connect(function() -- Line: 1257  -  Edit
  02:26:48.396  L2066 [:Connect(]:             p276.StartHead.Weekly.Activated:Connect(function() -- Line: 1257  -  Edit
  02:26:48.396  L2136 [:Connect(function]:                 u292.Activated:Connect(function() -- Line: 1292  -  Edit
  02:26:48.396  L2136 [:Connect(]:                 u292.Activated:Connect(function() -- Line: 1292  -  Edit
  02:26:48.396  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Pickers  -  Edit
  02:26:48.396  CLASS: ModuleScript  -  Edit
  02:26:48.396  L106 [:Connect(function]:         NUI_Search:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 106  -  Edit
  02:26:48.396  L106 [:Connect(]:         NUI_Search:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 106  -  Edit
  02:26:48.396  L138 [:Connect(function]:         v.Activated:Connect(function() -- Line: 124  -  Edit
  02:26:48.396  L138 [:Connect(]:         v.Activated:Connect(function() -- Line: 124  -  Edit
  02:26:48.396  L224 [:Connect(]:         btn.Activated:Connect(p32);  -  Edit
  02:26:48.396  L233 [:Connect(function]:             u33.Activated:Connect(function() -- Line: 194  -  Edit
  02:26:48.396  L233 [:Connect(]:             u33.Activated:Connect(function() -- Line: 194  -  Edit
  02:26:48.397  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Entries  -  Edit
  02:26:48.397  CLASS: ModuleScript  -  Edit
  02:26:48.397  L273 [:Connect(function]:         v33[1].btn.Activated:Connect(function() -- Line: 208  -  Edit
  02:26:48.397  L273 [:Connect(]:         v33[1].btn.Activated:Connect(function() -- Line: 208  -  Edit
  02:26:48.397  L279 [:Connect(function]:         v33[2].btn.Activated:Connect(function() -- Line: 211  -  Edit
  02:26:48.397  L279 [:Connect(]:         v33[2].btn.Activated:Connect(function() -- Line: 211  -  Edit
  02:26:48.397  L286 [:Connect(function]:         v33[3].btn.Activated:Connect(function() -- Line: 214  -  Edit
  02:26:48.397  L286 [:Connect(]:         v33[3].btn.Activated:Connect(function() -- Line: 214  -  Edit
  02:26:48.397  L291 [:Connect(function]:         v33[4].btn.Activated:Connect(function() -- Line: 218  -  Edit
  02:26:48.397  L291 [:Connect(]:         v33[4].btn.Activated:Connect(function() -- Line: 218  -  Edit
  02:26:48.397  L455 [:Connect(function]:             btn.Activated:Connect(function() -- Line: 320  -  Edit
  02:26:48.397  L455 [:Connect(]:             btn.Activated:Connect(function() -- Line: 320  -  Edit
  02:26:48.397  L468 [:Connect(function]:                 u55.Activated:Connect(function() -- Line: 329  -  Edit
  02:26:48.397  L468 [:Connect(]:                 u55.Activated:Connect(function() -- Line: 329  -  Edit
  02:26:48.398  L759 [:Connect(function]:                 v105.Activated:Connect(function() -- Line: 515  -  Edit
  02:26:48.398  L759 [:Connect(]:                 v105.Activated:Connect(function() -- Line: 515  -  Edit
  02:26:48.398  L1089 [:Connect(function]:         p149.Go.Button.Activated:Connect(function() -- Line: 723  -  Edit
  02:26:48.398  L1089 [:Connect(]:         p149.Go.Button.Activated:Connect(function() -- Line: 723  -  Edit
  02:26:48.398  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Rejoin  -  Edit
  02:26:48.398  CLASS: ModuleScript  -  Edit
  02:26:48.398  L283 [:Connect(]:             btn_x.Activated:Connect(Close);  -  Edit
  02:26:48.398  L543 [:Connect(function]:         Localize.TranslatorChanged:Connect(function() -- Line: 351  -  Edit
  02:26:48.398  L543 [:Connect(]:         Localize.TranslatorChanged:Connect(function() -- Line: 351  -  Edit
  02:26:48.398  L555 [:Connect(function]:         v72[1].Activated:Connect(function() -- Line: 360  -  Edit
  02:26:48.398  L555 [:Connect(]:         v72[1].Activated:Connect(function() -- Line: 360  -  Edit
  02:26:48.398  L599 [:Connect(]:         v72[2].Activated:Connect(Close);  -  Edit
  02:26:48.398  L624 [:Connect(function]:         v76.Activated:Connect(function() -- Line: 377  -  Edit
  02:26:48.398  L624 [:Connect(]:         v76.Activated:Connect(function() -- Line: 377  -  Edit
  02:26:48.398  L877 [:Connect(function]:             btn.Activated:Connect(function() -- Line: 487  -  Edit
  02:26:48.398  L877 [:Connect(]:             btn.Activated:Connect(function() -- Line: 487  -  Edit
  02:26:48.398  L989 [:Connect(function]:                 u114.Activated:Connect(function() -- Line: 542  -  Edit
  02:26:48.398  L989 [:Connect(]:                 u114.Activated:Connect(function() -- Line: 542  -  Edit
  02:26:48.399  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Teleport  -  Edit
  02:26:48.399  CLASS: ModuleScript  -  Edit
  02:26:48.399  L354 [:Connect(function]:     LOCAL_PLAYER:GetAttributeChangedSignal("Teleporting"):Connect(function() -- Line: 311  -  Edit
  02:26:48.399  L354 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("Teleporting"):Connect(function() -- Line: 311  -  Edit
  02:26:48.399  L362 [:Connect(function]:     u1:Connect(function(p39) -- Line: 317  -  Edit
  02:26:48.399  L362 [:Connect(]:     u1:Connect(function(p39) -- Line: 317  -  Edit
  02:26:48.400  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.Cards  -  Edit
  02:26:48.400  CLASS: ModuleScript  -  Edit
  02:26:48.400  L435 [:Connect(function]:             u65.InputEnded:Connect(function(p66) -- Line: 380  -  Edit
  02:26:48.400  L435 [:Connect(]:             u65.InputEnded:Connect(function(p66) -- Line: 380  -  Edit
  02:26:48.400  L458 [:Connect(function]:             btn.Activated:Connect(function() -- Line: 397  -  Edit
  02:26:48.400  L458 [:Connect(]:             btn.Activated:Connect(function() -- Line: 397  -  Edit
  02:26:48.400  L1198 [:Connect(function]:         Reroll.Activated:Connect(function() -- Line: 888  -  Edit
  02:26:48.400  L1198 [:Connect(]:         Reroll.Activated:Connect(function() -- Line: 888  -  Edit
  02:26:48.400  L1300 [:Connect(function]:             btn.Activated:Connect(function() -- Line: 958  -  Edit
  02:26:48.400  L1300 [:Connect(]:             btn.Activated:Connect(function() -- Line: 958  -  Edit
  02:26:48.400  L2361 [:Connect(]:         GuiService:GetPropertyChangedSignal("SelectedObject"):Connect(RefreshGauntletFocus);  -  Edit
  02:26:48.400  L2362 [:Connect(]:         UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(RefreshGauntletFocus);  -  Edit
  02:26:48.400  L2363 [:Connect(function]:         u1:Connect(function(p276) -- Line: 1609  -  Edit
  02:26:48.401  L2363 [:Connect(]:         u1:Connect(function(p276) -- Line: 1609  -  Edit
  02:26:48.401  L2381 [:Connect(function]:         u2:Connect(function(p278) -- Line: 1618  -  Edit
  02:26:48.401  L2381 [:Connect(]:         u2:Connect(function(p278) -- Line: 1618  -  Edit
  02:26:48.401  L2390 [:Connect(function]:         u3:Connect(function(p279) -- Line: 1626  -  Edit
  02:26:48.401  L2390 [:Connect(]:         u3:Connect(function(p279) -- Line: 1626  -  Edit
  02:26:48.401  L2408 [:Connect(function]:         REPLICATED_STORAGE:GetAttributeChangedSignal("InGauntlet"):Connect(function() -- Line: 1635  -  Edit
  02:26:48.401  L2408 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal("InGauntlet"):Connect(function() -- Line: 1635  -  Edit
  02:26:48.401  L2412 [:Connect(function]:         REPLICATED_STORAGE:GetAttributeChangedSignal("TimeTrialDifficulty"):Connect(function() -- Line: 1641  -  Edit
  02:26:48.401  L2412 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal("TimeTrialDifficulty"):Connect(function() -- Line: 1641  -  Edit
  02:26:48.401  L2488 [:Connect(function]:             btn.Activated:Connect(function() -- Line: 1700  -  Edit
  02:26:48.401  L2488 [:Connect(]:             btn.Activated:Connect(function() -- Line: 1700  -  Edit
  02:26:48.401  L2504 [:Connect(function]:         p285.Closed:Connect(function() -- Line: 1705  -  Edit
  02:26:48.401  L2504 [:Connect(]:         p285.Closed:Connect(function() -- Line: 1705  -  Edit
  02:26:48.401  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Party.HeavenlyParty  -  Edit
  02:26:48.401  CLASS: ModuleScript  -  Edit
  02:26:48.401  L52 [:Connect(]:     REPLICATED_STORAGE:GetAttributeChangedSignal("HeavenPartyEnabled"):Connect(u4.RefreshOpen);  -  Edit
  02:26:48.401  L143 [:Connect(function]:             u25.Activated:Connect(function() -- Line: 71  -  Edit
  02:26:48.401  L143 [:Connect(]:             u25.Activated:Connect(function() -- Line: 71  -  Edit
  02:26:48.402  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Codes.Packs  -  Edit
  02:26:48.402  CLASS: ModuleScript  -  Edit
  02:26:48.402  L477 [:Connect(function]:                 v64.price_btn.Activated:Connect(function() -- Line: 340  -  Edit
  02:26:48.402  L477 [:Connect(]:                 v64.price_btn.Activated:Connect(function() -- Line: 340  -  Edit
  02:26:48.402  L550 [:Connect(function]:     u68.Buy.Activated:Connect(function() -- Line: 398  -  Edit
  02:26:48.402  L550 [:Connect(]:     u68.Buy.Activated:Connect(function() -- Line: 398  -  Edit
  02:26:48.402  L585 [:Connect(function]:         u73.Buy.Activated:Connect(function() -- Line: 429  -  Edit
  02:26:48.402  L585 [:Connect(]:         u73.Buy.Activated:Connect(function() -- Line: 429  -  Edit
  02:26:48.402  L700 [:Connect(function]:     Common.LOCAL_PLAYER:GetAttributeChangedSignal("SavePetRoom"):Connect(function() -- Line: 530  -  Edit
  02:26:48.402  L700 [:Connect(]:     Common.LOCAL_PLAYER:GetAttributeChangedSignal("SavePetRoom"):Connect(function() -- Line: 530  -  Edit
  02:26:48.402  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Codes.Bundles  -  Edit
  02:26:48.402  CLASS: ModuleScript  -  Edit
  02:26:48.402  L140 [:Connect(function]:             u23.price_row.price_btn.Activated:Connect(function() -- Line: 142  -  Edit
  02:26:48.402  L140 [:Connect(]:             u23.price_row.price_btn.Activated:Connect(function() -- Line: 142  -  Edit
  02:26:48.402  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Codes.Codes  -  Edit
  02:26:48.402  CLASS: ModuleScript  -  Edit
  02:26:48.402  L489 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 343  -  Edit
  02:26:48.402  L489 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 343  -  Edit
  02:26:48.403  L495 [:Connect(function]:     TextBox.FocusLost:Connect(function(p57) -- Line: 348  -  Edit
  02:26:48.403  L495 [:Connect(]:     TextBox.FocusLost:Connect(function(p57) -- Line: 348  -  Edit
  02:26:48.403  L502 [:Connect(function]:     sxt_field.btn.Activated:Connect(function() -- Line: 354  -  Edit
  02:26:48.403  L502 [:Connect(]:     sxt_field.btn.Activated:Connect(function() -- Line: 354  -  Edit
  02:26:48.403  L513 [:Connect(]:         sxt_code_head.Activated:Connect(RedeemAll);  -  Edit
  02:26:48.403  L618 [:Connect(function]:         btn.Activated:Connect(function() -- Line: 420  -  Edit
  02:26:48.403  L618 [:Connect(]:         btn.Activated:Connect(function() -- Line: 420  -  Edit
  02:26:48.403  L660 [:Connect(]:     u1:Connect(OnWarn);  -  Edit
  02:26:48.403  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Codes.Skins  -  Edit
  02:26:48.403  CLASS: ModuleScript  -  Edit
  02:26:48.403  L503 [:Connect(function]:                 v79.price_btn.Activated:Connect(function() -- Line: 393  -  Edit
  02:26:48.403  L503 [:Connect(]:                 v79.price_btn.Activated:Connect(function() -- Line: 393  -  Edit
  02:26:48.403  L563 [:Connect(function]:         ImageButton.Activated:Connect(function() -- Line: 442  -  Edit
  02:26:48.403  L563 [:Connect(]:         ImageButton.Activated:Connect(function() -- Line: 442  -  Edit
  02:26:48.403  L611 [:Connect(function]:     u83.Buy.Activated:Connect(function() -- Line: 482  -  Edit
  02:26:48.403  L611 [:Connect(]:     u83.Buy.Activated:Connect(function() -- Line: 482  -  Edit
  02:26:48.403  L647 [:Connect(function]:         u89.Buy.Activated:Connect(function() -- Line: 514  -  Edit
  02:26:48.403  L647 [:Connect(]:         u89.Buy.Activated:Connect(function() -- Line: 514  -  Edit
  02:26:48.404  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Gacha.Shared  -  Edit
  02:26:48.404  CLASS: ModuleScript  -  Edit
  02:26:48.404  L346 [:Connect(function]:             v57.Activated:Connect(function() -- Line: 273  -  Edit
  02:26:48.404  L346 [:Connect(]:             v57.Activated:Connect(function() -- Line: 273  -  Edit
  02:26:48.404  L651 [:Connect(function]:     v101.Activated:Connect(function() -- Line: 503  -  Edit
  02:26:48.404  L651 [:Connect(]:     v101.Activated:Connect(function() -- Line: 503  -  Edit
  02:26:48.404  L852 [:Connect(function]:         u136.Activated:Connect(function() -- Line: 694  -  Edit
  02:26:48.404  L852 [:Connect(]:         u136.Activated:Connect(function() -- Line: 694  -  Edit
  02:26:48.404  L865 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 703  -  Edit
  02:26:48.404  L865 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 703  -  Edit
  02:26:48.404  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Gacha.Machine  -  Edit
  02:26:48.404  CLASS: ModuleScript  -  Edit
  02:26:48.404  L578 [:Connect(function]:     v75.Completed:Connect(function() -- Line: 402  -  Edit
  02:26:48.404  L578 [:Connect(]:     v75.Completed:Connect(function() -- Line: 402  -  Edit
  02:26:48.404  L780 [:Connect(]:     u2.RollButton.Activated:Connect(Roll);  -  Edit
  02:26:48.405  L781 [:Connect(]:     u2.AutoButton.Activated:Connect(ToggleAuto);  -  Edit
  02:26:48.405  L784 [:Connect(]:         u2.X10Button.Activated:Connect(Roll10);  -  Edit
  02:26:48.405  L787 [:Connect(function]:     GENERAL_EVENT:Connect(function(p94) -- Line: 574  -  Edit
  02:26:48.405  L787 [:Connect(]:     GENERAL_EVENT:Connect(function(p94) -- Line: 574  -  Edit
  02:26:48.405  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Gacha.Exchange  -  Edit
  02:26:48.405  CLASS: ModuleScript  -  Edit
  02:26:48.405  L195 [:Connect(function]:             v.Activated:Connect(function() -- Line: 151  -  Edit
  02:26:48.405  L195 [:Connect(]:             v.Activated:Connect(function() -- Line: 151  -  Edit
  02:26:48.405  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Gacha.Hub  -  Edit
  02:26:48.405  CLASS: ModuleScript  -  Edit
  02:26:48.405  L280 [:Connect(function]:             Kit.Hit(u36, 20).Activated:Connect(function() -- Line: 189  -  Edit
  02:26:48.405  L280 [:Connect(]:             Kit.Hit(u36, 20).Activated:Connect(function() -- Line: 189  -  Edit
  02:26:48.406  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrader.Shared  -  Edit
  02:26:48.406  CLASS: ModuleScript  -  Edit
  02:26:48.406  L657 [:Connect(function]:     v95.Upgrade.Activated:Connect(function() -- Line: 542  -  Edit
  02:26:48.406  L657 [:Connect(]:     v95.Upgrade.Activated:Connect(function() -- Line: 542  -  Edit
  02:26:48.406  L666 [:Connect(function]:     v95.Exchange.Activated:Connect(function() -- Line: 547  -  Edit
  02:26:48.406  L666 [:Connect(]:     v95.Exchange.Activated:Connect(function() -- Line: 547  -  Edit
  02:26:48.406  L675 [:Connect(function]:     v99.Activated:Connect(function() -- Line: 552  -  Edit
  02:26:48.406  L675 [:Connect(]:     v99.Activated:Connect(function() -- Line: 552  -  Edit
  02:26:48.406  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrader.Machine  -  Edit
  02:26:48.406  CLASS: ModuleScript  -  Edit
  02:26:48.406  L563 [:Connect(function]:         u64.Activated:Connect(function() -- Line: 382  -  Edit
  02:26:48.406  L563 [:Connect(]:         u64.Activated:Connect(function() -- Line: 382  -  Edit
  02:26:48.406  L663 [:Connect(]:     u2.Craft.Activated:Connect(Craft);  -  Edit
  02:26:48.406  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrader.Exchange  -  Edit
  02:26:48.406  CLASS: ModuleScript  -  Edit
  02:26:48.406  L252 [:Connect(function]:             v.Activated:Connect(function() -- Line: 181  -  Edit
  02:26:48.406  L252 [:Connect(]:             v.Activated:Connect(function() -- Line: 181  -  Edit
  02:26:48.407  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Upgrader.Hub  -  Edit
  02:26:48.407  CLASS: ModuleScript  -  Edit
  02:26:48.407  L87 [:Connect(]:     v20.Activated:Connect(p18);  -  Edit
  02:26:48.407  L141 [:Connect(]:     TextButton.Activated:Connect(HideSheet);  -  Edit
  02:26:48.407  L519 [:Connect(function]:         Kit.Hit(u63, 10).Activated:Connect(function() -- Line: 418  -  Edit
  02:26:48.407  L519 [:Connect(]:         Kit.Hit(u63, 10).Activated:Connect(function() -- Line: 418  -  Edit
  02:26:48.407  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Logs  -  Edit
  02:26:48.407  CLASS: ModuleScript  -  Edit
  02:26:48.407  L332 [:Connect(]:     u48.Activated:Connect(Pick);  -  Edit
  02:26:48.407  L336 [:Connect(]:             descendant.Activated:Connect(Pick);  -  Edit
  02:26:48.407  L660 [:Connect(function]:         Kit.Hit(u77, u77.ZIndex + 2).Activated:Connect(function() -- Line: 461  -  Edit
  02:26:48.407  L660 [:Connect(]:         Kit.Hit(u77, u77.ZIndex + 2).Activated:Connect(function() -- Line: 461  -  Edit
  02:26:48.407  L1036 [:Connect(function]:         REPLICATED_STORAGE:GetAttributeChangedSignal("ServerTime"):Connect(function() -- Line: 677  -  Edit
  02:26:48.408  L1036 [:Connect(]:         REPLICATED_STORAGE:GetAttributeChangedSignal("ServerTime"):Connect(function() -- Line: 677  -  Edit
  02:26:48.408  L1139 [:Connect(]:     u1:Connect(OnWarn);  -  Edit
  02:26:48.408  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Expeditions.Pick  -  Edit
  02:26:48.408  CLASS: ModuleScript  -  Edit
  02:26:48.408  L66 [:Connect(function]:         v12.Activated:Connect(function() -- Line: 63  -  Edit
  02:26:48.408  L66 [:Connect(]:         v12.Activated:Connect(function() -- Line: 63  -  Edit
  02:26:48.408  L174 [:Connect(function]:             u23.Activated:Connect(function() -- Line: 140  -  Edit
  02:26:48.408  L174 [:Connect(]:             u23.Activated:Connect(function() -- Line: 140  -  Edit
  02:26:48.408  L189 [:Connect(function]:                 slot.Activated:Connect(function() -- Line: 145  -  Edit
  02:26:48.408  L189 [:Connect(]:                 slot.Activated:Connect(function() -- Line: 145  -  Edit
  02:26:48.409  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Expeditions.View  -  Edit
  02:26:48.409  CLASS: ModuleScript  -  Edit
  02:26:48.409  L123 [:Connect(function]:             Ui.ClaimAll.Activated:Connect(function() -- Line: 115  -  Edit
  02:26:48.409  L123 [:Connect(]:             Ui.ClaimAll.Activated:Connect(function() -- Line: 115  -  Edit
  02:26:48.409  L410 [:Connect(function]:         Ui.AutoPick.Activated:Connect(function() -- Line: 324  -  Edit
  02:26:48.409  L410 [:Connect(]:         Ui.AutoPick.Activated:Connect(function() -- Line: 324  -  Edit
  02:26:48.409  L414 [:Connect(function]:         Ui.Start.Activated:Connect(function() -- Line: 327  -  Edit
  02:26:48.409  L414 [:Connect(]:         Ui.Start.Activated:Connect(function() -- Line: 327  -  Edit
  02:26:48.409  L421 [:Connect(function]:         Ui.ClaimBtn.Activated:Connect(function() -- Line: 333  -  Edit
  02:26:48.409  L421 [:Connect(]:         Ui.ClaimBtn.Activated:Connect(function() -- Line: 333  -  Edit
  02:26:48.409  L443 [:Connect(function]:                 Ui.Cancel.Activated:Connect(function() -- Line: 346  -  Edit
  02:26:48.409  L443 [:Connect(]:                 Ui.Cancel.Activated:Connect(function() -- Line: 346  -  Edit
  02:26:48.409  L450 [:Connect(function]:                 Ui.Skip.Activated:Connect(function() -- Line: 351  -  Edit
  02:26:48.409  L450 [:Connect(]:                 Ui.Skip.Activated:Connect(function() -- Line: 351  -  Edit
  02:26:48.409  L644 [:Connect(]:         u87.Activated:Connect(Tap);  -  Edit
  02:26:48.409  L648 [:Connect(]:             slot.Activated:Connect(Tap);  -  Edit
  02:26:48.409  L1046 [:Connect(]:             descendant.Activated:Connect(v150);  -  Edit
  02:26:48.410  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Expeditions.Claim  -  Edit
  02:26:48.410  CLASS: ModuleScript  -  Edit
  02:26:48.410  L48 [:Connect(function]:         v5.Button.Activated:Connect(function() -- Line: 51  -  Edit
  02:26:48.410  L48 [:Connect(]:         v5.Button.Activated:Connect(function() -- Line: 51  -  Edit
  02:26:48.411  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Recipes  -  Edit
  02:26:48.411  CLASS: ModuleScript  -  Edit
  02:26:48.411  L744 [:Connect(]:     u97.Activated:Connect(Pick);  -  Edit
  02:26:48.411  L748 [:Connect(]:             descendant.Activated:Connect(Pick);  -  Edit
  02:26:48.411  L1978 [:Connect(function]:             v.Activated:Connect(function() -- Line: 1199  -  Edit
  02:26:48.411  L1978 [:Connect(]:             v.Activated:Connect(function() -- Line: 1199  -  Edit
  02:26:48.411  L2128 [:Connect(function]:     v262.Activated:Connect(function() -- Line: 1326  -  Edit
  02:26:48.411  L2128 [:Connect(]:     v262.Activated:Connect(function() -- Line: 1326  -  Edit
  02:26:48.411  L2132 [:Connect(function]:     v263.Activated:Connect(function() -- Line: 1329  -  Edit
  02:26:48.411  L2132 [:Connect(]:     v263.Activated:Connect(function() -- Line: 1329  -  Edit
  02:26:48.412  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ItemShop  -  Edit
  02:26:48.412  CLASS: ModuleScript  -  Edit
  02:26:48.412  L199 [:Connect(function]:             u19.Activated:Connect(function() -- Line: 180  -  Edit
  02:26:48.412  L199 [:Connect(]:             u19.Activated:Connect(function() -- Line: 180  -  Edit
  02:26:48.412  L521 [:Connect(function]:     v67.Activated:Connect(function() -- Line: 388  -  Edit
  02:26:48.412  L521 [:Connect(]:     v67.Activated:Connect(function() -- Line: 388  -  Edit
  02:26:48.412  L1143 [:Connect(function]:         v.Activated:Connect(function() -- Line: 775  -  Edit
  02:26:48.412  L1143 [:Connect(]:         v.Activated:Connect(function() -- Line: 775  -  Edit
  02:26:48.412  L1198 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(OnQuery);  -  Edit
  02:26:48.412  L1199 [:Connect(]:     TextBox.FocusLost:Connect(OnQuery);  -  Edit
  02:26:48.412  L1200 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 826  -  Edit
  02:26:48.412  L1200 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 826  -  Edit
  02:26:48.412  L1240 [:Connect(function]:     Kit.Hit(u2.Sort, u2.SortText.ZIndex + 2).Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.412  L1240 [:Connect(]:     Kit.Hit(u2.Sort, u2.SortText.ZIndex + 2).Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.412  L1265 [:Connect(function]:             v.Activated:Connect(function() -- Line: 875  -  Edit
  02:26:48.412  L1265 [:Connect(]:             v.Activated:Connect(function() -- Line: 875  -  Edit
  02:26:48.413  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ItemShop.Panel  -  Edit
  02:26:48.413  CLASS: ModuleScript  -  Edit
  02:26:48.413  L881 [:Connect(]:     u3.AmountStep.Activated:Connect(u118.OnAmount);  -  Edit
  02:26:48.413  L882 [:Connect(]:     u3.RankStep.Activated:Connect(u118.OnRank);  -  Edit
  02:26:48.413  L891 [:Connect(]:     u3.Buy.Activated:Connect(u118.OnBuy);  -  Edit
  02:26:48.413  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.ItemShop.Sheet  -  Edit
  02:26:48.413  CLASS: ModuleScript  -  Edit
  02:26:48.413  L191 [:Connect(function]:         u23.price_btn.Activated:Connect(function() -- Line: 139  -  Edit
  02:26:48.413  L191 [:Connect(]:         u23.price_btn.Activated:Connect(function() -- Line: 139  -  Edit
  02:26:48.413  L211 [:Connect(]:     footer.btn.Activated:Connect(u1.Close);  -  Edit
  02:26:48.413  L215 [:Connect(]:         Kit.Veil(nsh_sheet_dim, nsh_sheet_dim.ZIndex + 1).Activated:Connect(u1.Close);  -  Edit
  02:26:48.413  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Gifts  -  Edit
  02:26:48.413  CLASS: ModuleScript  -  Edit
  02:26:48.413  L339 [:Connect(function]:         v.Activated:Connect(function() -- Line: 274  -  Edit
  02:26:48.413  L339 [:Connect(]:         v.Activated:Connect(function() -- Line: 274  -  Edit
  02:26:48.413  L357 [:Connect(function]:     u3.ClaimAll.Activated:Connect(function() -- Line: 291  -  Edit
  02:26:48.413  L357 [:Connect(]:     u3.ClaimAll.Activated:Connect(function() -- Line: 291  -  Edit
  02:26:48.413  L380 [:Connect(function]:         u55.btn.Activated:Connect(function() -- Line: 310  -  Edit
  02:26:48.413  L380 [:Connect(]:         u55.btn.Activated:Connect(function() -- Line: 310  -  Edit
  02:26:48.414  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Donations  -  Edit
  02:26:48.414  CLASS: ModuleScript  -  Edit
  02:26:48.414  L102 [:Connect(function]:     MarketplaceService.PromptProductPurchaseFinished:Connect(function(p21, p22, p23) -- Line: 105  -  Edit
  02:26:48.414  L102 [:Connect(]:     MarketplaceService.PromptProductPurchaseFinished:Connect(function(p21, p22, p23) -- Line: 105  -  Edit
  02:26:48.414  L138 [:Connect(function]:                 price_btn.Activated:Connect(function() -- Line: 136  -  Edit
  02:26:48.414  L138 [:Connect(]:                 price_btn.Activated:Connect(function() -- Line: 136  -  Edit
  02:26:48.414  L332 [:Connect(]:     l_workspace.ChildAdded:Connect(Changed);  -  Edit
  02:26:48.414  L333 [:Connect(]:     l_workspace.ChildRemoved:Connect(Changed);  -  Edit
  02:26:48.414  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Index.Shared  -  Edit
  02:26:48.414  CLASS: ModuleScript  -  Edit
  02:26:48.414  L833 [:Connect(function]:                 u85 = child:GetAttributeChangedSignal("Dead"):Connect(function() -- Line: 509  -  Edit
  02:26:48.414  L833 [:Connect(]:                 u85 = child:GetAttributeChangedSignal("Dead"):Connect(function() -- Line: 509  -  Edit
  02:26:48.414  L851 [:Connect(function]:                 u86 = child.AncestryChanged:Connect(function() -- Line: 512  -  Edit
  02:26:48.414  L851 [:Connect(]:                 u86 = child.AncestryChanged:Connect(function() -- Line: 512  -  Edit
  02:26:48.415  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Index.Panel  -  Edit
  02:26:48.415  CLASS: ModuleScript  -  Edit
  02:26:48.415  L224 [:Connect(function]:         u22.LockBtn.Activated:Connect(function() -- Line: 189  -  Edit
  02:26:48.415  L224 [:Connect(]:         u22.LockBtn.Activated:Connect(function() -- Line: 189  -  Edit
  02:26:48.415  L233 [:Connect(function]:         u22.DestroyBtn.Activated:Connect(function() -- Line: 196  -  Edit
  02:26:48.415  L233 [:Connect(]:         u22.DestroyBtn.Activated:Connect(function() -- Line: 196  -  Edit
  02:26:48.415  L242 [:Connect(function]:         u22.CloseBtn.Activated:Connect(function() -- Line: 203  -  Edit
  02:26:48.415  L242 [:Connect(]:         u22.CloseBtn.Activated:Connect(function() -- Line: 203  -  Edit
  02:26:48.415  L359 [:Connect(function]:         NUI_Input.FocusLost:Connect(function() -- Line: 297  -  Edit
  02:26:48.415  L359 [:Connect(]:         NUI_Input.FocusLost:Connect(function() -- Line: 297  -  Edit
  02:26:48.415  L385 [:Connect(function]:         v56[1].Activated:Connect(function() -- Line: 317  -  Edit
  02:26:48.415  L385 [:Connect(]:         v56[1].Activated:Connect(function() -- Line: 317  -  Edit
  02:26:48.415  L392 [:Connect(function]:         v56[2].Activated:Connect(function() -- Line: 322  -  Edit
  02:26:48.415  L392 [:Connect(]:         v56[2].Activated:Connect(function() -- Line: 322  -  Edit
  02:26:48.415  L489 [:Connect(function]:             v68.Activated:Connect(function() -- Line: 385  -  Edit
  02:26:48.415  L489 [:Connect(]:             v68.Activated:Connect(function() -- Line: 385  -  Edit
  02:26:48.416  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Index.Tab  -  Edit
  02:26:48.416  CLASS: ModuleScript  -  Edit
  02:26:48.416  L185 [:Connect(function]:             u27.Activated:Connect(function() -- Line: 171  -  Edit
  02:26:48.416  L185 [:Connect(]:             u27.Activated:Connect(function() -- Line: 171  -  Edit
  02:26:48.416  L189 [:Connect(function]:             u27.MouseEnter:Connect(function() -- Line: 175  -  Edit
  02:26:48.416  L189 [:Connect(]:             u27.MouseEnter:Connect(function() -- Line: 175  -  Edit
  02:26:48.416  L198 [:Connect(function]:             u27.MouseLeave:Connect(function() -- Line: 182  -  Edit
  02:26:48.416  L198 [:Connect(]:             u27.MouseLeave:Connect(function() -- Line: 182  -  Edit
  02:26:48.416  L499 [:Connect(function]:             v64.Activated:Connect(function() -- Line: 435  -  Edit
  02:26:48.416  L499 [:Connect(]:             v64.Activated:Connect(function() -- Line: 435  -  Edit
  02:26:48.416  L802 [:Connect(function]:             u4.TrackBtn.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.416  L802 [:Connect(]:             u4.TrackBtn.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.416  L806 [:Connect(function]:             u4.LockBtn.Activated:Connect(function() -- Line: 606  -  Edit
  02:26:48.416  L806 [:Connect(]:             u4.LockBtn.Activated:Connect(function() -- Line: 606  -  Edit
  02:26:48.416  L810 [:Connect(function]:             u4.DestroyBtn.Activated:Connect(function() -- Line: 609  -  Edit
  02:26:48.416  L810 [:Connect(]:             u4.DestroyBtn.Activated:Connect(function() -- Line: 609  -  Edit
  02:26:48.417  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Index.Worlds  -  Edit
  02:26:48.417  CLASS: ModuleScript  -  Edit
  02:26:48.417  L354 [:Connect(function]:         u47.Activated:Connect(function() -- Line: 284  -  Edit
  02:26:48.417  L354 [:Connect(]:         u47.Activated:Connect(function() -- Line: 284  -  Edit
  02:26:48.417  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Teleports  -  Edit
  02:26:48.417  CLASS: ModuleScript  -  Edit
  02:26:48.417  L15 [:Connect(function]:     v5[1].Activated:Connect(function() -- Line: 31  -  Edit
  02:26:48.417  L15 [:Connect(]:     v5[1].Activated:Connect(function() -- Line: 31  -  Edit
  02:26:48.417  L19 [:Connect(function]:     v5[2].Activated:Connect(function() -- Line: 34  -  Edit
  02:26:48.417  L19 [:Connect(]:     v5[2].Activated:Connect(function() -- Line: 34  -  Edit
  02:26:48.418  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Talents  -  Edit
  02:26:48.418  CLASS: ModuleScript  -  Edit
  02:26:48.418  L1858 [:Connect(function]:     TextButton.Activated:Connect(function() -- Line: 1145  -  Edit
  02:26:48.418  L1858 [:Connect(]:     TextButton.Activated:Connect(function() -- Line: 1145  -  Edit
  02:26:48.418  L1868 [:Connect(]:         u238:GetPropertyChangedSignal(v):Connect(Update);  -  Edit
  02:26:48.418  L1899 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1171  -  Edit
  02:26:48.418  L1899 [:Connect(]:         v.Activated:Connect(function() -- Line: 1171  -  Edit
  02:26:48.418  L1930 [:Connect(]:     Kit.Hit(tal_pass, 5).Activated:Connect(BuyPass);  -  Edit
  02:26:48.418  L1954 [:Connect(function]:         tal_ph_name.Focused:Connect(function() -- Line: 1207  -  Edit
  02:26:48.418  L1954 [:Connect(]:         tal_ph_name.Focused:Connect(function() -- Line: 1207  -  Edit
  02:26:48.418  L1965 [:Connect(function]:         tal_ph_name:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1210  -  Edit
  02:26:48.418  L1965 [:Connect(]:         tal_ph_name:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 1210  -  Edit
  02:26:48.418  L1973 [:Connect(function]:         tal_ph_name.FocusLost:Connect(function() -- Line: 1215  -  Edit
  02:26:48.418  L1973 [:Connect(]:         tal_ph_name.FocusLost:Connect(function() -- Line: 1215  -  Edit
  02:26:48.418  L1981 [:Connect(function]:             tal_ph_pen.Activated:Connect(function() -- Line: 1221  -  Edit
  02:26:48.418  L1981 [:Connect(]:             tal_ph_pen.Activated:Connect(function() -- Line: 1221  -  Edit
  02:26:48.418  L1989 [:Connect(]:     tal_reset_box.btn.Activated:Connect(Reset);  -  Edit
  02:26:48.418  L2131 [:Connect(function]:             v.Activated:Connect(function() -- Line: 1325  -  Edit
  02:26:48.418  L2131 [:Connect(]:             v.Activated:Connect(function() -- Line: 1325  -  Edit
  02:26:48.418  L2217 [:Connect(function]:         v.Activated:Connect(function() -- Line: 1362  -  Edit
  02:26:48.418  L2217 [:Connect(]:         v.Activated:Connect(function() -- Line: 1362  -  Edit
  02:26:48.418  L2259 [:Connect(]:     v284[1].Activated:Connect(Learn);  -  Edit
  02:26:48.418  L2260 [:Connect(function]:     v284[2].Activated:Connect(function() -- Line: 1374  -  Edit
  02:26:48.418  L2260 [:Connect(]:     v284[2].Activated:Connect(function() -- Line: 1374  -  Edit
  02:26:48.418  L2366 [:Connect(function]:         Level.Activated:Connect(function() -- Line: 1442  -  Edit
  02:26:48.419  L2366 [:Connect(]:         Level.Activated:Connect(function() -- Line: 1442  -  Edit
  02:26:48.419  L2375 [:Connect(function]:         Stats.Activated:Connect(function() -- Line: 1449  -  Edit
  02:26:48.419  L2375 [:Connect(]:         Stats.Activated:Connect(function() -- Line: 1449  -  Edit
  02:26:48.419  L2387 [:Connect(function]:         Profile.Activated:Connect(function() -- Line: 1457  -  Edit
  02:26:48.419  L2387 [:Connect(]:         Profile.Activated:Connect(function() -- Line: 1457  -  Edit
  02:26:48.419  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Admin  -  Edit
  02:26:48.419  CLASS: ModuleScript  -  Edit
  02:26:48.419  L720 [:Connect(]:     u1:Connect(OnServer);  -  Edit
  02:26:48.419  L721 [:Connect(function]:     UserInputService.InputBegan:Connect(function(p78, p79) -- Line: 480  -  Edit
  02:26:48.419  L721 [:Connect(]:     UserInputService.InputBegan:Connect(function(p78, p79) -- Line: 480  -  Edit
  02:26:48.419  L727 [:Connect(]:     LOCAL_PLAYER:GetAttributeChangedSignal("GroupRank"):Connect(Greet);  -  Edit
  02:26:48.419  L729 [:Connect(function]:     Players.PlayerRemoving:Connect(function(p80) -- Line: 488  -  Edit
  02:26:48.419  L729 [:Connect(]:     Players.PlayerRemoving:Connect(function(p80) -- Line: 488  -  Edit
  02:26:48.419  L768 [:Connect(function]:     ad_target.ad_me.Activated:Connect(function() -- Line: 517  -  Edit
  02:26:48.419  L768 [:Connect(]:     ad_target.ad_me.Activated:Connect(function() -- Line: 517  -  Edit
  02:26:48.419  L777 [:Connect(function]:     ad_target.ad_pick.Activated:Connect(function() -- Line: 520  -  Edit
  02:26:48.419  L777 [:Connect(]:     ad_target.ad_pick.Activated:Connect(function() -- Line: 520  -  Edit
  02:26:48.419  L813 [:Connect(function]:         u84.Activated:Connect(function() -- Line: 550  -  Edit
  02:26:48.419  L813 [:Connect(]:         u84.Activated:Connect(function() -- Line: 550  -  Edit
  02:26:48.419  L828 [:Connect(]:     u3.Run.Activated:Connect(Run);  -  Edit
  02:26:48.419  L872 [:Connect(function]:         v89.Activated:Connect(function() -- Line: 595  -  Edit
  02:26:48.419  L872 [:Connect(]:         v89.Activated:Connect(function() -- Line: 595  -  Edit
  02:26:48.420  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Admin.Form  -  Edit
  02:26:48.420  CLASS: ModuleScript  -  Edit
  02:26:48.420  L252 [:Connect(function]:     se_toggle.Activated:Connect(function() -- Line: 176  -  Edit
  02:26:48.420  L252 [:Connect(]:     se_toggle.Activated:Connect(function() -- Line: 176  -  Edit
  02:26:48.420  L287 [:Connect(function]:         u51:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 208  -  Edit
  02:26:48.420  L287 [:Connect(]:         u51:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 208  -  Edit
  02:26:48.420  L334 [:Connect(function]:         u53.FocusLost:Connect(function() -- Line: 238  -  Edit
  02:26:48.420  L334 [:Connect(]:         u53.FocusLost:Connect(function() -- Line: 238  -  Edit
  02:26:48.420  L373 [:Connect(function]:         u47[1].Activated:Connect(function() -- Line: 261  -  Edit
  02:26:48.420  L373 [:Connect(]:         u47[1].Activated:Connect(function() -- Line: 261  -  Edit
  02:26:48.420  L377 [:Connect(function]:         u47[2].Activated:Connect(function() -- Line: 264  -  Edit
  02:26:48.420  L377 [:Connect(]:         u47[2].Activated:Connect(function() -- Line: 264  -  Edit
  02:26:48.420  L440 [:Connect(function]:         u47[1].Activated:Connect(function() -- Line: 297  -  Edit
  02:26:48.420  L440 [:Connect(]:         u47[1].Activated:Connect(function() -- Line: 297  -  Edit
  02:26:48.420  L460 [:Connect(function]:         u47[2].Activated:Connect(function() -- Line: 300  -  Edit
  02:26:48.420  L460 [:Connect(]:         u47[2].Activated:Connect(function() -- Line: 300  -  Edit
  02:26:48.420  L484 [:Connect(function]:             v76.Activated:Connect(function() -- Line: 306  -  Edit
  02:26:48.420  L484 [:Connect(]:             v76.Activated:Connect(function() -- Line: 306  -  Edit
  02:26:48.420  L560 [:Connect(]:     u47[2].Activated:Connect(Open);  -  Edit
  02:26:48.420  L563 [:Connect(]:     v84.Activated:Connect(Open);  -  Edit
  02:26:48.420  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Admin.Picker  -  Edit
  02:26:48.420  CLASS: ModuleScript  -  Edit
  02:26:48.420  L269 [:Connect(]:     p32.ad_pback.Activated:Connect(u1.Close);  -  Edit
  02:26:48.420  L285 [:Connect(function]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 222  -  Edit
  02:26:48.420  L285 [:Connect(]:     TextBox:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 222  -  Edit
  02:26:48.421  L308 [:Connect(function]:         u36.Activated:Connect(function() -- Line: 243  -  Edit
  02:26:48.421  L308 [:Connect(]:         u36.Activated:Connect(function() -- Line: 243  -  Edit
  02:26:48.421  L356 [:Connect(function]:             u37.Activated:Connect(function() -- Line: 278  -  Edit
  02:26:48.421  L356 [:Connect(]:             u37.Activated:Connect(function() -- Line: 278  -  Edit
  02:26:48.421  L372 [:Connect(function]:             slot.Activated:Connect(function() -- Line: 281  -  Edit
  02:26:48.421  L372 [:Connect(]:             slot.Activated:Connect(function() -- Line: 281  -  Edit
  02:26:48.421  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.UIChoice  -  Edit
  02:26:48.421  CLASS: ModuleScript  -  Edit
  02:26:48.421  L95 [:Connect(function]:             v12.Activated:Connect(function() -- Line: 77  -  Edit
  02:26:48.421  L95 [:Connect(]:             v12.Activated:Connect(function() -- Line: 77  -  Edit
  02:26:48.421  L107 [:Connect(function]:         uc_cols.Activated:Connect(function() -- Line: 84  -  Edit
  02:26:48.421  L107 [:Connect(]:         uc_cols.Activated:Connect(function() -- Line: 84  -  Edit
  02:26:48.422  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.SpectralForge  -  Edit
  02:26:48.422  CLASS: ModuleScript  -  Edit
  02:26:48.422  L1218 [:Connect(]:     u195.Activated:Connect(Pick);  -  Edit
  02:26:48.422  L1222 [:Connect(]:             descendant.Activated:Connect(Pick);  -  Edit
  02:26:48.422  L2770 [:Connect(function]:             v.Activated:Connect(function() -- Line: 1498  -  Edit
  02:26:48.422  L2770 [:Connect(]:             v.Activated:Connect(function() -- Line: 1498  -  Edit
  02:26:48.422  L2846 [:Connect(]:     sf_forge.Activated:Connect(u10.Forge);  -  Edit
  02:26:48.423  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Bank  -  Edit
  02:26:48.423  CLASS: ModuleScript  -  Edit
  02:26:48.423  L539 [:Connect(function]:             v88.Activated:Connect(function() -- Line: 297  -  Edit
  02:26:48.423  L539 [:Connect(]:             v88.Activated:Connect(function() -- Line: 297  -  Edit
  02:26:48.423  L932 [:Connect(function]:             u127.Activated:Connect(function() -- Line: 520  -  Edit
  02:26:48.423  L932 [:Connect(]:             u127.Activated:Connect(function() -- Line: 520  -  Edit
  02:26:48.423  L951 [:Connect(function]:     u7.Search:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 539  -  Edit
  02:26:48.423  L951 [:Connect(]:     u7.Search:GetPropertyChangedSignal("Text"):Connect(function() -- Line: 539  -  Edit
  02:26:48.423  L990 [:Connect(function]:         v132.Activated:Connect(function() -- Line: 550  -  Edit
  02:26:48.423  L990 [:Connect(]:         v132.Activated:Connect(function() -- Line: 550  -  Edit
  02:26:48.423  L1009 [:Connect(]:     bk_inv.bk_top.bk_store.Activated:Connect(Store);  -  Edit
  02:26:48.423  L1010 [:Connect(]:     bk_inv.bk_top.bk_storeall.Activated:Connect(StoreAll);  -  Edit
  02:26:48.423  L1025 [:Connect(function]:     u7.SelRarity.Activated:Connect(function() -- Line: 583  -  Edit
  02:26:48.423  L1025 [:Connect(]:     u7.SelRarity.Activated:Connect(function() -- Line: 583  -  Edit
  02:26:48.423  L1029 [:Connect(function]:     u7.SelRank.Activated:Connect(function() -- Line: 584  -  Edit
  02:26:48.423  L1029 [:Connect(]:     u7.SelRank.Activated:Connect(function() -- Line: 584  -  Edit
  02:26:48.423  L1033 [:Connect(function]:     game:GetService("UserInputService").InputBegan:Connect(function(u133) -- Line: 586  -  Edit
  02:26:48.423  L1033 [:Connect(]:     game:GetService("UserInputService").InputBegan:Connect(function(u133) -- Line: 586  -  Edit
  02:26:48.423  L1106 [:Connect(]:     bk_bank.bk_top.bk_take.Activated:Connect(Take);  -  Edit
  02:26:48.423  L1112 [:Connect(]:         bk_takeall.Activated:Connect(TakeAll);  -  Edit
  02:26:48.423  L1115 [:Connect(function]:     u7.Prev.Activated:Connect(function() -- Line: 612  -  Edit
  02:26:48.423  L1115 [:Connect(]:     u7.Prev.Activated:Connect(function() -- Line: 612  -  Edit
  02:26:48.423  L1119 [:Connect(function]:     u7.Next.Activated:Connect(function() -- Line: 613  -  Edit
  02:26:48.423  L1119 [:Connect(]:     u7.Next.Activated:Connect(function() -- Line: 613  -  Edit
  02:26:48.423  L1123 [:Connect(function]:     GENERAL_EVENT:Connect(function(p139) -- Line: 616  -  Edit
  02:26:48.424  L1123 [:Connect(]:     GENERAL_EVENT:Connect(function(p139) -- Line: 616  -  Edit
  02:26:48.424  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.TitanAltar  -  Edit
  02:26:48.424  CLASS: ModuleScript  -  Edit
  02:26:48.424  L642 [:Connect(function]:             u107.Activated:Connect(function() -- Line: 399  -  Edit
  02:26:48.424  L642 [:Connect(]:             u107.Activated:Connect(function() -- Line: 399  -  Edit
  02:26:48.424  L668 [:Connect(]:     u5.Summon.Activated:Connect(Summon);  -  Edit
  02:26:48.424  L669 [:Connect(function]:     u5.BuyTickets.Activated:Connect(function() -- Line: 421  -  Edit
  02:26:48.424  L669 [:Connect(]:     u5.BuyTickets.Activated:Connect(function() -- Line: 421  -  Edit
  02:26:48.424  L673 [:Connect(function]:     u5.BuyRobux.Activated:Connect(function() -- Line: 422  -  Edit
  02:26:48.424  L673 [:Connect(]:     u5.BuyRobux.Activated:Connect(function() -- Line: 422  -  Edit
  02:26:48.424  L677 [:Connect(function]:     window:FindFirstChild("ta_craft", true).Activated:Connect(function() -- Line: 423  -  Edit
  02:26:48.424  L677 [:Connect(]:     window:FindFirstChild("ta_craft", true).Activated:Connect(function() -- Line: 423  -  Edit
  02:26:48.424  L685 [:Connect(function]:         ReplicatedStorage:GetAttributeChangedSignal(v):Connect(function() -- Line: 429  -  Edit
  02:26:48.424  L685 [:Connect(]:         ReplicatedStorage:GetAttributeChangedSignal(v):Connect(function() -- Line: 429  -  Edit
  02:26:48.424  L734 [:Connect(function]:     u104:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 444  -  Edit
  02:26:48.424  L734 [:Connect(]:     u104:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 444  -  Edit
  02:26:48.424  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.DropHistory  -  Edit
  02:26:48.424  CLASS: ModuleScript  -  Edit
  02:26:48.424  L239 [:Connect(function]:             v.Activated:Connect(function() -- Line: 192  -  Edit
  02:26:48.424  L239 [:Connect(]:             v.Activated:Connect(function() -- Line: 192  -  Edit
  02:26:48.425  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.WeeklyRank  -  Edit
  02:26:48.425  CLASS: ModuleScript  -  Edit
  02:26:48.425  L550 [:Connect(function]:                 v88.Activated:Connect(function() -- Line: 355  -  Edit
  02:26:48.425  L550 [:Connect(]:                 v88.Activated:Connect(function() -- Line: 355  -  Edit
  02:26:48.425  L1651 [:Connect(function]:     p221.Activated:Connect(function() -- Line: 785  -  Edit
  02:26:48.425  L1651 [:Connect(]:     p221.Activated:Connect(function() -- Line: 785  -  Edit
  02:26:48.426  L1699 [:Connect(function]:     u1:Connect(function(p228) -- Line: 808  -  Edit
  02:26:48.426  L1699 [:Connect(]:     u1:Connect(function(p228) -- Line: 808  -  Edit
  02:26:48.426  L1941 [:Connect(function]:     u12.This.Activated:Connect(function() -- Line: 850  -  Edit
  02:26:48.426  L1941 [:Connect(]:     u12.This.Activated:Connect(function() -- Line: 850  -  Edit
  02:26:48.426  L1945 [:Connect(function]:     u12.Last.Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.426  L1945 [:Connect(]:     u12.Last.Activated:Connect(function() -- Line: 853  -  Edit
  02:26:48.426  L1951 [:Connect(function]:         u12.Play.Activated:Connect(function() -- Line: 857  -  Edit
  02:26:48.426  L1951 [:Connect(]:         u12.Play.Activated:Connect(function() -- Line: 857  -  Edit
  02:26:48.426  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.RiftMastery  -  Edit
  02:26:48.426  CLASS: ModuleScript  -  Edit
  02:26:48.426  L867 [:Connect(function]:         v.Activated:Connect(function() -- Line: 566  -  Edit
  02:26:48.426  L867 [:Connect(]:         v.Activated:Connect(function() -- Line: 566  -  Edit
  02:26:48.426  L879 [:Connect(]:     p111.btn.Activated:Connect(ClaimAll);  -  Edit
  02:26:48.426  L904 [:Connect(]:     v121.Activated:Connect(ClaimAll);  -  Edit
  02:26:48.426  L1021 [:Connect(function]:         slot.Activated:Connect(function() -- Line: 704  -  Edit
  02:26:48.426  L1021 [:Connect(]:         slot.Activated:Connect(function() -- Line: 704  -  Edit
  02:26:48.427  L1025 [:Connect(function]:         v139.Button.Activated:Connect(function() -- Line: 707  -  Edit
  02:26:48.427  L1025 [:Connect(]:         v139.Button.Activated:Connect(function() -- Line: 707  -  Edit
  02:26:48.427  L1066 [:Connect(function]:     v141.Activated:Connect(function() -- Line: 743  -  Edit
  02:26:48.427  L1066 [:Connect(]:     v141.Activated:Connect(function() -- Line: 743  -  Edit
  02:26:48.427  L1078 [:Connect(function]:     Kit.Hit(card, 1).Activated:Connect(function() -- Line: 753  -  Edit
  02:26:48.427  L1078 [:Connect(]:     Kit.Hit(card, 1).Activated:Connect(function() -- Line: 753  -  Edit
  02:26:48.427  L1273 [:Connect(function]:     Kit.Hit(u6.Info.Chip.Frame, 1).Activated:Connect(function() -- Line: 910  -  Edit
  02:26:48.427  L1273 [:Connect(]:     Kit.Hit(u6.Info.Chip.Frame, 1).Activated:Connect(function() -- Line: 910  -  Edit
  02:26:48.427  L1316 [:Connect(function]:     Kit.Hit(ev_road.ev_earn_col.ev_feat, 1).Activated:Connect(function() -- Line: 937  -  Edit
  02:26:48.427  L1316 [:Connect(]:     Kit.Hit(ev_road.ev_earn_col.ev_feat, 1).Activated:Connect(function() -- Line: 937  -  Edit
  02:26:48.428  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Profile  -  Edit
  02:26:48.428  CLASS: ModuleScript  -  Edit
  02:26:48.428  L2798 [:Connect(function]:     u17.Compare.Activated:Connect(function() -- Line: 1429  -  Edit
  02:26:48.428  L2798 [:Connect(]:     u17.Compare.Activated:Connect(function() -- Line: 1429  -  Edit
  02:26:48.429  L2839 [:Connect(function]:     u17.Copy.Activated:Connect(function() -- Line: 1435  -  Edit
  02:26:48.429  L2839 [:Connect(]:     u17.Copy.Activated:Connect(function() -- Line: 1435  -  Edit
  02:26:48.429  L2946 [:Connect(function]:             u462.b:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 1519  -  Edit
  02:26:48.429  L2946 [:Connect(]:             u462.b:GetPropertyChangedSignal("TextBounds"):Connect(function() -- Line: 1519  -  Edit
  02:26:48.429  L2972 [:Connect(function]:             v464.Activated:Connect(function() -- Line: 1534  -  Edit
  02:26:48.429  L2972 [:Connect(]:             v464.Activated:Connect(function() -- Line: 1534  -  Edit
  02:26:48.429  L2996 [:Connect(]:     u17.Scroll:GetPropertyChangedSignal("CanvasPosition"):Connect(HighlightChip);  -  Edit
  02:26:48.429  L3013 [:Connect(function]:             v469.Activated:Connect(function() -- Line: 1561  -  Edit
  02:26:48.429  L3013 [:Connect(]:             v469.Activated:Connect(function() -- Line: 1561  -  Edit
  02:26:48.429  L3120 [:Connect(]:         p478.Activated:Connect(Go);  -  Edit
  02:26:48.429  L3125 [:Connect(function]:     p478.InputBegan:Connect(function(p480) -- Line: 1619  -  Edit
  02:26:48.429  L3125 [:Connect(]:     p478.InputBegan:Connect(function(p480) -- Line: 1619  -  Edit
  02:26:48.429  L3192 [:Connect(function]:     u1:Connect(function(p486) -- Line: 1665  -  Edit
  02:26:48.429  L3192 [:Connect(]:     u1:Connect(function(p486) -- Line: 1665  -  Edit
  02:26:48.429  L3216 [:Connect(function]:     Players.PlayerRemoving:Connect(function(p487) -- Line: 1682  -  Edit
  02:26:48.429  L3216 [:Connect(]:     Players.PlayerRemoving:Connect(function(p487) -- Line: 1682  -  Edit
  02:26:48.429  L3226 [:Connect(function]:     UserInputService.InputBegan:Connect(function(u489, p490) -- Line: 1692  -  Edit
  02:26:48.429  L3226 [:Connect(]:     UserInputService.InputBegan:Connect(function(u489, p490) -- Line: 1692  -  Edit
  02:26:48.429  L3257 [:Connect(function]:     UserInputService.InputEnded:Connect(function(p493) -- Line: 1716  -  Edit
  02:26:48.429  L3257 [:Connect(]:     UserInputService.InputEnded:Connect(function(p493) -- Line: 1716  -  Edit
  02:26:48.430  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.EventAltar  -  Edit
  02:26:48.430  CLASS: ModuleScript  -  Edit
  02:26:48.430  L804 [:Connect(function]:             u111.Activated:Connect(function() -- Line: 473  -  Edit
  02:26:48.430  L804 [:Connect(]:             u111.Activated:Connect(function() -- Line: 473  -  Edit
  02:26:48.430  L830 [:Connect(function]:     u4.BuyTickets.Activated:Connect(function() -- Line: 494  -  Edit
  02:26:48.430  L830 [:Connect(]:     u4.BuyTickets.Activated:Connect(function() -- Line: 494  -  Edit
  02:26:48.430  L834 [:Connect(function]:     u4.BuyRobux.Activated:Connect(function() -- Line: 495  -  Edit
  02:26:48.430  L834 [:Connect(]:     u4.BuyRobux.Activated:Connect(function() -- Line: 495  -  Edit
  02:26:48.430  L838 [:Connect(function]:     GENERAL_EVENT:Connect(function(p115) -- Line: 497  -  Edit
  02:26:48.430  L838 [:Connect(]:     GENERAL_EVENT:Connect(function(p115) -- Line: 497  -  Edit
  02:26:48.430  L855 [:Connect(function]:     u108:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 507  -  Edit
  02:26:48.430  L855 [:Connect(]:     u108:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 507  -  Edit
  02:26:48.432  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.SkillTree  -  Edit
  02:26:48.432  CLASS: ModuleScript  -  Edit
  02:26:48.432  L1160 [:Connect(function]:                     v159.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.432  L1160 [:Connect(]:                     v159.Activated:Connect(function() -- Line: 603  -  Edit
  02:26:48.432  L1295 [:Connect(function]:         u182.hit.Activated:Connect(function() -- Line: 690  -  Edit
  02:26:48.432  L1295 [:Connect(]:         u182.hit.Activated:Connect(function() -- Line: 690  -  Edit
  02:26:48.432  L1312 [:Connect(function]:         hit.Activated:Connect(function() -- Line: 703  -  Edit
  02:26:48.432  L1312 [:Connect(]:         hit.Activated:Connect(function() -- Line: 703  -  Edit
  02:26:48.432  L1333 [:Connect(function]:     u7.Reset.Activated:Connect(function() -- Line: 718  -  Edit
  02:26:48.432  L1333 [:Connect(]:     u7.Reset.Activated:Connect(function() -- Line: 718  -  Edit
  02:26:48.432  L1408 [:Connect(function]:     u190.InputBegan:Connect(function(p192) -- Line: 750  -  Edit
  02:26:48.432  L1408 [:Connect(]:     u190.InputBegan:Connect(function(p192) -- Line: 750  -  Edit
  02:26:48.432  L1506 [:Connect(function]:     u190.InputEnded:Connect(function(p207) -- Line: 786  -  Edit
  02:26:48.432  L1506 [:Connect(]:     u190.InputEnded:Connect(function(p207) -- Line: 786  -  Edit
  02:26:48.432  L1512 [:Connect(]:     u190.MouseLeave:Connect(Stop);  -  Edit
  02:26:48.432  L1565 [:Connect(function]:     u7.Learn.Activated:Connect(function() -- Line: 820  -  Edit
  02:26:48.432  L1565 [:Connect(]:     u7.Learn.Activated:Connect(function() -- Line: 820  -  Edit
  02:26:48.433  L1655 [:Connect(function]:     u7.Refund.Activated:Connect(function() -- Line: 847  -  Edit
  02:26:48.433  L1655 [:Connect(]:     u7.Refund.Activated:Connect(function() -- Line: 847  -  Edit
  02:26:48.433  L2319 [:Connect(function]:             u20.Toggles.RightHit.Activated:Connect(function() -- Line: 1080  -  Edit
  02:26:48.433  L2319 [:Connect(]:             u20.Toggles.RightHit.Activated:Connect(function() -- Line: 1080  -  Edit
  02:26:48.433  L2327 [:Connect(function]:             u20.Toggles.LeftHit.Activated:Connect(function() -- Line: 1086  -  Edit
  02:26:48.433  L2327 [:Connect(]:             u20.Toggles.LeftHit.Activated:Connect(function() -- Line: 1086  -  Edit
  02:26:48.433  L3484 [:Connect(function]:     u439.Activated:Connect(function() -- Line: 1583  -  Edit
  02:26:48.433  L3484 [:Connect(]:     u439.Activated:Connect(function() -- Line: 1583  -  Edit
  02:26:48.433  L3568 [:Connect(]:             v449.Activated:Connect(v);  -  Edit
  02:26:48.433  L3582 [:Connect(function]:         Profile.Activated:Connect(function() -- Line: 1620  -  Edit
  02:26:48.433  L3582 [:Connect(]:         Profile.Activated:Connect(function() -- Line: 1620  -  Edit
  02:26:48.433  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.DungeonMarker  -  Edit
  02:26:48.433  CLASS: LocalScript  -  Edit
  02:26:48.433  L288 [:Connect(function]:     u2.ChildAdded:Connect(function(p19) -- Line: 210  -  Edit
  02:26:48.433  L288 [:Connect(]:     u2.ChildAdded:Connect(function(p19) -- Line: 210  -  Edit
  02:26:48.433  L292 [:Connect(function]:     u2.ChildRemoved:Connect(function(p20) -- Line: 213  -  Edit
  02:26:48.433  L292 [:Connect(]:     u2.ChildRemoved:Connect(function(p20) -- Line: 213  -  Edit
  02:26:48.433  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.CauldronMeter  -  Edit
  02:26:48.433  CLASS: LocalScript  -  Edit
  02:26:48.433  L135 [:Connect(]: CollectionService:GetInstanceAddedSignal("SeasonCauldronBoard"):Connect(Track);  -  Edit
  02:26:48.433  L138 [:Connect(]:     ReplicatedStorage:GetAttributeChangedSignal(v):Connect(FillAll);  -  Edit
  02:26:48.433  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.LuaSoulEater  -  Edit
  02:26:48.433  CLASS: LocalScript  -  Edit
  02:26:48.433  L198 [:Connect(function]: CollectionService:GetInstanceAddedSignal("LuaSoulEater"):Connect(function(p39) -- Line: 178  -  Edit
  02:26:48.433  L198 [:Connect(]: CollectionService:GetInstanceAddedSignal("LuaSoulEater"):Connect(function(p39) -- Line: 178  -  Edit
  02:26:48.433  L202 [:Connect(]: CollectionService:GetInstanceRemovedSignal("LuaSoulEater"):Connect(Unregister);  -  Edit
  02:26:48.433  L203 [:Connect(function]: RunService.RenderStepped:Connect(function(p40) -- Line: 183  -  Edit
  02:26:48.433  L203 [:Connect(]: RunService.RenderStepped:Connect(function(p40) -- Line: 183  -  Edit
  02:26:48.434  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.EclipseCeu  -  Edit
  02:26:48.434  CLASS: LocalScript  -  Edit
  02:26:48.434  L138 [:Connect(function]: CollectionService:GetInstanceAddedSignal("EclipseCeu"):Connect(function(p21) -- Line: 140  -  Edit
  02:26:48.434  L138 [:Connect(]: CollectionService:GetInstanceAddedSignal("EclipseCeu"):Connect(function(p21) -- Line: 140  -  Edit
  02:26:48.434  L142 [:Connect(]: CollectionService:GetInstanceRemovedSignal("EclipseCeu"):Connect(Unregister);  -  Edit
  02:26:48.434  L148 [:Connect(function]: CollectionService:GetInstanceAddedSignal("CeuFade"):Connect(function(p22) -- Line: 148  -  Edit
  02:26:48.434  L148 [:Connect(]: CollectionService:GetInstanceAddedSignal("CeuFade"):Connect(function(p22) -- Line: 148  -  Edit
  02:26:48.434  L152 [:Connect(]: CollectionService:GetInstanceRemovedSignal("CeuFade"):Connect(Unregister);  -  Edit
  02:26:48.434  L153 [:Connect(function]: RunService.RenderStepped:Connect(function(p23) -- Line: 153  -  Edit
  02:26:48.434  L153 [:Connect(]: RunService.RenderStepped:Connect(function(p23) -- Line: 153  -  Edit
  02:26:48.434  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.EventFollow  -  Edit
  02:26:48.434  CLASS: LocalScript  -  Edit
  02:26:48.434  L99 [:Connect(function]: ReplicatedStorage:GetAttributeChangedSignal("Dungeon"):Connect(function() -- Line: 81  -  Edit
  02:26:48.434  L99 [:Connect(]: ReplicatedStorage:GetAttributeChangedSignal("Dungeon"):Connect(function() -- Line: 81  -  Edit
  02:26:48.434  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.UpdateHandler  -  Edit
  02:26:48.434  CLASS: LocalScript  -  Edit
  02:26:48.434  L17 [ReferenceBridge("GENERAL_EVENT")]: local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.434  L327 [:Connect(function]: LocalPlayer:GetAttributeChangedSignal("ActiveMount"):Connect(function() -- Line: 246  -  Edit
  02:26:48.434  L327 [:Connect(]: LocalPlayer:GetAttributeChangedSignal("ActiveMount"):Connect(function() -- Line: 246  -  Edit
  02:26:48.434  L394 [:Connect(function]:     Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 293  -  Edit
  02:26:48.434  L394 [:Connect(]:     Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 293  -  Edit
  02:26:48.434  L429 [:Connect(function]:     Hud.Activated:Connect(function() -- Line: 316  -  Edit
  02:26:48.434  L429 [:Connect(]:     Hud.Activated:Connect(function() -- Line: 316  -  Edit
  02:26:48.434  L519 [:Connect(function]:     u41 = Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 376  -  Edit
  02:26:48.435  L519 [:Connect(]:     u41 = Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 376  -  Edit
  02:26:48.435  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ClassicEvents  -  Edit
  02:26:48.435  CLASS: LocalScript  -  Edit
  02:26:48.435  L19 [ReferenceBridge("GENERAL_EVENT")]: local v1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.435  L318 [:Connect(function]: v1:Connect(function(p29) -- Line: 226  -  Edit
  02:26:48.435  L318 [:Connect(]: v1:Connect(function(p29) -- Line: 226  -  Edit
  02:26:48.435  L338 [:Connect(function]: v2:Connect(function(u31) -- Line: 238  -  Edit
  02:26:48.435  L338 [:Connect(]: v2:Connect(function(u31) -- Line: 238  -  Edit
  02:26:48.436  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.NoviceGuide  -  Edit
  02:26:48.436  CLASS: LocalScript  -  Edit
  02:26:48.436  L1897 [:Connect(function]:     RunService.RenderStepped:Connect(function(u209) -- Line: 1211  -  Edit
  02:26:48.436  L1897 [:Connect(]:     RunService.RenderStepped:Connect(function(u209) -- Line: 1211  -  Edit
  02:26:48.436  L1921 [:Connect(]:     LocalPlayer:GetAttributeChangedSignal("QuestGuide"):Connect(Poke);  -  Edit
  02:26:48.437  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.GuildBase  -  Edit
  02:26:48.437  CLASS: LocalScript  -  Edit
  02:26:48.437  L15 [ReferenceBridge("GENERAL_EVENT")]: local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:26:48.437  L2427 [:Connect(]: u1:Connect(OnServer);  -  Edit
  02:26:48.437  L2428 [:Connect(function]: u8.Base.Pieces.ChildAdded:Connect(function(p216) -- Line: 1213  -  Edit
  02:26:48.437  L2428 [:Connect(]: u8.Base.Pieces.ChildAdded:Connect(function(p216) -- Line: 1213  -  Edit
  02:26:48.437  L2438 [:Connect(function]: u8.Base.Pieces.ChildRemoved:Connect(function(p217) -- Line: 1220  -  Edit
  02:26:48.437  L2438 [:Connect(]: u8.Base.Pieces.ChildRemoved:Connect(function(p217) -- Line: 1220  -  Edit
  02:26:48.437  L2462 [:Connect(]: u8.Base.Rooms.ChildAdded:Connect(RoomsChanged);  -  Edit
  02:26:48.437  L2463 [:Connect(]: u8.Base.Rooms.ChildRemoved:Connect(RoomsChanged);  -  Edit
  02:26:48.437  L2464 [:Connect(function]: u8.Base:GetAttributeChangedSignal("GBSize"):Connect(function() -- Line: 1240  -  Edit
  02:26:48.437  L2464 [:Connect(]: u8.Base:GetAttributeChangedSignal("GBSize"):Connect(function() -- Line: 1240  -  Edit
  02:26:48.437  L2468 [:Connect(]: UserInputService.InputBegan:Connect(OnInput);  -  Edit
  02:26:48.437  L2469 [:Connect(]: UserInputService.TouchTap:Connect(OnTap);  -  Edit
  02:26:48.437  L2470 [:Connect(function]: game:GetService("ProximityPromptService").PromptTriggered:Connect(function(p218) -- Line: 1246  -  Edit
  02:26:48.438  L2470 [:Connect(]: game:GetService("ProximityPromptService").PromptTriggered:Connect(function(p218) -- Line: 1246  -  Edit
  02:26:48.438  L2483 [:Connect(]: RunService.RenderStepped:Connect(Step);  -  Edit
  02:26:48.438  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.GuildBase.Ui  -  Edit
  02:26:48.438  CLASS: ModuleScript  -  Edit
  02:26:48.438  L69 [:Connect(]:         p17.Activated:Connect(p18);  -  Edit
  02:26:48.438  L439 [:Connect(]:                 v84.Activated:Connect(v86);  -  Edit
  02:26:48.438  L661 [:Connect(]:                 v94.Activated:Connect(v110);  -  Edit
  02:26:48.438  L825 [:Connect(]:                 v131.Activated:Connect(v133);  -  Edit
  02:26:48.438  L938 [:Connect(]:                 v140.Activated:Connect(v152);  -  Edit
  02:26:48.438  L1018 [:Connect(]:                 v159.Activated:Connect(v163);  -  Edit
  02:26:48.438  L1099 [:Connect(function]:     u174:GetPropertyChangedSignal("Scale"):Connect(function() -- Line: 391  -  Edit
  02:26:48.438  L1099 [:Connect(]:     u174:GetPropertyChangedSignal("Scale"):Connect(function() -- Line: 391  -  Edit
  02:26:48.438  L1182 [:Connect(]:         Open.Activated:Connect(Toggle);  -  Edit
  02:26:48.438  L1240 [:Connect(]:             v182.Activated:Connect(v);  -  Edit
  02:26:48.438  L1258 [:Connect(]:         v183.Activated:Connect(v184);  -  Edit
  02:26:48.439  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.GuildBase.Camera  -  Edit
  02:26:48.439  CLASS: ModuleScript  -  Edit
  02:26:48.439  L286 [:Connect(]:     table.insert(u3.Connections, RunService.RenderStepped:Connect(Step));  -  Edit
  02:26:48.439  L292 [:Connect(function]:     table.insert(u3.Connections, UserInputService.TouchPan:Connect(function(p34, p35, p36, p37, p38) -- Line: 192  -  Edit
  02:26:48.439  L292 [:Connect(]:     table.insert(u3.Connections, UserInputService.TouchPan:Connect(function(p34, p35, p36, p37, p38) -- Line: 192  -  Edit
  02:26:48.439  L310 [:Connect(function]:     table.insert(u3.Connections, UserInputService.TouchPinch:Connect(function(p41, p42, p43, p44, p45) -- Line: 205  -  Edit
  02:26:48.439  L310 [:Connect(]:     table.insert(u3.Connections, UserInputService.TouchPinch:Connect(function(p41, p42, p43, p44, p45) -- Line: 205  -  Edit
  02:26:48.439  L326 [:Connect(function]:     table.insert(u3.Connections, UserInputService.TouchRotate:Connect(function(p47, p48, p49, p50, p51) -- Line: 216  -  Edit
  02:26:48.439  L326 [:Connect(]:     table.insert(u3.Connections, UserInputService.TouchRotate:Connect(function(p47, p48, p49, p50, p51) -- Line: 216  -  Edit
  02:26:48.439  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.AdBoards  -  Edit
  02:26:48.439  CLASS: LocalScript  -  Edit
  02:26:48.439  L341 [:Connect(]: UserInputService.InputBegan:Connect(Touched);  -  Edit
  02:26:48.439  L342 [:Connect(]: UserInputService.InputChanged:Connect(Touched);  -  Edit
  02:26:48.439  L343 [:Connect(function]: Players.LocalPlayer.Idled:Connect(function() -- Line: 250  -  Edit
  02:26:48.439  L343 [:Connect(]: Players.LocalPlayer.Idled:Connect(function() -- Line: 250  -  Edit
  02:26:48.439  L349 [:Connect(function]: CollectionService:GetInstanceAddedSignal(AdsInfo.BoardTag):Connect(function(p36) -- Line: 255  -  Edit
  02:26:48.439  L349 [:Connect(]: CollectionService:GetInstanceAddedSignal(AdsInfo.BoardTag):Connect(function(p36) -- Line: 255  -  Edit
  02:26:48.439  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ApexMoves  -  Edit
  02:26:48.439  CLASS: ModuleScript  -  Edit
  02:26:48.440  L205 [:Connect(]: RunService.Heartbeat:Connect(Step);  -  Edit
  02:26:48.440  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.GemFX  -  Edit
  02:26:48.440  CLASS: LocalScript  -  Edit
  02:26:48.440  L310 [:Connect(function]: v1:Connect(function(p39) -- Line: 145  -  Edit
  02:26:48.440  L310 [:Connect(]: v1:Connect(function(p39) -- Line: 145  -  Edit
  02:26:48.440  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.TalentFX  -  Edit
  02:26:48.440  CLASS: LocalScript  -  Edit
  02:26:48.440  L73 [:Connect(function]:         u15:GetAttributeChangedSignal(i):Connect(function() -- Line: 85  -  Edit
  02:26:48.440  L73 [:Connect(]:         u15:GetAttributeChangedSignal(i):Connect(function() -- Line: 85  -  Edit
  02:26:48.440  L99 [:Connect(function]: v1:Connect(function(p16) -- Line: 105  -  Edit
  02:26:48.440  L99 [:Connect(]: v1:Connect(function(p16) -- Line: 105  -  Edit
  02:26:48.440  L143 [:Connect(function]:     u20.CharacterAdded:Connect(function(p21) -- Line: 95  -  Edit
  02:26:48.440  L143 [:Connect(]:     u20.CharacterAdded:Connect(function(p21) -- Line: 95  -  Edit
  02:26:48.440  L154 [:Connect(function]:     v.CharacterAdded:Connect(function(p22) -- Line: 95  -  Edit
  02:26:48.440  L154 [:Connect(]:     v.CharacterAdded:Connect(function(p22) -- Line: 95  -  Edit
  02:26:48.440  L160 [:Connect(]: Players.PlayerAdded:Connect(WatchPlayer);  -  Edit
  02:26:48.440  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ThirdWeaponHandler  -  Edit
  02:26:48.440  CLASS: LocalScript  -  Edit
  02:26:48.440  L17 [:Connect(function]: v1:Connect(function(p3) -- Line: 42  -  Edit
  02:26:48.440  L17 [:Connect(]: v1:Connect(function(p3) -- Line: 42  -  Edit
  02:26:48.440  L42 [:Connect(]:     u4.CharacterAdded:Connect(Spawned);  -  Edit
  02:26:48.440  L56 [:Connect(]: Players.PlayerAdded:Connect(Watch);  -  Edit
  02:26:48.440  L69 [:Connect(]:     v.CharacterAdded:Connect(v7);  -  Edit
  02:26:48.440  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ThirdArtMeter  -  Edit
  02:26:48.440  CLASS: LocalScript  -  Edit
  02:26:48.440  L116 [:Connect(]:     u8:GetAttributeChangedSignal(u1):Connect(Show);  -  Edit
  02:26:48.440  L131 [:Connect(function]:             u8:GetAttributeChangedSignal(u13.Name):Connect(function() -- Line: 117  -  Edit
  02:26:48.440  L131 [:Connect(]:             u8:GetAttributeChangedSignal(u13.Name):Connect(function() -- Line: 117  -  Edit
  02:26:48.440  L158 [:Connect(function]: LocalPlayer.CharacterAdded:Connect(function(p17) -- Line: 136  -  Edit
  02:26:48.441  L158 [:Connect(]: LocalPlayer.CharacterAdded:Connect(function(p17) -- Line: 136  -  Edit
  02:26:48.441  
SCRIPT: StarterPlayer.StarterPlayerScripts.PlayerScripts.ForgeHeatFX  -  Edit
  02:26:48.441  CLASS: LocalScript  -  Edit
  02:26:48.441  L46 [:Connect(function]:     u2:GetAttributeChangedSignal("ForgeQuench"):Connect(function() -- Line: 53  -  Edit
  02:26:48.441  L46 [:Connect(]:     u2:GetAttributeChangedSignal("ForgeQuench"):Connect(function() -- Line: 53  -  Edit
  02:26:48.441  L57 [:Connect(function]:     v:GetAttributeChangedSignal("ForgeQuench"):Connect(function() -- Line: 53  -  Edit
  02:26:48.441  L57 [:Connect(]:     v:GetAttributeChangedSignal("ForgeQuench"):Connect(function() -- Line: 53  -  Edit
  02:26:48.441  L67 [:Connect(]: Players.PlayerAdded:Connect(WatchPlayer);  -  Edit
  02:26:48.441  
SCRIPT: StarterPlayer.StarterCharacterScripts.Animate  -  Edit
  02:26:48.441  CLASS: LocalScript  -  Edit
  02:26:48.441  L502 [:Connect(function]: script.ResetAnim.Event:Connect(function() -- Line: 473  -  Edit
  02:26:48.441  L502 [:Connect(]: script.ResetAnim.Event:Connect(function() -- Line: 473  -  Edit
  02:26:48.441  
SCRIPT: StarterPlayer.StarterCharacterScripts.CharacterScripts.IdleHandler  -  Edit
  02:26:48.441  CLASS: LocalScript  -  Edit
  02:26:48.441  L64 [:Connect(function]: u1:WaitForChild("Humanoid"):GetPropertyChangedSignal("MoveDirection"):Connect(function() -- Line: 51  -  Edit
  02:26:48.441  L64 [:Connect(]: u1:WaitForChild("Humanoid"):GetPropertyChangedSignal("MoveDirection"):Connect(function() -- Line: 51  -  Edit
  02:26:48.441  L74 [:Connect(function]: UserInputService.InputBegan:Connect(function(p12) -- Line: 64  -  Edit
  02:26:48.441  L74 [:Connect(]: UserInputService.InputBegan:Connect(function(p12) -- Line: 64  -  Edit
  02:26:48.441  
SCRIPT: StarterPlayer.StarterCharacterScripts.CharacterScripts.SwinController  -  Edit
  02:26:48.441  CLASS: LocalScript  -  Edit
  02:26:48.441  L25 [:Connect(function]: UserInputService.JumpRequest:Connect(function() -- Line: 37  -  Edit
  02:26:48.441  L25 [:Connect(]: UserInputService.JumpRequest:Connect(function() -- Line: 37  -  Edit
  02:26:48.442  
SCRIPT: StarterPlayer.StarterCharacterScripts.CharacterScripts.proximtDesc  -  Edit
  02:26:48.442  CLASS: LocalScript  -  Edit
  02:26:48.442  L3 [:Connect(function]: workspace:GetAttributeChangedSignal("ProximityDelete"):Connect(function() -- Line: 1  -  Edit
  02:26:48.442  L3 [:Connect(]: workspace:GetAttributeChangedSignal("ProximityDelete"):Connect(function() -- Line: 1  -  Edit
  02:26:48.442  
SCRIPT: StarterPlayer.StarterCharacterScripts.CharacterScripts.RangeController  -  Edit
  02:26:48.442  CLASS: LocalScript  -  Edit
  02:26:48.442  L82 [:Connect(function]: RunService.Heartbeat:Connect(function(p5) -- Line: 92  -  Edit
  02:26:48.442  L82 [:Connect(]: RunService.Heartbeat:Connect(function(p5) -- Line: 92  -  Edit
  02:26:48.442  
SCRIPT: StarterPlayer.StarterCharacterScripts.CharacterScripts.PumpkinsController  -  Edit
  02:26:48.442  CLASS: LocalScript  -  Edit
  02:26:48.442  L37 [:Connect(function]:     u4:GetAttributeChangedSignal(u1):Connect(function() -- Line: 28  -  Edit
  02:26:48.442  L37 [:Connect(]:     u4:GetAttributeChangedSignal(u1):Connect(function() -- Line: 28  -  Edit
  02:26:48.442  L45 [:Connect(function]:     v:GetAttributeChangedSignal(u1):Connect(function() -- Line: 28  -  Edit
  02:26:48.442  L45 [:Connect(]:     v:GetAttributeChangedSignal(u1):Connect(function() -- Line: 28  -  Edit
  02:26:48.442  L51 [:Connect(]: __Pumps.ChildAdded:Connect(Watch);  -  Edit
  02:26:48.442  
========== SCAN 9 COMPLETE ==========  -  Edit
  02:26:48.442  Scripts with matching lines: 373  -  Edit
  02:26:48.442  Read-only source inspection.  -  Edit
