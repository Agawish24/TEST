  02:42:47.746  > 
-- SCAN 18: SERVER BRIDGE REGISTRATION + BOOTSTRAP TRACE
-- READ ONLY. Static source inspection only.
-- Does not execute modules, invoke remotes, or modify scripts.

local RS = game:GetService("ReplicatedStorage")
local SSS = game:GetService("ServerScriptService")
local SS = game:GetService("ServerStorage")

local targets = {
	"DungeonAction",
	"QuestClaim",
	"QuestReset",
	"TicketRefill",
	"PunchAttackAoE",
	"HLRaidAction",
	"RaidAction",
	"SetLimitBreaker",
	"GENERAL_EVENT",
	"ENEMY_EVENT",
	"PET_EVENT",
}

local function readSource(obj)
	local ok, source = pcall(function()
		return obj.Source
	end)
	return ok and source or nil
end

local function contains(text, pattern)
	return string.find(
		string.lower(text),
		string.lower(pattern),
		1,
		true
	) ~= nil
end

local function printFullSource(obj)
	local source = readSource(obj)

	print("\nOBJECT:", obj:GetFullName())
	print("CLASS:", obj.ClassName)
	print("SOURCE LENGTH:", source and #source or "UNAVAILABLE")

	if source then
		for i, line in ipairs(string.split(source, "\n")) do
			print(string.format("%04d | %s", i, line))
		end
	end
end

print("========== SCAN 18: BOOTSTRAP ==========")

local guild = workspace:FindFirstChild("__Main")
local world = guild and guild:FindFirstChild("__World")
local hall = world and world:FindFirstChild("GuildHall")
local bootstrap = hall and hall:FindFirstChild("Script")

if bootstrap then
	printFullSource(bootstrap)
else
	print("Workspace GuildHall Script NOT FOUND")
end

print("\n========== SCAN 18: SERVER BRIDGE IMPLEMENTATION ==========")

local bridge = RS:FindFirstChild("BridgeNet2")
local jolt = bridge and bridge:FindFirstChild("Jolt")
local server = jolt and jolt:FindFirstChild("Server")

if server then
	printFullSource(server)
else
	print("BridgeNet2.Jolt.Server NOT FOUND")
end

print("\n========== SCAN 18: SERVER API REFERENCES ==========")

local containers = {
	RS,
	SSS,
	SS,
	workspace
}

local serverPatterns = {
	"BridgeNet2.Server",
	"Jolt.Server",
	"ReferenceBridge",
	":Connect(function",
	":Connect(",
	".OnInvoke",
	"OnServerEvent",
	"OnServerInvoke",
}

for _, container in ipairs(containers) do
	for _, obj in ipairs(container:GetDescendants()) do
		if obj:IsA("Script") or obj:IsA("ModuleScript") then
			local source = readSource(obj)

			if source then
				local lines = string.split(source, "\n")
				local printed = {}

				for lineNo, line in ipairs(lines) do
					for _, pattern in ipairs(serverPatterns) do
						if contains(line, pattern) then
							table.insert(printed, {
								number = lineNo,
								text = line
							})
							break
						end
					end
				end

				if #printed > 0 then
					print("\nOBJECT:", obj:GetFullName())
					print("CLASS:", obj.ClassName)
					print("MATCHES:", #printed)

					for _, item in ipairs(printed) do
						print(
							string.format(
								"%04d | %s",
								item.number,
								item.text
							)
						)
					end
				end
			end
		end
	end
end

print("\n========== SCAN 18: TARGET EVENT REFERENCES ==========")

for _, container in ipairs(containers) do
	for _, obj in ipairs(container:GetDescendants()) do
		if obj:IsA("Script") or obj:IsA("ModuleScript") then
			local source = readSource(obj)

			if source then
				local lines = string.split(source, "\n")
				local matches = {}

				for lineNo, line in ipairs(lines) do
					for _, target in ipairs(targets) do
						if contains(line, target) then
							table.insert(matches, {
								number = lineNo,
								text = line,
								target = target
							})
						end
					end
				end

				if #matches > 0 then
					print("\nOBJECT:", obj:GetFullName())
					print("CLASS:", obj.ClassName)
					print("MATCHES:", #matches)

					for _, item in ipairs(matches) do
						print(
							string.format(
								"%04d | [%s] %s",
								item.number,
								item.target,
								item.text
							)
						)
					end
				end
			end
		end
	end
end

print("\n========== SCAN 18 COMPLETE ==========")
print("READ ONLY. No modules executed. No remotes invoked.")
  -  Studio
  02:42:47.760  ========== SCAN 18: BOOTSTRAP ==========  -  Edit
  02:42:47.760  
OBJECT: Workspace.__Main.__World.GuildHall.Script  -  Edit
  02:42:47.761  CLASS: Script  -  Edit
  02:42:47.761  SOURCE LENGTH: 40  -  Edit
  02:42:47.761  0001 | -- Script failed to decompile or ignored  -  Edit
  02:42:47.761  
========== SCAN 18: SERVER BRIDGE IMPLEMENTATION ==========  -  Edit
  02:42:47.761  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Server  -  Edit
  02:42:47.761  CLASS: ModuleScript  -  Edit
  02:42:47.761  SOURCE LENGTH: 17945  -  Edit
  02:42:47.761  0001 | -- Decompiled with Potassium's decompiler.  -  Edit
  02:42:47.761  0002 |   -  Edit
  02:42:47.761  0003 | local u1 = {};  -  Edit
  02:42:47.761  0004 | u1.__index = u1;  -  Edit
  02:42:47.761  0005 | local Players = game:GetService("Players");  -  Edit
  02:42:47.761  0006 | local u2 = require("./Utils/Buffers");  -  Edit
  02:42:47.761  0007 | local u3 = require("./Utils/Remotes");  -  Edit
  02:42:47.761  0008 | local u4 = require("./Utils/Signal");  -  Edit
  02:42:47.761  0009 | local u5 = require("./Bridge");  -  Edit
  02:42:47.761  0010 | local MAX_PACKET_BYTES = u5.MAX_PACKET_BYTES;  -  Edit
  02:42:47.761  0011 | local MAX_PACKET_MESSAGES = u5.MAX_PACKET_MESSAGES;  -  Edit
  02:42:47.761  0012 | local u6 = MAX_PACKET_BYTES * 2;  -  Edit
  02:42:47.761  0013 | local task_spawn = task.spawn;  -  Edit
  02:42:47.761  0014 | local task_delay = task.delay;  -  Edit
  02:42:47.761  0015 | local task_cancel = task.cancel;  -  Edit
  02:42:47.761  0016 | local coroutine_running = coroutine.running;  -  Edit
  02:42:47.761  0017 | local coroutine_yield = coroutine.yield;  -  Edit
  02:42:47.761  0018 | local table_unpack = table.unpack;  -  Edit
  02:42:47.761  0019 | local math_min = math.min;  -  Edit
  02:42:47.761  0020 | local math_max = math.max;  -  Edit
  02:42:47.761  0021 | local u7 = nil;  -  Edit
  02:42:47.761  0022 | local u8 = nil;  -  Edit
  02:42:47.762  0023 | local u9 = {};  -  Edit
  02:42:47.762  0024 | local u10 = setmetatable({}, {  -  Edit
  02:42:47.762  0025 |     __mode = "k"  -  Edit
  02:42:47.762  0026 | });  -  Edit
  02:42:47.762  0027 | local u11 = {};  -  Edit
  02:42:47.762  0028 | local u12 = nil;  -  Edit
  02:42:47.762  0029 | local u13 = nil;  -  Edit
  02:42:47.762  0030 |   -  Edit
  02:42:47.762  0031 | local function GetBudget(p14: userdata, p15: number) -- Line: 103  -  Edit
  02:42:47.762  0032 |     -- upvalues: u10 (copy), math_min (copy)  -  Edit
  02:42:47.762  0033 |     local v16 = u10[p14];  -  Edit
  02:42:47.762  0034 |   -  Edit
  02:42:47.762  0035 |     if v16 then  -  Edit
  02:42:47.762  0036 |         local v17 = p15 - v16.at;  -  Edit
  02:42:47.762  0037 |   -  Edit
  02:42:47.762  0038 |         if v17 > 0 then  -  Edit
  02:42:47.762  0039 |             v16.at = p15;  -  Edit
  02:42:47.762  0040 |             v16.packets = math_min(600, v16.packets + v17 * 180);  -  Edit
  02:42:47.762  0041 |             v16.bytes = math_min(131072, v16.bytes + v17 * 32768);  -  Edit
  02:42:47.762  0042 |             v16.messages = math_min(1200, v16.messages + v17 * 240);  -  Edit
  02:42:47.762  0043 |         end;  -  Edit
  02:42:47.762  0044 |   -  Edit
  02:42:47.762  0045 |         return v16;  -  Edit
  02:42:47.762  0046 |     end;  -  Edit
  02:42:47.762  0047 |   -  Edit
  02:42:47.762  0048 |     local v18 = {  -  Edit
  02:42:47.762  0049 |         packets = 600,  -  Edit
  02:42:47.762  0050 |         bytes = 131072,  -  Edit
  02:42:47.762  0051 |         messages = 1200,  -  Edit
  02:42:47.762  0052 |         malformed = 0,  -  Edit
  02:42:47.762  0053 |         floodLast = (-1 / 0),  -  Edit
  02:42:47.762  0054 |         warned = false,  -  Edit
  02:42:47.762  0055 |         kicked = false,  -  Edit
  02:42:47.762  0056 |         at = p15,  -  Edit
  02:42:47.762  0057 |         malformedAt = p15,  -  Edit
  02:42:47.762  0058 |         floodSince = p15  -  Edit
  02:42:47.762  0059 |     };  -  Edit
  02:42:47.762  0060 |     u10[p14] = v18;  -  Edit
  02:42:47.762  0061 |   -  Edit
  02:42:47.762  0062 |     return v18;  -  Edit
  02:42:47.762  0063 | end;  -  Edit
  02:42:47.763  0064 |   -  Edit
  02:42:47.763  0065 | local function WarnDrop(p19: userdata, p20: table, p21: string) -- Line: 132  -  Edit
  02:42:47.763  0066 |     if p20.warned then  -  Edit
  02:42:47.763  0067 |         return;  -  Edit
  02:42:47.763  0068 |     end;  -  Edit
  02:42:47.763  0069 |   -  Edit
  02:42:47.763  0070 |     p20.warned = true;  -  Edit
  02:42:47.763  0071 |     warn(string.format("[Jolt] Dropping packets from %s (%s)", p19.Name, p21));  -  Edit
  02:42:47.763  0072 | end;  -  Edit
  02:42:47.763  0073 |   -  Edit
  02:42:47.763  0074 | local function Kick(p22: userdata, p23: table, p24: string) -- Line: 140  -  Edit
  02:42:47.763  0075 |     p23.kicked = true;  -  Edit
  02:42:47.763  0076 |     warn(string.format("[Jolt] Kicking %s: %s", p22.Name, p24));  -  Edit
  02:42:47.763  0077 |     p22:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.763  0078 | end;  -  Edit
  02:42:47.763  0079 |   -  Edit
  02:42:47.763  0080 | local function Malformed(p25: userdata, p26: table, p27: number, p28: string) -- Line: 146  -  Edit
  02:42:47.763  0081 |     -- upvalues: math_max (copy)  -  Edit
  02:42:47.763  0082 |     if not p26.warned then  -  Edit
  02:42:47.763  0083 |         p26.warned = true;  -  Edit
  02:42:47.763  0084 |         warn(string.format("[Jolt] Dropping packets from %s (%s)", p25.Name, p28));  -  Edit
  02:42:47.763  0085 |     end;  -  Edit
  02:42:47.763  0086 |   -  Edit
  02:42:47.763  0087 |     p26.malformed = math_max(0, p26.malformed - (p27 - p26.malformedAt) * 20) + 20;  -  Edit
  02:42:47.763  0088 |     p26.malformedAt = p27;  -  Edit
  02:42:47.763  0089 |   -  Edit
  02:42:47.763  0090 |     if p26.malformed >= 400 then  -  Edit
  02:42:47.763  0091 |         p26.kicked = true;  -  Edit
  02:42:47.763  0092 |         warn(string.format("[Jolt] Kicking %s: %s", p25.Name, "malformed packets"));  -  Edit
  02:42:47.763  0093 |         p25:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.763  0094 |     end;  -  Edit
  02:42:47.763  0095 | end;  -  Edit
  02:42:47.763  0096 |   -  Edit
  02:42:47.763  0097 | local function Flood(p29: userdata, p30: table, p31: number, p32: string) -- Line: 157  -  Edit
  02:42:47.763  0098 |     if not p30.warned then  -  Edit
  02:42:47.763  0099 |         p30.warned = true;  -  Edit
  02:42:47.763  0100 |         warn(string.format("[Jolt] Dropping packets from %s (%s)", p29.Name, p32));  -  Edit
  02:42:47.763  0101 |     end;  -  Edit
  02:42:47.763  0102 |   -  Edit
  02:42:47.763  0103 |     if p31 - p30.floodLast > 1 then  -  Edit
  02:42:47.763  0104 |         p30.floodSince = p31;  -  Edit
  02:42:47.763  0105 |     end;  -  Edit
  02:42:47.764  0106 |   -  Edit
  02:42:47.764  0107 |     p30.floodLast = p31;  -  Edit
  02:42:47.764  0108 |   -  Edit
  02:42:47.764  0109 |     if p31 - p30.floodSince >= 5 then  -  Edit
  02:42:47.764  0110 |         p30.kicked = true;  -  Edit
  02:42:47.764  0111 |         warn(string.format("[Jolt] Kicking %s: %s", p29.Name, "packet flood"));  -  Edit
  02:42:47.764  0112 |         p29:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.764  0113 |     end;  -  Edit
  02:42:47.764  0114 | end;  -  Edit
  02:42:47.764  0115 |   -  Edit
  02:42:47.764  0116 | local function Decode(p33: any, p34: table) -- Line: 170  -  Edit
  02:42:47.764  0117 |     -- upvalues: MAX_PACKET_MESSAGES (copy), u2 (copy)  -  Edit
  02:42:47.764  0118 |     local v35 = 0;  -  Edit
  02:42:47.764  0119 |   -  Edit
  02:42:47.764  0120 |     while p33.cursor < p33.len do  -  Edit
  02:42:47.764  0121 |         v35 = v35 + 1;  -  Edit
  02:42:47.764  0122 |   -  Edit
  02:42:47.764  0123 |         if MAX_PACKET_MESSAGES < v35 then  -  Edit
  02:42:47.764  0124 |             error("too many messages", 0);  -  Edit
  02:42:47.764  0125 |         end;  -  Edit
  02:42:47.764  0126 |   -  Edit
  02:42:47.764  0127 |         local v36 = u2.ReadString(p33);  -  Edit
  02:42:47.764  0128 |         local v37, v38 = u2.ReadPacketHeader(p33);  -  Edit
  02:42:47.764  0129 |   -  Edit
  02:42:47.764  0130 |         if p33.len - p33.cursor < v38 then  -  Edit
  02:42:47.764  0131 |             error("argument count larger than packet", 0);  -  Edit
  02:42:47.764  0132 |         end;  -  Edit
  02:42:47.764  0133 |   -  Edit
  02:42:47.764  0134 |         local table_create_ret = table.create(v38 + 1);  -  Edit
  02:42:47.764  0135 |         table_create_ret[1] = v37;  -  Edit
  02:42:47.764  0136 |   -  Edit
  02:42:47.764  0137 |         for i = 1, v38 do  -  Edit
  02:42:47.764  0138 |             table_create_ret[i + 1] = u2.ReadAny(p33);  -  Edit
  02:42:47.764  0139 |             local _ = i;  -  Edit
  02:42:47.764  0140 |         end;  -  Edit
  02:42:47.764  0141 |   -  Edit
  02:42:47.764  0142 |         local v39 = v35 * 3;  -  Edit
  02:42:47.764  0143 |         p34[v39 - 2] = v36;  -  Edit
  02:42:47.764  0144 |         p34[v39 - 1] = table_create_ret;  -  Edit
  02:42:47.764  0145 |         p34[v39] = v38 + 1;  -  Edit
  02:42:47.764  0146 |     end;  -  Edit
  02:42:47.764  0147 |   -  Edit
  02:42:47.764  0148 |     return v35;  -  Edit
  02:42:47.764  0149 | end;  -  Edit
  02:42:47.764  0150 |   -  Edit
  02:42:47.764  0151 | local function Initialize() -- Line: 199  -  Edit
  02:42:47.764  0152 |     -- upvalues: u7 (ref), u5 (copy), u3 (copy), u12 (ref), u13 (ref), u9 (copy), table_unpack (copy), task_spawn (copy), task_cancel (copy), Players (copy), GetBudget (copy), math_max (copy), MAX_PACKET_BYTES (copy), u2 (copy), u6 (copy), Decode (copy), u8 (ref), u10 (copy)  -  Edit
  02:42:47.764  0153 |     if u7 and u7.Connected then  -  Edit
  02:42:47.764  0154 |         return;  -  Edit
  02:42:47.764  0155 |     end;  -  Edit
  02:42:47.764  0156 |   -  Edit
  02:42:47.764  0157 |     u5.Initialize();  -  Edit
  02:42:47.764  0158 |     local v40 = u3.Get();  -  Edit
  02:42:47.765  0159 |     u12 = v40.Reliable;  -  Edit
  02:42:47.765  0160 |     u13 = v40.Unreliable;  -  Edit
  02:42:47.765  0161 |   -  Edit
  02:42:47.765  0162 |     local function dispatch(u41: userdata, u42: string, u43: table, u44: number) -- Line: 209  -  Edit
  02:42:47.765  0163 |         -- upvalues: u9 (ref), table_unpack (ref), task_spawn (ref), u5 (ref), task_cancel (ref)  -  Edit
  02:42:47.765  0164 |         local v45 = u43[1];  -  Edit
  02:42:47.765  0165 |         local v46 = u9[u42];  -  Edit
  02:42:47.765  0166 |   -  Edit
  02:42:47.765  0167 |         if not v46 then  -  Edit
  02:42:47.765  0168 |             return;  -  Edit
  02:42:47.765  0169 |         end;  -  Edit
  02:42:47.765  0170 |   -  Edit
  02:42:47.765  0171 |         if v45 == 1 then  -  Edit
  02:42:47.765  0172 |             v46._signal:Fire(u41, table_unpack(u43, 2, u44));  -  Edit
  02:42:47.765  0173 |   -  Edit
  02:42:47.765  0174 |             return;  -  Edit
  02:42:47.765  0175 |         end;  -  Edit
  02:42:47.765  0176 |   -  Edit
  02:42:47.765  0177 |         if v45 == 2 then  -  Edit
  02:42:47.765  0178 |             local u47 = u43[2];  -  Edit
  02:42:47.765  0179 |             local OnInvoke = v46.OnInvoke;  -  Edit
  02:42:47.765  0180 |   -  Edit
  02:42:47.765  0181 |             if OnInvoke then  -  Edit
  02:42:47.765  0182 |                 task_spawn(function() -- Line: 222  -  Edit
  02:42:47.765  0183 |                     -- upvalues: OnInvoke (copy), u41 (copy), u43 (copy), u44 (copy), table_unpack (ref), u5 (ref), u42 (copy), u47 (copy)  -  Edit
  02:42:47.765  0184 |                     local table_pack_ret = table.pack(pcall(OnInvoke, u41, table_unpack(u43, 3, u44)));  -  Edit
  02:42:47.765  0185 |   -  Edit
  02:42:47.765  0186 |                     if table_pack_ret[1] then  -  Edit
  02:42:47.765  0187 |                         u5.Send(true, u41, u42, 3, u47, true, table_unpack(table_pack_ret, 2, table_pack_ret.n));  -  Edit
  02:42:47.765  0188 |   -  Edit
  02:42:47.765  0189 |                         return;  -  Edit
  02:42:47.765  0190 |                     end;  -  Edit
  02:42:47.765  0191 |   -  Edit
  02:42:47.765  0192 |                     u5.Send(true, u41, u42, 3, u47, false, table_pack_ret[2]);  -  Edit
  02:42:47.765  0193 |                 end);  -  Edit
  02:42:47.765  0194 |             end;  -  Edit
  02:42:47.765  0195 |         elseif v45 == 3 then  -  Edit
  02:42:47.765  0196 |             local v48 = u43[2];  -  Edit
  02:42:47.765  0197 |             local v49 = u43[3] == true and true or u43[3] == 1;  -  Edit
  02:42:47.765  0198 |             local v50 = v46._requests[u41];  -  Edit
  02:42:47.765  0199 |   -  Edit
  02:42:47.765  0200 |             if v50 then  -  Edit
  02:42:47.765  0201 |                 local v51 = v50[v48];  -  Edit
  02:42:47.765  0202 |   -  Edit
  02:42:47.765  0203 |                 if v51 and coroutine.status(v51.thread) ~= "dead" then  -  Edit
  02:42:47.765  0204 |                     v50[v48] = nil;  -  Edit
  02:42:47.765  0205 |                     task_cancel(v51.timer);  -  Edit
  02:42:47.765  0206 |                     task_spawn(v51.thread, v49, table_unpack(u43, 4, u44));  -  Edit
  02:42:47.765  0207 |   -  Edit
  02:42:47.765  0208 |                     return;  -  Edit
  02:42:47.765  0209 |                 end;  -  Edit
  02:42:47.766  0210 |   -  Edit
  02:42:47.766  0211 |                 if v51 then  -  Edit
  02:42:47.766  0212 |                     v50[v48] = nil;  -  Edit
  02:42:47.766  0213 |                     task_cancel(v51.timer);  -  Edit
  02:42:47.766  0214 |                 end;  -  Edit
  02:42:47.766  0215 |             end;  -  Edit
  02:42:47.766  0216 |         end;  -  Edit
  02:42:47.766  0217 |     end;  -  Edit
  02:42:47.766  0218 |   -  Edit
  02:42:47.766  0219 |     local function onEvent(p52: userdata, p53: buffer, p54: table) -- Line: 250  -  Edit
  02:42:47.766  0220 |         -- upvalues: Players (ref), GetBudget (ref), math_max (ref), MAX_PACKET_BYTES (ref), u2 (ref), u6 (ref), Decode (ref), dispatch (copy)  -  Edit
  02:42:47.766  0221 |         if p52.Parent ~= Players then  -  Edit
  02:42:47.766  0222 |             return;  -  Edit
  02:42:47.766  0223 |         end;  -  Edit
  02:42:47.766  0224 |   -  Edit
  02:42:47.766  0225 |         local os_clock_ret = os.clock();  -  Edit
  02:42:47.766  0226 |         local v55 = GetBudget(p52, os_clock_ret);  -  Edit
  02:42:47.766  0227 |   -  Edit
  02:42:47.766  0228 |         if v55.kicked then  -  Edit
  02:42:47.766  0229 |             return;  -  Edit
  02:42:47.766  0230 |         end;  -  Edit
  02:42:47.766  0231 |   -  Edit
  02:42:47.766  0232 |         if typeof(p53) ~= "buffer" or p54 ~= nil and type(p54) ~= "table" then  -  Edit
  02:42:47.766  0233 |             if not v55.warned then  -  Edit
  02:42:47.766  0234 |                 v55.warned = true;  -  Edit
  02:42:47.766  0235 |                 warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, "bad remote arguments"));  -  Edit
  02:42:47.766  0236 |             end;  -  Edit
  02:42:47.766  0237 |   -  Edit
  02:42:47.766  0238 |             v55.malformed = math_max(0, v55.malformed - (os_clock_ret - v55.malformedAt) * 20) + 20;  -  Edit
  02:42:47.766  0239 |             v55.malformedAt = os_clock_ret;  -  Edit
  02:42:47.766  0240 |   -  Edit
  02:42:47.766  0241 |             if v55.malformed >= 400 then  -  Edit
  02:42:47.766  0242 |                 v55.kicked = true;  -  Edit
  02:42:47.766  0243 |                 warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "malformed packets"));  -  Edit
  02:42:47.766  0244 |                 p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.766  0245 |             end;  -  Edit
  02:42:47.766  0246 |   -  Edit
  02:42:47.766  0247 |             return;  -  Edit
  02:42:47.766  0248 |         end;  -  Edit
  02:42:47.766  0249 |   -  Edit
  02:42:47.766  0250 |         local buffer_len_ret = buffer.len(p53);  -  Edit
  02:42:47.766  0251 |   -  Edit
  02:42:47.767  0252 |         if MAX_PACKET_BYTES < buffer_len_ret then  -  Edit
  02:42:47.767  0253 |             local string_format_ret = string.format("packet of %d bytes", buffer_len_ret);  -  Edit
  02:42:47.767  0254 |   -  Edit
  02:42:47.767  0255 |             if not v55.warned then  -  Edit
  02:42:47.767  0256 |                 v55.warned = true;  -  Edit
  02:42:47.767  0257 |                 warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, string_format_ret));  -  Edit
  02:42:47.767  0258 |             end;  -  Edit
  02:42:47.767  0259 |   -  Edit
  02:42:47.767  0260 |             v55.malformed = math_max(0, v55.malformed - (os_clock_ret - v55.malformedAt) * 20) + 20;  -  Edit
  02:42:47.767  0261 |             v55.malformedAt = os_clock_ret;  -  Edit
  02:42:47.767  0262 |   -  Edit
  02:42:47.767  0263 |             if v55.malformed >= 400 then  -  Edit
  02:42:47.767  0264 |                 v55.kicked = true;  -  Edit
  02:42:47.767  0265 |                 warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "malformed packets"));  -  Edit
  02:42:47.767  0266 |                 p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.767  0267 |             end;  -  Edit
  02:42:47.767  0268 |   -  Edit
  02:42:47.767  0269 |             return;  -  Edit
  02:42:47.767  0270 |         end;  -  Edit
  02:42:47.767  0271 |   -  Edit
  02:42:47.767  0272 |         if v55.packets < 1 or v55.bytes < buffer_len_ret then  -  Edit
  02:42:47.767  0273 |             if not v55.warned then  -  Edit
  02:42:47.767  0274 |                 v55.warned = true;  -  Edit
  02:42:47.767  0275 |                 warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, "packet/byte rate limit"));  -  Edit
  02:42:47.767  0276 |             end;  -  Edit
  02:42:47.767  0277 |   -  Edit
  02:42:47.767  0278 |             if os_clock_ret - v55.floodLast > 1 then  -  Edit
  02:42:47.767  0279 |                 v55.floodSince = os_clock_ret;  -  Edit
  02:42:47.767  0280 |             end;  -  Edit
  02:42:47.767  0281 |   -  Edit
  02:42:47.767  0282 |             v55.floodLast = os_clock_ret;  -  Edit
  02:42:47.767  0283 |   -  Edit
  02:42:47.767  0284 |             if os_clock_ret - v55.floodSince >= 5 then  -  Edit
  02:42:47.767  0285 |                 v55.kicked = true;  -  Edit
  02:42:47.767  0286 |                 warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "packet flood"));  -  Edit
  02:42:47.767  0287 |                 p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.767  0288 |             end;  -  Edit
  02:42:47.768  0289 |   -  Edit
  02:42:47.768  0290 |             return;  -  Edit
  02:42:47.768  0291 |         end;  -  Edit
  02:42:47.768  0292 |   -  Edit
  02:42:47.768  0293 |         v55.packets = v55.packets - 1;  -  Edit
  02:42:47.768  0294 |         v55.bytes = v55.bytes - buffer_len_ret;  -  Edit
  02:42:47.768  0295 |         local v56 = u2.CreateReader(p53, p54);  -  Edit
  02:42:47.768  0296 |         v56.maxDepth = 16;  -  Edit
  02:42:47.768  0297 |         v56.maxValues = u6;  -  Edit
  02:42:47.768  0298 |         local v57 = {};  -  Edit
  02:42:47.768  0299 |         local success, result = pcall(Decode, v56, v57);  -  Edit
  02:42:47.768  0300 |         u2.FreeReader(v56);  -  Edit
  02:42:47.768  0301 |   -  Edit
  02:42:47.768  0302 |         if success then  -  Edit
  02:42:47.768  0303 |             if v55.messages >= result then  -  Edit
  02:42:47.768  0304 |                 v55.messages = v55.messages - result;  -  Edit
  02:42:47.768  0305 |   -  Edit
  02:42:47.768  0306 |                 for i = 1, result do  -  Edit
  02:42:47.768  0307 |                     local v58 = i * 3;  -  Edit
  02:42:47.768  0308 |                     local success2, result2 = pcall(dispatch, p52, v57[v58 - 2], v57[v58 - 1], v57[v58]);  -  Edit
  02:42:47.768  0309 |   -  Edit
  02:42:47.768  0310 |                     if not success2 then  -  Edit
  02:42:47.768  0311 |                         local v59 = "dispatch error: " .. tostring(result2);  -  Edit
  02:42:47.768  0312 |   -  Edit
  02:42:47.768  0313 |                         if not v55.warned then  -  Edit
  02:42:47.768  0314 |                             v55.warned = true;  -  Edit
  02:42:47.768  0315 |                             warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, v59));  -  Edit
  02:42:47.768  0316 |                         end;  -  Edit
  02:42:47.768  0317 |   -  Edit
  02:42:47.768  0318 |                         v55.malformed = math_max(0, v55.malformed - (os_clock_ret - v55.malformedAt) * 20) + 20;  -  Edit
  02:42:47.768  0319 |                         v55.malformedAt = os_clock_ret;  -  Edit
  02:42:47.768  0320 |   -  Edit
  02:42:47.768  0321 |                         if v55.malformed >= 400 then  -  Edit
  02:42:47.768  0322 |                             v55.kicked = true;  -  Edit
  02:42:47.768  0323 |                             warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "malformed packets"));  -  Edit
  02:42:47.768  0324 |                             p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.768  0325 |                         end;  -  Edit
  02:42:47.768  0326 |   -  Edit
  02:42:47.768  0327 |                         return;  -  Edit
  02:42:47.768  0328 |                     end;  -  Edit
  02:42:47.768  0329 |   -  Edit
  02:42:47.768  0330 |                     local _ = i;  -  Edit
  02:42:47.769  0331 |                 end;  -  Edit
  02:42:47.769  0332 |   -  Edit
  02:42:47.769  0333 |                 return;  -  Edit
  02:42:47.769  0334 |             end;  -  Edit
  02:42:47.769  0335 |   -  Edit
  02:42:47.769  0336 |             if not v55.warned then  -  Edit
  02:42:47.769  0337 |                 v55.warned = true;  -  Edit
  02:42:47.769  0338 |                 warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, "message rate limit"));  -  Edit
  02:42:47.769  0339 |             end;  -  Edit
  02:42:47.769  0340 |   -  Edit
  02:42:47.769  0341 |             if os_clock_ret - v55.floodLast > 1 then  -  Edit
  02:42:47.769  0342 |                 v55.floodSince = os_clock_ret;  -  Edit
  02:42:47.769  0343 |             end;  -  Edit
  02:42:47.769  0344 |   -  Edit
  02:42:47.769  0345 |             v55.floodLast = os_clock_ret;  -  Edit
  02:42:47.769  0346 |   -  Edit
  02:42:47.769  0347 |             if os_clock_ret - v55.floodSince >= 5 then  -  Edit
  02:42:47.769  0348 |                 v55.kicked = true;  -  Edit
  02:42:47.769  0349 |                 warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "packet flood"));  -  Edit
  02:42:47.769  0350 |                 p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.769  0351 |             end;  -  Edit
  02:42:47.769  0352 |   -  Edit
  02:42:47.769  0353 |             return;  -  Edit
  02:42:47.769  0354 |         end;  -  Edit
  02:42:47.769  0355 |   -  Edit
  02:42:47.769  0356 |         local v60 = "malformed packet: " .. tostring(result);  -  Edit
  02:42:47.769  0357 |   -  Edit
  02:42:47.769  0358 |         if not v55.warned then  -  Edit
  02:42:47.769  0359 |             v55.warned = true;  -  Edit
  02:42:47.769  0360 |             warn(string.format("[Jolt] Dropping packets from %s (%s)", p52.Name, v60));  -  Edit
  02:42:47.769  0361 |         end;  -  Edit
  02:42:47.769  0362 |   -  Edit
  02:42:47.769  0363 |         v55.malformed = math_max(0, v55.malformed - (os_clock_ret - v55.malformedAt) * 20) + 20;  -  Edit
  02:42:47.769  0364 |         v55.malformedAt = os_clock_ret;  -  Edit
  02:42:47.769  0365 |   -  Edit
  02:42:47.769  0366 |         if v55.malformed >= 400 then  -  Edit
  02:42:47.769  0367 |             v55.kicked = true;  -  Edit
  02:42:47.769  0368 |             warn(string.format("[Jolt] Kicking %s: %s", p52.Name, "malformed packets"));  -  Edit
  02:42:47.769  0369 |             p52:Kick("Disconnected: too much network traffic.");  -  Edit
  02:42:47.769  0370 |         end;  -  Edit
  02:42:47.769  0371 |     end;  -  Edit
  02:42:47.769  0372 |   -  Edit
  02:42:47.769  0373 |     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:42:47.769  0374 |     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:42:47.769  0375 |     Players.PlayerRemoving:Connect(function(p61) -- Line: 309  -  Edit
  02:42:47.769  0376 |         -- upvalues: u10 (ref), u9 (ref)  -  Edit
  02:42:47.769  0377 |         u10[p61] = nil;  -  Edit
  02:42:47.769  0378 |   -  Edit
  02:42:47.769  0379 |         for _, v in pairs(u9) do  -  Edit
  02:42:47.770  0380 |             v._requests[p61] = nil;  -  Edit
  02:42:47.770  0381 |             v._requestIdCounters[p61] = nil;  -  Edit
  02:42:47.770  0382 |         end;  -  Edit
  02:42:47.770  0383 |     end);  -  Edit
  02:42:47.770  0384 | end;  -  Edit
  02:42:47.770  0385 |   -  Edit
  02:42:47.770  0386 | function u1.new(p62: string) -- Line: 318  -  Edit
  02:42:47.770  0387 |     -- upvalues: u7 (ref), Initialize (copy), u9 (copy), u4 (copy), u1 (copy)  -  Edit
  02:42:47.770  0388 |     if not (u7 and u7.Connected) then  -  Edit
  02:42:47.770  0389 |         Initialize();  -  Edit
  02:42:47.770  0390 |     end;  -  Edit
  02:42:47.770  0391 |   -  Edit
  02:42:47.770  0392 |     if u9[p62] then  -  Edit
  02:42:47.770  0393 |         return u9[p62];  -  Edit
  02:42:47.770  0394 |     end;  -  Edit
  02:42:47.770  0395 |   -  Edit
  02:42:47.770  0396 |     local v63 = {  -  Edit
  02:42:47.770  0397 |         OnInvoke = nil,  -  Edit
  02:42:47.770  0398 |         _id = p62,  -  Edit
  02:42:47.770  0399 |         _signal = u4.new(),  -  Edit
  02:42:47.770  0400 |         _requests = {},  -  Edit
  02:42:47.770  0401 |         _requestIdCounters = {}  -  Edit
  02:42:47.770  0402 |     };  -  Edit
  02:42:47.770  0403 |     local v64 = setmetatable(v63, u1);  -  Edit
  02:42:47.770  0404 |     u9[p62] = v64;  -  Edit
  02:42:47.770  0405 |   -  Edit
  02:42:47.770  0406 |     return v64;  -  Edit
  02:42:47.770  0407 | end;  -  Edit
  02:42:47.770  0408 |   -  Edit
  02:42:47.770  0409 | function u1.Connect(p65: table, p66: function) -- Line: 339  -  Edit
  02:42:47.770  0410 |     if not p65._id then  -  Edit
  02:42:47.770  0411 |         error("Jolt: Server method must be called with \':\' (e.g., event:Connect(callback))", 2);  -  Edit
  02:42:47.770  0412 |     end;  -  Edit
  02:42:47.770  0413 |   -  Edit
  02:42:47.770  0414 |     return p65._signal:Connect(p66);  -  Edit
  02:42:47.770  0415 | end;  -  Edit
  02:42:47.770  0416 |   -  Edit
  02:42:47.770  0417 | function u1.Once(p67: table, p68: function) -- Line: 346  -  Edit
  02:42:47.770  0418 |     if not p67._id then  -  Edit
  02:42:47.770  0419 |         error("Jolt: Server method must be called with \':\' (e.g., event:Once(callback))", 2);  -  Edit
  02:42:47.770  0420 |     end;  -  Edit
  02:42:47.770  0421 |   -  Edit
  02:42:47.770  0422 |     return p67._signal:Once(p68);  -  Edit
  02:42:47.770  0423 | end;  -  Edit
  02:42:47.770  0424 |   -  Edit
  02:42:47.770  0425 | function u1.Wait(p69) -- Line: 353  -  Edit
  02:42:47.770  0426 |     if not p69._id then  -  Edit
  02:42:47.770  0427 |         error("Jolt: Server method must be called with \':\' (e.g., event:Wait())", 2);  -  Edit
  02:42:47.770  0428 |     end;  -  Edit
  02:42:47.770  0429 |   -  Edit
  02:42:47.770  0430 |     return p69._signal:Wait();  -  Edit
  02:42:47.770  0431 | end;  -  Edit
  02:42:47.770  0432 |   -  Edit
  02:42:47.771  0433 | local function Send(p70: table, p71: boolean, p72: userdata?, p73: number, ...) -- Line: 360  -  Edit
  02:42:47.771  0434 |     -- upvalues: u5 (copy)  -  Edit
  02:42:47.771  0435 |     u5.Send(p71, p72, p70._id, p73, ...);  -  Edit
  02:42:47.771  0436 | end;  -  Edit
  02:42:47.771  0437 |   -  Edit
  02:42:47.771  0438 | local function PlayersNear(p74: vector, p75: number) -- Line: 365  -  Edit
  02:42:47.771  0439 |     -- upvalues: u11 (copy), Players (copy)  -  Edit
  02:42:47.771  0440 |     table.clear(u11);  -  Edit
  02:42:47.771  0441 |   -  Edit
  02:42:47.771  0442 |     for _, v in ipairs(Players:GetPlayers()) do  -  Edit
  02:42:47.771  0443 |         local Character = v.Character;  -  Edit
  02:42:47.771  0444 |   -  Edit
  02:42:47.771  0445 |         if Character then  -  Edit
  02:42:47.771  0446 |             Character = Character.PrimaryPart;  -  Edit
  02:42:47.771  0447 |         end;  -  Edit
  02:42:47.771  0448 |   -  Edit
  02:42:47.771  0449 |         if Character and (Character.Position - p74).Magnitude <= p75 then  -  Edit
  02:42:47.771  0450 |             table.insert(u11, v);  -  Edit
  02:42:47.771  0451 |         end;  -  Edit
  02:42:47.771  0452 |     end;  -  Edit
  02:42:47.771  0453 |   -  Edit
  02:42:47.771  0454 |     return u11;  -  Edit
  02:42:47.771  0455 | end;  -  Edit
  02:42:47.771  0456 |   -  Edit
  02:42:47.771  0457 | function u1.Fire(p76: table, p77: userdata, ...) -- Line: 377  -  Edit
  02:42:47.771  0458 |     -- upvalues: Send (copy)  -  Edit
  02:42:47.771  0459 |     if not p76._id then  -  Edit
  02:42:47.771  0460 |         error("Jolt: Server method must be called with \':\' (e.g., event:Fire(player, ...))", 2);  -  Edit
  02:42:47.771  0461 |     end;  -  Edit
  02:42:47.771  0462 |   -  Edit
  02:42:47.771  0463 |     Send(p76, true, p77, 1, ...);  -  Edit
  02:42:47.771  0464 | end;  -  Edit
  02:42:47.771  0465 |   -  Edit
  02:42:47.771  0466 | function u1.FireUnreliable(p78: table, p79: userdata, ...) -- Line: 384  -  Edit
  02:42:47.771  0467 |     -- upvalues: Send (copy)  -  Edit
  02:42:47.771  0468 |     if not p78._id then  -  Edit
  02:42:47.771  0469 |         error("Jolt: Server method must be called with \':\' (e.g., event:FireUnreliable(player, ...))", 2);  -  Edit
  02:42:47.771  0470 |     end;  -  Edit
  02:42:47.771  0471 |   -  Edit
  02:42:47.771  0472 |     Send(p78, false, p79, 1, ...);  -  Edit
  02:42:47.771  0473 | end;  -  Edit
  02:42:47.771  0474 |   -  Edit
  02:42:47.771  0475 | function u1.FireAll(p80, ...) -- Line: 391  -  Edit
  02:42:47.771  0476 |     -- upvalues: Send (copy)  -  Edit
  02:42:47.771  0477 |     if not p80._id then  -  Edit
  02:42:47.771  0478 |         error("Jolt: Server method must be called with \':\' (e.g., event:FireAll(...))", 2);  -  Edit
  02:42:47.771  0479 |     end;  -  Edit
  02:42:47.771  0480 |   -  Edit
  02:42:47.771  0481 |     Send(p80, true, nil, 1, ...);  -  Edit
  02:42:47.771  0482 | end;  -  Edit
  02:42:47.771  0483 |   -  Edit
  02:42:47.772  0484 | function u1.FireAllUnreliable(p81, ...) -- Line: 398  -  Edit
  02:42:47.772  0485 |     -- upvalues: Send (copy)  -  Edit
  02:42:47.772  0486 |     if not p81._id then  -  Edit
  02:42:47.772  0487 |         error("Jolt: Server method must be called with \':\' (e.g., event:FireAllUnreliable(...))", 2);  -  Edit
  02:42:47.772  0488 |     end;  -  Edit
  02:42:47.772  0489 |   -  Edit
  02:42:47.772  0490 |     Send(p81, false, nil, 1, ...);  -  Edit
  02:42:47.772  0491 | end;  -  Edit
  02:42:47.772  0492 |   -  Edit
  02:42:47.772  0493 | function u1.FireList(p82: table, p83: table, ...) -- Line: 405  -  Edit
  02:42:47.772  0494 |     -- upvalues: u5 (copy)  -  Edit
  02:42:47.772  0495 |     if not p82._id then  -  Edit
  02:42:47.772  0496 |         error("Jolt: Server method must be called with \':\' (e.g., event:FireList(players, ...))", 2);  -  Edit
  02:42:47.772  0497 |     end;  -  Edit
  02:42:47.772  0498 |   -  Edit
  02:42:47.772  0499 |     u5.SendList(true, p83, p82._id, 1, ...);  -  Edit
  02:42:47.772  0500 | end;  -  Edit
  02:42:47.772  0501 |   -  Edit
  02:42:47.772  0502 | function u1.FireListUnreliable(p84: table, p85: table, ...) -- Line: 412  -  Edit
  02:42:47.772  0503 |     -- upvalues: u5 (copy)  -  Edit
  02:42:47.772  0504 |     if not p84._id then  -  Edit
  02:42:47.772  0505 |         error("Jolt: Server method must be called with \':\' (e.g., event:FireListUnreliable(players, ...))", 2);  -  Edit
  02:42:47.772  0506 |     end;  -  Edit
  02:42:47.772  0507 |   -  Edit
  02:42:47.772  0508 |     u5.SendList(false, p85, p84._id, 1, ...);  -  Edit
  02:42:47.772  0509 | end;  -  Edit
  02:42:47.772  0510 |   -  Edit
  02:42:47.772  0511 | function u1.FireNear(p86: table, p87: vector, p88: number, ...) -- Line: 419  -  Edit
  02:42:47.772  0512 |     -- upvalues: u5 (copy), PlayersNear (copy)  -  Edit
  02:42:47.772  0513 |     if not p86._id then  -  Edit
  02:42:47.772  0514 |         error("Jolt: Server method must be called with \':\' (e.g., event:FireNear(position, radius, ...))", 2);  -  Edit
  02:42:47.772  0515 |     end;  -  Edit
  02:42:47.772  0516 |   -  Edit
  02:42:47.772  0517 |     u5.SendList(true, PlayersNear(p87, p88), p86._id, 1, ...);  -  Edit
  02:42:47.772  0518 | end;  -  Edit
  02:42:47.772  0519 |   -  Edit
  02:42:47.772  0520 | function u1.FireNearUnreliable(p89: table, p90: vector, p91: number, ...) -- Line: 426  -  Edit
  02:42:47.772  0521 |     -- upvalues: u5 (copy), PlayersNear (copy)  -  Edit
  02:42:47.772  0522 |     if not p89._id then  -  Edit
  02:42:47.772  0523 |         error(  -  Edit
  02:42:47.772  0524 |             "Jolt: Server method must be called with \':\' (e.g., event:FireNearUnreliable(position, radius, ...))",  -  Edit
  02:42:47.772  0525 |             2  -  Edit
  02:42:47.772  0526 |         );  -  Edit
  02:42:47.772  0527 |     end;  -  Edit
  02:42:47.772  0528 |   -  Edit
  02:42:47.772  0529 |     u5.SendList(false, PlayersNear(p90, p91), p89._id, 1, ...);  -  Edit
  02:42:47.772  0530 | end;  -  Edit
  02:42:47.772  0531 |   -  Edit
  02:42:47.772  0532 | function u1.Invoke(u92: table, u93: userdata, ...) -- Line: 433  -  Edit
  02:42:47.772  0533 |     -- upvalues: Send (copy), coroutine_running (copy), task_delay (copy), task_spawn (copy), coroutine_yield (copy), table_unpack (copy)  -  Edit
  02:42:47.772  0534 |     if not u92._id then  -  Edit
  02:42:47.773  0535 |         error("Jolt: Server method must be called with \':\' (e.g., event:Invoke(player, ...))", 2);  -  Edit
  02:42:47.773  0536 |     end;  -  Edit
  02:42:47.773  0537 |   -  Edit
  02:42:47.773  0538 |     if not u92._requests[u93] then  -  Edit
  02:42:47.773  0539 |         u92._requests[u93] = {};  -  Edit
  02:42:47.773  0540 |         u92._requestIdCounters[u93] = 0;  -  Edit
  02:42:47.773  0541 |     end;  -  Edit
  02:42:47.773  0542 |   -  Edit
  02:42:47.773  0543 |     local u94 = u92._requestIdCounters[u93];  -  Edit
  02:42:47.773  0544 |     local _requestIdCounters = u92._requestIdCounters;  -  Edit
  02:42:47.773  0545 |     _requestIdCounters[u93] = _requestIdCounters[u93] + 1;  -  Edit
  02:42:47.773  0546 |     Send(u92, true, u93, 2, u94, ...);  -  Edit
  02:42:47.773  0547 |     local u95 = coroutine_running();  -  Edit
  02:42:47.773  0548 |     local v96 = task_delay(60, function() -- Line: 449  -  Edit
  02:42:47.773  0549 |         -- upvalues: u92 (copy), u93 (copy), u94 (copy), u95 (copy), task_spawn (ref)  -  Edit
  02:42:47.773  0550 |         if u92._requests[u93] and (u92._requests[u93][u94] and u92._requests[u93][u94].thread == u95) then  -  Edit
  02:42:47.773  0551 |             u92._requests[u93][u94] = nil;  -  Edit
  02:42:47.773  0552 |   -  Edit
  02:42:47.773  0553 |             if coroutine.status(u95) ~= "dead" then  -  Edit
  02:42:47.773  0554 |                 task_spawn(u95, false, "Request timed out");  -  Edit
  02:42:47.773  0555 |             end;  -  Edit
  02:42:47.773  0556 |         end;  -  Edit
  02:42:47.773  0557 |     end);  -  Edit
  02:42:47.773  0558 |     u92._requests[u93][u94] = {  -  Edit
  02:42:47.773  0559 |         thread = u95,  -  Edit
  02:42:47.773  0560 |         timer = v96  -  Edit
  02:42:47.773  0561 |     };  -  Edit
  02:42:47.773  0562 |     local table_pack_ret = table.pack(coroutine_yield());  -  Edit
  02:42:47.773  0563 |   -  Edit
  02:42:47.773  0564 |     if not table_pack_ret[1] then  -  Edit
  02:42:47.773  0565 |         error((tostring(table_pack_ret[2])));  -  Edit
  02:42:47.773  0566 |     end;  -  Edit
  02:42:47.773  0567 |   -  Edit
  02:42:47.773  0568 |     return table_unpack(table_pack_ret, 2, table_pack_ret.n);  -  Edit
  02:42:47.773  0569 | end;  -  Edit
  02:42:47.773  0570 |   -  Edit
  02:42:47.773  0571 | return u1;  -  Edit
  02:42:47.773  
========== SCAN 18: SERVER API REFERENCES ==========  -  Edit
  02:42:47.784  
OBJECT: ReplicatedStorage.InfiniteMath  -  Edit
  02:42:47.784  CLASS: ModuleScript  -  Edit
  02:42:47.784  MATCHES: 1  -  Edit
  02:42:47.784  0104 | 			"fireserver", "invokeserver", "onserverevent",  -  Edit
  02:42:47.801  
OBJECT: ReplicatedStorage.BridgeNet2  -  Edit
  02:42:47.801  CLASS: ModuleScript  -  Edit
  02:42:47.801  MATCHES: 12  -  Edit
  02:42:47.801  0066 |         script_Jolt.Server(v15[i]):Fire(p14, v15[i + 1]);  -  Edit
  02:42:47.801  0302 |     return u43._jolt:Connect(function(p45, p46) -- Line: 181  -  Edit
  02:42:47.801  0318 |     u49 = p47:Connect(function(p50, p51) -- Line: 194  -  Edit
  02:42:47.801  0360 |     return p63._jolt:Connect(p64);  -  Edit
  02:42:47.801  0365 |     u67 = p65._jolt:Connect(function(p68) -- Line: 238  -  Edit
  02:42:47.801  0422 | function v9.ReferenceBridge(p72) -- Line: 279  -  Edit
  02:42:47.801  0425 |         error("[BridgeNet2] ReferenceBridge expects a string name", 2);  -  Edit
  02:42:47.801  0440 |             _jolt = script_Jolt.Server(p72),  -  Edit
  02:42:47.801  0460 |     v75 = v9.ReferenceBridge;  -  Edit
  02:42:47.801  0471 |     v76 = v9.ReferenceBridge;  -  Edit
  02:42:47.801  0510 |         script_Jolt.Server("__BN2_READY"):Connect(MarkReady);  -  Edit
  02:42:47.801  0511 |         Players.PlayerRemoving:Connect(function(p79) -- Line: 329  -  Edit
  02:42:47.801  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt  -  Edit
  02:42:47.801  CLASS: ModuleScript  -  Edit
  02:42:47.801  MATCHES: 3  -  Edit
  02:42:47.801  0010 | function v1.ReferenceBridge(p6: string) -- Line: 44  -  Edit
  02:42:47.801  0020 |     error("Jolt.ReferenceBridge can only be used on the server or the client.");  -  Edit
  02:42:47.801  0026 |         error("Jolt.Server can only be called on the server.");  -  Edit
  02:42:47.802  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Bridge  -  Edit
  02:42:47.802  CLASS: ModuleScript  -  Edit
  02:42:47.802  MATCHES: 2  -  Edit
  02:42:47.802  0107 |         Players.PlayerRemoving:Connect(function(p29) -- Line: 108  -  Edit
  02:42:47.802  0127 |     u14 = RunService.Heartbeat:Connect(function(p32) -- Line: 123  -  Edit
  02:42:47.803  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Client  -  Edit
  02:42:47.803  CLASS: ModuleScript  -  Edit
  02:42:47.803  MATCHES: 5  -  Edit
  02:42:47.803  0049 |             local OnInvoke = v16.OnInvoke;  -  Edit
  02:42:47.803  0118 |     u6 = u9.OnClientEvent:Connect(onEvent);  -  Edit
  02:42:47.803  0119 |     u7 = u10.OnClientEvent:Connect(onEvent);  -  Edit
  02:42:47.803  0147 |         error("Jolt: Client method must be called with \':\' (e.g., event:Connect(callback))", 2);  -  Edit
  02:42:47.803  0150 |     return p30._signal:Connect(p31);  -  Edit
  02:42:47.804  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Server  -  Edit
  02:42:47.804  CLASS: ModuleScript  -  Edit
  02:42:47.804  MATCHES: 6  -  Edit
  02:42:47.804  0179 |             local OnInvoke = v46.OnInvoke;  -  Edit
  02:42:47.804  0373 |     u7 = u12.OnServerEvent:Connect(onEvent);  -  Edit
  02:42:47.804  0374 |     u8 = u13.OnServerEvent:Connect(onEvent);  -  Edit
  02:42:47.804  0375 |     Players.PlayerRemoving:Connect(function(p61) -- Line: 309  -  Edit
  02:42:47.804  0411 |         error("Jolt: Server method must be called with \':\' (e.g., event:Connect(callback))", 2);  -  Edit
  02:42:47.804  0414 |     return p65._signal:Connect(p66);  -  Edit
  02:42:47.807  
OBJECT: ReplicatedStorage.BridgeNet2.Jolt.Utils.Signal  -  Edit
  02:42:47.807  CLASS: ModuleScript  -  Edit
  02:42:47.807  MATCHES: 2  -  Edit
  02:42:47.807  0096 |     u16 = p14:Connect(function(...) -- Line: 116  -  Edit
  02:42:47.807  0130 |     u20 = p19:Connect(function(...) -- Line: 144  -  Edit
  02:42:48.258  
OBJECT: ReplicatedStorage.SharedModules.BoostModule  -  Edit
  02:42:48.259  CLASS: ModuleScript  -  Edit
  02:42:48.259  MATCHES: 1  -  Edit
  02:42:48.259  0763 | Players.PlayerRemoving:Connect(function(p96) -- Line: 525  -  Edit
  02:42:48.259  
OBJECT: ReplicatedStorage.SharedModules.CooldownModule  -  Edit
  02:42:48.259  CLASS: ModuleScript  -  Edit
  02:42:48.259  MATCHES: 1  -  Edit
  02:42:48.259  0017 | Players.PlayerRemoving:Connect(function(p7) -- Line: 22  -  Edit
  02:42:48.273  
OBJECT: ReplicatedStorage.SharedModules.ExtraFunctions  -  Edit
  02:42:48.273  CLASS: ModuleScript  -  Edit
  02:42:48.273  MATCHES: 4  -  Edit
  02:42:48.273  5003 |             u92.AncestryChanged:Connect(function(p95, p96) -- Line: 1492  -  Edit
  02:42:48.273  5142 |     u126 = UserInputService.InputBegan:Connect(function(p129) -- Line: 1598  -  Edit
  02:42:48.273  6422 |         BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire({  -  Edit
  02:42:48.273  6502 |             BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire(v338);  -  Edit
  02:42:48.278  
OBJECT: ReplicatedStorage.SharedModules.WarnModule  -  Edit
  02:42:48.278  CLASS: ModuleScript  -  Edit
  02:42:48.278  MATCHES: 11  -  Edit
  02:42:48.278  0899 |     LocalPlayer:GetAttributeChangedSignal("NUI_DropsFloor"):Connect(function() -- Line: 672  -  Edit
  02:42:48.278  0905 |     LocalPlayer:GetAttributeChangedSignal("NUI_ToastsTop"):Connect(function() -- Line: 678  -  Edit
  02:42:48.278  0929 |     LocalPlayer:GetAttributeChangedSignal("NUI_CoverTop"):Connect(function() -- Line: 698  -  Edit
  02:42:48.279  1011 |         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:42:48.279  1172 |         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:42:48.279  1274 |     toast_go.Activated:Connect(function() -- Line: 931  -  Edit
  02:42:48.279  1283 |             u44 = u44 or require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:48.279  1294 |                 u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:42:48.279  1457 |             u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:42:48.279  1580 |         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:42:48.279  1905 |         u35 = RunService.Heartbeat:Connect(Tick);  -  Edit
  02:42:48.283  
OBJECT: ReplicatedStorage.SharedModules.WeaponsModule  -  Edit
  02:42:48.283  CLASS: ModuleScript  -  Edit
  02:42:48.283  MATCHES: 2  -  Edit
  02:42:48.283  0020 | local u1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:42:48.284  1017 |     u139.DrawConnection = u140:GetAttributeChangedSignal("DrawWeapon"):Connect(function() -- Line: 903  -  Edit
  02:42:48.288  
OBJECT: ReplicatedStorage.SharedModules.DamageFunctions  -  Edit
  02:42:48.288  CLASS: ModuleScript  -  Edit
  02:42:48.288  MATCHES: 2  -  Edit
  02:42:48.288  2245 | Players.PlayerRemoving:Connect(function(p372) -- Line: 1362  -  Edit
  02:42:48.288  2258 |     v373.AttributeChanged:Connect(function() -- Line: 1375  -  Edit
  02:42:48.289  
OBJECT: ReplicatedStorage.SharedModules.WaveRunClient  -  Edit
  02:42:48.289  CLASS: ModuleScript  -  Edit
  02:42:48.289  MATCHES: 1  -  Edit
  02:42:48.289  0092 |     u13.Bridge:Connect(function(p14) -- Line: 88  -  Edit
  02:42:48.290  
OBJECT: ReplicatedStorage.SharedModules.PartyClient  -  Edit
  02:42:48.290  CLASS: ModuleScript  -  Edit
  02:42:48.290  MATCHES: 1  -  Edit
  02:42:48.290  0365 |     u34.Bridge:Connect(function(p55) -- Line: 247  -  Edit
  02:42:48.291  
OBJECT: ReplicatedStorage.SharedModules.ClientData  -  Edit
  02:42:48.291  CLASS: ModuleScript  -  Edit
  02:42:48.291  MATCHES: 1  -  Edit
  02:42:48.291  0551 | __DataSync.OnClientEvent:Connect(function(p90, p91, p92) -- Line: 441  -  Edit
  02:42:48.296  
OBJECT: ReplicatedStorage.SharedModules.UICreation  -  Edit
  02:42:48.296  CLASS: ModuleScript  -  Edit
  02:42:48.296  MATCHES: 20  -  Edit
  02:42:48.296  0195 |     u27.Destroying:Connect(function() -- Line: 209  -  Edit
  02:42:48.296  0243 |         u19 = RunService.RenderStepped:Connect(function(p38) -- Line: 241  -  Edit
  02:42:48.296  0287 |         u19 = RunService.RenderStepped:Connect(function(p48) -- Line: 241  -  Edit
  02:42:48.296  0923 |             u19 = RunService.RenderStepped:Connect(function(p120) -- Line: 241  -  Edit
  02:42:48.296  0980 |             u19 = RunService.RenderStepped:Connect(function(p126) -- Line: 241  -  Edit
  02:42:48.296  1007 |                         u19 = RunService.RenderStepped:Connect(function(p129) -- Line: 241  -  Edit
  02:42:48.296  1085 |     table.insert(u109._connections, u110.MouseEnter:Connect(function() -- Line: 779  -  Edit
  02:42:48.296  1091 |     table.insert(u109._connections, u110.MouseLeave:Connect(leave));  -  Edit
  02:42:48.296  1092 |     table.insert(u109._connections, u110.SelectionGained:Connect(enter));  -  Edit
  02:42:48.296  1093 |     table.insert(u109._connections, u110.SelectionLost:Connect(leave));  -  Edit
  02:42:48.296  1094 |     table.insert(u109._connections, u110.MouseButton1Down:Connect(function() -- Line: 787  -  Edit
  02:42:48.296  1103 |     table.insert(u109._connections, u110.MouseButton1Up:Connect(function() -- Line: 794  -  Edit
  02:42:48.296  1133 |     table.insert(u109._connections, u110.Activated:Connect(function() -- Line: 807  -  Edit
  02:42:48.296  1372 |                         u19 = RunService.RenderStepped:Connect(function(p163) -- Line: 241  -  Edit
  02:42:48.297  1402 |                         u19 = RunService.RenderStepped:Connect(function(p170) -- Line: 241  -  Edit
  02:42:48.297  1963 |                 u19 = RunService.RenderStepped:Connect(function(p248) -- Line: 241  -  Edit
  02:42:48.297  2119 |         table.insert(u262._connections, u252.DescendantAdded:Connect(function(u268) -- Line: 1433  -  Edit
  02:42:48.297  2145 |         table.insert(_connections, PropertyChangedSignal:Connect(function() -- Line: 1454  -  Edit
  02:42:48.297  2153 |             table.insert(_connections2, PropertyChangedSignal2:Connect(function() -- Line: 1459  -  Edit
  02:42:48.297  2159 |         table.insert(u262._connections, UserInputService.LastInputTypeChanged:Connect(function() -- Line: 1463  -  Edit
  02:42:48.310  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Common  -  Edit
  02:42:48.310  CLASS: ModuleScript  -  Edit
  02:42:48.310  MATCHES: 3  -  Edit
  02:42:48.310  0032 |     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:42:48.310  0033 |     PET_EVENT = BridgeNet2.ReferenceBridge("PET_EVENT"),  -  Edit
  02:42:48.310  0421 |     return p90.Activated:Connect(function(...) -- Line: 517  -  Edit
  02:42:48.337  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shop  -  Edit
  02:42:48.337  CLASS: ModuleScript  -  Edit
  02:42:48.337  MATCHES: 2  -  Edit
  02:42:48.337  0450 |         p83.DescendantAdded:Connect(InvalidatePriceRules);  -  Edit
  02:42:48.337  0451 |         p83.DescendantRemoving:Connect(InvalidatePriceRules);  -  Edit
  02:42:48.343  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Systems.Picker  -  Edit
  02:42:48.343  CLASS: ModuleScript  -  Edit
  02:42:48.343  MATCHES: 2  -  Edit
  02:42:48.343  0164 |         u24:GetPropertyChangedSignal("Parent"):Connect(function() -- Line: 231  -  Edit
  02:42:48.343  0297 |             Frame:GetPropertyChangedSignal("Parent"):Connect(function() -- Line: 231  -  Edit
  02:42:48.344  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Common  -  Edit
  02:42:48.344  CLASS: ModuleScript  -  Edit
  02:42:48.344  MATCHES: 1  -  Edit
  02:42:48.344  0132 |     u27 = u24:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 189  -  Edit
  02:42:48.345  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Hud  -  Edit
  02:42:48.345  CLASS: ModuleScript  -  Edit
  02:42:48.345  MATCHES: 3  -  Edit
  02:42:48.345  0011 | local u1 = require(game:GetService("ReplicatedStorage").BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:48.345  0147 |     u26.InputBegan:Connect(function(p28) -- Line: 127  -  Edit
  02:42:48.345  0208 |                     u35.InputBegan:Connect(function(p39) -- Line: 127  -  Edit
  02:42:48.345  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Indexer  -  Edit
  02:42:48.345  CLASS: ModuleScript  -  Edit
  02:42:48.345  MATCHES: 1  -  Edit
  02:42:48.346  0209 |     Frame:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 180  -  Edit
  02:42:48.351  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Profile  -  Edit
  02:42:48.351  CLASS: ModuleScript  -  Edit
  02:42:48.351  MATCHES: 3  -  Edit
  02:42:48.351  0515 |     u75.Activated:Connect(function() -- Line: 358  -  Edit
  02:42:48.351  0839 |                 PresetName.Focused:Connect(function() -- Line: 580  -  Edit
  02:42:48.351  0845 |                 PresetName.FocusLost:Connect(function() -- Line: 585  -  Edit
  02:42:48.354  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Progression  -  Edit
  02:42:48.354  CLASS: ModuleScript  -  Edit
  02:42:48.354  MATCHES: 7  -  Edit
  02:42:48.355  0022 | local u1 = require(REPLICATED_STORAGE.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:48.355  0098 |     ClaimAll.Button.Activated:Connect(function() -- Line: 117  -  Edit
  02:42:48.355  0290 |     u42.Destroying:Connect(function() -- Line: 250  -  Edit
  02:42:48.355  0429 |     u68.Button.Activated:Connect(function() -- Line: 370  -  Edit
  02:42:48.355  0760 |     u128.Activated:Connect(function() -- Line: 625  -  Edit
  02:42:48.355  0894 |         REPLICATED_STORAGE:GetAttributeChangedSignal("DateTime"):Connect(function() -- Line: 693  -  Edit
  02:42:48.355  1194 |     Main.Parent:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 910  -  Edit
  02:42:48.356  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Settings  -  Edit
  02:42:48.356  CLASS: ModuleScript  -  Edit
  02:42:48.356  MATCHES: 7  -  Edit
  02:42:48.356  0527 |     u73.Frame.Main.Slider.InputBegan:Connect(function(p74) -- Line: 310  -  Edit
  02:42:48.357  0539 |         local u77 = UserInputService.InputChanged:Connect(function(p76) -- Line: 321  -  Edit
  02:42:48.357  0545 |         u75 = UserInputService.InputEnded:Connect(function(p78) -- Line: 326  -  Edit
  02:42:48.357  0638 |         u93.Frame.Main.Slider.InputBegan:Connect(function(p94) -- Line: 310  -  Edit
  02:42:48.357  0650 |             local u97 = UserInputService.InputChanged:Connect(function(p96) -- Line: 321  -  Edit
  02:42:48.357  0656 |             u95 = UserInputService.InputEnded:Connect(function(p98) -- Line: 326  -  Edit
  02:42:48.357  0772 |     LOCAL_PLAYER:GetAttributeChangedSignal("GroupRank"):Connect(function() -- Line: 451  -  Edit
  02:42:48.360  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Shop  -  Edit
  02:42:48.360  CLASS: ModuleScript  -  Edit
  02:42:48.360  MATCHES: 1  -  Edit
  02:42:48.360  0663 |         SeasonExchange.Activated:Connect(function() -- Line: 510  -  Edit
  02:42:48.363  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Systems.VirtualGrid  -  Edit
  02:42:48.363  CLASS: ModuleScript  -  Edit
  02:42:48.363  MATCHES: 5  -  Edit
  02:42:48.363  0198 |     table.insert(u8, PropertyChangedSignal:Connect(v6.Refresh));  -  Edit
  02:42:48.363  0200 |     table.insert(u8, PropertyChangedSignal2:Connect(v6.Refresh));  -  Edit
  02:42:48.363  0202 |     table.insert(u8, PropertyChangedSignal3:Connect(v6.Refresh));  -  Edit
  02:42:48.363  0204 |     table.insert(u8, PropertyChangedSignal4:Connect(v6.Refresh));  -  Edit
  02:42:48.363  0208 |         table.insert(u8, PropertyChangedSignal5:Connect(v6.Refresh));  -  Edit
  02:42:48.366  
OBJECT: ReplicatedStorage.SharedModules.InviteClient  -  Edit
  02:42:48.366  CLASS: ModuleScript  -  Edit
  02:42:48.366  MATCHES: 4  -  Edit
  02:42:48.366  0010 | local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("INVITE_EVENT");  -  Edit
  02:42:48.366  0069 |         SocialService.GameInvitePromptClosed:Connect(function(p11, p12) -- Line: 40  -  Edit
  02:42:48.366  0083 |         LocalPlayer:GetAttributeChangedSignal("InviteCount"):Connect(Update);  -  Edit
  02:42:48.366  0084 |         u1:Connect(function(p13) -- Line: 48  -  Edit
  02:42:48.368  
OBJECT: ReplicatedStorage.SharedModules.ThirdWeaponVisual  -  Edit
  02:42:48.368  CLASS: ModuleScript  -  Edit
  02:42:48.368  MATCHES: 2  -  Edit
  02:42:48.368  0540 |     RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.368  0546 |     Players.PlayerRemoving:Connect(function(p93) -- Line: 424  -  Edit
  02:42:48.369  
OBJECT: ReplicatedStorage.SharedModules.HouseAdsClient  -  Edit
  02:42:48.369  CLASS: ModuleScript  -  Edit
  02:42:48.369  MATCHES: 2  -  Edit
  02:42:48.369  0009 | local u1 = BridgeNet2.ReferenceBridge(HouseAdsInfo.Bridge);  -  Edit
  02:42:48.369  0137 | u1:Connect(function(p20) -- Line: 114  -  Edit
  02:42:48.370  
OBJECT: ReplicatedStorage.SharedModules.HouseAdsMedia  -  Edit
  02:42:48.370  CLASS: ModuleScript  -  Edit
  02:42:48.370  MATCHES: 2  -  Edit
  02:42:48.370  0274 |             u2 = RunService.Heartbeat:Connect(Step);  -  Edit
  02:42:48.370  0329 |         table.insert(u27.Links, u23.Button.Activated:Connect(function() -- Line: 167  -  Edit
  02:42:48.371  
OBJECT: ReplicatedStorage.SharedModules.SpinWheelClient  -  Edit
  02:42:48.371  CLASS: ModuleScript  -  Edit
  02:42:48.371  MATCHES: 1  -  Edit
  02:42:48.371  0008 | local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:48.373  
OBJECT: ReplicatedStorage.SharedModules.Others.GuiFunctions  -  Edit
  02:42:48.373  CLASS: ModuleScript  -  Edit
  02:42:48.373  MATCHES: 3  -  Edit
  02:42:48.373  0347 |     u40 = RunService.Heartbeat:Connect(function(p41) -- Line: 299  -  Edit
  02:42:48.373  0517 |         u6 = RunService.RenderStepped:Connect(UpdateDrops);  -  Edit
  02:42:48.373  0894 |         u126 = LocalPlayer:GetAttributeChangedSignal(UiMode.ATTRIBUTE):Connect(function() -- Line: 766  -  Edit
  02:42:48.374  
OBJECT: ReplicatedStorage.SharedModules.Others.MusicModule  -  Edit
  02:42:48.374  CLASS: ModuleScript  -  Edit
  02:42:48.374  MATCHES: 1  -  Edit
  02:42:48.374  0087 | u4.MusicLoop = Music.Ended:Connect(function() -- Line: 155  -  Edit
  02:42:48.375  
OBJECT: ReplicatedStorage.SharedModules.Others.SettingsModule  -  Edit
  02:42:48.375  CLASS: ModuleScript  -  Edit
  02:42:48.375  MATCHES: 3  -  Edit
  02:42:48.375  0014 | BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:48.375  0015 | local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:42:48.375  0084 |         workspace.__Main.__World.DescendantAdded:Connect(function(p12) -- Line: 105  -  Edit
  02:42:48.376  
OBJECT: ReplicatedStorage.SharedModules.Others.Interactions  -  Edit
  02:42:48.376  CLASS: ModuleScript  -  Edit
  02:42:48.376  MATCHES: 9  -  Edit
  02:42:48.376  0017 | local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:48.376  0018 | local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:42:48.376  0044 |             }, true):GetMarkerReachedSignal("Hit"):Connect(function() -- Line: 55  -  Edit
  02:42:48.376  0177 |                 u17.Model.SpawnPrompt.Triggered:Connect(function() -- Line: 213  -  Edit
  02:42:48.377  0206 |             ProximityPrompt.Triggered:Connect(function() -- Line: 248  -  Edit
  02:42:48.377  0250 |             ProximityPrompt.Triggered:Connect(function() -- Line: 300  -  Edit
  02:42:48.377  0285 |                 ProximityPrompt.Triggered:Connect(function() -- Line: 340  -  Edit
  02:42:48.377  0329 |                 ProximityPrompt.Triggered:Connect(function() -- Line: 392  -  Edit
  02:42:48.377  0450 |     v25:GetMarkerReachedSignal("Hit"):Connect(function() -- Line: 502  -  Edit
  02:42:48.377  
OBJECT: ReplicatedStorage.SharedModules.Others.AnalyticsClient  -  Edit
  02:42:48.377  CLASS: ModuleScript  -  Edit
  02:42:48.377  MATCHES: 1  -  Edit
  02:42:48.377  0004 | local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("ANALYTICS_EVENT");  -  Edit
  02:42:48.382  
OBJECT: ReplicatedStorage.SharedModules.Others.UiLayers  -  Edit
  02:42:48.382  CLASS: ModuleScript  -  Edit
  02:42:48.382  MATCHES: 5  -  Edit
  02:42:48.382  0638 |     RemoteEvent.OnServerEvent:Connect(u11.Serve);  -  Edit
  02:42:48.382  0864 |     RemoteEvent.OnServerEvent:Connect(function(p110) -- Line: 673  -  Edit
  02:42:48.382  1165 |                     table.insert(u143, PropertyChangedSignal:Connect(Fit));  -  Edit
  02:42:48.382  1167 |                     table.insert(u143, PropertyChangedSignal2:Connect(Fit));  -  Edit
  02:42:48.382  1174 |         u141:GetPropertyChangedSignal("Parent"):Connect(Hook);  -  Edit
  02:42:48.386  
OBJECT: ReplicatedStorage.SharedModules.Others.GuiClassic  -  Edit
  02:42:48.386  CLASS: ModuleScript  -  Edit
  02:42:48.386  MATCHES: 13  -  Edit
  02:42:48.386  0129 |             p25:GetPropertyChangedSignal("Visible"):Connect(QueueTopbar);  -  Edit
  02:42:48.386  0136 |             child:GetPropertyChangedSignal("Visible"):Connect(QueueTopbar);  -  Edit
  02:42:48.386  0140 |     p24.ChildAdded:Connect(function(p26) -- Line: 148  -  Edit
  02:42:48.386  0144 |             p26:GetPropertyChangedSignal("Visible"):Connect(QueueTopbar);  -  Edit
  02:42:48.386  0152 |     p24.ChildRemoved:Connect(QueueTopbar);  -  Edit
  02:42:48.386  0398 |         u54.MouseEnter = p50.MouseEnter:Connect(function() -- Line: 330  -  Edit
  02:42:48.386  0402 |         u54.MouseLeave = p50.MouseLeave:Connect(function() -- Line: 333  -  Edit
  02:42:48.386  0406 |         u54.SelectionGained = p50.SelectionGained:Connect(function() -- Line: 336  -  Edit
  02:42:48.386  0410 |         u54.SelectionLost = p50.SelectionLost:Connect(function() -- Line: 339  -  Edit
  02:42:48.386  0414 |         u54.Destroying = p50.Destroying:Connect(function() -- Line: 342  -  Edit
  02:42:48.386  0610 |         u79.NumberChanged = u79.NumberValue.Changed:Connect(function() -- Line: 482  -  Edit
  02:42:48.386  1251 |                 u149.Activated = u150.Action.Activated:Connect(function() -- Line: 890  -  Edit
  02:42:48.386  1256 |                 u149.Destroying = v.Destroying:Connect(function() -- Line: 894  -  Edit
  02:42:48.387  
OBJECT: ReplicatedStorage.SharedModules.Others.AssetsByPlace  -  Edit
  02:42:48.387  CLASS: ModuleScript  -  Edit
  02:42:48.387  MATCHES: 2  -  Edit
  02:42:48.387  0303 |         RemoteEvent.OnServerEvent:Connect(OnFetch);  -  Edit
  02:42:48.388  0304 |         Players.PlayerRemoving:Connect(function(p32) -- Line: 248  -  Edit
  02:42:48.391  
OBJECT: ReplicatedStorage.SharedModules.Pets.PetClass  -  Edit
  02:42:48.391  CLASS: ModuleScript  -  Edit
  02:42:48.391  MATCHES: 2  -  Edit
  02:42:48.391  0564 |     u81.Connections = { Folder:GetAttributeChangedSignal("Target"):Connect(function() -- Line: 549  -  Edit
  02:42:48.391  0688 |     u88.UltConnection = u91:GetAttributeChangedSignal("InUlt"):Connect(function() -- Line: 634  -  Edit
  02:42:48.391  
OBJECT: ReplicatedStorage.SharedModules.Pets.PetBillboardClass  -  Edit
  02:42:48.391  CLASS: ModuleScript  -  Edit
  02:42:48.391  MATCHES: 3  -  Edit
  02:42:48.392  0091 |         u5 = RunService.Heartbeat:Connect(StepDriver);  -  Edit
  02:42:48.392  0208 |                 u5 = RunService.Heartbeat:Connect(StepDriver);  -  Edit
  02:42:48.392  0243 |             u5 = RunService.Heartbeat:Connect(StepDriver);  -  Edit
  02:42:48.397  
OBJECT: ReplicatedStorage.SharedModules.Pets.PetsController  -  Edit
  02:42:48.397  CLASS: ModuleScript  -  Edit
  02:42:48.397  MATCHES: 14  -  Edit
  02:42:48.397  0025 | local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:42:48.397  0559 |         table.insert(u102.FolderConnections, v103.ChildAdded:Connect(v104));  -  Edit
  02:42:48.397  0560 |         table.insert(u102.FolderConnections, v103.ChildRemoved:Connect(v104));  -  Edit
  02:42:48.397  1644 | UserInputService.InputBegan:Connect(function(p236, p237) -- Line: 1204  -  Edit
  02:42:48.397  1716 | UserInputService.InputEnded:Connect(function(p246, p247) -- Line: 1229  -  Edit
  02:42:48.397  2303 |     u30[u317] = { u317:GetAttributeChangedSignal("PetsArise"):Connect(v321), u317:GetAttributeChangedSignal("Loaded"):Connect(v321) };  -  Edit
  02:42:48.397  2306 | Players.PlayerAdded:Connect(WatchPlayer);  -  Edit
  02:42:48.397  2307 | Players.PlayerRemoving:Connect(function(p322) -- Line: 1624  -  Edit
  02:42:48.397  2322 | __Pets.ChildAdded:Connect(function(p323) -- Line: 1635  -  Edit
  02:42:48.397  2330 | __Pets.ChildRemoved:Connect(function(p325) -- Line: 1641  -  Edit
  02:42:48.397  2365 | RunService.Heartbeat:Connect(HandleTarget);  -  Edit
  02:42:48.398  2366 | Client.ChildAdded:Connect(SweepGui);  -  Edit
  02:42:48.398  2367 | RunService.PreRender:Connect(function() -- Line: 1668  -  Edit
  02:42:48.398  2371 | RunService.Heartbeat:Connect(RenderLoop);  -  Edit
  02:42:48.403  
OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyController  -  Edit
  02:42:48.403  CLASS: ModuleScript  -  Edit
  02:42:48.403  MATCHES: 6  -  Edit
  02:42:48.403  0022 | local v1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:42:48.403  1371 | EnemyLocal.Changed:Connect(function(p169, p170, p171) -- Line: 928  -  Edit
  02:42:48.403  2404 | CollectionService:GetInstanceAddedSignal("EnemyServer"):Connect(OnServerAdded);  -  Edit
  02:42:48.403  2405 | CollectionService:GetInstanceRemovedSignal("EnemyServer"):Connect(function(p285) -- Line: 602, Name: OnServerRemoved  -  Edit
  02:42:48.403  2558 | v1:Connect(OnEnemyEvent);  -  Edit
  02:42:48.403  2559 | RunService.Heartbeat:Connect(RenderLoop);  -  Edit
  02:42:48.407  
OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyClass  -  Edit
  02:42:48.407  CLASS: ModuleScript  -  Edit
  02:42:48.407  MATCHES: 1  -  Edit
  02:42:48.407  0391 |     u53.Connection = Server.AttributeChanged:Connect(function(p61) -- Line: 380  -  Edit
  02:42:48.409  
OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyLocal  -  Edit
  02:42:48.409  CLASS: ModuleScript  -  Edit
  02:42:48.409  MATCHES: 2  -  Edit
  02:42:48.409  0176 |         u35 = u33:GetAttributeChangedSignal("Arised"):Connect(function() -- Line: 148  -  Edit
  02:42:48.409  0188 |     local v39 = u6.Changed:Connect(function(p36, p37, p38) -- Line: 140  -  Edit
  02:42:48.411  
OBJECT: ReplicatedStorage.SharedModules.Mounts.FlyingModule  -  Edit
  02:42:48.411  CLASS: ModuleScript  -  Edit
  02:42:48.411  MATCHES: 5  -  Edit
  02:42:48.411  0117 |     u21.maid:GiveTask(Model:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 121  -  Edit
  02:42:48.411  0121 |     u21.maid:GiveTask(Model.AncestryChanged:Connect(function(p22, p23) -- Line: 124  -  Edit
  02:42:48.411  0127 |     u21.maid:GiveTask(u21.Humanoid.Died:Connect(function() -- Line: 129  -  Edit
  02:42:48.411  0131 |     u21.maid:GiveTask(u21.Humanoid.Seated:Connect(function(p24) -- Line: 132  -  Edit
  02:42:48.411  0137 |     u21.maid:GiveTask(RunService.Heartbeat:Connect(function(p25) -- Line: 137  -  Edit
  02:42:48.413  
OBJECT: ReplicatedStorage.SharedModules.Mounts.GroundModule  -  Edit
  02:42:48.413  CLASS: ModuleScript  -  Edit
  02:42:48.413  MATCHES: 5  -  Edit
  02:42:48.413  0128 |     u23.maid:GiveTask(Model:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 116  -  Edit
  02:42:48.413  0132 |     u23.maid:GiveTask(Model.AncestryChanged:Connect(function(p25, p26) -- Line: 119  -  Edit
  02:42:48.413  0138 |     u23.maid:GiveTask(Humanoid.Died:Connect(function() -- Line: 124  -  Edit
  02:42:48.413  0142 |     u23.maid:GiveTask(Humanoid.Seated:Connect(function(p27) -- Line: 127  -  Edit
  02:42:48.413  0148 |     u23.maid:GiveTask(RunService.Heartbeat:Connect(function(p28) -- Line: 132  -  Edit
  02:42:48.415  
OBJECT: ReplicatedStorage.SharedModules.Mounts.AquaticModule  -  Edit
  02:42:48.415  CLASS: ModuleScript  -  Edit
  02:42:48.415  MATCHES: 3  -  Edit
  02:42:48.415  0480 |     u95.Maid:GiveTask(u95.Seat:GetPropertyChangedSignal("Occupant"):Connect(function() -- Line: 342  -  Edit
  02:42:48.415  0484 |     u95.Maid:GiveTask(u95.Boat:GetAttributeChangedSignal("Destroying"):Connect(function() -- Line: 345  -  Edit
  02:42:48.415  0807 |     u130.maid:GiveTask(RunService.Heartbeat:Connect(function(p135) -- Line: 610  -  Edit
  02:42:48.425  
OBJECT: ReplicatedStorage.Effects.GenericEffects  -  Edit
  02:42:48.425  CLASS: ModuleScript  -  Edit
  02:42:48.425  MATCHES: 3  -  Edit
  02:42:48.425  0587 |         u53.CFrameChanged = u53.CFrameValue:GetAttributeChangedSignal("Value"):Connect(function() -- Line: 625  -  Edit
  02:42:48.425  0650 |                     u6[u55.Effect] = RunService.RenderStepped:Connect(function(p57) -- Line: 731  -  Edit
  02:42:48.425  0668 |                 local v60 = RunService.RenderStepped:Connect(function(p59) -- Line: 699  -  Edit
  02:42:48.429  
OBJECT: ReplicatedStorage.Effects.UtilityEffects  -  Edit
  02:42:48.429  CLASS: ModuleScript  -  Edit
  02:42:48.429  MATCHES: 5  -  Edit
  02:42:48.429  0134 |                     u34 = (v21 and RunService2.Stepped or RunService2.RenderStepped):Connect(function() -- Line: 155  -  Edit
  02:42:48.429  0566 |                 u126 = RunService.RenderStepped:Connect(function() -- Line: 584  -  Edit
  02:42:48.429  0654 |                 u144 = RunService.RenderStepped:Connect(function() -- Line: 676  -  Edit
  02:42:48.429  0874 |     u169.Destroyin = u169.PlacePart.Destroying:Connect(function() -- Line: 872  -  Edit
  02:42:48.429  0966 |     u169.UpdateVisual = RunService.RenderStepped:Connect(function(p185) -- Line: 981  -  Edit
  02:42:48.430  
OBJECT: ReplicatedStorage.Effects.Bezier  -  Edit
  02:42:48.430  CLASS: ModuleScript  -  Edit
  02:42:48.430  MATCHES: 6  -  Edit
  02:42:48.430  0052 |         local u15 = p11.Changed:Connect(function(p14) -- Line: 84  -  Edit
  02:42:48.430  0058 |         local v18 = p11.AncestryChanged:Connect(function(p16, p17) -- Line: 91  -  Edit
  02:42:48.430  0338 |         u60.Changed:Connect(function(p62) -- Line: 493  -  Edit
  02:42:48.430  0342 |                     u61 = NumberValue.Changed:Connect(function(p63) -- Line: 497  -  Edit
  02:42:48.430  0396 |         u69.Changed:Connect(function(p71) -- Line: 554  -  Edit
  02:42:48.430  0400 |                     u70 = NumberValue.Changed:Connect(function(p72) -- Line: 558  -  Edit
  02:42:48.433  
OBJECT: ReplicatedStorage.Effects.HallPower  -  Edit
  02:42:48.433  CLASS: ModuleScript  -  Edit
  02:42:48.433  MATCHES: 3  -  Edit
  02:42:48.433  0212 |         u33 = RunService.RenderStepped:Connect(function(p34) -- Line: 279  -  Edit
  02:42:48.433  0283 |     u44 = RunService.RenderStepped:Connect(function(p45) -- Line: 279  -  Edit
  02:42:48.433  0353 |     u56 = RunService.RenderStepped:Connect(function(p57) -- Line: 279  -  Edit
  02:42:48.434  
OBJECT: ReplicatedStorage.Effects.UltAssets  -  Edit
  02:42:48.434  CLASS: ModuleScript  -  Edit
  02:42:48.434  MATCHES: 1  -  Edit
  02:42:48.434  0008 | local u1 = BridgeNet2.ReferenceBridge("ASSET_EVENT");  -  Edit
  02:42:48.440  
OBJECT: ReplicatedStorage.Effects.ArchitectAura  -  Edit
  02:42:48.440  CLASS: ModuleScript  -  Edit
  02:42:48.440  MATCHES: 5  -  Edit
  02:42:48.440  1324 |     u169:GetAttributeChangedSignal("ArchitectAura"):Connect(function() -- Line: 425  -  Edit
  02:42:48.440  1328 |     u169.AncestryChanged:Connect(function(p170, p171) -- Line: 428  -  Edit
  02:42:48.440  1392 |     Players.PlayerAdded:Connect(function(p178) -- Line: 475, Name: onPlayer  -  Edit
  02:42:48.440  1394 |         p178.CharacterAdded:Connect(Track);  -  Edit
  02:42:48.440  1402 |         v.CharacterAdded:Connect(Track);  -  Edit
  02:42:48.445  
OBJECT: ReplicatedStorage.Effects.TelegraphFX  -  Edit
  02:42:48.445  CLASS: ModuleScript  -  Edit
  02:42:48.445  MATCHES: 1  -  Edit
  02:42:48.445  2133 |         u8 = RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.448  
OBJECT: ReplicatedStorage.Effects.BoatWake  -  Edit
  02:42:48.448  CLASS: ModuleScript  -  Edit
  02:42:48.448  MATCHES: 6  -  Edit
  02:42:48.448  0920 |                     table.insert(Connections, PropertyChangedSignal:Connect(function() -- Line: 472  -  Edit
  02:42:48.448  0976 |     table.insert(v182.Connections, u181.Destroying:Connect(function() -- Line: 514  -  Edit
  02:42:48.449  1174 |         u206 = u205:GetAttributeChangedSignal("BoatType"):Connect(function() -- Line: 691  -  Edit
  02:42:48.449  1189 |     __Mounts.ChildAdded:Connect(Watch);  -  Edit
  02:42:48.449  1190 |     __Mounts.ChildRemoved:Connect(u7.Detach);  -  Edit
  02:42:48.449  1191 |     RunService.Heartbeat:Connect(function(p207) -- Line: 705  -  Edit
  02:42:48.453  
OBJECT: ReplicatedStorage.Effects.ApexAura  -  Edit
  02:42:48.453  CLASS: ModuleScript  -  Edit
  02:42:48.453  MATCHES: 9  -  Edit
  02:42:48.453  0432 |     RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.453  0473 |         RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.453  0506 |     u73:GetAttributeChangedSignal("ApexRing"):Connect(function() -- Line: 403  -  Edit
  02:42:48.453  0510 |     u73:GetAttributeChangedSignal("ApexTitle"):Connect(function() -- Line: 406  -  Edit
  02:42:48.453  0514 |     u73.AncestryChanged:Connect(function(p74, p75) -- Line: 409  -  Edit
  02:42:48.453  0634 |         RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.453  0645 |     Players.PlayerAdded:Connect(function(p92) -- Line: 488, Name: onPlayer  -  Edit
  02:42:48.453  0647 |         p92.CharacterAdded:Connect(Track);  -  Edit
  02:42:48.453  0655 |         v.CharacterAdded:Connect(Track);  -  Edit
  02:42:48.459  
OBJECT: ReplicatedStorage.Effects.VeteranAura  -  Edit
  02:42:48.459  CLASS: ModuleScript  -  Edit
  02:42:48.459  MATCHES: 9  -  Edit
  02:42:48.459  0660 |     RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.459  0710 |         RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.459  0783 |     u123:GetAttributeChangedSignal(TIER_ATTRIBUTE):Connect(function() -- Line: 505  -  Edit
  02:42:48.459  0787 |     u123:GetAttributeChangedSignal(CREATOR_ATTRIBUTE):Connect(function() -- Line: 508  -  Edit
  02:42:48.459  0791 |     u123.AncestryChanged:Connect(function(p124, p125) -- Line: 511  -  Edit
  02:42:48.459  0916 |         RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.459  0927 |     Players.PlayerAdded:Connect(function(p142) -- Line: 572, Name: onPlayer  -  Edit
  02:42:48.459  0929 |         p142.CharacterAdded:Connect(Track);  -  Edit
  02:42:48.459  0937 |         v.CharacterAdded:Connect(Track);  -  Edit
  02:42:48.462  
OBJECT: ReplicatedStorage.Effects.RankAura  -  Edit
  02:42:48.462  CLASS: ModuleScript  -  Edit
  02:42:48.462  MATCHES: 8  -  Edit
  02:42:48.462  0772 |     RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.462  0810 |         RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.462  0866 |         u135:GetAttributeChangedSignal(v):Connect(function() -- Line: 570  -  Edit
  02:42:48.462  0911 |     u135.CharacterAdded:Connect(function(u142) -- Line: 574, Name: onCharacter  -  Edit
  02:42:48.462  0913 |         u142.AncestryChanged:Connect(function(p143, p144) -- Line: 575  -  Edit
  02:42:48.462  0932 |         Character.AncestryChanged:Connect(function(p147, p148) -- Line: 575  -  Edit
  02:42:48.462  1088 |         RunService.RenderStepped:Connect(Step);  -  Edit
  02:42:48.462  1099 |     Players.PlayerAdded:Connect(Track);  -  Edit
  02:42:48.463  
OBJECT: ReplicatedStorage.Effects.Ults.Freeza  -  Edit
  02:42:48.463  CLASS: ModuleScript  -  Edit
  02:42:48.463  MATCHES: 3  -  Edit
  02:42:48.463  0037 |     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 43  -  Edit
  02:42:48.463  0058 |     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 71  -  Edit
  02:42:48.463  0101 |     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 121  -  Edit
  02:42:48.470  
OBJECT: ReplicatedStorage.Effects.Ults.Jolyne  -  Edit
  02:42:48.470  CLASS: ModuleScript  -  Edit
  02:42:48.470  MATCHES: 1  -  Edit
  02:42:48.470  0063 |     u12 = v13.Completed:Connect(function() -- Line: 79  -  Edit
  02:42:48.471  
OBJECT: ReplicatedStorage.Effects.Ults.Josuke  -  Edit
  02:42:48.471  CLASS: ModuleScript  -  Edit
  02:42:48.471  MATCHES: 1  -  Edit
  02:42:48.471  0063 |     u12 = v13.Completed:Connect(function() -- Line: 78  -  Edit
  02:42:48.471  
OBJECT: ReplicatedStorage.Effects.Ults.Jotaro  -  Edit
  02:42:48.471  CLASS: ModuleScript  -  Edit
  02:42:48.471  MATCHES: 1  -  Edit
  02:42:48.472  0063 |     u12 = v13.Completed:Connect(function() -- Line: 80  -  Edit
  02:42:48.473  
OBJECT: ReplicatedStorage.Effects.Ults.Pucci  -  Edit
  02:42:48.473  CLASS: ModuleScript  -  Edit
  02:42:48.473  MATCHES: 1  -  Edit
  02:42:48.473  0063 |     u12 = v13.Completed:Connect(function() -- Line: 78  -  Edit
  02:42:48.474  
OBJECT: ReplicatedStorage.Effects.Ults.Diavolo  -  Edit
  02:42:48.474  CLASS: ModuleScript  -  Edit
  02:42:48.474  MATCHES: 1  -  Edit
  02:42:48.474  0063 |     u12 = v13.Completed:Connect(function() -- Line: 79  -  Edit
  02:42:48.475  
OBJECT: ReplicatedStorage.Effects.Ults.Naruto  -  Edit
  02:42:48.475  CLASS: ModuleScript  -  Edit
  02:42:48.475  MATCHES: 1  -  Edit
  02:42:48.475  0072 |     u12 = RunService.Heartbeat:Connect(function(p13) -- Line: 80  -  Edit
  02:42:48.476  
OBJECT: ReplicatedStorage.Effects.Ults.AntQueen  -  Edit
  02:42:48.476  CLASS: ModuleScript  -  Edit
  02:42:48.476  MATCHES: 1  -  Edit
  02:42:48.476  0050 |     u9 = RunService.RenderStepped:Connect(function(p12) -- Line: 54  -  Edit
  02:42:48.477  
OBJECT: ReplicatedStorage.Effects.Ults.Beru  -  Edit
  02:42:48.477  CLASS: ModuleScript  -  Edit
  02:42:48.477  MATCHES: 2  -  Edit
  02:42:48.477  0050 |         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:42:48.477  0137 |     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:42:48.478  
OBJECT: ReplicatedStorage.Effects.Ults.Denji  -  Edit
  02:42:48.478  CLASS: ModuleScript  -  Edit
  02:42:48.478  MATCHES: 1  -  Edit
  02:42:48.478  0094 |         u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:42:48.479  
OBJECT: ReplicatedStorage.Effects.Ults.Tornado  -  Edit
  02:42:48.479  CLASS: ModuleScript  -  Edit
  02:42:48.479  MATCHES: 1  -  Edit
  02:42:48.479  0058 |         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:42:48.481  
OBJECT: ReplicatedStorage.Effects.Ults.Aira  -  Edit
  02:42:48.481  CLASS: ModuleScript  -  Edit
  02:42:48.481  MATCHES: 1  -  Edit
  02:42:48.481  0090 |             u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:42:48.483  
OBJECT: ReplicatedStorage.Effects.Ults.Asta  -  Edit
  02:42:48.483  CLASS: ModuleScript  -  Edit
  02:42:48.483  MATCHES: 1  -  Edit
  02:42:48.483  0054 |         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:42:48.484  
OBJECT: ReplicatedStorage.Effects.Ults.Goto  -  Edit
  02:42:48.484  CLASS: ModuleScript  -  Edit
  02:42:48.484  MATCHES: 1  -  Edit
  02:42:48.484  0087 |     u7 = RunService.RenderStepped:Connect(function(p12) -- Line: 87  -  Edit
  02:42:48.485  
OBJECT: ReplicatedStorage.Effects.Ults.Shion  -  Edit
  02:42:48.485  CLASS: ModuleScript  -  Edit
  02:42:48.485  MATCHES: 1  -  Edit
  02:42:48.485  0049 |     local u12 = RunService.RenderStepped:Connect(function(p11) -- Line: 61  -  Edit
  02:42:48.486  
OBJECT: ReplicatedStorage.Effects.Ults.Benimaru  -  Edit
  02:42:48.486  CLASS: ModuleScript  -  Edit
  02:42:48.486  MATCHES: 2  -  Edit
  02:42:48.486  0031 |     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:42:48.486  0052 |     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:42:48.488  
OBJECT: ReplicatedStorage.Effects.Ults.SummerBeru  -  Edit
  02:42:48.488  CLASS: ModuleScript  -  Edit
  02:42:48.488  MATCHES: 2  -  Edit
  02:42:48.488  0050 |         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:42:48.488  0137 |     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:42:48.493  
OBJECT: ReplicatedStorage.Effects.Ults.Mikasa  -  Edit
  02:42:48.493  CLASS: ModuleScript  -  Edit
  02:42:48.493  MATCHES: 1  -  Edit
  02:42:48.493  0054 |                 v8.Completed:Connect(function() -- Line: 60  -  Edit
  02:42:48.494  
OBJECT: ReplicatedStorage.Effects.Ults.ABeast  -  Edit
  02:42:48.494  CLASS: ModuleScript  -  Edit
  02:42:48.494  MATCHES: 1  -  Edit
  02:42:48.494  0075 |     local v12 = NumberValue.Changed:Connect(function(p10) -- Line: 82  -  Edit
  02:42:48.494  
OBJECT: ReplicatedStorage.Effects.Ults.Stark  -  Edit
  02:42:48.494  CLASS: ModuleScript  -  Edit
  02:42:48.494  MATCHES: 1  -  Edit
  02:42:48.494  0054 |         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:42:48.495  
OBJECT: ReplicatedStorage.Effects.Ults.Ubel  -  Edit
  02:42:48.495  CLASS: ModuleScript  -  Edit
  02:42:48.495  MATCHES: 1  -  Edit
  02:42:48.495  0049 |     u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 55  -  Edit
  02:42:48.495  
OBJECT: ReplicatedStorage.Effects.Ults.Himmel  -  Edit
  02:42:48.495  CLASS: ModuleScript  -  Edit
  02:42:48.495  MATCHES: 1  -  Edit
  02:42:48.495  0046 |     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:42:48.497  
OBJECT: ReplicatedStorage.Effects.Ults.StoneStark  -  Edit
  02:42:48.497  CLASS: ModuleScript  -  Edit
  02:42:48.497  MATCHES: 1  -  Edit
  02:42:48.497  0054 |         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:42:48.497  
OBJECT: ReplicatedStorage.Effects.Ults.Raphtalia  -  Edit
  02:42:48.497  CLASS: ModuleScript  -  Edit
  02:42:48.497  MATCHES: 2  -  Edit
  02:42:48.497  0054 |         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:42:48.497  0094 |         u14 = RunService.RenderStepped:Connect(function(p15) -- Line: 98  -  Edit
  02:42:48.499  
OBJECT: ReplicatedStorage.Effects.Ults.Arima  -  Edit
  02:42:48.499  CLASS: ModuleScript  -  Edit
  02:42:48.499  MATCHES: 2  -  Edit
  02:42:48.500  0031 |     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:42:48.500  0052 |     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:42:48.500  
OBJECT: ReplicatedStorage.Effects.Ults.Beerus  -  Edit
  02:42:48.500  CLASS: ModuleScript  -  Edit
  02:42:48.500  MATCHES: 3  -  Edit
  02:42:48.500  0041 |     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:42:48.500  0062 |     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:42:48.500  0105 |     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:42:48.501  
OBJECT: ReplicatedStorage.Effects.Ults.Amon  -  Edit
  02:42:48.501  CLASS: ModuleScript  -  Edit
  02:42:48.501  MATCHES: 1  -  Edit
  02:42:48.501  0046 |     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:42:48.502  
OBJECT: ReplicatedStorage.Effects.Ults.Delta  -  Edit
  02:42:48.502  CLASS: ModuleScript  -  Edit
  02:42:48.502  MATCHES: 2  -  Edit
  02:42:48.502  0046 |     v11:GetMarkerReachedSignal("Punch"):Connect(function() -- Line: 50  -  Edit
  02:42:48.502  0050 |     v11:GetMarkerReachedSignal("Kick"):Connect(function() -- Line: 53  -  Edit
  02:42:48.503  
OBJECT: ReplicatedStorage.Effects.Ults.HLGunhee  -  Edit
  02:42:48.503  CLASS: ModuleScript  -  Edit
  02:42:48.503  MATCHES: 2  -  Edit
  02:42:48.503  0058 |     u17 = RunService.RenderStepped:Connect(function(p18) -- Line: 66  -  Edit
  02:42:48.503  0138 |     u9 = RunService.RenderStepped:Connect(function(p26) -- Line: 143  -  Edit
  02:42:48.504  
OBJECT: ReplicatedStorage.Effects.Ults.HLIgris  -  Edit
  02:42:48.504  CLASS: ModuleScript  -  Edit
  02:42:48.504  MATCHES: 1  -  Edit
  02:42:48.504  0052 |     u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 58  -  Edit
  02:42:48.504  
OBJECT: ReplicatedStorage.Effects.Ults.HLAndre  -  Edit
  02:42:48.504  CLASS: ModuleScript  -  Edit
  02:42:48.504  MATCHES: 1  -  Edit
  02:42:48.504  0076 |     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 71  -  Edit
  02:42:48.504  
OBJECT: ReplicatedStorage.Effects.Ults.Kei  -  Edit
  02:42:48.504  CLASS: ModuleScript  -  Edit
  02:42:48.504  MATCHES: 1  -  Edit
  02:42:48.504  0058 |         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:42:48.507  
OBJECT: ReplicatedStorage.Effects.Ults.Gowther  -  Edit
  02:42:48.507  CLASS: ModuleScript  -  Edit
  02:42:48.507  MATCHES: 1  -  Edit
  02:42:48.507  0059 |             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:42:48.508  
OBJECT: ReplicatedStorage.Effects.Ults.Klein  -  Edit
  02:42:48.508  CLASS: ModuleScript  -  Edit
  02:42:48.508  MATCHES: 1  -  Edit
  02:42:48.508  0046 |     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:42:48.509  
OBJECT: ReplicatedStorage.Effects.Ults.Yuuki  -  Edit
  02:42:48.509  CLASS: ModuleScript  -  Edit
  02:42:48.509  MATCHES: 1  -  Edit
  02:42:48.510  0054 |         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:42:48.514  
OBJECT: ReplicatedStorage.Effects.Ults.Querah  -  Edit
  02:42:48.514  CLASS: ModuleScript  -  Edit
  02:42:48.514  MATCHES: 1  -  Edit
  02:42:48.514  0055 |             u10 = RunService.RenderStepped:Connect(function(p13) -- Line: 65  -  Edit
  02:42:48.514  
OBJECT: ReplicatedStorage.Effects.Ults.Ram  -  Edit
  02:42:48.514  CLASS: ModuleScript  -  Edit
  02:42:48.514  MATCHES: 1  -  Edit
  02:42:48.515  0054 |         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:42:48.515  
OBJECT: ReplicatedStorage.Effects.Ults.Rem  -  Edit
  02:42:48.515  CLASS: ModuleScript  -  Edit
  02:42:48.515  MATCHES: 1  -  Edit
  02:42:48.515  0094 |         u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:42:48.516  
OBJECT: ReplicatedStorage.Effects.Ults.Beatriz  -  Edit
  02:42:48.516  CLASS: ModuleScript  -  Edit
  02:42:48.516  MATCHES: 1  -  Edit
  02:42:48.516  0059 |             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:42:48.516  
OBJECT: ReplicatedStorage.Effects.Ults.Reinhard  -  Edit
  02:42:48.516  CLASS: ModuleScript  -  Edit
  02:42:48.516  MATCHES: 1  -  Edit
  02:42:48.516  0054 |         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 60  -  Edit
  02:42:48.516  
OBJECT: ReplicatedStorage.Effects.Ults.Echidna  -  Edit
  02:42:48.516  CLASS: ModuleScript  -  Edit
  02:42:48.516  MATCHES: 1  -  Edit
  02:42:48.516  0059 |             local v13 = NumberValue.Changed:Connect(function(p11) -- Line: 62  -  Edit
  02:42:48.521  
OBJECT: ReplicatedStorage.Effects.Ults.Beerus_Frozen  -  Edit
  02:42:48.521  CLASS: ModuleScript  -  Edit
  02:42:48.521  MATCHES: 3  -  Edit
  02:42:48.521  0041 |     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:42:48.521  0062 |     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:42:48.521  0105 |     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:42:48.522  
OBJECT: ReplicatedStorage.Effects.Ults.Jotaro_Frozen  -  Edit
  02:42:48.522  CLASS: ModuleScript  -  Edit
  02:42:48.522  MATCHES: 1  -  Edit
  02:42:48.522  0063 |     u12 = v13.Completed:Connect(function() -- Line: 80  -  Edit
  02:42:48.525  
OBJECT: ReplicatedStorage.Effects.Ults.Mirajane  -  Edit
  02:42:48.525  CLASS: ModuleScript  -  Edit
  02:42:48.525  MATCHES: 1  -  Edit
  02:42:48.525  0090 |             u20 = RunService.Stepped:Connect(function(p21, p22) -- Line: 107  -  Edit
  02:42:48.526  
OBJECT: ReplicatedStorage.Effects.Ults.XBeru  -  Edit
  02:42:48.526  CLASS: ModuleScript  -  Edit
  02:42:48.526  MATCHES: 2  -  Edit
  02:42:48.526  0050 |         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:42:48.526  0137 |     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:42:48.528  
OBJECT: ReplicatedStorage.Effects.Ults.Iskandar  -  Edit
  02:42:48.528  CLASS: ModuleScript  -  Edit
  02:42:48.528  MATCHES: 1  -  Edit
  02:42:48.528  0046 |     u6 = RunService.RenderStepped:Connect(function(p7) -- Line: 51  -  Edit
  02:42:48.528  
OBJECT: ReplicatedStorage.Effects.Ults.Rin  -  Edit
  02:42:48.529  CLASS: ModuleScript  -  Edit
  02:42:48.529  MATCHES: 2  -  Edit
  02:42:48.529  0031 |     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:42:48.529  0052 |     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:42:48.530  
OBJECT: ReplicatedStorage.Effects.Ults.Iris  -  Edit
  02:42:48.530  CLASS: ModuleScript  -  Edit
  02:42:48.530  MATCHES: 2  -  Edit
  02:42:48.530  0031 |     u9 = RunService.RenderStepped:Connect(function(p11) -- Line: 38  -  Edit
  02:42:48.530  0052 |     u9 = RunService.RenderStepped:Connect(function(p14) -- Line: 66  -  Edit
  02:42:48.531  
OBJECT: ReplicatedStorage.Effects.Ults.GGBeru  -  Edit
  02:42:48.531  CLASS: ModuleScript  -  Edit
  02:42:48.531  MATCHES: 2  -  Edit
  02:42:48.531  0050 |         u8 = RunService.RenderStepped:Connect(function(p10) -- Line: 58  -  Edit
  02:42:48.531  0137 |     u12 = RunService.RenderStepped:Connect(function(p17) -- Line: 141  -  Edit
  02:42:48.694  
OBJECT: ReplicatedStorage.Effects.Ults.Divine_Beerus  -  Edit
  02:42:48.694  CLASS: ModuleScript  -  Edit
  02:42:48.694  MATCHES: 3  -  Edit
  02:42:48.694  0041 |     u10 = RunService.RenderStepped:Connect(function(p12) -- Line: 46  -  Edit
  02:42:48.694  0062 |     u10 = RunService.RenderStepped:Connect(function(p15) -- Line: 74  -  Edit
  02:42:48.694  0105 |     u20 = RunService.RenderStepped:Connect(function(p23) -- Line: 124  -  Edit
  02:42:48.839  
OBJECT: ReplicatedStorage.Effects.Cutscenes.BeruSpawn  -  Edit
  02:42:48.839  CLASS: ModuleScript  -  Edit
  02:42:48.839  MATCHES: 1  -  Edit
  02:42:48.839  0048 |     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 55  -  Edit
  02:42:48.839  
OBJECT: ReplicatedStorage.Effects.Cutscenes.QueenDeath  -  Edit
  02:42:48.839  CLASS: ModuleScript  -  Edit
  02:42:48.839  MATCHES: 1  -  Edit
  02:42:48.839  0048 |     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 53  -  Edit
  02:42:48.840  
OBJECT: ReplicatedStorage.Effects.Cutscenes.Arise  -  Edit
  02:42:48.840  CLASS: ModuleScript  -  Edit
  02:42:48.841  MATCHES: 1  -  Edit
  02:42:48.841  0301 |     local u40 = RunService.Heartbeat:Connect(function(p37) -- Line: 283  -  Edit
  02:42:48.841  
OBJECT: ReplicatedStorage.Effects.Cutscenes.BossRoom  -  Edit
  02:42:48.841  CLASS: ModuleScript  -  Edit
  02:42:48.841  MATCHES: 1  -  Edit
  02:42:48.841  0164 |     local u18 = RunService.Heartbeat:Connect(function(p17) -- Line: 202  -  Edit
  02:42:48.842  
OBJECT: ReplicatedStorage.Effects.Cutscenes.SnowSpawn  -  Edit
  02:42:48.842  CLASS: ModuleScript  -  Edit
  02:42:48.842  MATCHES: 3  -  Edit
  02:42:48.842  0106 |             u13 = RunService2.RenderStepped:Connect(function(p14: number) -- Line: 95  -  Edit
  02:42:48.842  0144 |         u17 = RunService2.RenderStepped:Connect(function(p18: number) -- Line: 124  -  Edit
  02:42:48.842  0226 |     local v30 = RunService.Heartbeat:Connect(function(p29) -- Line: 213  -  Edit
  02:42:48.842  
OBJECT: ReplicatedStorage.Effects.Cutscenes.UpgradePet  -  Edit
  02:42:48.842  CLASS: ModuleScript  -  Edit
  02:42:48.842  MATCHES: 3  -  Edit
  02:42:48.842  0107 |             u13 = RunService2.RenderStepped:Connect(function(p14: number) -- Line: 96  -  Edit
  02:42:48.842  0145 |         u17 = RunService2.RenderStepped:Connect(function(p18: number) -- Line: 125  -  Edit
  02:42:48.842  0264 |     local v33 = RunService.Heartbeat:Connect(function(p32) -- Line: 252  -  Edit
  02:42:48.843  
OBJECT: ReplicatedStorage.Effects.Cutscenes.GateEnter  -  Edit
  02:42:48.843  CLASS: ModuleScript  -  Edit
  02:42:48.843  MATCHES: 3  -  Edit
  02:42:48.843  0106 |             u15 = RunService2.RenderStepped:Connect(function(p16: number) -- Line: 95  -  Edit
  02:42:48.843  0144 |         u19 = RunService2.RenderStepped:Connect(function(p20: number) -- Line: 124  -  Edit
  02:42:48.843  0271 |     local v36 = RunService.Heartbeat:Connect(function(p35) -- Line: 280  -  Edit
  02:42:48.843  
OBJECT: ReplicatedStorage.Effects.Cutscenes.QueenDeath2  -  Edit
  02:42:48.844  CLASS: ModuleScript  -  Edit
  02:42:48.844  MATCHES: 1  -  Edit
  02:42:48.844  0049 |     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 54  -  Edit
  02:42:48.844  
OBJECT: ReplicatedStorage.Effects.Cutscenes.BeruSpawn2  -  Edit
  02:42:48.844  CLASS: ModuleScript  -  Edit
  02:42:48.844  MATCHES: 1  -  Edit
  02:42:48.844  0047 |     local v6 = RunService.Heartbeat:Connect(function(p5) -- Line: 55  -  Edit
  02:42:48.845  
OBJECT: ReplicatedStorage.Effects.Cutscenes.Arise2  -  Edit
  02:42:48.845  CLASS: ModuleScript  -  Edit
  02:42:48.845  MATCHES: 1  -  Edit
  02:42:48.845  0178 |     local u18 = RunService.Heartbeat:Connect(function(p17) -- Line: 223  -  Edit
  02:42:48.845  
OBJECT: ReplicatedStorage.Effects.Cutscenes.StatueAwaken  -  Edit
  02:42:48.845  CLASS: ModuleScript  -  Edit
  02:42:48.845  MATCHES: 1  -  Edit
  02:42:48.845  0054 |     local v12 = RunService.RenderStepped:Connect(function() -- Line: 68  -  Edit
  02:42:48.850  
OBJECT: ReplicatedStorage.Effects.Arts.AxeRift  -  Edit
  02:42:48.850  CLASS: ModuleScript  -  Edit
  02:42:48.850  MATCHES: 1  -  Edit
  02:42:48.850  0046 |         u7 = RunService.RenderStepped:Connect(function(p8) -- Line: 55  -  Edit
  02:42:48.851  
OBJECT: ReplicatedStorage.Effects.Arts.AstaBlackCrimson  -  Edit
  02:42:48.851  CLASS: ModuleScript  -  Edit
  02:42:48.851  MATCHES: 1  -  Edit
  02:42:48.851  0049 |         u9 = RunService.RenderStepped:Connect(function(p10) -- Line: 61  -  Edit
  02:42:48.852  
OBJECT: ReplicatedStorage.Effects.Arts.TornadoEarthWrath  -  Edit
  02:42:48.853  CLASS: ModuleScript  -  Edit
  02:42:48.853  MATCHES: 1  -  Edit
  02:42:48.853  0058 |         v8.Completed:Connect(function() -- Line: 59  -  Edit
  02:42:48.899  
OBJECT: ReplicatedStorage.Effects.TalentFX.Sword  -  Edit
  02:42:48.899  CLASS: ModuleScript  -  Edit
  02:42:48.899  MATCHES: 1  -  Edit
  02:42:48.899  2239 | RunService.Heartbeat:Connect(function() -- Line: 996  -  Edit
  02:42:48.912  
OBJECT: ReplicatedStorage.Effects.TalentFX.Utility  -  Edit
  02:42:48.912  CLASS: ModuleScript  -  Edit
  02:42:48.913  MATCHES: 2  -  Edit
  02:42:48.913  2903 |     u193 = RunService.RenderStepped:Connect(function(p277) -- Line: 1109  -  Edit
  02:42:48.913  3048 |         u193 = RunService.RenderStepped:Connect(function(p291) -- Line: 1109  -  Edit
  02:42:48.926  
OBJECT: ReplicatedStorage.Effects.TalentFX.Tree  -  Edit
  02:42:48.926  CLASS: ModuleScript  -  Edit
  02:42:48.926  MATCHES: 1  -  Edit
  02:42:48.926  6051 | local u1254 = RunService.PreRender:Connect(function(p1253) -- Line: 2030  -  Edit
  02:42:48.928  
OBJECT: ReplicatedStorage.__OthersModules.FastCastRedux.ActiveCast  -  Edit
  02:42:48.928  CLASS: ModuleScript  -  Edit
  02:42:48.928  MATCHES: 1  -  Edit
  02:42:48.928  0504 |     u70.StateInfo.UpdateConnection = v73:Connect(function(p74) -- Line: 535  -  Edit
  02:42:48.931  
OBJECT: ReplicatedStorage.__OthersModules.Signal  -  Edit
  02:42:48.931  CLASS: ModuleScript  -  Edit
  02:42:48.931  MATCHES: 2  -  Edit
  02:42:48.931  0077 |     u15._proxyHandler = p12:Connect(function(...) -- Line: 177  -  Edit
  02:42:48.931  0126 |     u25 = p23:Connect(function(...) -- Line: 253  -  Edit
  02:42:48.932  
OBJECT: ReplicatedStorage.__OthersModules.Janitor  -  Edit
  02:42:48.932  CLASS: ModuleScript  -  Edit
  02:42:48.932  MATCHES: 1  -  Edit
  02:42:48.932  0357 |     return u58:Add(p59.Destroying:Connect(function() -- Line: 742  -  Edit
  02:42:48.932  
OBJECT: ReplicatedStorage.__OthersModules.LightningBolt  -  Edit
  02:42:48.933  CLASS: ModuleScript  -  Edit
  02:42:48.933  MATCHES: 1  -  Edit
  02:42:48.933  0120 | game:GetService("RunService").Heartbeat:Connect(function() -- Line: 130  -  Edit
  02:42:48.933  
OBJECT: ReplicatedStorage.__OthersModules.LightningBolt.LightningSparks  -  Edit
  02:42:48.933  CLASS: ModuleScript  -  Edit
  02:42:48.933  MATCHES: 1  -  Edit
  02:42:48.933  0049 | game:GetService("RunService").Heartbeat:Connect(function() -- Line: 50  -  Edit
  02:42:48.933  
OBJECT: ReplicatedStorage.__OthersModules.LightningBolt.LightningExplosion  -  Edit
  02:42:48.933  CLASS: ModuleScript  -  Edit
  02:42:48.933  MATCHES: 1  -  Edit
  02:42:48.934  0134 | game:GetService("RunService").Heartbeat:Connect(function() -- Line: 133  -  Edit
  02:42:48.973  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon  -  Edit
  02:42:48.973  CLASS: ModuleScript  -  Edit
  02:42:48.973  MATCHES: 23  -  Edit
  02:42:48.973  0239 |     Instance.MouseButton1Click:Connect(function() -- Line: 296  -  Edit
  02:42:48.973  0263 |     Instance.TouchTap:Connect(function() -- Line: 301  -  Edit
  02:42:48.973  0287 |     v15:add(UserInputService.InputBegan:Connect(function(p23, p24) -- Line: 314  -  Edit
  02:42:48.973  0327 |     u14.joinedParent:Connect(function() -- Line: 344  -  Edit
  02:42:48.973  0339 |     Instance.MouseEnter:Connect(function() -- Line: 349  -  Edit
  02:42:48.973  0355 |     v15:add(UserInputService.TouchEnded:Connect(viewingEnded));  -  Edit
  02:42:48.973  0356 |     Instance.MouseLeave:Connect(viewingEnded);  -  Edit
  02:42:48.973  0357 |     Instance.SelectionGained:Connect(function(p28) -- Line: 326, Name: viewingStarted  -  Edit
  02:42:48.973  0370 |     Instance.SelectionLost:Connect(viewingEnded);  -  Edit
  02:42:48.973  0371 |     Instance.MouseButton1Down:Connect(function() -- Line: 358  -  Edit
  02:42:48.973  0390 |     Instance.MouseButton1Up:Connect(function() -- Line: 369  -  Edit
  02:42:48.973  0395 |     u14.viewingStarted:Connect(function() -- Line: 375  -  Edit
  02:42:48.974  0399 |     u14.viewingEnded:Connect(function() -- Line: 378  -  Edit
  02:42:48.974  0403 |     v15:add(u4:Connect(function(p30) -- Line: 383  -  Edit
  02:42:48.974  0434 |     u14.toggled:Connect(function(p32) -- Line: 415  -  Edit
  02:42:48.974  0449 |     u14.selected:Connect(function() -- Line: 438  -  Edit
  02:42:48.974  0463 |     u14.deselected:Connect(function() -- Line: 451  -  Edit
  02:42:48.974  1022 |     u157.bindedEvents[p158] = v160:Connect(function(...) -- Line: 912  -  Edit
  02:42:48.974  1108 |         singleClickJanitor:add(u184.selected:Connect(function() -- Line: 992  -  Edit
  02:42:48.974  1249 |             u211:addToJanitor(Instance:GetPropertyChangedSignal(v):Connect(function() -- Line: 1129  -  Edit
  02:42:48.974  1368 |         u211:addToJanitor(u212.Frame.ChildAdded:Connect(adjustSize));  -  Edit
  02:42:48.974  1369 |         u211:addToJanitor(u212.Frame.ChildRemoved:Connect(adjustSize));  -  Edit
  02:42:48.974  1370 |         u211:addToJanitor(u211.iconAdded:Connect(function() -- Line: 1208  -  Edit
  02:42:48.976  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Utility  -  Edit
  02:42:48.976  CLASS: ModuleScript  -  Edit
  02:42:48.976  MATCHES: 14  -  Edit
  02:42:48.976  0127 |     LocalPlayer.CharacterRemoving:Connect(p25);  -  Edit
  02:42:48.976  0189 |     u29:add(u27.alignmentChanged:Connect(updateScreenGui));  -  Edit
  02:42:48.976  0217 |     u29:add(widget:GetPropertyChangedSignal("Visible"):Connect(updateVisibility));  -  Edit
  02:42:48.976  0296 |                 u29:add(v36:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:42:48.976  0410 |                         u29:add(v45:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:42:48.976  0422 |         u29:add(u30:GetPropertyChangedSignal(u42):Connect(u49));  -  Edit
  02:42:48.976  0423 |         u29:add(u30:GetAttributeChangedSignal("ForceUpdate"):Connect(function() -- Line: 317  -  Edit
  02:42:48.976  0428 |         u29:add(u30:GetPropertyChangedSignal(u42):Connect(v50));  -  Edit
  02:42:48.976  0431 |             u29:add(u32:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 336  -  Edit
  02:42:48.976  0513 |             u29:add(v51:GetPropertyChangedSignal("AbsoluteWindowSize"):Connect(function() -- Line: 265  -  Edit
  02:42:48.976  0531 |     u29:add(u28:GetPropertyChangedSignal("Visible"):Connect(function() -- Line: 348  -  Edit
  02:42:48.976  0537 |         u29:add(u28:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 358  -  Edit
  02:42:48.976  0559 |     joinJanitor:add(u56.alignmentChanged:Connect(function() -- Line: 378, Name: updateAlignent  -  Edit
  02:42:48.976  0583 |     joinJanitor:add(u56.toggled:Connect(makeSelectable));  -  Edit
  02:42:48.977  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Caption  -  Edit
  02:42:48.977  CLASS: ModuleScript  -  Edit
  02:42:48.977  MATCHES: 8  -  Edit
  02:42:48.977  0125 |     Frame:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 145  -  Edit
  02:42:48.977  0132 |     captionJanitor:add(CanvasGroup:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 155, Name: matchSize  -  Edit
  02:42:48.977  0168 |     CanvasGroup:GetAttributeChangedSignal("CaptionText"):Connect(updateHotkey);  -  Edit
  02:42:48.977  0243 |         local u14 = RunService.Heartbeat:Connect(updateCaret);  -  Edit
  02:42:48.977  0251 |     captionJanitor:add(Instance2:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 258  -  Edit
  02:42:48.977  0256 |     captionJanitor:add(u1.toggleKeyAdded:Connect(updateHotkey));  -  Edit
  02:42:48.977  0282 |     captionJanitor:add(u1.fakeToggleKeyChanged:Connect(updateHotkey));  -  Edit
  02:42:48.977  0348 |     captionJanitor:add(u1.stateChanged:Connect(function(p22) -- Line: 299  -  Edit
  02:42:48.978  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Container  -  Edit
  02:42:48.978  CLASS: ModuleScript  -  Edit
  02:42:48.978  MATCHES: 13  -  Edit
  02:42:48.978  0065 |                 GuiService:GetPropertyChangedSignal("MenuIsOpen"):Connect(decideToHideTopbar);  -  Edit
  02:42:48.978  0104 |     GuiService:GetPropertyChangedSignal("TopbarInset"):Connect(checkInset);  -  Edit
  02:42:48.978  0107 |     u5:Connect(function() -- Line: 98  -  Edit
  02:42:48.978  0119 |     u3.baseDisplayOrderChanged:Connect(function() -- Line: 109  -  Edit
  02:42:48.978  0126 |     u5:Connect(function() -- Line: 116  -  Edit
  02:42:48.978  0154 |     u3.baseDisplayOrderChanged:Connect(function() -- Line: 134  -  Edit
  02:42:48.978  0159 |     u5:Connect(updateCenteredHoldersHeight);  -  Edit
  02:42:48.978  0164 |     u3.baseDisplayOrderChanged:Connect(function() -- Line: 145  -  Edit
  02:42:48.978  0172 |     u3.baseDisplayOrderChanged:Connect(function() -- Line: 153  -  Edit
  02:42:48.978  0180 |     u5:Connect(function() -- Line: 162  -  Edit
  02:42:48.978  0201 |     u5:Connect(function() -- Line: 183  -  Edit
  02:42:48.978  0211 |     u5:Connect(function() -- Line: 193  -  Edit
  02:42:48.978  0220 |     u5:Connect(function() -- Line: 202  -  Edit
  02:42:48.978  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Indicator  -  Edit
  02:42:48.978  CLASS: ModuleScript  -  Edit
  02:42:48.978  MATCHES: 4  -  Edit
  02:42:48.978  0043 |     u1.janitor:add(GuiService:GetPropertyChangedSignal("SelectedObject"):Connect(selectionChanged));  -  Edit
  02:42:48.978  0079 |     u1.janitor:add(GamepadService:GetPropertyChangedSignal("GamepadCursorEnabled"):Connect(setIndicatorVisible));  -  Edit
  02:42:48.979  0080 |     u1.indicatorSet:Connect(function(p4) -- Line: 74  -  Edit
  02:42:48.979  0093 |     widget:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 83, Name: updateSize  -  Edit
  02:42:48.979  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Menu  -  Edit
  02:42:48.979  CLASS: ModuleScript  -  Edit
  02:42:48.979  MATCHES: 12  -  Edit
  02:42:48.979  0037 |     u1.menuChildAdded:Connect(function() -- Line: 39, Name: totalChildrenChanged  -  Edit
  02:42:48.979  0052 |         menuJanitor:add(u1.toggled:Connect(function() -- Line: 53  -  Edit
  02:42:48.979  0078 |         menuJanitor:add(u1.selected:Connect(rightAlignCanvas));  -  Edit
  02:42:48.979  0079 |         menuJanitor:add(ScrollingFrame:GetPropertyChangedSignal("AbsoluteCanvasSize"):Connect(rightAlignCanvas));  -  Edit
  02:42:48.979  0101 |         menuJanitor:add(u1.alignmentChanged:Connect(function() -- Line: 104, Name: updateAlignent  -  Edit
  02:42:48.979  0128 |         ScrollingFrame:GetAttributeChangedSignal("MenuCanvasWidth"):Connect(function() -- Line: 120  -  Edit
  02:42:48.979  0134 |         menuJanitor:add(u1.updateMenu:Connect(function() -- Line: 125  -  Edit
  02:42:48.979  0177 |         menuJanitor:add(ScrollingFrame.ChildAdded:Connect(startMenuUpdate));  -  Edit
  02:42:48.979  0178 |         menuJanitor:add(ScrollingFrame.ChildRemoved:Connect(startMenuUpdate));  -  Edit
  02:42:48.979  0179 |         menuJanitor:add(ScrollingFrame:GetAttributeChangedSignal("MaxIcons"):Connect(startMenuUpdate));  -  Edit
  02:42:48.979  0180 |         menuJanitor:add(ScrollingFrame:GetAttributeChangedSignal("MaxWidth"):Connect(startMenuUpdate));  -  Edit
  02:42:48.979  0186 |     u1.menuSet:Connect(function(p16) -- Line: 165  -  Edit
  02:42:48.980  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Notice  -  Edit
  02:42:48.980  CLASS: ModuleScript  -  Edit
  02:42:48.980  MATCHES: 4  -  Edit
  02:42:48.980  0039 |     u1.noticeChanged:Connect(function(p3) -- Line: 43  -  Edit
  02:42:48.980  0063 |     u1.noticeStarted:Connect(function(p6, p7) -- Line: 71  -  Edit
  02:42:48.980  0074 |         u9:add(u1.endNotices:Connect(function() -- Line: 83  -  Edit
  02:42:48.980  0078 |         u9:add(v8:Connect(function() -- Line: 86  -  Edit
  02:42:48.980  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Selection  -  Edit
  02:42:48.980  CLASS: ModuleScript  -  Edit
  02:42:48.980  MATCHES: 2  -  Edit
  02:42:48.980  0031 |     Frame2:GetAttributeChangedSignal("RotationSpeed"):Connect(function() -- Line: 37  -  Edit
  02:42:48.980  0035 |     RunService.Heartbeat:Connect(function() -- Line: 40  -  Edit
  02:42:48.981  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Widget  -  Edit
  02:42:48.981  CLASS: ModuleScript  -  Edit
  02:42:48.981  MATCHES: 7  -  Edit
  02:42:48.981  0020 |     u1.deselected:Connect(function() -- Line: 25  -  Edit
  02:42:48.981  0039 |     u1.janitor:add(GuiService:GetPropertyChangedSignal("PreferredTransparency"):Connect(function() -- Line: 44  -  Edit
  02:42:48.981  0396 |     u1.startMenuUpdate:Connect(u21);  -  Edit
  02:42:48.981  0397 |     u1.updateSize:Connect(u21);  -  Edit
  02:42:48.981  0415 |     u1.alignmentChanged:Connect(function(p27) -- Line: 392  -  Edit
  02:42:48.981  0440 |     u1.janitor:add(LocalPlayer:GetPropertyChangedSignal("LocaleId"):Connect(function() -- Line: 404  -  Edit
  02:42:48.981  0457 |     NumberValue:GetPropertyChangedSignal("Value"):Connect(function() -- Line: 419  -  Edit
  02:42:48.982  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Elements.Dropdown  -  Edit
  02:42:48.982  CLASS: ModuleScript  -  Edit
  02:42:48.982  MATCHES: 22  -  Edit
  02:42:48.982  0028 |     u1.janitor:add(GuiService:GetPropertyChangedSignal("PreferredTransparency"):Connect(function() -- Line: 28  -  Edit
  02:42:48.982  0076 |     u1.dropdownChildAdded:Connect(function(u3) -- Line: 81  -  Edit
  02:42:48.982  0098 |     u1.dropdownSet:Connect(function(p5) -- Line: 101  -  Edit
  02:42:48.982  0208 |             u13.Completed:Connect(function() -- Line: 187  -  Edit
  02:42:48.983  0224 |         u12.Completed:Connect(function() -- Line: 180  -  Edit
  02:42:48.983  0230 |     dropdownJanitor:add(u1.toggled:Connect(updateVisibility));  -  Edit
  02:42:48.983  0266 |         u12.Completed:Connect(function() -- Line: 215  -  Edit
  02:42:48.983  0272 |     dropdownJanitor:add(u1.toggled:Connect(updateVisibility));  -  Edit
  02:42:48.983  0369 |     dropdownJanitor:add(ScrollingFrame:GetPropertyChangedSignal("AbsoluteCanvasSize"):Connect(updateMaxIconsListener));  -  Edit
  02:42:48.983  0370 |     dropdownJanitor:add(ScrollingFrame.ChildAdded:Connect(updateMaxIconsListener));  -  Edit
  02:42:48.983  0371 |     dropdownJanitor:add(ScrollingFrame.ChildRemoved:Connect(updateChildSize));  -  Edit
  02:42:48.983  0372 |     dropdownJanitor:add(ScrollingFrame.ChildRemoved:Connect(updateMaxIconsListener));  -  Edit
  02:42:48.983  0373 |     dropdownJanitor:add(Frame:GetAttributeChangedSignal("MaxIcons"):Connect(updateMaxIconsListener));  -  Edit
  02:42:48.983  0374 |     dropdownJanitor:add(Frame:GetAttributeChangedSignal("MaxIcons"):Connect(updateChildSize));  -  Edit
  02:42:48.983  0375 |     dropdownJanitor:add(u1.childThemeModified:Connect(updateMaxIconsListener));  -  Edit
  02:42:48.983  0381 |             p36:GetPropertyChangedSignal("Visible"):Connect(updateChildSize);  -  Edit
  02:42:48.983  0382 |             p36:GetPropertyChangedSignal("Size"):Connect(updateChildSize);  -  Edit
  02:42:48.983  0388 |             child:GetPropertyChangedSignal("Visible"):Connect(updateChildSize);  -  Edit
  02:42:48.983  0389 |             child:GetPropertyChangedSignal("Size"):Connect(updateChildSize);  -  Edit
  02:42:48.983  0393 |     ScrollingFrame.ChildAdded:Connect(function(p37) -- Line: 305  -  Edit
  02:42:48.983  0398 |             p37:GetPropertyChangedSignal("Visible"):Connect(updateChildSize);  -  Edit
  02:42:48.983  0399 |             p37:GetPropertyChangedSignal("Size"):Connect(updateChildSize);  -  Edit
  02:42:48.983  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Gamepad  -  Edit
  02:42:48.983  CLASS: ModuleScript  -  Edit
  02:42:48.983  MATCHES: 5  -  Edit
  02:42:48.983  0118 |         GuiService:GetPropertyChangedSignal("SelectedObject"):Connect(updateSelectedObject);  -  Edit
  02:42:48.983  0130 |         UserInputService:GetPropertyChangedSignal("PreferredInput"):Connect(preferredInputChanged);  -  Edit
  02:42:48.983  0138 |         UserInputService.InputBegan:Connect(function(p11, p12) -- Line: 109  -  Edit
  02:42:48.984  0198 |     u15.InputBegan:Connect(function(p17) -- Line: 164  -  Edit
  02:42:48.984  0205 |     local u20 = UserInputService.InputBegan:Connect(function(p18) -- Line: 173  -  Edit
  02:42:48.984  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Overflow  -  Edit
  02:42:48.984  CLASS: ModuleScript  -  Edit
  02:42:48.984  MATCHES: 5  -  Edit
  02:42:48.984  0059 |     u9.iconAdded:Connect(u14);  -  Edit
  02:42:48.984  0060 |     u9.iconRemoved:Connect(u14);  -  Edit
  02:42:48.984  0061 |     u9.iconChanged:Connect(u14);  -  Edit
  02:42:48.984  0062 |     workspace_CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function() -- Line: 67  -  Edit
  02:42:48.984  0066 |     v11:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() -- Line: 70  -  Edit
  02:42:48.985  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Features.Themes  -  Edit
  02:42:48.985  CLASS: ModuleScript  -  Edit
  02:42:48.985  MATCHES: 1  -  Edit
  02:42:48.985  0292 |     themesJanitor:add(u62.stateChanged:Connect(function() -- Line: 265  -  Edit
  02:42:48.986  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Packages.GoodSignal  -  Edit
  02:42:48.986  CLASS: ModuleScript  -  Edit
  02:42:48.986  MATCHES: 2  -  Edit
  02:42:48.986  0116 |     u20 = p19:Connect(function(...) -- Line: 152  -  Edit
  02:42:48.986  0127 |     u23 = p21:Connect(function(...) -- Line: 163  -  Edit
  02:42:48.987  
OBJECT: ReplicatedStorage.__OthersModules.TopbarPlus.Icon.Packages.Janitor  -  Edit
  02:42:48.987  CLASS: ModuleScript  -  Edit
  02:42:48.987  MATCHES: 1  -  Edit
  02:42:48.987  0279 |     u51 = p49.AncestryChanged:Connect(function(p55, p56) -- Line: 271, Name: ChangedFunction  -  Edit
  02:42:48.988  
OBJECT: ReplicatedStorage.__Assets.__Templates.Freecam.FreecamScript  -  Edit
  02:42:48.988  CLASS: LocalScript  -  Edit
  02:42:48.988  MATCHES: 2  -  Edit
  02:42:48.988  0025 | Workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function() -- Line: 32  -  Edit
  02:42:48.988  0452 |     script:GetAttributeChangedSignal("FreecamEnabled"):Connect(function() -- Line: 482  -  Edit
  02:42:49.009  
========== SCAN 18: TARGET EVENT REFERENCES ==========  -  Edit
  02:42:49.020  
OBJECT: ReplicatedStorage.InfiniteMath  -  Edit
  02:42:49.020  CLASS: ModuleScript  -  Edit
  02:42:49.020  MATCHES: 3  -  Edit
  02:42:49.020  0103 | [GENERAL_EVENT] 			"general_event", "enemy_event", "pet_event",  -  Edit
  02:42:49.020  0103 | [ENEMY_EVENT] 			"general_event", "enemy_event", "pet_event",  -  Edit
  02:42:49.020  0103 | [PET_EVENT] 			"general_event", "enemy_event", "pet_event",  -  Edit
  02:42:49.081  
OBJECT: ReplicatedStorage.Indexer.ProductInfo  -  Edit
  02:42:49.081  CLASS: ModuleScript  -  Edit
  02:42:49.081  MATCHES: 4  -  Edit
  02:42:49.082  1900 | [QuestReset]         WeeklyQuestReset = {  -  Edit
  02:42:49.082  1908 | [QuestReset]             Item = "QuestReset",  -  Edit
  02:42:49.082  1913 | [QuestReset]         DailyQuestReset = {  -  Edit
  02:42:49.082  1921 | [QuestReset]             Item = "QuestReset",  -  Edit
  02:42:49.603  
OBJECT: ReplicatedStorage.Indexer.AdsInfo  -  Edit
  02:42:49.603  CLASS: ModuleScript  -  Edit
  02:42:49.603  MATCHES: 5  -  Edit
  02:42:49.603  0018 | [QuestReset]         QuestReset = {  -  Edit
  02:42:49.603  0034 | [QuestReset]         QuestReset = {  -  Edit
  02:42:49.603  0036 | [QuestReset]             Group = "QuestReset",  -  Edit
  02:42:49.603  0038 | [QuestReset]             Rewards = { "DailyQuestReset" }  -  Edit
  02:42:49.603  0076 | [QuestReset]         DailyQuestReset = {  -  Edit
  02:42:49.658  
OBJECT: ReplicatedStorage.SharedModules.ExtraFunctions  -  Edit
  02:42:49.658  CLASS: ModuleScript  -  Edit
  02:42:49.658  MATCHES: 2  -  Edit
  02:42:49.658  6422 | [GENERAL_EVENT]         BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire({  -  Edit
  02:42:49.658  6502 | [GENERAL_EVENT]             BridgeNet2.ReferenceBridge("GENERAL_EVENT"):Fire(v338);  -  Edit
  02:42:49.665  
OBJECT: ReplicatedStorage.SharedModules.WarnModule  -  Edit
  02:42:49.665  CLASS: ModuleScript  -  Edit
  02:42:49.665  MATCHES: 1  -  Edit
  02:42:49.665  1283 | [GENERAL_EVENT]             u44 = u44 or require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:49.671  
OBJECT: ReplicatedStorage.SharedModules.WeaponsModule  -  Edit
  02:42:49.671  CLASS: ModuleScript  -  Edit
  02:42:49.671  MATCHES: 2  -  Edit
  02:42:49.671  0020 | [ENEMY_EVENT] local u1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:42:49.671  1307 | [PunchAttackAoE]             Event = "PunchAttackAoE",  -  Edit
  02:42:49.703  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Common  -  Edit
  02:42:49.703  CLASS: ModuleScript  -  Edit
  02:42:49.703  MATCHES: 4  -  Edit
  02:42:49.703  0032 | [GENERAL_EVENT]     GENERAL_EVENT = BridgeNet2.ReferenceBridge("GENERAL_EVENT"),  -  Edit
  02:42:49.704  0033 | [PET_EVENT]     PET_EVENT = BridgeNet2.ReferenceBridge("PET_EVENT"),  -  Edit
  02:42:49.704  0430 | [GENERAL_EVENT]     local GENERAL_EVENT = u16.GENERAL_EVENT;  -  Edit
  02:42:49.704  0441 | [GENERAL_EVENT]     GENERAL_EVENT:Fire(v103);  -  Edit
  02:42:49.709  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Equipment  -  Edit
  02:42:49.709  CLASS: ModuleScript  -  Edit
  02:42:49.709  MATCHES: 20  -  Edit
  02:42:49.709  0011 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.709  0094 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.709  0095 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  0175 | [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), Enchants (copy), GetEnchantCost (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.709  0210 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  0229 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  0429 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:42:49.709  0430 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  1061 | [GENERAL_EVENT]     -- upvalues: Common (copy), u6 (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.709  1075 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  1347 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.709  1348 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  1702 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), GUI_FUNCTIONS (copy), CLIENT_DATA (copy), ItemsInfo (copy), ShowGemReplaceConfirm (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.709  1723 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  1737 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.709  1748 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.709  1771 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), u7 (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.710  1776 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.710  1809 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), PlayerData (copy), GENERAL_EVENT (copy), GetEquippedWeaponArts (copy), Common (copy)  -  Edit
  02:42:49.710  1845 | [GENERAL_EVENT]     GENERAL_EVENT:Fire(v358);  -  Edit
  02:42:49.711  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.GameModes  -  Edit
  02:42:49.711  CLASS: ModuleScript  -  Edit
  02:42:49.711  MATCHES: 57  -  Edit
  02:42:49.711  0010 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.711  0027 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.711  0028 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.711  0036 | [GENERAL_EVENT]     -- upvalues: LOCAL_PLAYER (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:42:49.711  0038 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.711  0050 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), LeaveRoomAndClose (copy), u1 (copy), GUI_FUNCTIONS (copy), Common (copy)  -  Edit
  02:42:49.711  0054 | [GENERAL_EVENT]         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.712  0058 | [GENERAL_EVENT]         GENERAL_EVENT:Fire(v17);  -  Edit
  02:42:49.712  0067 | [GENERAL_EVENT]         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.712  0068 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0076 | [GENERAL_EVENT]         -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.712  0080 | [GENERAL_EVENT]         GENERAL_EVENT:Fire(v24);  -  Edit
  02:42:49.712  0086 | [GENERAL_EVENT]                 -- upvalues: v (copy), u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.712  0093 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire(v28);  -  Edit
  02:42:49.712  0098 | [GENERAL_EVENT]             -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.712  0105 | [GENERAL_EVENT]             GENERAL_EVENT:Fire(v32);  -  Edit
  02:42:49.712  0111 | [GENERAL_EVENT]             -- upvalues: u13 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.712  0117 | [GENERAL_EVENT]             GENERAL_EVENT:Fire(v36);  -  Edit
  02:42:49.712  0123 | [GENERAL_EVENT]             -- upvalues: u13 (copy), GENERAL_EVENT (ref), GUI_FUNCTIONS (ref)  -  Edit
  02:42:49.712  0143 | [GENERAL_EVENT]             GENERAL_EVENT:Fire(v41);  -  Edit
  02:42:49.712  0190 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0191 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0192 | [DungeonAction]         Event = "DungeonAction",  -  Edit
  02:42:49.712  0210 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0211 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0212 | [DungeonAction]         Event = "DungeonAction",  -  Edit
  02:42:49.712  0219 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0220 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0221 | [DungeonAction]         Event = "DungeonAction",  -  Edit
  02:42:49.712  0228 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0229 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0230 | [DungeonAction]         Event = "DungeonAction",  -  Edit
  02:42:49.712  0237 | [DungeonAction]     LeaveRoomAndClose(p58, "InDungeon", "DungeonAction");  -  Edit
  02:42:49.712  0241 | [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0259 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0260 | [DungeonAction]             Event = "DungeonAction",  -  Edit
  02:42:49.712  0268 | [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), REPLICATED_STORAGE (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0282 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0283 | [DungeonAction]                 Event = "DungeonAction",  -  Edit
  02:42:49.712  0323 | [GENERAL_EVENT]         -- upvalues: PLAYER_GUI (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0329 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0330 | [DungeonAction]             Event = "DungeonAction",  -  Edit
  02:42:49.712  0354 | [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), PLAYER_GUI (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0361 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0374 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0375 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0383 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0384 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0432 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0433 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0443 | [GENERAL_EVENT]     -- upvalues: Common (copy), CLIENT_DATA (copy), CastleInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0467 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0500 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.712  0501 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.712  0502 | [DungeonAction]         Event = "DungeonAction",  -  Edit
  02:42:49.712  0582 | [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.713  0586 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.714  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Guild  -  Edit
  02:42:49.714  CLASS: ModuleScript  -  Edit
  02:42:49.714  MATCHES: 22  -  Edit
  02:42:49.714  0011 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.714  0136 | [GENERAL_EVENT]     -- upvalues: Common (copy), PLAYERS (copy), LOCAL_PLAYER (copy), DATA_ACCESS (copy), EXTRA_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.714  0148 | [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), v (copy)  -  Edit
  02:42:49.714  0149 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.714  0222 | [GENERAL_EVENT]     -- upvalues: u1 (copy), Color3_fromRGB_ret (copy), Color3_fromRGB_ret3 (copy), Color3_fromRGB_ret4 (copy), u2 (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.714  0284 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0345 | [GENERAL_EVENT]     -- upvalues: Common (copy), u2 (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.715  0370 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0385 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.715  0394 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0428 | [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy), Color3_fromRGB_ret2 (copy), Color3_fromRGB_ret3 (copy), Color3_fromRGB_ret4 (copy), u2 (copy)  -  Edit
  02:42:49.715  0440 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0476 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0527 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), Common (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy)  -  Edit
  02:42:49.715  0529 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0565 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0573 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), GENERAL_EVENT (copy), UDim2_fromScale_ret (copy)  -  Edit
  02:42:49.715  0587 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0599 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.715  0602 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0619 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.715  0621 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Hospital  -  Edit
  02:42:49.715  CLASS: ModuleScript  -  Edit
  02:42:49.715  MATCHES: 7  -  Edit
  02:42:49.715  0004 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.715  0013 | [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.715  0019 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.715  0020 | [HLRaidAction]         Event = "HLRaidAction",  -  Edit
  02:42:49.715  0020 | [RaidAction]         Event = "HLRaidAction",  -  Edit
  02:42:49.715  0042 | [HLRaidAction] function v2.HLRaidAction(p5, p6) -- Line: 42  -  Edit
  02:42:49.715  0042 | [RaidAction] function v2.HLRaidAction(p5, p6) -- Line: 42  -  Edit
  02:42:49.717  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Indexer  -  Edit
  02:42:49.717  CLASS: ModuleScript  -  Edit
  02:42:49.717  MATCHES: 4  -  Edit
  02:42:49.717  0011 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.717  0545 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), CLIENT_DATA (copy), u5 (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:42:49.717  0553 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.717  0568 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Inventory  -  Edit
  02:42:49.723  CLASS: ModuleScript  -  Edit
  02:42:49.723  MATCHES: 22  -  Edit
  02:42:49.723  0011 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.723  0226 | [GENERAL_EVENT]     -- upvalues: u1 (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:42:49.723  0230 | [GENERAL_EVENT]         return Common.FireList(GENERAL_EVENT, {  -  Edit
  02:42:49.723  0238 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  0277 | [GENERAL_EVENT]     -- upvalues: Common (copy), WeaponStacks (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  0295 | [GENERAL_EVENT]         task.delay(((p47 or 0) + i - 1) * Common.LIST_CHUNK_GAP, GENERAL_EVENT.Fire, GENERAL_EVENT, {  -  Edit
  02:42:49.723  1291 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  1293 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1302 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), Common (copy), PLAYER_GUI (copy), u7 (copy)  -  Edit
  02:42:49.723  1304 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1338 | [GENERAL_EVENT]     -- upvalues: ExtraHandStep (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  1343 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1828 | [GENERAL_EVENT]     -- upvalues: WARN_MODULES (copy), CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  1846 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1866 | [GENERAL_EVENT]     -- upvalues: EquipBestRelics (copy), u1 (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy), SUBMENU_BUTTON_SIZE (copy)  -  Edit
  02:42:49.723  1874 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1892 | [GENERAL_EVENT]     -- upvalues: EquipBestAcessorys (copy), u1 (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  1900 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1909 | [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  1923 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.723  1931 | [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.723  1947 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.724  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Mounts  -  Edit
  02:42:49.724  CLASS: ModuleScript  -  Edit
  02:42:49.725  MATCHES: 9  -  Edit
  02:42:49.725  0009 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.725  0228 | [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.725  0233 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.725  0241 | [GENERAL_EVENT]     -- upvalues: PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.725  0248 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.725  0265 | [GENERAL_EVENT]     -- upvalues: ListModes (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.725  0272 | [GENERAL_EVENT]     Common.FireList(GENERAL_EVENT, {  -  Edit
  02:42:49.725  0380 | [GENERAL_EVENT]     -- upvalues: LOCAL_PLAYER (copy), Common (copy), EXTRA_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.725  0403 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.727  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Pets  -  Edit
  02:42:49.727  CLASS: ModuleScript  -  Edit
  02:42:49.727  MATCHES: 20  -  Edit
  02:42:49.727  0010 | [PET_EVENT] local PET_EVENT = Common.PET_EVENT;  -  Edit
  02:42:49.727  0090 | [PET_EVENT]     -- upvalues: PET_EVENT (copy)  -  Edit
  02:42:49.727  0091 | [PET_EVENT]     PET_EVENT:Fire({  -  Edit
  02:42:49.727  0273 | [PET_EVENT]     -- upvalues: Common (copy), PlayerData (copy), GUI_FUNCTIONS (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy), PET_EVENT (copy)  -  Edit
  02:42:49.727  0283 | [GENERAL_EVENT]         Common.GENERAL_EVENT:Fire({  -  Edit
  02:42:49.727  0316 | [PET_EVENT]     PET_EVENT:Fire({  -  Edit
  02:42:49.727  0323 | [PET_EVENT]     -- upvalues: PET_EVENT (copy)  -  Edit
  02:42:49.727  0324 | [PET_EVENT]     PET_EVENT:Fire({  -  Edit
  02:42:49.727  0350 | [PET_EVENT]     -- upvalues: ListModes (copy), Common (copy), PET_EVENT (copy)  -  Edit
  02:42:49.727  0357 | [PET_EVENT]     Common.FireList(PET_EVENT, {  -  Edit
  02:42:49.727  0452 | [PET_EVENT]     -- upvalues: Common (copy), PET_EVENT (copy), ListModes (copy)  -  Edit
  02:42:49.727  0453 | [PET_EVENT]     Common.FireList(PET_EVENT, {  -  Edit
  02:42:49.727  0461 | [PET_EVENT]     -- upvalues: Common (copy), PET_EVENT (copy), ListModes (copy)  -  Edit
  02:42:49.727  0462 | [PET_EVENT]     Common.FireList(PET_EVENT, {  -  Edit
  02:42:49.727  0497 | [PET_EVENT]     -- upvalues: PlayerData (copy), Common (copy), PET_EVENT (copy)  -  Edit
  02:42:49.727  0510 | [PET_EVENT]     PET_EVENT:Fire({  -  Edit
  02:42:49.727  0517 | [PET_EVENT]     -- upvalues: PlayerData (copy), Common (copy), PET_EVENT (copy)  -  Edit
  02:42:49.727  0537 | [PET_EVENT]         PET_EVENT:Fire({  -  Edit
  02:42:49.727  0567 | [PET_EVENT]     -- upvalues: PLAYER_GUI (copy), Common (copy), PET_EVENT (copy)  -  Edit
  02:42:49.727  0584 | [PET_EVENT]     PET_EVENT:Fire({  -  Edit
  02:42:49.732  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Profile  -  Edit
  02:42:49.732  CLASS: ModuleScript  -  Edit
  02:42:49.732  MATCHES: 38  -  Edit
  02:42:49.732  0010 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.732  0137 | [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0165 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0173 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0177 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0246 | [GENERAL_EVENT]     -- upvalues: ChosenInTip (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0255 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0263 | [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Talents (copy), Common (copy), BalanceInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0288 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0350 | [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0365 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0408 | [GENERAL_EVENT]     -- upvalues: NextPresetSlot (copy), TalentPresets (copy), Common (copy), CLIENT_DATA (copy), BalanceInfo (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0448 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0456 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), TalentPresets (copy), CLIENT_DATA (copy), BuyPreset (copy), Common (copy), BalanceInfo (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0490 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  0501 | [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), MaxLength (copy), Common (copy), u73 (ref), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  0526 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1124 | [GENERAL_EVENT]     -- upvalues: EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  1132 | [GENERAL_EVENT]         -- upvalues: EXTRA_FUNCTIONS (ref), u196 (copy), u194 (copy), u195 (copy), CLIENT_DATA (ref), u193 (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.732  1189 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1204 | [GENERAL_EVENT]     -- upvalues: EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:42:49.732  1206 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1265 | [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy), EXTRA_FUNCTIONS (copy), CLIENT_DATA (copy), CaptureShortcutKey (copy)  -  Edit
  02:42:49.732  1270 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1278 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1288 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1314 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1336 | [GENERAL_EVENT]     -- upvalues: u3 (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  1340 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1356 | [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:42:49.732  1377 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1386 | [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  1397 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1418 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1554 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  1555 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.732  1562 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.732  1563 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.737  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Progression  -  Edit
  02:42:49.737  CLASS: ModuleScript  -  Edit
  02:42:49.737  MATCHES: 17  -  Edit
  02:42:49.737  0012 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.737  0416 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.737  0417 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.737  0523 | [GENERAL_EVENT]     -- upvalues: FireQuestEvent (copy), GUI_FUNCTIONS (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:42:49.737  0538 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1050 | [GENERAL_EVENT]     -- upvalues: GetSelectedShadows (copy), AutoPickShadows (copy), GENERAL_EVENT (copy), COOLDOWN_MODULES (copy), CLIENT_DATA (copy), ExpeditionCore (copy), Common (copy)  -  Edit
  02:42:49.738  1073 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1085 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1094 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1117 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1340 | [GENERAL_EVENT]     -- upvalues: Recipes (copy), KeyChain (copy), Common (copy), GetRecipeItems (copy), ItemsInfo (copy), HasRecipeItems (copy), EXTRA_FUNCTIONS (copy), LOCAL_PLAYER (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:42:49.738  1380 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1386 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1598 | [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.738  1606 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.738  1614 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), Common (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.738  1622 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shadows  -  Edit
  02:42:49.743  CLASS: ModuleScript  -  Edit
  02:42:49.743  MATCHES: 31  -  Edit
  02:42:49.743  0010 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.743  0011 | [PET_EVENT] local PET_EVENT = Common.PET_EVENT;  -  Edit
  02:42:49.743  0328 | [GENERAL_EVENT]     -- upvalues: ForEachUpgraderSlot (copy), Common (copy), BalanceInfo (copy), PetsInfo (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:42:49.743  0367 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  0743 | [GENERAL_EVENT]     -- upvalues: ForEachUpgraderSlot (copy), Common (copy), BalanceInfo (copy), EXTRA_FUNCTIONS (copy), ItemsInfo (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:42:49.743  0780 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  0907 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  0908 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  0948 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), GUI_FUNCTIONS (copy)  -  Edit
  02:42:49.743  0950 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  0958 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  0959 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  0977 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  0978 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1060 | [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  1089 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1105 | [GENERAL_EVENT]     -- upvalues: COOLDOWN_MODULES (copy), PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  1143 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1158 | [GENERAL_EVENT]     -- upvalues: PlayerData (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  1180 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1189 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  1193 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1201 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), PlayerData (copy), OkGreen (copy), u3 (copy)  -  Edit
  02:42:49.743  1229 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1240 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1352 | [GENERAL_EVENT]     -- upvalues: PlayerData (copy), Common (copy), Enchants (copy), GetEnchantPrice (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.743  1407 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1608 | [GENERAL_EVENT]     -- upvalues: Common (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:42:49.743  1617 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.743  1716 | [PET_EVENT]     -- upvalues: PET_EVENT (copy)  -  Edit
  02:42:49.743  1717 | [PET_EVENT]     PET_EVENT:Fire({  -  Edit
  02:42:49.746  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Shop  -  Edit
  02:42:49.746  CLASS: ModuleScript  -  Edit
  02:42:49.746  MATCHES: 25  -  Edit
  02:42:49.746  0013 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.746  0268 | [GENERAL_EVENT]     -- upvalues: BuyConfirmed (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0274 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0474 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0476 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0487 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0499 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0608 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0609 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0690 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0691 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0722 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0723 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0752 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0753 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0762 | [GENERAL_EVENT]     -- upvalues: SpinWheelClient (copy), REPLICATED_STORAGE (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.747  0778 | [GENERAL_EVENT]     GENERAL_EVENT:Fire(v139);  -  Edit
  02:42:49.747  0782 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy), GUI_FUNCTIONS (copy), CLIENT_DATA (copy), SpinWheelRules (copy), SpinWheelClient (copy), Common (copy), Buttons (copy), REPLICATED_STORAGE (copy)  -  Edit
  02:42:49.747  0784 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0795 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0816 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0826 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.747  0861 | [GENERAL_EVENT]     GENERAL_EVENT:Fire(v143);  -  Edit
  02:42:49.747  0881 | [GENERAL_EVENT]     -- upvalues: TrySkipLevels (copy), GENERAL_EVENT (copy), Common (copy)  -  Edit
  02:42:49.747  0895 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  
OBJECT: ReplicatedStorage.SharedModules.ButtonsModule.Screens.Upgrades  -  Edit
  02:42:49.751  CLASS: ModuleScript  -  Edit
  02:42:49.751  MATCHES: 26  -  Edit
  02:42:49.751  0010 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.751  0404 | [GENERAL_EVENT]     -- upvalues: GENERAL_EVENT (copy)  -  Edit
  02:42:49.751  0405 | [GENERAL_EVENT]     GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  0480 | [GENERAL_EVENT]     -- upvalues: CLIENT_DATA (copy), HookAwayLabel (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:42:49.751  0518 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  0553 | [GENERAL_EVENT]     GENERAL_EVENT:Fire(v100);  -  Edit
  02:42:49.751  0598 | [GENERAL_EVENT]     -- upvalues: BuildExchangeList (copy), Gachas (copy), CLIENT_DATA (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.751  0618 | [GENERAL_EVENT]             -- upvalues: GENERAL_EVENT (ref), u111 (copy)  -  Edit
  02:42:49.751  0619 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  0701 | [GENERAL_EVENT]     -- upvalues: Gachas (copy), Common (copy), GENERAL_EVENT (copy), ItemsInfo (copy), ToggleAutoRoll (copy)  -  Edit
  02:42:49.751  0713 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  0763 | [GENERAL_EVENT]     -- upvalues: PLAYER_GUI (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.751  0773 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  0783 | [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), Gachas (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:42:49.751  0794 | [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), BuyGacha (copy)  -  Edit
  02:42:49.751  0795 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  0815 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  1061 | [GENERAL_EVENT]     -- upvalues: Upgrades (copy), CLIENT_DATA (copy), Common (copy), GetNextLevelCosts (copy), u4 (ref), GENERAL_EVENT (copy)  -  Edit
  02:42:49.751  1100 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  1180 | [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), Upgrades (copy), GENERAL_EVENT (copy), Common (copy), ItemsInfo (copy)  -  Edit
  02:42:49.751  1190 | [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), BuyUpgrader (copy)  -  Edit
  02:42:49.751  1191 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  1211 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.751  1226 | [GENERAL_EVENT]     -- upvalues: GUI_FUNCTIONS (copy), BuildExchangeList (copy), Upgrades (copy), GENERAL_EVENT (copy), Buttons (copy)  -  Edit
  02:42:49.751  1263 | [GENERAL_EVENT]             -- upvalues: GENERAL_EVENT (ref), Attribute (copy)  -  Edit
  02:42:49.751  1264 | [GENERAL_EVENT]             GENERAL_EVENT:Fire({  -  Edit
  02:42:49.757  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Hud  -  Edit
  02:42:49.758  CLASS: ModuleScript  -  Edit
  02:42:49.758  MATCHES: 1  -  Edit
  02:42:49.758  0011 | [GENERAL_EVENT] local u1 = require(game:GetService("ReplicatedStorage").BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:49.769  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Progression  -  Edit
  02:42:49.769  CLASS: ModuleScript  -  Edit
  02:42:49.769  MATCHES: 1  -  Edit
  02:42:49.769  0022 | [GENERAL_EVENT] local u1 = require(REPLICATED_STORAGE.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:49.771  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Settings  -  Edit
  02:42:49.771  CLASS: ModuleScript  -  Edit
  02:42:49.771  MATCHES: 5  -  Edit
  02:42:49.771  0012 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.771  0403 | [GENERAL_EVENT]     -- upvalues: SettingsMenu (copy), SettingsModule (copy), u7 (copy), GENERAL_EVENT (copy), Common (copy), RepaintAll (copy)  -  Edit
  02:42:49.772  0421 | [GENERAL_EVENT]                 -- upvalues: u7 (ref), Row (copy), GENERAL_EVENT (ref)  -  Edit
  02:42:49.772  0424 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.772  0432 | [GENERAL_EVENT]         GENERAL_EVENT:Fire({  -  Edit
  02:42:49.775  
OBJECT: ReplicatedStorage.SharedModules.UpdateModule.Screens.Shop  -  Edit
  02:42:49.776  CLASS: ModuleScript  -  Edit
  02:42:49.776  MATCHES: 8  -  Edit
  02:42:49.776  0009 | [GENERAL_EVENT] local GENERAL_EVENT = Common.GENERAL_EVENT;  -  Edit
  02:42:49.776  0978 | [GENERAL_EVENT]     -- upvalues: Common (copy), DailyRewards (copy), White (copy), GENERAL_EVENT (copy)  -  Edit
  02:42:49.776  1014 | [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), u167 (copy)  -  Edit
  02:42:49.776  1015 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.776  1239 | [GENERAL_EVENT]     -- upvalues: BattlePass (copy), Common (copy), FillTierReward (copy), GENERAL_EVENT (copy), CLIENT_DATA (copy), PaintTier (copy)  -  Edit
  02:42:49.776  1251 | [GENERAL_EVENT]         -- upvalues: u204 (copy), Common (ref), u203 (copy), FillTierReward (ref), GENERAL_EVENT (ref), CLIENT_DATA (ref), BattlePass (ref), PaintTier (ref)  -  Edit
  02:42:49.776  1261 | [GENERAL_EVENT]                 -- upvalues: GENERAL_EVENT (ref), v (copy), u206 (copy)  -  Edit
  02:42:49.776  1262 | [GENERAL_EVENT]                 GENERAL_EVENT:Fire({  -  Edit
  02:42:49.789  
OBJECT: ReplicatedStorage.SharedModules.SpinWheelClient  -  Edit
  02:42:49.789  CLASS: ModuleScript  -  Edit
  02:42:49.789  MATCHES: 1  -  Edit
  02:42:49.789  0008 | [GENERAL_EVENT] local u1 = require(ReplicatedStorage.BridgeNet2).ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:49.795  
OBJECT: ReplicatedStorage.SharedModules.Others.SettingsModule  -  Edit
  02:42:49.795  CLASS: ModuleScript  -  Edit
  02:42:49.795  MATCHES: 2  -  Edit
  02:42:49.795  0014 | [GENERAL_EVENT] BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:49.795  0015 | [PET_EVENT] local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:42:49.797  
OBJECT: ReplicatedStorage.SharedModules.Others.Interactions  -  Edit
  02:42:49.797  CLASS: ModuleScript  -  Edit
  02:42:49.797  MATCHES: 2  -  Edit
  02:42:49.797  0017 | [GENERAL_EVENT] local u1 = BridgeNet2.ReferenceBridge("GENERAL_EVENT");  -  Edit
  02:42:49.797  0018 | [PET_EVENT] local u2 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:42:49.824  
OBJECT: ReplicatedStorage.SharedModules.Pets.PetsController  -  Edit
  02:42:49.824  CLASS: ModuleScript  -  Edit
  02:42:49.824  MATCHES: 1  -  Edit
  02:42:49.824  0025 | [PET_EVENT] local u1 = BridgeNet2.ReferenceBridge("PET_EVENT");  -  Edit
  02:42:49.832  
OBJECT: ReplicatedStorage.SharedModules.Enemies.EnemyController  -  Edit
  02:42:49.832  CLASS: ModuleScript  -  Edit
  02:42:49.832  MATCHES: 1  -  Edit
  02:42:49.832  0022 | [ENEMY_EVENT] local v1 = BridgeNet2.ReferenceBridge("ENEMY_EVENT");  -  Edit
  02:42:50.587  
========== SCAN 18 COMPLETE ==========  -  Edit
  02:42:50.587  READ ONLY. No modules executed. No remotes invoked.  -  Edit
