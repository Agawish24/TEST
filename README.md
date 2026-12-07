  02:39:18.143  > 
-- SCAN 17: TARGETED ACTION HANDLERS + VALIDATION
-- READ ONLY. Static source inspection only.
-- Does not execute modules, invoke remotes, or modify scripts.

local targets = {
	"DungeonAction",
	"QuestClaim",
	"QuestReset",
	"TicketRefill",
	"PunchAttackAoE",
	"ENEMY_EVENT",
	"PET_EVENT",
	"GENERAL_EVENT",
	"HLRaidAction",
	"Rebirth",
	"RaidAction",
	"SetLimitBreaker",
}

local serverIndicators = {
	"OnServerEvent",
	"OnServerInvoke",
	"OnServer",
	"RunService:IsServer",
	"IsServer()",
	"ProcessReceipt",
}

local function readSource(obj)
	local ok, source = pcall(function()
		return obj.Source
	end)
	return ok and source or nil
end

local function contains(text, pattern)
	return string.find(string.lower(text), string.lower(pattern), 1, true) ~= nil
end

local function isRelevantLine(line)
	for _, target in ipairs(targets) do
		if contains(line, target) then
			return true
		end
	end

	for _, marker in ipairs(serverIndicators) do
		if contains(line, marker) then
			return true
		end
	end

	return false
end

local objects = {}

for _, obj in ipairs(game:GetDescendants()) do
	if obj:IsA("Script") or obj:IsA("ModuleScript") then
		table.insert(objects, obj)
	end
end

table.sort(objects, function(a, b)
	return a:GetFullName() < b:GetFullName()
end)

print("========== SCAN 17: TARGETED HANDLER EXTRACTION ==========")
print("Objects inspected:", #objects)
print("Targets:", table.concat(targets, ", "))

local totalBlocks = 0
local totalLines = 0
local MAX_BLOCKS_PER_OBJECT = 12
local MAX_TOTAL_LINES = 1400
local CONTEXT_BEFORE = 16
local CONTEXT_AFTER = 28

for _, obj in ipairs(objects) do
	if totalLines >= MAX_TOTAL_LINES then
		print("GLOBAL OUTPUT LIMIT REACHED")
		break
	end

	local source = readSource(obj)

	if source then
		local lines = string.split(source, "\n")
		local hits = {}

		for i, line in ipairs(lines) do
			if isRelevantLine(line) then
				table.insert(hits, i)
			end
		end

		if #hits > 0 then
			print("\n==================================================")
			print("OBJECT:", obj:GetFullName())
			print("CLASS:", obj.ClassName)
			print("SOURCE LENGTH:", #source)
			print("MATCH COUNT:", #hits)

			local printed = 0
			local lastEnd = 0

			for _, hit in ipairs(hits) do
				if printed >= MAX_BLOCKS_PER_OBJECT
					or totalLines >= MAX_TOTAL_LINES then
					print("OBJECT OUTPUT LIMIT REACHED")
					break
				end

				local first = math.max(1, hit - CONTEXT_BEFORE)
				local last = math.min(#lines, hit + CONTEXT_AFTER)

				if first > lastEnd then
					print("\n----- SOURCE LINES " .. first .. "-" .. last .. " -----")

					for lineNo = first, last do
						if totalLines >= MAX_TOTAL_LINES then
							print("GLOBAL OUTPUT LIMIT REACHED")
							break
						end

						print(string.format("%04d | %s", lineNo, lines[lineNo]))
						totalLines = totalLines + 1
					end

					printed = printed + 1
					totalBlocks = totalBlocks + 1
					lastEnd = last
				end
			end
		end
	end
end

print("\n========== SCAN 17 SUMMARY ==========")
print("Objects inspected:", #objects)
print("Context blocks printed:", totalBlocks)
print("Source lines printed:", totalLines)
print("READ ONLY: no modules executed and no remotes invoked.")
print("========== SCAN 17 COMPLETE ==========")
  -  Studio
  02:39:18.181  ========== SCAN 17: TARGETED HANDLER EXTRACTION ==========  -  Edit
  02:39:18.181  Objects inspected: 1166  -  Edit
  02:39:18.181  Targets: DungeonAction, QuestClaim, QuestReset, TicketRefill, PunchAttackAoE, ENEMY_EVENT, PET_EVENT, GENERAL_EVENT, HLRaidAction, Rebirth, RaidAction, SetLimitBreaker  -  Edit
  02:39:18.196  
==================================================  -  Edit
  02:39:18.196  OBJECT: ReplicatedStorage.BridgeNet2  -  Edit
  02:39:18.196  CLASS: ModuleScript  -  Edit
  02:39:18.196  SOURCE LENGTH: 11635  -  Edit
  02:39:18.196  MATCH COUNT: 1  -  Edit
  02:39:18.196  
----- SOURCE LINES 1-35 -----  -  Edit
  02:39:18.196  0001 | -- Decompiled with Potassium's decompiler.  -  Edit
  02:39:18.197  0002 |   -  Edit
  02:39:18.197  0003 | local RunService = game:GetService("RunService");  -  Edit
  02:39:18.197  0004 | local Players = game:GetService("Players");  -  Edit
  02:39:18.197  0005 | local HttpService = game:GetService("HttpService");  -  Edit
  02:39:18.197  0006 | local script_Jolt = require(script.Jolt);  -  Edit
  02:39:18.197  0007 | local u1 = RunService:IsServer();  -  Edit
  02:39:18.197  0008 | local u2 = RunService:IsStudio() and not RunService:IsRunning();  -  Edit
  02:39:18.197  0009 | local u3 = {};  -  Edit
  02:39:18.197  0010 | local u4 = {};  -  Edit
  02:39:18.197  0011 | local u5 = {};  -  Edit
  02:39:18.197  0012 | local u6 = {};  -  Edit
  02:39:18.197  0013 | u6.__index = u6;  -  Edit
  02:39:18.197  0014 |   -  Edit
  02:39:18.197  0015 | function u6.__tostring() -- Line: 40  -  Edit
  02:39:18.197  0016 |     return "ServerBridge";  -  Edit
  02:39:18.197  0017 | end;  -  Edit
  02:39:18.197  0018 |   -  Edit
  02:39:18.197  0019 | local u7 = {};  -  Edit
  02:39:18.197  0020 | u7.__index = u7;  -  Edit
  02:39:18.197  0021 |   -  Edit
  02:39:18.197  0022 | function u7.__tostring() -- Line: 45  -  Edit
  02:39:18.197  0023 |     return "ClientBridge";  -  Edit
  02:39:18.197  0024 | end;  -  Edit
  02:39:18.197  0025 |   -  Edit
  02:39:18.197  0026 | local u8 = {};  -  Edit
  02:39:18.197  0027 | u8.__index = u8;  -  Edit
  02:39:18.197  0028 | local v9 = {};  -  Edit
  02:39:18.197  0029 |   -  Edit
  02:39:18.197  0030 | local function Queue(p10, p11, p12) -- Line: 55  -  Edit
  02:39:18.197  0031 |     -- upvalues: Players (copy), u4 (copy)  -  Edit
  02:39:18.197  0032 |     if p10.Parent ~= Players then  -  Edit
  02:39:18.197  0033 |         return;  -  Edit
  02:39:18.197  0034 |     end;  -  Edit
  02:39:18.197  0035 |   -  Edit
  02:39:18.197  
==================================================  -  Edit
  02:39:18.197  OBJECT: ReplicatedStorage.BridgeNet2.Jolt  -  Edit
  02:39:18.197  CLASS: ModuleScript  -  Edit
  02:39:18.197  SOURCE LENGTH: 969  -  Edit
  02:39:18.197  MATCH COUNT: 1  -  Edit
  02:39:18.198  
----- SOURCE LINES 1-33 -----  -  Edit
  02:39:18.198  0001 | -- Decompiled with Potassium's decompiler.  -  Edit
  02:39:18.198  0002 |   -  Edit
  02:39:18.198  0003 | local v1 = {};  -  Edit
  02:39:18.198  0004 | local RunService = game:GetService("RunService");  -  Edit
  02:39:18.198  0005 | local u2 = RunService:IsServer();  -  Edit
  02:39:18.198  0006 | local u3 = RunService:IsClient();  -  Edit
  02:39:18.198  0007 | local u4 = require("@self/Client");  -  Edit
  02:39:18.198  0008 | local u5 = require("@self/Server");  -  Edit
  02:39:18.198  0009 |   -  Edit
  02:39:18.198  0010 | function v1.ReferenceBridge(p6: string) -- Line: 44  -  Edit
  02:39:18.198  0011 |     -- upvalues: u2 (copy), u5 (copy), u3 (copy), u4 (copy)  -  Edit
  02:39:18.198  0012 |     if u2 then  -  Edit
  02:39:18.198  0013 |         return u5.new(p6);  -  Edit
  02:39:18.198  0014 |     end;  -  Edit
  02:39:18.198  0015 |   -  Edit
  02:39:18.198  0016 |     if u3 then  -  Edit
  02:39:18.198  0017 |         return u4.new(p6);  -  Edit
  02:39:18.198  0018 |     end;  -  Edit
  02:39:18.198  0019 |   -  Edit
  02:39:18.198  0020 |     error("Jolt.ReferenceBridge can only be used on the server or the client.");  -  Edit
  02:39:18.198  0021 | end;  -  Edit
  02:39:18.198  0022 |   -  Edit
  02:39:18.198  0023 | function v1.Server(p7: string) -- Line: 55  -  Edit
  02:39:18.198  0024 |     -- upvalues: u2 (copy), u5 (copy)  -  Edit
  02:39:18.198  0025 |     if not u2 then  -  Edit
  02:39:18.198  0026 |         error("Jolt.Server can only be called on the server.");  -  Edit
  02:39:18.198  0027 |     end;  -  Edit
  02:39:18.198  0028 |   -  Edit
  02:39:18.198  0029 |     return u5.new(p7);  -  Edit
  02:39:18.198  0030 | end;  -  Edit
  02:39:18.198  0031 |   -  Edit
  02:39:18.198  0032 | function v1.Client(p8: string) -- Line: 63  -  Edit
  02:39:18.198  0033 |     -- upvalues: u3 (copy), u4 (copy)  -  Edit
  02:39:18.200  
==================================================  -  Edit
  02:39:18.200  OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Bridge  -  Edit
  02:39:18.200  CLASS: ModuleScript  -  Edit
  02:39:18.200  SOURCE LENGTH: 11855  -  Edit
  02:39:18.200  MATCH COUNT: 1  -  Edit
  02:39:18.200  
----- SOURCE LINES 1-36 -----  -  Edit
  02:39:18.200  0001 | -- Decompiled with Potassium's decompiler.  -  Edit
  02:39:18.200  0002 |   -  Edit
  02:39:18.200  0003 | local RunService = game:GetService("RunService");  -  Edit
  02:39:18.200  0004 | local Players = game:GetService("Players");  -  Edit
  02:39:18.200  0005 | local u1 = require("./Utils/Buffers");  -  Edit
  02:39:18.200  0006 | local u2 = require("./Utils/Remotes");  -  Edit
  02:39:18.200  0007 | local u3 = {};  -  Edit
  02:39:18.200  0008 | local u4 = RunService:IsServer();  -  Edit
  02:39:18.200  0009 | u3.MAX_PACKET_BYTES = 8192;  -  Edit
  02:39:18.200  0010 | u3.MAX_PACKET_MESSAGES = 64;  -  Edit
  02:39:18.200  0011 | local u5 = u4 and (1 / 0) or u3.MAX_PACKET_BYTES;  -  Edit
  02:39:18.200  0012 | local u6 = u4 and (1 / 0) or u3.MAX_PACKET_MESSAGES;  -  Edit
  02:39:18.200  0013 | local u7 = {};  -  Edit
  02:39:18.200  0014 | local u8 = {};  -  Edit
  02:39:18.201  0015 | local u9 = nil;  -  Edit
  02:39:18.201  0016 | local u10 = nil;  -  Edit
  02:39:18.201  0017 | local u11 = nil;  -  Edit
  02:39:18.201  0018 | local u12 = nil;  -  Edit
  02:39:18.201  0019 | local u13 = 0;  -  Edit
  02:39:18.201  0020 | local u14 = nil;  -  Edit
  02:39:18.201  0021 | local u15 = {};  -  Edit
  02:39:18.201  0022 | local u16 = nil;  -  Edit
  02:39:18.201  0023 |   -  Edit
  02:39:18.201  0024 | local function WarnThrottled(p17: any, p18: string) -- Line: 53  -  Edit
  02:39:18.201  0025 |     -- upvalues: u15 (copy)  -  Edit
  02:39:18.201  0026 |     local os_clock_ret = os.clock();  -  Edit
  02:39:18.201  0027 |     local v19 = u15[p17];  -  Edit
  02:39:18.201  0028 |   -  Edit
  02:39:18.201  0029 |     if v19 and os_clock_ret - v19 < 60 then  -  Edit
  02:39:18.201  0030 |         return;  -  Edit
  02:39:18.201  0031 |     end;  -  Edit
  02:39:18.201  0032 |   -  Edit
  02:39:18.201  0033 |     u15[p17] = os_clock_ret;  -  Edit
  02:39:18.201  0034 |     warn(p18);  -  Edit
  02:39:18.201  0035 | end;  -  Edit
  02:39:18.201  0036 |   -  Edit
  02:39:18.205  
==================================================  -  Edit
  02:39:18.206  OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Server  -  Edit
  02:39:18.206  CLASS: ModuleScript  -  Edit
  02:39:18.206  SOURCE LENGTH: 17945  -  Edit
  02:39:18.206  MATCH COUNT: 2  -  Edit
  02:39:18.206  
----- SOURCE LINES 357-401 -----  -  Edit
  02:39:18.206  0357 |   -  Edit
  02:39:18.206  0358 |         if not v55.warned then  -  Edit
  02:39:18.206  0359 |             v55.warned = true;  -  Edit
  02:39:18.206  0360 |             warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, v60));  -  Edit
  02:39:18.206  0361 |         end;  -  Edit
  02:39:18.206  0362 |   -  Edit
  02:39:18.206  0363 |         v55.malformed = math_max(0, v55.malformed - (os_clock_ret - v55.malformedAt) * 20) + 20;  -  Edit
  02:39:18.206  0364 |         v55.malformedAt = os_clock_ret;  -  Edit
  02:39:18.206  0365 |   -  Edit
  02:39:18.206  0366 |         if v55.malformed >= 400 then  -  Edit
  02:39:18.206  0367 |             v55.kicked = true;  -  Edit
  02:39:18.206  0368 |             warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "malformed packets"));  -  Edit
  02:39:18.206  0369 |             p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:39:18.206  0370 |         end;  -  Edit
  02:39:18.206  0371 |     end;  -  Edit
  02:39:18.206  0372 |   -  Edit
  02:39:18.206  0373 |     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:39:18.206  0374 |     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:39:18.206  0375 |     Players.PlayerRemoving:Connect(function(p61) -- Line: 309  -  Edit
  02:39:18.206  0376 |         -- upvalues: u10 (ref), u9 (ref)  -  Edit
  02:39:18.206  0377 |         u10[p61] = nil;  -  Edit
  02:39:18.206  0378 |   -  Edit
  02:39:18.206  0379 |         for _, v in pairs(u9) do  -  Edit
  02:39:18.206  0380 |             v._requests[p61] = nil;  -  Edit
  02:39:18.206  0381 |             v._requestIdCounters[p61] = nil;  -  Edit
  02:39:18.206  0382 |         end;  -  Edit
  02:39:18.206  0383 |     end);  -  Edit
  02:39:18.206  0384 | end;  -  Edit
  02:39:18.206  0385 |   -  Edit
  02:39:18.206  0386 | function u1.new(p62: string) -- Line: 318  -  Edit
  02:39:18.206  0387 |     -- upvalues: u7 (ref), Initialize (copy), u9 (copy), u4 (copy), u1 (copy)  -  Edit
  02:39:18.206  0388 |     if not (u7 and u7.Connected) then  -  Edit
  02:39:18.206  0389 |         Initialize();  -  Edit
  02:39:18.206  0390 |     end;  -  Edit
  02:39:18.206  0391 |   -  Edit
  02:39:18.206  0392 |     if u9[p62] then  -  Edit
  02:39:18.206  0393 |         return u9[p62];  -  Edit
  02:39:18.206  0394 |     end;  -  Edit
  02:39:18.206  0395 |   -  Edit
  02:39:18.206  0396 |     local v63 = {  -  Edit
  02:39:18.206  0397 |         OnInvoke = nil,  -  Edit
  02:39:18.206  0398 |         _id = p62,  -  Edit
  02:39:18.206  0399 |         _signal = u4.new(),  -  Edit
  02:39:18.207  0400 |         _requests = {},  -  Edit
  02:39:18.207  0401 |         _requestIdCounters = {}  -  Edit
  02:39:18.328  
==================================================  -  Edit
  02:39:18.328  OBJECT: ReplicatedStorage.Effects.GenericEffects  -  Edit
  02:39:18.328  CLASS: ModuleScript  -  Edit
  02:39:18.328  SOURCE LENGTH: 59054  -  Edit
  02:39:18.328  MATCH COUNT: 1  -  Edit
  02:39:18.328  
----- SOURCE LINES 989-1033 -----  -  Edit
  02:39:18.328  0989 |   -  Edit
  02:39:18.328  0990 |     if v86 == nil then  -  Edit
  02:39:18.328  0991 |         return;  -  Edit
  02:39:18.328  0992 |     end;  -  Edit
  02:39:18.328  0993 |   -  Edit
  02:39:18.328  0994 |     local v88 = __Assets.__Templates.HitEffect:Clone();  -  Edit
  02:39:18.328  0995 |     v88:ScaleTo(12);  -  Edit
  02:39:18.328  0996 |     v88.Parent = workspace.__Extra.__Effects;  -  Edit
  02:39:18.328  0997 |     v88:PivotTo(v86.CFrame);  -  Edit
  02:39:18.328  0998 |     ExtraFunctions.LoadSound("CriticalMelee", {  -  Edit
  02:39:18.328  0999 |         Parent = v88.PrimaryPart  -  Edit
  02:39:18.329  1000 |     });  -  Edit
  02:39:18.329  1001 |     ExtraFunctions.Debris(v88, 1);  -  Edit
  02:39:18.329  1002 |     UtilityEffects.EmitAll(v88);  -  Edit
  02:39:18.329  1003 | end;  -  Edit
  02:39:18.329  1004 |   -  Edit
  02:39:18.329  1005 | function u61.RebirthEffect(u89) -- Line: 1081  -  Edit
  02:39:18.329  1006 |     -- upvalues: ExtraFunctions (copy), DeadEmitter (copy), TweenService (copy)  -  Edit
  02:39:18.329  1007 |     local v90 = {};  -  Edit
  02:39:18.329  1008 |   -  Edit
  02:39:18.329  1009 |     for _, descendant in ipairs(u89.Model:GetDescendants()) do  -  Edit
  02:39:18.329  1010 |         if descendant:IsA("BasePart") then  -  Edit
  02:39:18.329  1011 |             table.insert(v90, descendant);  -  Edit
  02:39:18.329  1012 |         end;  -  Edit
  02:39:18.329  1013 |     end;  -  Edit
  02:39:18.329  1014 |   -  Edit
  02:39:18.329  1015 |     for _, v in ipairs(v90) do  -  Edit
  02:39:18.329  1016 |         local u91 = v:Clone();  -  Edit
  02:39:18.329  1017 |         u91.CollisionGroup = "NoCollide";  -  Edit
  02:39:18.329  1018 |         u91:ClearAllChildren();  -  Edit
  02:39:18.329  1019 |         u91.Anchored = true;  -  Edit
  02:39:18.329  1020 |         u91.Parent = workspace.__Extra.__Effects;  -  Edit
  02:39:18.329  1021 |         ExtraFunctions.Debris(u91, 3);  -  Edit
  02:39:18.329  1022 |         local u92, u93;  -  Edit
  02:39:18.329  1023 |   -  Edit
  02:39:18.329  1024 |         if u89.Color == nil then  -  Edit
  02:39:18.329  1025 |             u92 = DeadEmitter(1, "Aura");  -  Edit
  02:39:18.329  1026 |             u93 = DeadEmitter(1, "Dust");  -  Edit
  02:39:18.329  1027 |         else  -  Edit
  02:39:18.329  1028 |             u92 = DeadEmitter(2, "Aura");  -  Edit
  02:39:18.329  1029 |             u93 = DeadEmitter(2, "Dust");  -  Edit
  02:39:18.329  1030 |         end;  -  Edit
  02:39:18.329  1031 |   -  Edit
  02:39:18.329  1032 |         if u92 then  -  Edit
  02:39:18.329  1033 |             u92.Parent = u91;  -  Edit
  02:39:19.267  
==================================================  -  Edit
  02:39:19.267  OBJECT: ReplicatedStorage.Effects.UtilityEffects  -  Edit
  02:39:19.267  CLASS: ModuleScript  -  Edit
  02:39:19.267  SOURCE LENGTH: 41357  -  Edit
  02:39:19.267  MATCH COUNT: 1  -  Edit
  02:39:19.267  
----- SOURCE LINES 58-102 -----  -  Edit
  02:39:19.267  0058 |                 if Attribute == nil then  -  Edit
  02:39:19.267  0059 |                     if descendant.Transparency < 1 then  -  Edit
  02:39:19.267  0060 |                         Attribute = descendant.Transparency;  -  Edit
  02:39:19.267  0061 |                         descendant:SetAttribute("BaseTransparency", Attribute);  -  Edit
  02:39:19.267  0062 |                         descendant.Transparency = math.max(Attribute, p14);  -  Edit
  02:39:19.267  0063 |                     end;  -  Edit
  02:39:19.267  0064 |                 else  -  Edit
  02:39:19.267  0065 |                     descendant.Transparency = math.max(Attribute, p14);  -  Edit
  02:39:19.267  0066 |                 end;  -  Edit
  02:39:19.267  0067 |             end;  -  Edit
  02:39:19.267  0068 |         end;  -  Edit
  02:39:19.268  0069 |     end,  -  Edit
  02:39:19.268  0070 |   -  Edit
  02:39:19.268  0071 |     scalePartWithParticles = function(p15, p16, p17, p18, u19, u20) -- Line: 93, Name: scalePartWithParticles  -  Edit
  02:39:19.268  0072 |         local TweenService2 = game:GetService("TweenService");  -  Edit
  02:39:19.268  0073 |         local RunService2 = game:GetService("RunService");  -  Edit
  02:39:19.268  0074 |         local v21 = game:GetService("RunService"):IsServer();  -  Edit
  02:39:19.268  0075 |         local u22 = p17 or false;  -  Edit
  02:39:19.268  0076 |         local u23 = p18 or 0.5;  -  Edit
  02:39:19.268  0077 |   -  Edit
  02:39:19.268  0078 |         if not p15 then  -  Edit
  02:39:19.268  0079 |             return;  -  Edit
  02:39:19.268  0080 |         end;  -  Edit
  02:39:19.268  0081 |   -  Edit
  02:39:19.268  0082 |         local function tweenProperty(p24, p25, p26) -- Line: 104  -  Edit
  02:39:19.268  0083 |             -- upvalues: u22 (ref), TweenService2 (copy), u23 (ref), u19 (copy), u20 (copy)  -  Edit
  02:39:19.268  0084 |             if u22 then  -  Edit
  02:39:19.268  0085 |                 local v27 = TweenService2:Create(p24, TweenInfo.new(u23, u19 or Enum.EasingStyle.Linear, u20 or Enum.EasingDirection.InOut), {  -  Edit
  02:39:19.268  0086 |                     [p25] = p26  -  Edit
  02:39:19.268  0087 |                 });  -  Edit
  02:39:19.268  0088 |                 v27:Play();  -  Edit
  02:39:19.268  0089 |   -  Edit
  02:39:19.268  0090 |                 return v27;  -  Edit
  02:39:19.268  0091 |             end;  -  Edit
  02:39:19.268  0092 |   -  Edit
  02:39:19.268  0093 |             p24[p25] = p26;  -  Edit
  02:39:19.268  0094 |         end;  -  Edit
  02:39:19.268  0095 |   -  Edit
  02:39:19.268  0096 |         local function scaleNumberRange(p28, p29) -- Line: 126  -  Edit
  02:39:19.268  0097 |             return NumberRange.new(p28.Min * p29, p28.Max * p29);  -  Edit
  02:39:19.268  0098 |         end;  -  Edit
  02:39:19.268  0099 |   -  Edit
  02:39:19.268  0100 |         tweenProperty(p15, "Size", p15.Size * p16);  -  Edit
  02:39:19.268  0101 |   -  Edit
  02:39:19.268  0102 |         local function scaleNumberSequence(p30, p31) -- Line: 118  -  Edit
  02:39:19.319  
==================================================  -  Edit
  02:39:19.319  OBJECT: ReplicatedStorage.Indexer.Achievements  -  Edit
  02:39:19.319  CLASS: ModuleScript  -  Edit
  02:39:19.319  SOURCE LENGTH: 221177  -  Edit
  02:39:19.319  MATCH COUNT: 1  -  Edit
  02:39:19.319  
----- SOURCE LINES 6138-6182 -----  -  Edit
  02:39:19.319  6138 |         };  -  Edit
  02:39:19.320  6139 |     end;  -  Edit
  02:39:19.320  6140 |   -  Edit
  02:39:19.320  6141 |     v1[i] = {  -  Edit
  02:39:19.320  6142 |         Goal = v3,  -  Edit
  02:39:19.320  6143 |         Diff = v4,  -  Edit
  02:39:19.320  6144 |         DescGoal = "Limit Break " .. v3,  -  Edit
  02:39:19.320  6145 |         RewardText = v7,  -  Edit
  02:39:19.320  6146 |         Reward = {  -  Edit
  02:39:19.320  6147 |             AchievBonus = v8  -  Edit
  02:39:19.320  6148 |         }  -  Edit
  02:39:19.320  6149 |     };  -  Edit
  02:39:19.320  6150 | end;  -  Edit
  02:39:19.320  6151 |   -  Edit
  02:39:19.320  6152 | u2.LimitBreaker = {  -  Edit
  02:39:19.320  6153 |     Name = "Limit Breaker",  -  Edit
  02:39:19.320  6154 |     Desc = "Max rebirth + max level: EXP fills Limit Break",  -  Edit
  02:39:19.320  6155 |     Icon = "rbxassetid://72616829382351",  -  Edit
  02:39:19.320  6156 |     CanC = "Number",  -  Edit
  02:39:19.320  6157 |     GFind = { "GeneralStats", "LimitBreak" },  -  Edit
  02:39:19.320  6158 |     Levels = v1  -  Edit
  02:39:19.320  6159 | };  -  Edit
  02:39:19.320  6160 | local v9 = {};  -  Edit
  02:39:19.320  6161 |   -  Edit
  02:39:19.320  6162 | for _, v in ipairs(require(game:GetService("ReplicatedStorage").Indexer.VeteranVisual).TIERS) do  -  Edit
  02:39:19.320  6163 |     v9[v.Level] = v.Name;  -  Edit
  02:39:19.320  6164 | end;  -  Edit
  02:39:19.320  6165 |   -  Edit
  02:39:19.320  6166 | for i, v in ipairs(u2.TimelessWalker.Levels) do  -  Edit
  02:39:19.320  6167 |     if v9[i] then  -  Edit
  02:39:19.320  6168 |         v.RewardText = "Crown: " .. v9[i];  -  Edit
  02:39:19.320  6169 |     end;  -  Edit
  02:39:19.320  6170 | end;  -  Edit
  02:39:19.320  6171 |   -  Edit
  02:39:19.320  6172 | local v10 = {};  -  Edit
  02:39:19.320  6173 |   -  Edit
  02:39:19.320  6174 | for i, v in ipairs({ { 10, "VeryEasy", 0.25 }, { 20, "VeryEasy", 0.4 }, { 30, "VeryEasy", 0.6 }, { 40, "VeryEasy", 0.8 }, { 50, "VeryEasy", 1 }, { 60, "Easy", 1.5 }, { 70, "Easy", 2 }, { 80, "Easy", 2.5 }, { 90, "Easy", 3 }, { 100, "Easy", 4 }, { 110, "Medium", 5 }, { 120, "Medium", 6 }, { 130, "Medium", 7.5 }, { 140, "Medium", 9 }, { 150, "Medium", 10 }, { 160, "Hard", 12 }, { 170, "Hard", 14 }, { 180, "Hard", 16 }, { 190, "Hard", 18 }, { 200, "Hard", 20 }, { 210, "VeryHard", 21 }, { 220, "VeryHard", 22 }, { 230, "VeryHard", 23 }, { 240, "VeryHard", 24 }, { 250, "Extreme", 25 } }) do  -  Edit
  02:39:19.320  6175 |     local v11 = v[1];  -  Edit
  02:39:19.320  6176 |     local v12 = v[3];  -  Edit
  02:39:19.320  6177 |     v10[i] = {  -  Edit
  02:39:19.320  6178 |         Goal = v11,  -  Edit
  02:39:19.320  6179 |         Diff = v[2],  -  Edit
  02:39:19.320  6180 |         DescGoal = "Floor " .. v11,  -  Edit
  02:39:19.320  6181 |         RewardText = string.format("+%g%% Exp", v12 * 100),  -  Edit
  02:39:19.320  6182 |         Reward = {  -  Edit
  02:39:19.321  
==================================================  -  Edit
  02:39:19.321  OBJECT: ReplicatedStorage.Indexer.AdsInfo  -  Edit
  02:39:19.321  CLASS: ModuleScript  -  Edit
  02:39:19.322  SOURCE LENGTH: 5869  -  Edit
  02:39:19.322  MATCH COUNT: 5  -  Edit
  02:39:19.322  
----- SOURCE LINES 2-46 -----  -  Edit
  02:39:19.322  0002 |   -  Edit
  02:39:19.322  0003 | local u1 = {  -  Edit
  02:39:19.322  0004 |     Enabled = true,  -  Edit
  02:39:19.322  0005 |     Release = "HallowArmy",  -  Edit
  02:39:19.322  0006 |     Attribute = "AdsAllowed",  -  Edit
  02:39:19.322  0007 |     TestAttribute = "AdsTest",  -  Edit
  02:39:19.322  0008 |     ArmTime = 4,  -  Edit
  02:39:19.322  0009 |     BusyTime = 60,  -  Edit
  02:39:19.322  0010 |     IdleOff = 60,  -  Edit
  02:39:19.322  0011 |     BoardTag = "AdBoard",  -  Edit
  02:39:19.322  0012 |     RetryPolicy = { 5, 15, 60, 120 },  -  Edit
  02:39:19.322  0013 |     Groups = {  -  Edit
  02:39:19.322  0014 |         Potion = {  -  Edit
  02:39:19.322  0015 |             PerDay = 3,  -  Edit
  02:39:19.322  0016 |             Gap = 600  -  Edit
  02:39:19.322  0017 |         },  -  Edit
  02:39:19.322  0018 |         QuestReset = {  -  Edit
  02:39:19.322  0019 |             PerDay = 1,  -  Edit
  02:39:19.322  0020 |             Gap = 0  -  Edit
  02:39:19.322  0021 |         },  -  Edit
  02:39:19.322  0022 |         Tickets = {  -  Edit
  02:39:19.322  0023 |             PerDay = 1,  -  Edit
  02:39:19.322  0024 |             Gap = 0  -  Edit
  02:39:19.322  0025 |         }  -  Edit
  02:39:19.322  0026 |     },  -  Edit
  02:39:19.322  0027 |     Points = {  -  Edit
  02:39:19.322  0028 |         Potion = {  -  Edit
  02:39:19.322  0029 |             On = true,  -  Edit
  02:39:19.322  0030 |             Group = "Potion",  -  Edit
  02:39:19.322  0031 |             Placement = nil,  -  Edit
  02:39:19.322  0032 |             Rewards = { "CoinsBoost", "GemsBoost", "ExpBoost", "DropsBoost", "ShadowBoost", "SwordBoost", "AriseTry" }  -  Edit
  02:39:19.322  0033 |         },  -  Edit
  02:39:19.322  0034 |         QuestReset = {  -  Edit
  02:39:19.322  0035 |             On = true,  -  Edit
  02:39:19.322  0036 |             Group = "QuestReset",  -  Edit
  02:39:19.322  0037 |             Placement = nil,  -  Edit
  02:39:19.322  0038 |             Rewards = { "DailyQuestReset" }  -  Edit
  02:39:19.322  0039 |         },  -  Edit
  02:39:19.322  0040 |         Tickets = {  -  Edit
  02:39:19.322  0041 |             On = true,  -  Edit
  02:39:19.322  0042 |             Group = "Tickets",  -  Edit
  02:39:19.322  0043 |             Placement = nil,  -  Edit
  02:39:19.322  0044 |             Rewards = { "Ticket1" }  -  Edit
  02:39:19.322  0045 |         }  -  Edit
  02:39:19.322  0046 |     },  -  Edit
  02:39:19.322  
----- SOURCE LINES 60-104 -----  -  Edit
  02:39:19.322  0060 |         DropsBoost = {  -  Edit
  02:39:19.322  0061 |             Table = "Products",  -  Edit
  02:39:19.323  0062 |             Text = "1 Drops Potion"  -  Edit
  02:39:19.323  0063 |         },  -  Edit
  02:39:19.323  0064 |         ShadowBoost = {  -  Edit
  02:39:19.323  0065 |             Table = "Products",  -  Edit
  02:39:19.323  0066 |             Text = "1 Shadow Potion"  -  Edit
  02:39:19.323  0067 |         },  -  Edit
  02:39:19.323  0068 |         SwordBoost = {  -  Edit
  02:39:19.323  0069 |             Table = "Products",  -  Edit
  02:39:19.323  0070 |             Text = "1 Weapon Potion"  -  Edit
  02:39:19.323  0071 |         },  -  Edit
  02:39:19.323  0072 |         AriseTry = {  -  Edit
  02:39:19.323  0073 |             Table = "Products",  -  Edit
  02:39:19.323  0074 |             Text = "1 +1 Arise Potion"  -  Edit
  02:39:19.323  0075 |         },  -  Edit
  02:39:19.323  0076 |         DailyQuestReset = {  -  Edit
  02:39:19.323  0077 |             Table = "Products",  -  Edit
  02:39:19.323  0078 |             Text = "new Daily Quests",  -  Edit
  02:39:19.323  0079 |             Quest = "Daily"  -  Edit
  02:39:19.323  0080 |         },  -  Edit
  02:39:19.323  0081 |         Ticket1 = {  -  Edit
  02:39:19.323  0082 |             Table = "Ticket",  -  Edit
  02:39:19.323  0083 |             Text = "10 Tickets"  -  Edit
  02:39:19.323  0084 |         }  -  Edit
  02:39:19.323  0085 |     }  -  Edit
  02:39:19.323  0086 | };  -  Edit
  02:39:19.323  0087 |   -  Edit
  02:39:19.323  0088 | function u1.Open(p2) -- Line: 80  -  Edit
  02:39:19.323  0089 |     -- upvalues: u1 (copy)  -  Edit
  02:39:19.323  0090 |     local v3;  -  Edit
  02:39:19.323  0091 |   -  Edit
  02:39:19.323  0092 |     if u1.Enabled == true then  -  Edit
  02:39:19.323  0093 |         v3 = u1.Release == nil and true or p2(u1.Release) == true;  -  Edit
  02:39:19.323  0094 |     else  -  Edit
  02:39:19.323  0095 |         v3 = false;  -  Edit
  02:39:19.323  0096 |     end;  -  Edit
  02:39:19.323  0097 |   -  Edit
  02:39:19.323  0098 |     return v3;  -  Edit
  02:39:19.323  0099 | end;  -  Edit
  02:39:19.323  0100 |   -  Edit
  02:39:19.323  0101 | function u1.Today(p4) -- Line: 84  -  Edit
  02:39:19.323  0102 |     local v5 = (tonumber(p4) or 0) / 86400;  -  Edit
  02:39:19.323  0103 |   -  Edit
  02:39:19.323  0104 |     return math.floor(v5);  -  Edit
  02:39:19.336  
==================================================  -  Edit
  02:39:19.337  OBJECT: ReplicatedStorage.Indexer.BalanceInfo  -  Edit
  02:39:19.337  CLASS: ModuleScript  -  Edit
  02:39:19.337  SOURCE LENGTH: 46568  -  Edit
  02:39:19.337  MATCH COUNT: 80  -  Edit
  02:39:19.337  
----- SOURCE LINES 1054-1098 -----  -  Edit
  02:39:19.337  1054 |         dl = 51,  -  Edit
  02:39:19.337  1055 |         ["dl+"] = 52,  -  Edit
  02:39:19.337  1056 |         sm = 53  -  Edit
  02:39:19.337  1057 |     },  -  Edit
  02:39:19.337  1058 |     WaitToArise = 8,  -  Edit
  02:39:19.337  1059 |     MaxLevel = 1100,  -  Edit
  02:39:19.337  1060 |     MaxAccLevel = 150,  -  Edit
  02:39:19.337  1061 |     MaxStats = 825,  -  Edit
  02:39:19.337  1062 |     DailyQuestAmount = 4,  -  Edit
  02:39:19.337  1063 |     WeeklyQuestAmount = 4,  -  Edit
  02:39:19.337  1064 |     MaxPlayerRank = 53,  -  Edit
  02:39:19.337  1065 |     MaxWUpgrade = 34,  -  Edit
  02:39:19.337  1066 |     MaxSUpgrade = 34,  -  Edit
  02:39:19.337  1067 |     MaxRelicUpgrade = 34,  -  Edit
  02:39:19.337  1068 |     MaxGradeRelic = 390,  -  Edit
  02:39:19.337  1069 |     GemBreakChance = 25,  -  Edit
  02:39:19.337  1070 |     TalentLoadRebirths = {  -  Edit
  02:39:19.337  1071 |         Load3 = 10,  -  Edit
  02:39:19.337  1072 |         Load4 = 10,  -  Edit
  02:39:19.337  1073 |         Load5 = 10,  -  Edit
  02:39:19.337  1074 |         Load6 = 10,  -  Edit
  02:39:19.337  1075 |         Load7 = 10,  -  Edit
  02:39:19.337  1076 |         Load8 = 10,  -  Edit
  02:39:19.337  1077 |         Load9 = 10,  -  Edit
  02:39:19.337  1078 |         Load10 = 10  -  Edit
  02:39:19.337  1079 |     },  -  Edit
  02:39:19.337  1080 |     MaxAutoRankUps = 500,  -  Edit
  02:39:19.337  1081 |     MaxAutoFusions = 1000,  -  Edit
  02:39:19.337  1082 |     MaxCraftRepeats = 100,  -  Edit
  02:39:19.337  1083 |     WeaponDamagePow = 1.085,  -  Edit
  02:39:19.337  1084 |     WeaponCashPow = 1.38,  -  Edit
  02:39:19.337  1085 |     MaxExpeditions = 24,  -  Edit
  02:39:19.337  1086 |     WorldsMaxRanks = { NumberRange.new(1, 7), NumberRange.new(8, 18), NumberRange.new(14, 29) },  -  Edit
  02:39:19.337  1087 |     MaxDG = 30,  -  Edit
  02:39:19.337  1088 |     MaxRebirth = 80,  -  Edit
  02:39:19.337  1089 |     MaxRebirthLevels = 2500,  -  Edit
  02:39:19.337  1090 |     RebirthLevelIncrease = 25,  -  Edit
  02:39:19.337  1091 |     RanksUpgradePrice = {  -  Edit
  02:39:19.337  1092 |         ["8"] = {  -  Edit
  02:39:19.337  1093 |             Ticket = 23,  -  Edit
  02:39:19.337  1094 |             EnchCommon = 179,  -  Edit
  02:39:19.337  1095 |             EnchRare = 59,  -  Edit
  02:39:19.337  1096 |             EnchLegendary = 0  -  Edit
  02:39:19.337  1097 |         },  -  Edit
  02:39:19.337  1098 |         ["9"] = {  -  Edit
  02:39:19.337  
----- SOURCE LINES 1798-1842 -----  -  Edit
  02:39:19.338  1798 |             Ticket = 169  -  Edit
  02:39:19.338  1799 |         },  -  Edit
  02:39:19.338  1800 |         {  -  Edit
  02:39:19.338  1801 |             Gems = 1e87,  -  Edit
  02:39:19.338  1802 |             Ticket = 171  -  Edit
  02:39:19.338  1803 |         },  -  Edit
  02:39:19.338  1804 |         {  -  Edit
  02:39:19.338  1805 |             Gems = 1e89,  -  Edit
  02:39:19.338  1806 |             Ticket = 173  -  Edit
  02:39:19.338  1807 |         },  -  Edit
  02:39:19.338  1808 |         {  -  Edit
  02:39:19.338  1809 |             Gems = 1e91,  -  Edit
  02:39:19.338  1810 |             Ticket = 175  -  Edit
  02:39:19.338  1811 |         }  -  Edit
  02:39:19.338  1812 |     },  -  Edit
  02:39:19.338  1813 |     DungeonWeaponRank = { 3, 3, 3, 3, 4, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 18, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30 },  -  Edit
  02:39:19.338  1814 |     Rebirth_Titles = {  -  Edit
  02:39:19.338  1815 |         {  -  Edit
  02:39:19.338  1816 |             Rebirths = 1,  -  Edit
  02:39:19.338  1817 |             Titles = { "LevelMonarch", "RebirthInitiate" }  -  Edit
  02:39:19.338  1818 |         },  -  Edit
  02:39:19.338  1819 |         {  -  Edit
  02:39:19.338  1820 |             Rebirths = 3,  -  Edit
  02:39:19.338  1821 |             Titles = { "RebirthAdept" }  -  Edit
  02:39:19.338  1822 |         },  -  Edit
  02:39:19.338  1823 |         {  -  Edit
  02:39:19.338  1824 |             Rebirths = 5,  -  Edit
  02:39:19.338  1825 |             Titles = { "RebirthMaster", "CosmicDeity" }  -  Edit
  02:39:19.338  1826 |         },  -  Edit
  02:39:19.338  1827 |         {  -  Edit
  02:39:19.338  1828 |             Rebirths = 7,  -  Edit
  02:39:19.338  1829 |             Titles = { "RebirthAscendant" }  -  Edit
  02:39:19.338  1830 |         },  -  Edit
  02:39:19.338  1831 |         {  -  Edit
  02:39:19.338  1832 |             Rebirths = 10,  -  Edit
  02:39:19.338  1833 |             Titles = { "RebirthTranscendent" }  -  Edit
  02:39:19.338  1834 |         },  -  Edit
  02:39:19.338  1835 |         {  -  Edit
  02:39:19.338  1836 |             Rebirths = 13,  -  Edit
  02:39:19.338  1837 |             Titles = { "PrimalOmega", "RebirthEternal" }  -  Edit
  02:39:19.338  1838 |         },  -  Edit
  02:39:19.338  1839 |         {  -  Edit
  02:39:19.338  1840 |             Rebirths = 15,  -  Edit
  02:39:19.338  1841 |             Titles = { "RebirthMythic" }  -  Edit
  02:39:19.338  1842 |         },  -  Edit
  02:39:19.338  
----- SOURCE LINES 1844-1888 -----  -  Edit
  02:39:19.338  1844 |             Rebirths = 17,  -  Edit
  02:39:19.338  1845 |             Titles = { "RebirthOmniSoul" }  -  Edit
  02:39:19.338  1846 |         },  -  Edit
  02:39:19.338  1847 |         {  -  Edit
  02:39:19.338  1848 |             Rebirths = 19,  -  Edit
  02:39:19.338  1849 |             Titles = { "AstralOverseer" }  -  Edit
  02:39:19.339  1850 |         },  -  Edit
  02:39:19.339  1851 |         {  -  Edit
  02:39:19.339  1852 |             Rebirths = 20,  -  Edit
  02:39:19.339  1853 |             Titles = { "RebirthPrimeDeity" }  -  Edit
  02:39:19.339  1854 |         },  -  Edit
  02:39:19.339  1855 |         {  -  Edit
  02:39:19.339  1856 |             Rebirths = 22,  -  Edit
  02:39:19.339  1857 |             Titles = { "RebirthCosmicEon" }  -  Edit
  02:39:19.339  1858 |         },  -  Edit
  02:39:19.339  1859 |         {  -  Edit
  02:39:19.339  1860 |             Rebirths = 24,  -  Edit
  02:39:19.339  1861 |             Titles = { "RebirthAstralOverlord" }  -  Edit
  02:39:19.339  1862 |         },  -  Edit
  02:39:19.339  1863 |         {  -  Edit
  02:39:19.339  1864 |             Rebirths = 25,  -  Edit
  02:39:19.339  1865 |             Titles = { "VoidParagon" }  -  Edit
  02:39:19.339  1866 |         },  -  Edit
  02:39:19.339  1867 |         {  -  Edit
  02:39:19.339  1868 |             Rebirths = 26,  -  Edit
  02:39:19.339  1869 |             Titles = { "RebirthInfiniteParagon" }  -  Edit
  02:39:19.339  1870 |         },  -  Edit
  02:39:19.339  1871 |         {  -  Edit
  02:39:19.339  1872 |             Rebirths = 28,  -  Edit
  02:39:19.339  1873 |             Titles = { "RebirthVoidSingularity" }  -  Edit
  02:39:19.339  1874 |         },  -  Edit
  02:39:19.339  1875 |         {  -  Edit
  02:39:19.339  1876 |             Rebirths = 30,  -  Edit
  02:39:19.339  1877 |             Titles = { "RebirthGenesisArchitect" }  -  Edit
  02:39:19.339  1878 |         },  -  Edit
  02:39:19.339  1879 |         {  -  Edit
  02:39:19.339  1880 |             Rebirths = 31,  -  Edit
  02:39:19.339  1881 |             Titles = { "GenesisArchitect" }  -  Edit
  02:39:19.339  1882 |         },  -  Edit
  02:39:19.339  1883 |         {  -  Edit
  02:39:19.339  1884 |             Rebirths = 32,  -  Edit
  02:39:19.339  1885 |             Titles = { "RebirthOmniversalSovereign" }  -  Edit
  02:39:19.339  1886 |         },  -  Edit
  02:39:19.339  1887 |         {  -  Edit
  02:39:19.339  1888 |             Rebirths = 34,  -  Edit
  02:39:19.339  
----- SOURCE LINES 1889-1933 -----  -  Edit
  02:39:19.339  1889 |             Titles = { "RebirthAbsoluteOrigin" }  -  Edit
  02:39:19.339  1890 |         },  -  Edit
  02:39:19.339  1891 |         {  -  Edit
  02:39:19.339  1892 |             Rebirths = 37,  -  Edit
  02:39:19.339  1893 |             Titles = { "RebirthParadoxEternal", "AbsoluteSingularity" }  -  Edit
  02:39:19.339  1894 |         },  -  Edit
  02:39:19.339  1895 |         {  -  Edit
  02:39:19.339  1896 |             Rebirths = 40,  -  Edit
  02:39:19.339  1897 |             Titles = { "RebirthTimelessAxiom" }  -  Edit
  02:39:19.339  1898 |         },  -  Edit
  02:39:19.339  1899 |         {  -  Edit
  02:39:19.339  1900 |             Rebirths = 43,  -  Edit
  02:39:19.340  1901 |             Titles = { "RebirthEternalNexus", "TranscendentZenith" }  -  Edit
  02:39:19.340  1902 |         },  -  Edit
  02:39:19.340  1903 |         {  -  Edit
  02:39:19.340  1904 |             Rebirths = 46,  -  Edit
  02:39:19.340  1905 |             Titles = { "RebirthCelestialZenith" }  -  Edit
  02:39:19.340  1906 |         },  -  Edit
  02:39:19.340  1907 |         {  -  Edit
  02:39:19.340  1908 |             Rebirths = 49,  -  Edit
  02:39:19.340  1909 |             Titles = { "RebirthDimensionalWeaver", "OmniversalSovereign" }  -  Edit
  02:39:19.340  1910 |         },  -  Edit
  02:39:19.340  1911 |         {  -  Edit
  02:39:19.340  1912 |             Rebirths = 52,  -  Edit
  02:39:19.340  1913 |             Titles = { "RebirthChaosMonarch" }  -  Edit
  02:39:19.340  1914 |         },  -  Edit
  02:39:19.340  1915 |         {  -  Edit
  02:39:19.340  1916 |             Rebirths = 55,  -  Edit
  02:39:19.340  1917 |             Titles = { "RebirthInfiniteSource", "InfinityApex" }  -  Edit
  02:39:19.340  1918 |         },  -  Edit
  02:39:19.340  1919 |         {  -  Edit
  02:39:19.340  1920 |             Rebirths = 58,  -  Edit
  02:39:19.340  1921 |             Titles = { "RebirthTheAbsolute" }  -  Edit
  02:39:19.340  1922 |         },  -  Edit
  02:39:19.340  1923 |         {  -  Edit
  02:39:19.340  1924 |             Rebirths = 60,  -  Edit
  02:39:19.340  1925 |             Titles = { "ExaltedCreator" }  -  Edit
  02:39:19.340  1926 |         },  -  Edit
  02:39:19.340  1927 |         {  -  Edit
  02:39:19.340  1928 |             Rebirths = 61,  -  Edit
  02:39:19.340  1929 |             Titles = { "RebirthPrimordialCycle" }  -  Edit
  02:39:19.340  1930 |         },  -  Edit
  02:39:19.340  1931 |         {  -  Edit
  02:39:19.340  1932 |             Rebirths = 64,  -  Edit
  02:39:19.340  1933 |             Titles = { "RebirthAstralRequiem" }  -  Edit
  02:39:19.340  
----- SOURCE LINES 1936-1980 -----  -  Edit
  02:39:19.340  1936 |             Rebirths = 67,  -  Edit
  02:39:19.340  1937 |             Titles = { "RebirthVoidAscension" }  -  Edit
  02:39:19.340  1938 |         },  -  Edit
  02:39:19.340  1939 |         {  -  Edit
  02:39:19.340  1940 |             Rebirths = 70,  -  Edit
  02:39:19.340  1941 |             Titles = { "RebirthEternalMonarch" }  -  Edit
  02:39:19.340  1942 |         },  -  Edit
  02:39:19.340  1943 |         {  -  Edit
  02:39:19.340  1944 |             Rebirths = 73,  -  Edit
  02:39:19.340  1945 |             Titles = { "RebirthAbyssalCrown" }  -  Edit
  02:39:19.340  1946 |         },  -  Edit
  02:39:19.340  1947 |         {  -  Edit
  02:39:19.340  1948 |             Rebirths = 76,  -  Edit
  02:39:19.340  1949 |             Titles = { "RebirthEclipseEternity" }  -  Edit
  02:39:19.340  1950 |         },  -  Edit
  02:39:19.340  1951 |         {  -  Edit
  02:39:19.340  1952 |             Rebirths = 80,  -  Edit
  02:39:19.340  1953 |             Titles = { "RebirthFinalCycle" }  -  Edit
  02:39:19.340  1954 |         },  -  Edit
  02:39:19.341  1955 |         {  -  Edit
  02:39:19.341  1956 |             Rebirths = 85,  -  Edit
  02:39:19.341  1957 |             Titles = { "RebirthBloodMoonCycle" }  -  Edit
  02:39:19.341  1958 |         },  -  Edit
  02:39:19.341  1959 |         {  -  Edit
  02:39:19.341  1960 |             Rebirths = 90,  -  Edit
  02:39:19.341  1961 |             Titles = { "RebirthSystemBreaker" }  -  Edit
  02:39:19.341  1962 |         },  -  Edit
  02:39:19.341  1963 |         {  -  Edit
  02:39:19.341  1964 |             Rebirths = 95,  -  Edit
  02:39:19.341  1965 |             Titles = { "RebirthSecondAwakening" }  -  Edit
  02:39:19.341  1966 |         },  -  Edit
  02:39:19.341  1967 |         {  -  Edit
  02:39:19.341  1968 |             Rebirths = 100,  -  Edit
  02:39:19.341  1969 |             Titles = { "RebirthHundredLives" }  -  Edit
  02:39:19.341  1970 |         }  -  Edit
  02:39:19.341  1971 |     }  -  Edit
  02:39:19.341  1972 | };  -  Edit
  02:39:19.341  1973 | require(game:GetService("ReplicatedStorage").Indexer.ReleaseCaps).Apply(v1, "MaxRebirth", { {  -  Edit
  02:39:19.341  1974 |         Release = "BloodMoon",  -  Edit
  02:39:19.341  1975 |         Value = 85  -  Edit
  02:39:19.341  1976 |     }, {  -  Edit
  02:39:19.341  1977 |         Release = "Architect",  -  Edit
  02:39:19.341  1978 |         Value = 100  -  Edit
  02:39:19.341  1979 |     } });  -  Edit
  02:39:19.341  1980 | v1.AwakenedTopGap = 17;  -  Edit
  02:39:19.345  
==================================================  -  Edit
  02:39:19.345  OBJECT: ReplicatedStorage.Indexer.BasicInfos  -  Edit
  02:39:19.345  CLASS: ModuleScript  -  Edit
  02:39:19.345  SOURCE LENGTH: 21501  -  Edit
  02:39:19.345  MATCH COUNT: 1  -  Edit
  02:39:19.345  
----- SOURCE LINES 556-600 -----  -  Edit
  02:39:19.345  0556 |     },  -  Edit
  02:39:19.345  0557 |     CutsceneOpt = {  -  Edit
  02:39:19.345  0558 |         Default = false  -  Edit
  02:39:19.345  0559 |     },  -  Edit
  02:39:19.345  0560 |     Gifts = {  -  Edit
  02:39:19.345  0561 |         Default = false  -  Edit
  02:39:19.345  0562 |     },  -  Edit
  02:39:19.345  0563 |     SkipEntrance = {  -  Edit
  02:39:19.345  0564 |         Default = false  -  Edit
  02:39:19.345  0565 |     },  -  Edit
  02:39:19.345  0566 |     FastSpin = {  -  Edit
  02:39:19.345  0567 |         Default = false  -  Edit
  02:39:19.345  0568 |     },  -  Edit
  02:39:19.345  0569 |     MobileShiftLock = {  -  Edit
  02:39:19.345  0570 |         Default = false  -  Edit
  02:39:19.345  0571 |     },  -  Edit
  02:39:19.345  0572 |     AutoRebirth = {  -  Edit
  02:39:19.345  0573 |         Default = false  -  Edit
  02:39:19.345  0574 |     },  -  Edit
  02:39:19.345  0575 |     CCLucky = {  -  Edit
  02:39:19.345  0576 |         Default = false  -  Edit
  02:39:19.345  0577 |     },  -  Edit
  02:39:19.345  0578 |     AutoDestroyin = {  -  Edit
  02:39:19.345  0579 |         Default = false  -  Edit
  02:39:19.345  0580 |     },  -  Edit
  02:39:19.345  0581 |     ShadowDestroyRank = {  -  Edit
  02:39:19.345  0582 |         Default = 0  -  Edit
  02:39:19.346  0583 |     },  -  Edit
  02:39:19.346  0584 |     WeaponDestroyRank = {  -  Edit
  02:39:19.346  0585 |         Default = 0  -  Edit
  02:39:19.346  0586 |     },  -  Edit
  02:39:19.346  0587 |     AutoDestroy = {  -  Edit
  02:39:19.346  0588 |         Default = {}  -  Edit
  02:39:19.346  0589 |     },  -  Edit
  02:39:19.346  0590 |     AutoDestroyW = {  -  Edit
  02:39:19.346  0591 |         Default = {}  -  Edit
  02:39:19.346  0592 |     },  -  Edit
  02:39:19.346  0593 |     AutoDestroyR = {  -  Edit
  02:39:19.346  0594 |         Default = {}  -  Edit
  02:39:19.346  0595 |     },  -  Edit
  02:39:19.346  0596 |     AutoDestroyA = {  -  Edit
  02:39:19.346  0597 |         Default = {}  -  Edit
  02:39:19.346  0598 |     },  -  Edit
  02:39:19.346  0599 |     AutoLock = {  -  Edit
  02:39:19.346  0600 |         Default = {}  -  Edit
  02:39:19.455  
==================================================  -  Edit
  02:39:19.455  OBJECT: ReplicatedStorage.Indexer.DungeonInfo  -  Edit
  02:39:19.456  CLASS: ModuleScript  -  Edit
  02:39:19.456  SOURCE LENGTH: 136996  -  Edit
  02:39:19.456  MATCH COUNT: 2  -  Edit
  02:39:19.456  
----- SOURCE LINES 1372-1416 -----  -  Edit
  02:39:19.456  1372 |                 }  -  Edit
  02:39:19.456  1373 |             },  -  Edit
  02:39:19.456  1374 |             HurricaneToken = {  -  Edit
  02:39:19.456  1375 |                 Chance = 100,  -  Edit
  02:39:19.456  1376 |                 Type = "Items",  -  Edit
  02:39:19.456  1377 |                 DropName = "HurricaneToken",  -  Edit
  02:39:19.456  1378 |                 OnlyWorld = 13,  -  Edit
  02:39:19.456  1379 |                 IsToken = true,  -  Edit
  02:39:19.456  1380 |                 Amount = NumberRange.new(2, 5)  -  Edit
  02:39:19.456  1381 |             },  -  Edit
  02:39:19.456  1382 |             DgSlimeRune = {  -  Edit
  02:39:19.456  1383 |                 Amount = 1,  -  Edit
  02:39:19.456  1384 |                 Chance = 30,  -  Edit
  02:39:19.456  1385 |                 Type = "Items",  -  Edit
  02:39:19.456  1386 |                 DropName = "DgSlimeRune"  -  Edit
  02:39:19.456  1387 |             },  -  Edit
  02:39:19.456  1388 |             RebirthCore = {  -  Edit
  02:39:19.456  1389 |                 Amount = 1,  -  Edit
  02:39:19.456  1390 |                 Chance = 60,  -  Edit
  02:39:19.456  1391 |                 Type = "Relics",  -  Edit
  02:39:19.456  1392 |                 OnlyBoss = true,  -  Edit
  02:39:19.456  1393 |                 DropName = "RebirthCore",  -  Edit
  02:39:19.456  1394 |                 OnlyWorld = 13  -  Edit
  02:39:19.456  1395 |             }  -  Edit
  02:39:19.456  1396 |         },  -  Edit
  02:39:19.456  1397 |         EnemyPool = { "Slime1", "Slime2", "Slime3" },  -  Edit
  02:39:19.456  1398 |         MapPool = { "DarkDungeon", "SlimeDungeon" },  -  Edit
  02:39:19.456  1399 |         Rejoin = {  -  Edit
  02:39:19.456  1400 |             Gems = 1.5995e18,  -  Edit
  02:39:19.456  1401 |             Tickets = 15  -  Edit
  02:39:19.456  1402 |         }  -  Edit
  02:39:19.456  1403 |     },  -  Edit
  02:39:19.456  1404 |     JJKWorld = {  -  Edit
  02:39:19.456  1405 |         Boss = "Jugo",  -  Edit
  02:39:19.456  1406 |         DoubleBoss = "JinWoo",  -  Edit
  02:39:19.456  1407 |         Rewards = {  -  Edit
  02:39:19.456  1408 |             Coins = {  -  Edit
  02:39:19.456  1409 |                 Name = "Cash",  -  Edit
  02:39:19.456  1410 |                 Icon = "rbxassetid://82853822197688",  -  Edit
  02:39:19.457  1411 |                 Order = 99,  -  Edit
  02:39:19.457  1412 |                 Type = "Currency",  -  Edit
  02:39:19.457  1413 |                 Rarity = "Common"  -  Edit
  02:39:19.457  1414 |             },  -  Edit
  02:39:19.457  1415 |             Gems = {  -  Edit
  02:39:19.457  1416 |                 Name = "Gems",  -  Edit
  02:39:19.528  
==================================================  -  Edit
  02:39:19.528  OBJECT: ReplicatedStorage.Indexer.GuideInfo  -  Edit
  02:39:19.528  CLASS: ModuleScript  -  Edit
  02:39:19.528  SOURCE LENGTH: 60497  -  Edit
  02:39:19.528  MATCH COUNT: 10  -  Edit
  02:39:19.528  
----- SOURCE LINES 169-213 -----  -  Edit
  02:39:19.528  0169 |     end;  -  Edit
  02:39:19.528  0170 |   -  Edit
  02:39:19.528  0171 |     for i, v in v33.Progress or {} do  -  Edit
  02:39:19.528  0172 |         local v34 = tonumber(string.match(i, "^" .. p31 .. "(%d+)$"));  -  Edit
  02:39:19.528  0173 |   -  Edit
  02:39:19.528  0174 |         if v34 and (type(v) == "table" and ((v.Current or 0) < (v.Max or 1) and p32 < v34)) then  -  Edit
  02:39:19.528  0175 |             return v34;  -  Edit
  02:39:19.528  0176 |         end;  -  Edit
  02:39:19.528  0177 |     end;  -  Edit
  02:39:19.528  0178 |   -  Edit
  02:39:19.528  0179 |     return nil;  -  Edit
  02:39:19.528  0180 | end;  -  Edit
  02:39:19.528  0181 |   -  Edit
  02:39:19.528  0182 | local function FreeTalents(p35) -- Line: 175  -  Edit
  02:39:19.528  0183 |     -- upvalues: BalanceInfo (copy), Talents (copy)  -  Edit
  02:39:19.528  0184 |     local v36 = p35.Get("Level") or 0;  -  Edit
  02:39:19.528  0185 |     local v37 = p35.Get("Rebirths") or 0;  -  Edit
  02:39:19.528  0186 |     local v38 = p35.Get("TalentsLoads", p35.Get("Equips", "Talents") or "Load1") or {};  -  Edit
  02:39:19.528  0187 |     local MaxLevel = BalanceInfo.MaxLevel;  -  Edit
  02:39:19.528  0188 |     local math_floor_ret = math.floor(v37 * BalanceInfo.RebirthLevelIncrease);  -  Edit
  02:39:19.528  0189 |     local v39 = MaxLevel + math.clamp(math_floor_ret, 0, BalanceInfo.MaxRebirthLevels);  -  Edit
  02:39:19.528  0190 |     local v40 = 0;  -  Edit
  02:39:19.528  0191 |   -  Edit
  02:39:19.528  0192 |     for i, v in Talents do  -  Edit
  02:39:19.528  0193 |         if type(v) == "table" and (type(v.Skills) == "table" and p35.IsOpen(v.Release)) then  -  Edit
  02:39:19.528  0194 |             local v41 = v.Level or 0;  -  Edit
  02:39:19.529  0195 |   -  Edit
  02:39:19.529  0196 |             if (v41 <= v36 or v37 >= 1 and v41 <= v39) and type(v38[i]) ~= "string" then  -  Edit
  02:39:19.529  0197 |                 v40 = v40 + 1;  -  Edit
  02:39:19.529  0198 |             end;  -  Edit
  02:39:19.529  0199 |         end;  -  Edit
  02:39:19.529  0200 |     end;  -  Edit
  02:39:19.529  0201 |   -  Edit
  02:39:19.529  0202 |     return v40;  -  Edit
  02:39:19.529  0203 | end;  -  Edit
  02:39:19.529  0204 |   -  Edit
  02:39:19.529  0205 | local function StatRoom(p42) -- Line: 215  -  Edit
  02:39:19.529  0206 |     -- upvalues: StatsInfo (copy)  -  Edit
  02:39:19.529  0207 |     if (p42.Get("SkillPoints") or 0) <= 0 then  -  Edit
  02:39:19.529  0208 |         return false;  -  Edit
  02:39:19.529  0209 |     end;  -  Edit
  02:39:19.529  0210 |   -  Edit
  02:39:19.529  0211 |     local v43 = p42.MaxStat();  -  Edit
  02:39:19.529  0212 |   -  Edit
  02:39:19.529  0213 |     for i in StatsInfo.Info do  -  Edit
  02:39:19.529  
----- SOURCE LINES 698-742 -----  -  Edit
  02:39:19.529  0698 |         Title = "Pick a new talent",  -  Edit
  02:39:19.529  0699 |         Why = "Your level unlocked a talent. Picking one is free.",  -  Edit
  02:39:19.529  0700 |         Go = {  -  Edit
  02:39:19.529  0701 |             Window = "talents"  -  Edit
  02:39:19.529  0702 |         },  -  Edit
  02:39:19.529  0703 |   -  Edit
  02:39:19.529  0704 |         Check = function(p107) -- Line: 518, Name: Check  -  Edit
  02:39:19.529  0705 |             -- upvalues: FreeTalents (copy)  -  Edit
  02:39:19.529  0706 |             local v108 = FreeTalents(p107);  -  Edit
  02:39:19.529  0707 |   -  Edit
  02:39:19.529  0708 |             return v108 > 0 and {  -  Edit
  02:39:19.529  0709 |                 Detail = v108 .. " FREE"  -  Edit
  02:39:19.529  0710 |             } or false;  -  Edit
  02:39:19.529  0711 |         end  -  Edit
  02:39:19.529  0712 |     },  -  Edit
  02:39:19.529  0713 |     {  -  Edit
  02:39:19.529  0714 |         Id = "rebirth_ready",  -  Edit
  02:39:19.529  0715 |         Group = "Power",  -  Edit
  02:39:19.529  0716 |         Icon = "Upgrade",  -  Edit
  02:39:19.529  0717 |         Title = "Rebirth is ready",  -  Edit
  02:39:19.529  0718 |         Why = "Go back to level 1 for more stat points, more Exp and a higher level cap.",  -  Edit
  02:39:19.529  0719 |         Go = {  -  Edit
  02:39:19.529  0720 |             Window = "stats"  -  Edit
  02:39:19.529  0721 |         },  -  Edit
  02:39:19.530  0722 |   -  Edit
  02:39:19.530  0723 |         Check = function(p109) -- Line: 528, Name: Check  -  Edit
  02:39:19.530  0724 |             return p109.CanRebirth();  -  Edit
  02:39:19.530  0725 |         end  -  Edit
  02:39:19.530  0726 |     },  -  Edit
  02:39:19.530  0727 |     {  -  Edit
  02:39:19.530  0728 |         Id = "limit_break",  -  Edit
  02:39:19.530  0729 |         Group = "Power",  -  Edit
  02:39:19.530  0730 |         Icon = "rbxassetid://72616829382351",  -  Edit
  02:39:19.530  0731 |         Title = "You broke the limit",  -  Edit
  02:39:19.530  0732 |         Why = "Your EXP now fills Limit Break levels. Every level gives a reward.",  -  Edit
  02:39:19.530  0733 |         Go = {  -  Edit
  02:39:19.530  0734 |             Window = "achievements"  -  Edit
  02:39:19.530  0735 |         },  -  Edit
  02:39:19.530  0736 |   -  Edit
  02:39:19.530  0737 |         Check = function(p110) -- Line: 538, Name: Check  -  Edit
  02:39:19.530  0738 |             -- upvalues: LimitBreak (copy)  -  Edit
  02:39:19.530  0739 |             local v111 = p110.LimitBreak() and ((p110.Stat(LimitBreak.Stat) or 0) < 1 and {  -  Edit
  02:39:19.530  0740 |                 Detail = "NEW"  -  Edit
  02:39:19.530  0741 |             } or false);  -  Edit
  02:39:19.530  0742 |   -  Edit
  02:39:19.530  
----- SOURCE LINES 776-820 -----  -  Edit
  02:39:19.530  0776 |                 else  -  Edit
  02:39:19.530  0777 |                     v117 = string.format("Next level: +%d Shadow & Weapon Lv. Farm EXP in dungeons and Boss Rush.", v115);  -  Edit
  02:39:19.530  0778 |                 end;  -  Edit
  02:39:19.530  0779 |             end;  -  Edit
  02:39:19.530  0780 |   -  Edit
  02:39:19.530  0781 |             v116.Why = v117;  -  Edit
  02:39:19.530  0782 |   -  Edit
  02:39:19.530  0783 |             return v116;  -  Edit
  02:39:19.530  0784 |         end  -  Edit
  02:39:19.530  0785 |     },  -  Edit
  02:39:19.530  0786 |     {  -  Edit
  02:39:19.530  0787 |         Id = "limit_break_info",  -  Edit
  02:39:19.530  0788 |         Group = "Power",  -  Edit
  02:39:19.530  0789 |         Icon = "rbxassetid://72616829382351",  -  Edit
  02:39:19.530  0790 |         Release = "HallowArmy",  -  Edit
  02:39:19.530  0791 |         Title = "How Limit Break works",  -  Edit
  02:39:19.530  0792 |         Why = "On your last rebirth at max level, EXP fills Limit Break levels with Gear Tomes.",  -  Edit
  02:39:19.530  0793 |         Go = {  -  Edit
  02:39:19.530  0794 |             Window = "achievements"  -  Edit
  02:39:19.530  0795 |         },  -  Edit
  02:39:19.530  0796 |   -  Edit
  02:39:19.530  0797 |         Check = function(p118) -- Line: 574, Name: Check  -  Edit
  02:39:19.530  0798 |             -- upvalues: LimitBreak (copy), BalanceInfo (copy)  -  Edit
  02:39:19.530  0799 |             if not p118.LimitBreak() then  -  Edit
  02:39:19.530  0800 |                 return (p118.Get("Rebirths") or 0) >= BalanceInfo.MaxRebirth and {  -  Edit
  02:39:19.531  0801 |                     Detail = "INFO"  -  Edit
  02:39:19.531  0802 |                 } or false;  -  Edit
  02:39:19.531  0803 |             end;  -  Edit
  02:39:19.531  0804 |   -  Edit
  02:39:19.531  0805 |             local v119 = LimitBreak.ExpIgnore.HeavenlyExp == false and "Tome of Knowledge EXP doesn\'t count in Limit Break." or "Heavenly Ascendant & Tome EXP don\'t count in Limit Break.";  -  Edit
  02:39:19.531  0806 |             local v120 = tonumber(p118.Stat(LimitBreak.Stat)) or 0;  -  Edit
  02:39:19.531  0807 |             local math_floor_ret = math.floor(v120);  -  Edit
  02:39:19.531  0808 |             local v121 = LimitBreak.CatchUpRef();  -  Edit
  02:39:19.531  0809 |             local v122 = LimitBreak.CatchUpText(LimitBreak.CatchUpMult(math_floor_ret, v121));  -  Edit
  02:39:19.531  0810 |   -  Edit
  02:39:19.531  0811 |             return (v122 == nil or v121 == nil) and {  -  Edit
  02:39:19.531  0812 |                 Detail = "INFO",  -  Edit
  02:39:19.531  0813 |                 Why = v119  -  Edit
  02:39:19.531  0814 |             } or {  -  Edit
  02:39:19.531  0815 |                 Detail = v122 .. " EXP",  -  Edit
  02:39:19.531  0816 |                 Why = string.format("Catch-up: %s Limit Break EXP, %d levels behind the top %d.", v122, v121 - math_floor_ret, LimitBreak.CatchUp.RefRank)  -  Edit
  02:39:19.531  0817 |             };  -  Edit
  02:39:19.531  0818 |         end  -  Edit
  02:39:19.531  0819 |     },  -  Edit
  02:39:19.531  0820 |     {  -  Edit
  02:39:19.531  
----- SOURCE LINES 1855-1899 -----  -  Edit
  02:39:19.531  1855 |                         Text = "Check Shadow Level and Weapon Level."  -  Edit
  02:39:19.531  1856 |                     }, {  -  Edit
  02:39:19.531  1857 |                         Title = "EXP accessories",  -  Edit
  02:39:19.531  1858 |                         Text = "Bloodmoon Manor completion rewards."  -  Edit
  02:39:19.531  1859 |                     }, {  -  Edit
  02:39:19.531  1860 |                         Title = "Use Gear Tomes",  -  Edit
  02:39:19.531  1861 |                         Text = "Each gives 500 EXP to equipped gear."  -  Edit
  02:39:19.531  1862 |                     }, {  -  Edit
  02:39:19.531  1863 |                         Title = "Next: grow both sides",  -  Edit
  02:39:19.531  1864 |                         Text = "Level accessories; compare new relics."  -  Edit
  02:39:19.531  1865 |                     } }  -  Edit
  02:39:19.531  1866 |             },  -  Edit
  02:39:19.531  1867 |             {  -  Edit
  02:39:19.531  1868 |                 Id = "build_limit",  -  Edit
  02:39:19.531  1869 |                 Title = "Limit Break build",  -  Edit
  02:39:19.531  1870 |                 Icon = "rbxassetid://139595881578302",  -  Edit
  02:39:19.531  1871 |                 Why = "Max rebirth: turn EXP into power.",  -  Edit
  02:39:19.531  1872 |                 Release = "HallowArmy",  -  Edit
  02:39:19.531  1873 |                 Steps = { {  -  Edit
  02:39:19.531  1874 |                         Title = "Reach your current cap",  -  Edit
  02:39:19.531  1875 |                         Text = "Maximum rebirth and maximum level."  -  Edit
  02:39:19.531  1876 |                     }, {  -  Edit
  02:39:19.531  1877 |                         Title = "Save your damage Team",  -  Edit
  02:39:19.532  1878 |                         Text = "Teams > NEW TEAM > Current Build."  -  Edit
  02:39:19.532  1879 |                     }, {  -  Edit
  02:39:19.532  1880 |                         Title = "Build an EXP Team",  -  Edit
  02:39:19.532  1881 |                         Text = "Teams > NEW TEAM > EXP."  -  Edit
  02:39:19.532  1882 |                     }, {  -  Edit
  02:39:19.532  1883 |                         Title = "Equip EXP gear",  -  Edit
  02:39:19.532  1884 |                         Text = "Bloodmoon Manor: completion rewards."  -  Edit
  02:39:19.532  1885 |                     }, {  -  Edit
  02:39:19.532  1886 |                         Title = "Farm EXP",  -  Edit
  02:39:19.532  1887 |                         Text = "Dungeons: pick EXP runes."  -  Edit
  02:39:19.532  1888 |                     }, {  -  Edit
  02:39:19.532  1889 |                         Title = "Another EXP route",  -  Edit
  02:39:19.532  1890 |                         Text = "Boss Rush: Nightmare."  -  Edit
  02:39:19.532  1891 |                     }, {  -  Edit
  02:39:19.532  1892 |                         Title = "Limit Break above 100",  -  Edit
  02:39:19.532  1893 |                         Text = "+8 levels to both per level, up to 150."  -  Edit
  02:39:19.532  1894 |                     }, {  -  Edit
  02:39:19.532  1895 |                         Title = "Smaller gains past 150",  -  Edit
  02:39:19.532  1896 |                         Text = "+4 per level; +2 past 200; +1 past 250."  -  Edit
  02:39:19.532  1897 |                     }, {  -  Edit
  02:39:19.532  1898 |                         Title = "Check earned levels",  -  Edit
  02:39:19.532  1899 |                         Text = "Stats > General Stats > Limit Break."  -  Edit
  02:39:19.543  
==================================================  -  Edit
  02:39:19.543  OBJECT: ReplicatedStorage.Indexer.HouseAdsInfo  -  Edit
  02:39:19.543  CLASS: ModuleScript  -  Edit
  02:39:19.543  SOURCE LENGTH: 27021  -  Edit
  02:39:19.543  MATCH COUNT: 5  -  Edit
  02:39:19.543  
----- SOURCE LINES 71-115 -----  -  Edit
  02:39:19.543  0071 |     shop_boosts = "Shop: Boosts",  -  Edit
  02:39:19.543  0072 |     shop_gems = "Shop: Gems",  -  Edit
  02:39:19.543  0073 |     pass = "Battle Pass",  -  Edit
  02:39:19.543  0074 |     vip = "VIP",  -  Edit
  02:39:19.543  0075 |     event = "Event",  -  Edit
  02:39:19.543  0076 |     event_shop = "Event Shop",  -  Edit
  02:39:19.543  0077 |     wheel = "Spin Wheel",  -  Edit
  02:39:19.543  0078 |     daily = "Daily Rewards",  -  Edit
  02:39:19.543  0079 |     modes = "Modes",  -  Edit
  02:39:19.543  0080 |     quests = "Quests",  -  Edit
  02:39:19.544  0081 |     gacha_hub = "Gacha",  -  Edit
  02:39:19.544  0082 |     expeditions = "Expeditions",  -  Edit
  02:39:19.544  0083 |     talents = "Talents",  -  Edit
  02:39:19.544  0084 |     index_shadows = "Shadow Index",  -  Edit
  02:39:19.544  0085 |     tutorials = "Guide"  -  Edit
  02:39:19.544  0086 | };  -  Edit
  02:39:19.544  0087 | local u17 = { "LevelMin", "LevelMax", "RebirthMin", "RebirthMax", "HoursMin", "HoursMax", "SpentMin", "SpentMax", "HasPass" };  -  Edit
  02:39:19.544  0088 | local u18 = { { "Level", "LevelMin", "LevelMax" }, { "Rebirths", "RebirthMin", "RebirthMax" }, { "Hours", "HoursMin", "HoursMax" }, { "Spent", "SpentMin", "SpentMax" } };  -  Edit
  02:39:19.544  0089 | local u19 = {  -  Edit
  02:39:19.544  0090 |     Store = "HouseAds",  -  Edit
  02:39:19.544  0091 |     Key = "Config",  -  Edit
  02:39:19.544  0092 |     StatsKey = "Stats_%d",  -  Edit
  02:39:19.544  0093 |     StatsShards = 32,  -  Edit
  02:39:19.544  0094 |     Topic = "GlobalMessage",  -  Edit
  02:39:19.544  0095 |     Message = "UpdateAds",  -  Edit
  02:39:19.544  0096 |     Bridge = "HOUSE_ADS",  -  Edit
  02:39:19.544  0097 |     Refresh = 300,  -  Edit
  02:39:19.544  0098 |     Jitter = 120,  -  Edit
  02:39:19.544  0099 |     StatsEvery = 900,  -  Edit
  02:39:19.544  0100 |     ListEvery = 60,  -  Edit
  02:39:19.544  0101 |     DoneSlack = 1,  -  Edit
  02:39:19.544  0102 |     DoneTimeout = 60,  -  Edit
  02:39:19.544  0103 |     ArmTime = 4,  -  Edit
  02:39:19.544  0104 |     MaxAds = 40,  -  Edit
  02:39:19.544  0105 |     MaxImages = 60,  -  Edit
  02:39:19.544  0106 |     MaxName = 40,  -  Edit
  02:39:19.544  0107 |     MaxTitle = 40,  -  Edit
  02:39:19.544  0108 |     MaxSub = 90,  -  Edit
  02:39:19.544  0109 |     MaxButton = 18,  -  Edit
  02:39:19.544  0110 |     Version = 1,  -  Edit
  02:39:19.544  0111 |     OwnerGroups = { 34644452 },  -  Edit
  02:39:19.544  0112 |     Settings = {  -  Edit
  02:39:19.544  0113 |         Boards = true,  -  Edit
  02:39:19.544  0114 |         Rewarded = true,  -  Edit
  02:39:19.544  0115 |         RobloxFirst = 20,  -  Edit
  02:39:19.544  
----- SOURCE LINES 676-720 -----  -  Edit
  02:39:19.544  0676 | function u19.Cover(p122) -- Line: 401  -  Edit
  02:39:19.544  0677 |     local v123 = p122.Media.Images[1];  -  Edit
  02:39:19.544  0678 |   -  Edit
  02:39:19.544  0679 |     if v123 then  -  Edit
  02:39:19.544  0680 |         return "rbxassetid://" .. v123;  -  Edit
  02:39:19.544  0681 |     end;  -  Edit
  02:39:19.544  0682 |   -  Edit
  02:39:19.544  0683 |     return nil;  -  Edit
  02:39:19.544  0684 | end;  -  Edit
  02:39:19.544  0685 |   -  Edit
  02:39:19.544  0686 | function u19.Profile(p124) -- Line: 409  -  Edit
  02:39:19.544  0687 |     -- upvalues: u5 (copy)  -  Edit
  02:39:19.544  0688 |     local v125 = type(p124) ~= "table" and {} or p124;  -  Edit
  02:39:19.544  0689 |     local v126 = {};  -  Edit
  02:39:19.545  0690 |     local v127 = tonumber(v125.Level);  -  Edit
  02:39:19.545  0691 |     v126.Level = (v127 == nil or (v127 ~= v127 or math.abs(v127) == (1 / 0))) and 0 or v127;  -  Edit
  02:39:19.545  0692 |     local v128 = tonumber(v125.Rebirths);  -  Edit
  02:39:19.545  0693 |     v126.Rebirths = (v128 == nil or (v128 ~= v128 or math.abs(v128) == (1 / 0))) and 0 or v128;  -  Edit
  02:39:19.545  0694 |     local v129 = tonumber(v125.Hours);  -  Edit
  02:39:19.545  0695 |     v126.Hours = (v129 == nil or (v129 ~= v129 or math.abs(v129) == (1 / 0))) and 0 or v129;  -  Edit
  02:39:19.545  0696 |     local v130 = tonumber(v125.Spent);  -  Edit
  02:39:19.545  0697 |     v126.Spent = (v130 == nil or (v130 ~= v130 or math.abs(v130) == (1 / 0))) and 0 or v130;  -  Edit
  02:39:19.545  0698 |     v126.Country = type(v125.Country) ~= "string" and "" or string.upper(v125.Country);  -  Edit
  02:39:19.545  0699 |     v126.Language = type(v125.Language) ~= "string" and "" or string.lower((string.sub(v125.Language, 1, 2)));  -  Edit
  02:39:19.545  0700 |     v126.Platform = table.find(u5, v125.Platform) == nil and "" or v125.Platform;  -  Edit
  02:39:19.545  0701 |     v126.Premium = v125.Premium == true;  -  Edit
  02:39:19.545  0702 |     v126.Returning = v125.Returning == true;  -  Edit
  02:39:19.545  0703 |     v126.Passes = type(v125.Passes) ~= "table" and {} or v125.Passes;  -  Edit
  02:39:19.545  0704 |   -  Edit
  02:39:19.545  0705 |     return v126;  -  Edit
  02:39:19.545  0706 | end;  -  Edit
  02:39:19.545  0707 |   -  Edit
  02:39:19.545  0708 | function u19.UsesProfile(p131) -- Line: 426  -  Edit
  02:39:19.545  0709 |     -- upvalues: u17 (copy)  -  Edit
  02:39:19.545  0710 |     local Audience = p131.Audience;  -  Edit
  02:39:19.545  0711 |   -  Edit
  02:39:19.545  0712 |     if Audience.Who ~= "All" or Audience.Premium ~= "Any" then  -  Edit
  02:39:19.545  0713 |         return true;  -  Edit
  02:39:19.545  0714 |     end;  -  Edit
  02:39:19.545  0715 |   -  Edit
  02:39:19.545  0716 |     for _, v in u17 do  -  Edit
  02:39:19.545  0717 |         local v132 = Audience[v];  -  Edit
  02:39:19.545  0718 |   -  Edit
  02:39:19.545  0719 |         if v132 ~= nil and v132 ~= 0 then  -  Edit
  02:39:19.545  0720 |             return true;  -  Edit
  02:39:19.545  
----- SOURCE LINES 921-965 -----  -  Edit
  02:39:19.545  0921 |         end;  -  Edit
  02:39:19.545  0922 |     end;  -  Edit
  02:39:19.545  0923 |   -  Edit
  02:39:19.545  0924 |     return tostring(p165);  -  Edit
  02:39:19.545  0925 | end;  -  Edit
  02:39:19.545  0926 |   -  Edit
  02:39:19.545  0927 | function u19.AudienceText(p166) -- Line: 590  -  Edit
  02:39:19.545  0928 |     -- upvalues: u19 (copy), u18 (copy)  -  Edit
  02:39:19.545  0929 |     local v167 = {};  -  Edit
  02:39:19.545  0930 |   -  Edit
  02:39:19.545  0931 |     if p166.Who ~= "All" then  -  Edit
  02:39:19.545  0932 |         table.insert(v167, u19.WhoText(p166.Who));  -  Edit
  02:39:19.545  0933 |     end;  -  Edit
  02:39:19.545  0934 |   -  Edit
  02:39:19.545  0935 |     local v168 = {  -  Edit
  02:39:19.545  0936 |         Level = "Lv",  -  Edit
  02:39:19.545  0937 |         Rebirths = "Rebirth",  -  Edit
  02:39:19.545  0938 |         Hours = "Hours",  -  Edit
  02:39:19.545  0939 |         Spent = "Robux spent"  -  Edit
  02:39:19.545  0940 |     };  -  Edit
  02:39:19.546  0941 |   -  Edit
  02:39:19.546  0942 |     for _, v in u18 do  -  Edit
  02:39:19.546  0943 |         local v169 = v168[v[1]];  -  Edit
  02:39:19.546  0944 |         local v170 = p166[v[2]];  -  Edit
  02:39:19.546  0945 |         local v171 = p166[v[3]];  -  Edit
  02:39:19.546  0946 |         local v172;  -  Edit
  02:39:19.546  0947 |   -  Edit
  02:39:19.546  0948 |         if v170 > 0 and v171 > 0 then  -  Edit
  02:39:19.546  0949 |             v172 = v169 .. " " .. v170 .. "-" .. v171;  -  Edit
  02:39:19.546  0950 |         elseif v170 > 0 then  -  Edit
  02:39:19.546  0951 |             v172 = v169 .. " " .. v170 .. "+";  -  Edit
  02:39:19.546  0952 |         elseif v171 > 0 then  -  Edit
  02:39:19.546  0953 |             v172 = v169 .. " up to " .. v171;  -  Edit
  02:39:19.546  0954 |         else  -  Edit
  02:39:19.546  0955 |             v172 = nil;  -  Edit
  02:39:19.546  0956 |         end;  -  Edit
  02:39:19.546  0957 |   -  Edit
  02:39:19.546  0958 |         if v172 then  -  Edit
  02:39:19.546  0959 |             table.insert(v167, v172);  -  Edit
  02:39:19.546  0960 |         end;  -  Edit
  02:39:19.546  0961 |     end;  -  Edit
  02:39:19.546  0962 |   -  Edit
  02:39:19.546  0963 |     if #p166.Countries > 0 then  -  Edit
  02:39:19.546  0964 |         table.insert(v167, table.concat(p166.Countries, "/"));  -  Edit
  02:39:19.546  0965 |     end;  -  Edit
  02:39:19.591  
==================================================  -  Edit
  02:39:19.591  OBJECT: ReplicatedStorage.Indexer.LimitBreak  -  Edit
  02:39:19.591  CLASS: ModuleScript  -  Edit
  02:39:19.591  SOURCE LENGTH: 27549  -  Edit
  02:39:19.591  MATCH COUNT: 2  -  Edit
  02:39:19.591  
----- SOURCE LINES 591-635 -----  -  Edit
  02:39:19.591  0591 |         return true;  -  Edit
  02:39:19.591  0592 |     end;  -  Edit
  02:39:19.591  0593 |   -  Edit
  02:39:19.591  0594 |     if u1 == nil then  -  Edit
  02:39:19.591  0595 |         u1 = require(ReplicatedStorage.SharedModules.Release);  -  Edit
  02:39:19.591  0596 |     end;  -  Edit
  02:39:19.591  0597 |   -  Edit
  02:39:19.591  0598 |     return u1.IsOpen(u2.Release);  -  Edit
  02:39:19.591  0599 | end;  -  Edit
  02:39:19.591  0600 |   -  Edit
  02:39:19.591  0601 | function u2.LevelCap(p31) -- Line: 347  -  Edit
  02:39:19.591  0602 |     -- upvalues: BalanceInfo (copy)  -  Edit
  02:39:19.591  0603 |     local v32 = tonumber(p31) or 0;  -  Edit
  02:39:19.591  0604 |     local MaxLevel = BalanceInfo.MaxLevel;  -  Edit
  02:39:19.591  0605 |   -  Edit
  02:39:19.591  0606 |     if v32 >= 1 then  -  Edit
  02:39:19.591  0607 |         MaxLevel = math.floor(MaxLevel + BalanceInfo.RebirthLevelIncrease * v32);  -  Edit
  02:39:19.591  0608 |     end;  -  Edit
  02:39:19.591  0609 |   -  Edit
  02:39:19.591  0610 |     return MaxLevel;  -  Edit
  02:39:19.591  0611 | end;  -  Edit
  02:39:19.591  0612 |   -  Edit
  02:39:19.591  0613 | function u2.IsActive(p33, p34) -- Line: 357  -  Edit
  02:39:19.591  0614 |     -- upvalues: u2 (copy), BalanceInfo (copy)  -  Edit
  02:39:19.592  0615 |     local v35 = tonumber(p34) or 0;  -  Edit
  02:39:19.592  0616 |     local v36 = u2.IsOpen();  -  Edit
  02:39:19.592  0617 |   -  Edit
  02:39:19.592  0618 |     if v36 then  -  Edit
  02:39:19.592  0619 |         if BalanceInfo.MaxRebirth <= v35 then  -  Edit
  02:39:19.592  0620 |             v36 = (tonumber(p33) or 0) >= u2.LevelCap(v35);  -  Edit
  02:39:19.592  0621 |         else  -  Edit
  02:39:19.592  0622 |             v36 = false;  -  Edit
  02:39:19.592  0623 |         end;  -  Edit
  02:39:19.592  0624 |     end;  -  Edit
  02:39:19.592  0625 |   -  Edit
  02:39:19.592  0626 |     return v36;  -  Edit
  02:39:19.592  0627 | end;  -  Edit
  02:39:19.592  0628 |   -  Edit
  02:39:19.592  0629 | function u2.Progress(p37, p38, p39, p40) -- Line: 364  -  Edit
  02:39:19.592  0630 |     -- upvalues: u2 (copy)  -  Edit
  02:39:19.592  0631 |     if not u2.IsActive(p37, p38) then  -  Edit
  02:39:19.592  0632 |         return nil;  -  Edit
  02:39:19.592  0633 |     end;  -  Edit
  02:39:19.592  0634 |   -  Edit
  02:39:19.592  0635 |     local v41 = tonumber(p39) or 0;  -  Edit
  02:39:19.605  
==================================================  -  Edit
  02:39:19.605  OBJECT: ReplicatedStorage.Indexer.MapInfo  -  Edit
  02:39:19.605  CLASS: ModuleScript  -  Edit
  02:39:19.605  SOURCE LENGTH: 91324  -  Edit
  02:39:19.605  MATCH COUNT: 2  -  Edit
  02:39:19.605  
----- SOURCE LINES 208-252 -----  -  Edit
  02:39:19.605  0208 |                 "ZenithCore",  -  Edit
  02:39:19.605  0209 |                 "SeraphimChains",  -  Edit
  02:39:19.605  0210 |                 "CodexOfTheHeavens",  -  Edit
  02:39:19.605  0211 |                 "DawnRegentSigil",  -  Edit
  02:39:19.605  0212 |                 "HeartOfDaybreak",  -  Edit
  02:39:19.605  0213 |                 "SeraphMonarchSeal",  -  Edit
  02:39:19.605  0214 |                 "EmpyreanShard",  -  Edit
  02:39:19.605  0215 |                 "DominionOfJudgment",  -  Edit
  02:39:19.605  0216 |                 "SunforgedHalo",  -  Edit
  02:39:19.605  0217 |                 "EternalDawnCore",  -  Edit
  02:39:19.605  0218 |                 "RadiantStarlightGambit",  -  Edit
  02:39:19.605  0219 |                 "RelicOfRadiance",  -  Edit
  02:39:19.605  0220 |                 "CrownOfTheEmpyrean",  -  Edit
  02:39:19.605  0221 |                 "EmblemOfAscension",  -  Edit
  02:39:19.605  0222 |                 "ProvidenceEngine",  -  Edit
  02:39:19.605  0223 |                 "HeartOfTheAbsoluteBeing",  -  Edit
  02:39:19.605  0224 |                 "ChaliceOfRebirth"  -  Edit
  02:39:19.605  0225 |             },  -  Edit
  02:39:19.605  0226 |             BossRush = { "GraveboundIdol", "WraithCandle", "SkullFragment", "AshenReliquary", "ForgottenCrown", "AncientPhylactery", "CrownOfOblivion", "AbyssalThroneShard", "DeathbringerHeart", "ApexCalamityCore" },  -  Edit
  02:39:19.605  0227 |             Winter = { "FrozenBellShard", "SnowboundFang", "IcicleRelic", "YuleKingSigil", "FrostboundCrown", "WinterStarCore", "SilentNightRelic", "HeartOfEverwinter", "FrozenMonarchCore", "XmasNightRelic", "GlacialHeart", "AuroraCompass", "FrostfireTorch", "YetiFurAmulet", "CrystalSnowflake", "KrampusChain", "SleighBellChoker", "AbsoluteZeroOrb", "SpiritOfWinter", "BurningSoul" },  -  Edit
  02:39:19.605  0228 |             TimeTrial = { "ChronoGraveIdol", "EternalWraithSigil", "ObsidianSkullCore", "VoidboundReliquary", "VoidboundMask", "CrownOfEndlessNight", "TemporalSovereignCore", "ShatteredChronolith", "ParadoxHourglass", "LastSecondCore" },  -  Edit
  02:39:19.605  0229 |             Gauntlet = { "ChallengerSigil", "TrialbreakerEmblem", "ChampionsLaurel", "CrownOfTheUnbroken" }  -  Edit
  02:39:19.605  0230 |         },  -  Edit
  02:39:19.605  0231 |         Acessorys = {  -  Edit
  02:39:19.605  0232 |             Halloween = { "PumpkinCape", "WitchHat", "BoneArmor", "CursedSword", "MidnightCape", "GhoulMask", "VampireArmor", "FlameCape", "SkullCrown", "PhantomArmor", "DemonRelic", "RotOrb", "VeilOfTheMarionette", "LaughingMask", "PerformersGarb", "EternalTicket", "CurtainOfTheFallenShow", "CarnivalHalo2", "GrandRingmasterSuit", "LaughingLantern", "ClownsTear", "MarionetteHeart" },  -  Edit
  02:39:19.605  0233 |             Dungeons = { "StormGlideHelm", "VoidMonarchOrb", "DragonsOathCloak", "EternalNightCrown" },  -  Edit
  02:39:19.605  0234 |             BossRush = { "ArcaneWatcherMask", "RevenantSoulIdol", "GodslayerBattleHalo", "TwilightDualityRelic", "ParadoxOverdriveArmor", "AbyssReaverCloak", "OblivionCrown", "WarlordTrophySkull", "DeathlessBonePlate", "ImpossibleMantle" },  -  Edit
  02:39:19.605  0235 |             Castle = {  -  Edit
  02:39:19.605  0236 |                 "InfernalAshCloak",  -  Edit
  02:39:19.605  0237 |                 "CinderHood",  -  Edit
  02:39:19.605  0238 |                 "SmolderingPlate",  -  Edit
  02:39:19.605  0239 |                 "EmberTalisman",  -  Edit
  02:39:19.605  0240 |                 "BlightfireMantle",  -  Edit
  02:39:19.605  0241 |                 "HornedGloomMask",  -  Edit
  02:39:19.605  0242 |                 "MoltenBoneArmor",  -  Edit
  02:39:19.605  0243 |                 "HellcoreShard",  -  Edit
  02:39:19.605  0244 |                 "HellboundShroud",  -  Edit
  02:39:19.605  0245 |                 "BloodforgedVisage",  -  Edit
  02:39:19.605  0246 |                 "InfernoGuardArmor",  -  Edit
  02:39:19.606  0247 |                 "InfernalOmen",  -  Edit
  02:39:19.606  0248 |                 "AbyssWardenCape",  -  Edit
  02:39:19.606  0249 |                 "DemonKingsGaze",  -  Edit
  02:39:19.606  0250 |                 "AbyssTyrantPlate",  -  Edit
  02:39:19.606  0251 |                 "AbyssalSoulEngine",  -  Edit
  02:39:19.606  0252 |                 "CelestialHellfireCape",  -  Edit
  02:39:19.606  
----- SOURCE LINES 1247-1291 -----  -  Edit
  02:39:19.606  1247 |                 -0.630672991,  -  Edit
  02:39:19.606  1248 |                 0  -  Edit
  02:39:19.606  1249 |             ),  -  Edit
  02:39:19.606  1250 |             CFrame.new(-1290.89624, 27.5740852, -4885.20459, 1, 0, 0, 0, 0, 1, 0, -1, 0),  -  Edit
  02:39:19.606  1251 |             CFrame.new(-798.115906, 25.9539948, -4810.73291, 0, 1, 0, 0, 0, 1, 1, 0, 0)  -  Edit
  02:39:19.606  1252 |         },  -  Edit
  02:39:19.606  1253 |         Dungeons = { "SlimeWorld" },  -  Edit
  02:39:19.606  1254 |         Pets = {  -  Edit
  02:39:19.606  1255 |             Normal = { "Shuna", "Shion", "Benimaru" },  -  Edit
  02:39:19.606  1256 |             Dungeons = { "Diablo", "Rimuru" }  -  Edit
  02:39:19.606  1257 |         },  -  Edit
  02:39:19.606  1258 |         Weapons = {  -  Edit
  02:39:19.606  1259 |             Normal = { "RusticAxe", "WarHammer", "HookedGlaive", "CurvedDagger", "ClassicRapier", "ElegantRapier" },  -  Edit
  02:39:19.606  1260 |             Dungeons = { "EmeraldSword" }  -  Edit
  02:39:19.606  1261 |         },  -  Edit
  02:39:19.606  1262 |         Relics = {  -  Edit
  02:39:19.606  1263 |             Dungeons = { "RebirthCore" }  -  Edit
  02:39:19.606  1264 |         }  -  Edit
  02:39:19.606  1265 |     },  -  Edit
  02:39:19.606  1266 |     JJKWorld = {  -  Edit
  02:39:19.606  1267 |         Name = "Cursed High",  -  Edit
  02:39:19.606  1268 |         Image = "rbxassetid://133803071080452",  -  Edit
  02:39:19.606  1269 |         Order = 14,  -  Edit
  02:39:19.606  1270 |         World = 2,  -  Edit
  02:39:19.606  1271 |         WorldQuest = "WorldQuestJJK",  -  Edit
  02:39:19.606  1272 |         DungeonSpawns = {  -  Edit
  02:39:19.606  1273 |             CFrame.new(  -  Edit
  02:39:19.606  1274 |                 254.046982,  -  Edit
  02:39:19.606  1275 |                 33.3634872,  -  Edit
  02:39:19.606  1276 |                 5211.9458,  -  Edit
  02:39:19.606  1277 |                 -0.359038949,  -  Edit
  02:39:19.606  1278 |                 -0.933322668,  -  Edit
  02:39:19.606  1279 |                 0,  -  Edit
  02:39:19.606  1280 |                 0,  -  Edit
  02:39:19.606  1281 |                 0,  -  Edit
  02:39:19.606  1282 |                 1,  -  Edit
  02:39:19.606  1283 |                 -0.933322787,  -  Edit
  02:39:19.606  1284 |                 0.359038919,  -  Edit
  02:39:19.606  1285 |                 0  -  Edit
  02:39:19.606  1286 |             ),  -  Edit
  02:39:19.606  1287 |             CFrame.new(  -  Edit
  02:39:19.606  1288 |                 399.144623,  -  Edit
  02:39:19.606  1289 |                 33.3634872,  -  Edit
  02:39:19.606  1290 |                 5500.39697,  -  Edit
  02:39:19.607  1291 |                 -0.359038889,  -  Edit
  02:39:19.632  
==================================================  -  Edit
  02:39:19.632  OBJECT: ReplicatedStorage.Indexer.NoviceInfo  -  Edit
  02:39:19.632  CLASS: ModuleScript  -  Edit
  02:39:19.632  SOURCE LENGTH: 48593  -  Edit
  02:39:19.632  MATCH COUNT: 2  -  Edit
  02:39:19.633  
----- SOURCE LINES 200-244 -----  -  Edit
  02:39:19.633  0200 |     local v11 = p10.Get("Level");  -  Edit
  02:39:19.633  0201 |   -  Edit
  02:39:19.633  0202 |     return (v11 == nil or v11 == false) and 0 or (type(v11) ~= "number" and (1 / 0) or v11);  -  Edit
  02:39:19.633  0203 | end;  -  Edit
  02:39:19.633  0204 |   -  Edit
  02:39:19.633  0205 | local function Stat(p12, p13) -- Line: 189  -  Edit
  02:39:19.633  0206 |     local v14 = p12.Get("GeneralStats", p13);  -  Edit
  02:39:19.633  0207 |   -  Edit
  02:39:19.633  0208 |     return (v14 == nil or v14 == false) and 0 or (type(v14) ~= "number" and (1 / 0) or v14);  -  Edit
  02:39:19.633  0209 | end;  -  Edit
  02:39:19.633  0210 |   -  Edit
  02:39:19.633  0211 | function u1.Active(p15) -- Line: 195  -  Edit
  02:39:19.633  0212 |     -- upvalues: u1 (copy)  -  Edit
  02:39:19.633  0213 |     local v16 = p15.Get("Rank");  -  Edit
  02:39:19.633  0214 |   -  Edit
  02:39:19.633  0215 |     if ((v16 == nil or v16 == false) and 0 or (type(v16) ~= "number" and (1 / 0) or v16)) <= u1.MaxRank then  -  Edit
  02:39:19.633  0216 |         local v17 = p15.Get("Rebirths");  -  Edit
  02:39:19.633  0217 |   -  Edit
  02:39:19.633  0218 |         if ((v17 == nil or v17 == false) and 0 or (type(v17) ~= "number" and (1 / 0) or v17)) <= 0 then  -  Edit
  02:39:19.633  0219 |             local v18 = p15.Get("Level");  -  Edit
  02:39:19.633  0220 |   -  Edit
  02:39:19.633  0221 |             if ((v18 == nil or v18 == false) and 0 or (type(v18) ~= "number" and (1 / 0) or v18)) >= u1.MaxLevel or p15.Get("Quests", "Completed", u1.EndQuest) == true then  -  Edit
  02:39:19.633  0222 |                 return false;  -  Edit
  02:39:19.633  0223 |             end;  -  Edit
  02:39:19.633  0224 |   -  Edit
  02:39:19.633  0225 |             local v19 = p15.Get("GeneralStats", "EnemiesDefeated");  -  Edit
  02:39:19.633  0226 |   -  Edit
  02:39:19.633  0227 |             return ((v19 == nil or v19 == false) and 0 or (type(v19) ~= "number" and (1 / 0) or v19)) < u1.MaxKills;  -  Edit
  02:39:19.633  0228 |         end;  -  Edit
  02:39:19.633  0229 |     end;  -  Edit
  02:39:19.633  0230 |   -  Edit
  02:39:19.633  0231 |     return false;  -  Edit
  02:39:19.633  0232 | end;  -  Edit
  02:39:19.633  0233 |   -  Edit
  02:39:19.633  0234 | function u1.Guided(p20) -- Line: 205  -  Edit
  02:39:19.633  0235 |     -- upvalues: u1 (copy)  -  Edit
  02:39:19.633  0236 |     local v21;  -  Edit
  02:39:19.633  0237 |   -  Edit
  02:39:19.633  0238 |     if p20.Get("Settings", u1.Setting) == false then  -  Edit
  02:39:19.633  0239 |         v21 = false;  -  Edit
  02:39:19.633  0240 |     else  -  Edit
  02:39:19.633  0241 |         v21 = u1.Active(p20);  -  Edit
  02:39:19.633  0242 |     end;  -  Edit
  02:39:19.633  0243 |   -  Edit
  02:39:19.633  0244 |     return v21;  -  Edit
  02:39:19.633  
----- SOURCE LINES 1207-1251 -----  -  Edit
  02:39:19.633  1207 |   -  Edit
  02:39:19.633  1208 |     local success2, result2 = pcall(result.IsOpen, p183);  -  Edit
  02:39:19.633  1209 |   -  Edit
  02:39:19.633  1210 |     if success2 then  -  Edit
  02:39:19.633  1211 |         success2 = result2 == true;  -  Edit
  02:39:19.634  1212 |     end;  -  Edit
  02:39:19.634  1213 |   -  Edit
  02:39:19.634  1214 |     return success2;  -  Edit
  02:39:19.634  1215 | end;  -  Edit
  02:39:19.634  1216 |   -  Edit
  02:39:19.634  1217 | function u1.Second(p184) -- Line: 553  -  Edit
  02:39:19.634  1218 |     -- upvalues: u1 (copy), success (copy), result (copy)  -  Edit
  02:39:19.634  1219 |     local Chapter2 = u1.Chapter2;  -  Edit
  02:39:19.634  1220 |     local v185 = p184.Get("Rank");  -  Edit
  02:39:19.634  1221 |   -  Edit
  02:39:19.634  1222 |     if ((v185 == nil or v185 == false) and 0 or (type(v185) ~= "number" and (1 / 0) or v185)) <= u1.MaxRank then  -  Edit
  02:39:19.634  1223 |         local v186 = p184.Get("Rebirths");  -  Edit
  02:39:19.634  1224 |   -  Edit
  02:39:19.634  1225 |         if ((v186 == nil or v186 == false) and 0 or (type(v186) ~= "number" and (1 / 0) or v186)) <= 0 then  -  Edit
  02:39:19.634  1226 |             local v187 = p184.Get("Level");  -  Edit
  02:39:19.634  1227 |   -  Edit
  02:39:19.634  1228 |             if ((v187 == nil or v187 == false) and 0 or (type(v187) ~= "number" and (1 / 0) or v187)) < Chapter2.MaxLevel then  -  Edit
  02:39:19.634  1229 |                 local v188 = not u1.Active(p184);  -  Edit
  02:39:19.634  1230 |   -  Edit
  02:39:19.634  1231 |                 if v188 then  -  Edit
  02:39:19.634  1232 |                     local Release = Chapter2.Release;  -  Edit
  02:39:19.634  1233 |   -  Edit
  02:39:19.634  1234 |                     if type(p184.IsOpen) == "function" then  -  Edit
  02:39:19.634  1235 |                         return p184.IsOpen(Release) == true;  -  Edit
  02:39:19.634  1236 |                     end;  -  Edit
  02:39:19.634  1237 |   -  Edit
  02:39:19.634  1238 |                     if not success or type(result) ~= "table" then  -  Edit
  02:39:19.634  1239 |                         return false;  -  Edit
  02:39:19.634  1240 |                     end;  -  Edit
  02:39:19.634  1241 |   -  Edit
  02:39:19.634  1242 |                     local v189;  -  Edit
  02:39:19.634  1243 |                     v188, v189 = pcall(result.IsOpen, Release);  -  Edit
  02:39:19.634  1244 |   -  Edit
  02:39:19.634  1245 |                     if v188 then  -  Edit
  02:39:19.634  1246 |                         v188 = v189 == true;  -  Edit
  02:39:19.634  1247 |                     end;  -  Edit
  02:39:19.634  1248 |                 end;  -  Edit
  02:39:19.634  1249 |   -  Edit
  02:39:19.634  1250 |                 return v188;  -  Edit
  02:39:19.634  1251 |             end;  -  Edit
  02:39:19.731  
==================================================  -  Edit
  02:39:19.731  OBJECT: ReplicatedStorage.Indexer.OnboardingInfo  -  Edit
  02:39:19.731  CLASS: ModuleScript  -  Edit
  02:39:19.731  SOURCE LENGTH: 8302  -  Edit
  02:39:19.731  MATCH COUNT: 2  -  Edit
  02:39:19.731  
----- SOURCE LINES 10-54 -----  -  Edit
  02:39:19.731  0010 |     if type(p2) == "table" then  -  Edit
  02:39:19.731  0011 |         for _, v in p2 do  -  Edit
  02:39:19.731  0012 |             if v ~= false and v ~= nil then  -  Edit
  02:39:19.731  0013 |                 v3 = v3 + 1;  -  Edit
  02:39:19.731  0014 |             end;  -  Edit
  02:39:19.731  0015 |         end;  -  Edit
  02:39:19.731  0016 |     end;  -  Edit
  02:39:19.731  0017 |   -  Edit
  02:39:19.731  0018 |     return v3;  -  Edit
  02:39:19.731  0019 | end;  -  Edit
  02:39:19.731  0020 |   -  Edit
  02:39:19.731  0021 | function u1.IsFresh(p4) -- Line: 35  -  Edit
  02:39:19.731  0022 |     if type(p4) ~= "table" then  -  Edit
  02:39:19.731  0023 |         return false;  -  Edit
  02:39:19.731  0024 |     end;  -  Edit
  02:39:19.731  0025 |   -  Edit
  02:39:19.731  0026 |     if (tonumber(p4.Level) or 1) > 1 or ((tonumber(p4.Rank) or 0) > 0 or (tonumber(p4.Rebirths) or 0) > 0) then  -  Edit
  02:39:19.731  0027 |         return false;  -  Edit
  02:39:19.731  0028 |     end;  -  Edit
  02:39:19.731  0029 |   -  Edit
  02:39:19.732  0030 |     local Quests = p4.Quests;  -  Edit
  02:39:19.732  0031 |     local v5;  -  Edit
  02:39:19.732  0032 |   -  Edit
  02:39:19.732  0033 |     if type(Quests) == "table" then  -  Edit
  02:39:19.732  0034 |         local Completed = Quests.Completed;  -  Edit
  02:39:19.732  0035 |         local v6 = 0;  -  Edit
  02:39:19.732  0036 |   -  Edit
  02:39:19.732  0037 |         if type(Completed) == "table" then  -  Edit
  02:39:19.732  0038 |             for _, v in Completed do  -  Edit
  02:39:19.732  0039 |                 if v ~= false and v ~= nil then  -  Edit
  02:39:19.732  0040 |                     v6 = v6 + 1;  -  Edit
  02:39:19.732  0041 |                 end;  -  Edit
  02:39:19.732  0042 |             end;  -  Edit
  02:39:19.732  0043 |         end;  -  Edit
  02:39:19.732  0044 |   -  Edit
  02:39:19.732  0045 |         v5 = v6 > 0;  -  Edit
  02:39:19.732  0046 |     else  -  Edit
  02:39:19.732  0047 |         v5 = false;  -  Edit
  02:39:19.732  0048 |     end;  -  Edit
  02:39:19.732  0049 |   -  Edit
  02:39:19.732  0050 |     return not v5;  -  Edit
  02:39:19.732  0051 | end;  -  Edit
  02:39:19.732  0052 |   -  Edit
  02:39:19.732  0053 | function u1.IsNew(p7) -- Line: 46  -  Edit
  02:39:19.732  0054 |     local v8;  -  Edit
  02:39:19.732  
----- SOURCE LINES 259-303 -----  -  Edit
  02:39:19.732  0259 |             else  -  Edit
  02:39:19.732  0260 |                 v34 = false;  -  Edit
  02:39:19.732  0261 |             end;  -  Edit
  02:39:19.732  0262 |   -  Edit
  02:39:19.732  0263 |             if type(v34) == "table" then  -  Edit
  02:39:19.732  0264 |                 for _, v in v34 do  -  Edit
  02:39:19.732  0265 |                     if type(v) == "table" and (type(v.Gems) == "table" and next(v.Gems) ~= nil) then  -  Edit
  02:39:19.732  0266 |                         return 1;  -  Edit
  02:39:19.732  0267 |                     end;  -  Edit
  02:39:19.732  0268 |                 end;  -  Edit
  02:39:19.733  0269 |             end;  -  Edit
  02:39:19.733  0270 |   -  Edit
  02:39:19.733  0271 |             return 0;  -  Edit
  02:39:19.733  0272 |         end  -  Edit
  02:39:19.733  0273 |     },  -  Edit
  02:39:19.733  0274 |     IntroLimitBreakReached = {  -  Edit
  02:39:19.733  0275 |         Paths = { "Rebirths", "GeneralStats.LimitBreak" },  -  Edit
  02:39:19.733  0276 |   -  Edit
  02:39:19.733  0277 |         Value = function(p35) -- Line: 88, Name: Value  -  Edit
  02:39:19.733  0278 |             local v36;  -  Edit
  02:39:19.733  0279 |   -  Edit
  02:39:19.733  0280 |             if type(p35.GeneralStats) == "table" then  -  Edit
  02:39:19.733  0281 |                 v36 = p35.GeneralStats.LimitBreak;  -  Edit
  02:39:19.733  0282 |             else  -  Edit
  02:39:19.733  0283 |                 v36 = false;  -  Edit
  02:39:19.733  0284 |             end;  -  Edit
  02:39:19.733  0285 |   -  Edit
  02:39:19.733  0286 |             return tonumber(v36) or 0;  -  Edit
  02:39:19.733  0287 |         end  -  Edit
  02:39:19.733  0288 |     }  -  Edit
  02:39:19.733  0289 | };  -  Edit
  02:39:19.733  0290 | u1.MenuBlock = "OnboardingMenu";  -  Edit
  02:39:19.733  0291 | u1.Menu = {  -  Edit
  02:39:19.733  0292 |     talents = {  -  Edit
  02:39:19.733  0293 |         Quests = { "IntroTalent", "IntroTree" },  -  Edit
  02:39:19.733  0294 |         Goals = { "IntroTalentPicked", "IntroTreeLearned" }  -  Edit
  02:39:19.733  0295 |     },  -  Edit
  02:39:19.733  0296 |     guilds = {  -  Edit
  02:39:19.733  0297 |         Quests = { "IntroGuild" },  -  Edit
  02:39:19.733  0298 |         Goals = { "IntroGuildJoined" }  -  Edit
  02:39:19.733  0299 |     }  -  Edit
  02:39:19.733  0300 | };  -  Edit
  02:39:19.733  0301 |   -  Edit
  02:39:19.733  0302 | function u1.MenuHidden(p37, p38) -- Line: 107  -  Edit
  02:39:19.733  0303 |     -- upvalues: u1 (copy)  -  Edit
  02:39:19.771  
==================================================  -  Edit
  02:39:19.771  OBJECT: ReplicatedStorage.Indexer.ProductInfo  -  Edit
  02:39:19.771  CLASS: ModuleScript  -  Edit
  02:39:19.771  SOURCE LENGTH: 86912  -  Edit
  02:39:19.771  MATCH COUNT: 4  -  Edit
  02:39:19.771  
----- SOURCE LINES 1884-1928 -----  -  Edit
  02:39:19.771  1884 |             Order = 6  -  Edit
  02:39:19.771  1885 |         },  -  Edit
  02:39:19.771  1886 |         InventorySlot50 = {  -  Edit
  02:39:19.771  1887 |             Name = "+50 Inventory Slots",  -  Edit
  02:39:19.771  1888 |             Slots = 50,  -  Edit
  02:39:19.771  1889 |             Value = 1,  -  Edit
  02:39:19.771  1890 |             Desc = "Unlock 50 more inventory slots!",  -  Edit
  02:39:19.771  1891 |             Image = "rbxassetid://138704896949095",  -  Edit
  02:39:19.771  1892 |             Price = 89,  -  Edit
  02:39:19.771  1893 |             ID = 3736001235,  -  Edit
  02:39:19.771  1894 |             Type = "Product",  -  Edit
  02:39:19.771  1895 |             Item = "InventorySlot",  -  Edit
  02:39:19.771  1896 |             Promo = false,  -  Edit
  02:39:19.772  1897 |             PromoV = 0,  -  Edit
  02:39:19.772  1898 |             Order = 6.5  -  Edit
  02:39:19.772  1899 |         },  -  Edit
  02:39:19.772  1900 |         WeeklyQuestReset = {  -  Edit
  02:39:19.772  1901 |             Name = "Weekly Quest Reset",  -  Edit
  02:39:19.772  1902 |             Value = 1,  -  Edit
  02:39:19.772  1903 |             Desc = "Reset your weekly quest progress and start over!",  -  Edit
  02:39:19.772  1904 |             Image = "rbxassetid://117307858972209",  -  Edit
  02:39:19.772  1905 |             Price = 149,  -  Edit
  02:39:19.772  1906 |             ID = 3287920679,  -  Edit
  02:39:19.772  1907 |             Type = "Product",  -  Edit
  02:39:19.772  1908 |             Item = "QuestReset",  -  Edit
  02:39:19.772  1909 |             Promo = false,  -  Edit
  02:39:19.772  1910 |             PromoV = 0,  -  Edit
  02:39:19.772  1911 |             Order = 7  -  Edit
  02:39:19.772  1912 |         },  -  Edit
  02:39:19.772  1913 |         DailyQuestReset = {  -  Edit
  02:39:19.772  1914 |             Name = "Daily Quest Reset",  -  Edit
  02:39:19.772  1915 |             Value = 1,  -  Edit
  02:39:19.772  1916 |             Desc = "Reset your daily quest progress and start over!",  -  Edit
  02:39:19.772  1917 |             Image = "rbxassetid://137977196245643",  -  Edit
  02:39:19.772  1918 |             Price = 59,  -  Edit
  02:39:19.772  1919 |             ID = 3287920425,  -  Edit
  02:39:19.772  1920 |             Type = "Product",  -  Edit
  02:39:19.772  1921 |             Item = "QuestReset",  -  Edit
  02:39:19.772  1922 |             Promo = false,  -  Edit
  02:39:19.772  1923 |             PromoV = 0,  -  Edit
  02:39:19.772  1924 |             Order = 8  -  Edit
  02:39:19.772  1925 |         },  -  Edit
  02:39:19.772  1926 |         Spin1 = {  -  Edit
  02:39:19.772  1927 |             Name = "Spin 1x",  -  Edit
  02:39:19.772  1928 |             Value = 1,  -  Edit
  02:39:19.774  
==================================================  -  Edit
  02:39:19.774  OBJECT: ReplicatedStorage.Indexer.ProfileBuffs  -  Edit
  02:39:19.774  CLASS: ModuleScript  -  Edit
  02:39:19.774  SOURCE LENGTH: 9558  -  Edit
  02:39:19.774  MATCH COUNT: 4  -  Edit
  02:39:19.774  
----- SOURCE LINES 104-148 -----  -  Edit
  02:39:19.774  0104 |         Accessories = {  -  Edit
  02:39:19.774  0105 |             Name = "Accessories",  -  Edit
  02:39:19.774  0106 |             From = "Equipped accessories (+1% per accessory level) and set bonuses"  -  Edit
  02:39:19.774  0107 |         },  -  Edit
  02:39:19.774  0108 |         ShadowPassives = {  -  Edit
  02:39:19.774  0109 |             Name = "Shadow passives",  -  Edit
  02:39:19.774  0110 |             From = "Passives of your equipped shadows (each shadow counts once)"  -  Edit
  02:39:19.774  0111 |         },  -  Edit
  02:39:19.774  0112 |         Achievements = {  -  Edit
  02:39:19.774  0113 |             Name = "Achievements & Apex",  -  Edit
  02:39:19.774  0114 |             From = "Rewards from achievements, Apex and island levels"  -  Edit
  02:39:19.774  0115 |         },  -  Edit
  02:39:19.774  0116 |         LimitBreak = {  -  Edit
  02:39:19.774  0117 |             Name = "Limit Break",  -  Edit
  02:39:19.774  0118 |             From = "Each Limit Break level above 100"  -  Edit
  02:39:19.774  0119 |         },  -  Edit
  02:39:19.774  0120 |         Rebirths = {  -  Edit
  02:39:19.774  0121 |             Name = "Rebirths",  -  Edit
  02:39:19.774  0122 |             From = "+25% EXP for each rebirth"  -  Edit
  02:39:19.774  0123 |         },  -  Edit
  02:39:19.774  0124 |         Passes = {  -  Edit
  02:39:19.774  0125 |             Name = "Game passes",  -  Edit
  02:39:19.774  0126 |             From = "2x passes and VIP"  -  Edit
  02:39:19.774  0127 |         },  -  Edit
  02:39:19.774  0128 |         Potions = {  -  Edit
  02:39:19.774  0129 |             Name = "Potions",  -  Edit
  02:39:19.774  0130 |             From = "Potions active right now"  -  Edit
  02:39:19.774  0131 |         },  -  Edit
  02:39:19.774  0132 |         Events = {  -  Edit
  02:39:19.774  0133 |             Name = "Events & world boosts",  -  Edit
  02:39:19.775  0134 |             From = "Server boosts active now (events, Cauldron, Time Trial cards)"  -  Edit
  02:39:19.775  0135 |         }  -  Edit
  02:39:19.775  0136 |     },  -  Edit
  02:39:19.775  0137 |     ORDER = { "Rank", "Stats", "Relics", "Titles", "Guild", "Talents", "Gachas", "Upgrades", "Accessories", "ShadowPassives", "Achievements", "LimitBreak", "Rebirths", "Passes", "Potions", "Events" }  -  Edit
  02:39:19.775  0138 | };  -  Edit
  02:39:19.775  0139 |   -  Edit
  02:39:19.775  GLOBAL OUTPUT LIMIT REACHED  -  Edit
  02:39:19.775  OBJECT OUTPUT LIMIT REACHED  -  Edit
  02:39:19.775  GLOBAL OUTPUT LIMIT REACHED  -  Edit
  02:39:19.775  
========== SCAN 17 SUMMARY ==========  -  Edit
  02:39:19.775  Objects inspected: 1166  -  Edit
  02:39:19.775  Context blocks printed: 32  -  Edit
  02:39:19.775  Source lines printed: 1400  -  Edit
  02:39:19.775  READ ONLY: no modules executed and no remotes invoked.  -  Edit
  02:39:19.775  ========== SCAN 17 COMPLETE ==========  -  Edit
