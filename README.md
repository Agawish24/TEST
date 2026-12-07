  02:36:02.171  > 
-- SCAN 15: SERVER BRANCHES + ACTUAL REQUIRE CALLERS
-- READ ONLY. Does not execute modules or invoke remotes.

local targets = {
	DataAccess = true,
	PetsService = true,
	DamageFunctions = true
}

local function readSource(obj)
	local ok, source = pcall(function()
		return obj.Source
	end)
	return ok and source or nil
end

local function printFullSource(obj)
	local source = readSource(obj)

	print("\n========== FULL SOURCE:", obj:GetFullName(), "==========")

	if source then
		print("SOURCE LENGTH:", #source)
		print(source)
	else
		print("SOURCE UNAVAILABLE")
	end
end

local function printBranchContext(obj)
	local source = readSource(obj)
	if not source then return end

	local lines = string.split(source, "\n")
	local selected = {}

	for i, line in ipairs(lines) do
		local lower = string.lower(line)

		local isBranch =
			string.find(lower, "if u1", 1, true)
			or string.find(lower, "if v1", 1, true)
			or string.find(lower, "if v2", 1, true)
			or string.find(lower, "if not u1", 1, true)
			or string.find(lower, "if not v1", 1, true)
			or string.find(lower, "if not v2", 1, true)
			or string.find(lower, "return {", 1, true)
			or string.find(lower, "return u", 1, true)
			or string.find(lower, "return v", 1, true)
			or string.find(lower, "onserverevent", 1, true)
			or string.find(lower, "onserverinvoke", 1, true)

		if isBranch then
			for n = math.max(1, i - 3),
				math.min(#lines, i + 12) do
				selected[n] = true
			end
		end
	end

	print("\n========== BRANCH CONTEXT:", obj:GetFullName(), "==========")

	local previous = 0
	for i = 1, #lines do
		if selected[i] then
			if i > previous + 1 then
				print("  ...")
			end
			print("L" .. i .. ": " .. lines[i])
			previous = i
		end
	end
end

local RS = game:GetService("ReplicatedStorage")
local modules = {}

for _, obj in ipairs(RS:GetDescendants()) do
	if obj:IsA("ModuleScript") and targets[obj.Name] then
		modules[obj.Name] = obj
	end
end

print("========== SCAN 15: MODULE SOURCES ==========")

for _, name in ipairs({"DataAccess", "PetsService"}) do
	local obj = modules[name]
	if obj then
		printFullSource(obj)
	else
		print("NOT FOUND:", name)
	end
end

local damage = modules.DamageFunctions
if damage then
	printBranchContext(damage)
else
	print("DamageFunctions NOT FOUND")
end

print("\n========== SCAN 15: ALL REQUIRE CALLERS ==========")

for _, obj in ipairs(game:GetDescendants()) do
	if obj:IsA("Script")
		or obj:IsA("LocalScript")
		or obj:IsA("ModuleScript") then

		local source = readSource(obj)

		if source then
			for lineNo, line in ipairs(string.split(source, "\n")) do
				local lower = string.lower(line)

				for name in pairs(targets) do
					if string.find(line, name, 1, true)
						and string.find(lower, "require", 1, true) then

						print(
							"CALLER:", obj:GetFullName(),
							"| CLASS:", obj.ClassName,
							"| L" .. lineNo,
							"| " .. line
						)
					end
				end
			end
		end
	end
end

print("\n========== SCAN 15 COMPLETE ==========")
print("Static source inspection only.")
  -  Studio
  02:36:02.183  ========== SCAN 15: MODULE SOURCES ==========  -  Edit
  02:36:02.183  
========== FULL SOURCE: ReplicatedStorage.SharedModules.DataAccess ==========  -  Edit
  02:36:02.184  SOURCE LENGTH: 1957  -  Edit
  02:36:02.184  -- Decompiled with Potassium's decompiler.

local RunService = game:GetService("RunService");
local Players = game:GetService("Players");
local u1 = RunService:IsServer();
local u2;

if u1 then
    u2 = nil;
else
    u2 = Players.LocalPlayer or nil;
end;

local u3;

if u1 then
    u3 = nil;
else
    u3 = require(script.Parent.ClientData) or nil;
end;

local u4 = nil;
local u5 = {};

local function GetServerService() -- Line: 30
    -- upvalues: u4 (ref)
    if u4 == nil then
        u4 = require(game:GetService("ServerStorage").Modules.PlayerDataService);
    end;

    return u4;
end;

function u5.Get(p6) -- Line: 38
    -- upvalues: u1 (copy), u4 (ref), u2 (copy), u3 (copy)
    if u1 then
        if u4 == nil then
            u4 = require(game:GetService("ServerStorage").Modules.PlayerDataService);
        end;

        return u4.Get(p6);
    end;

    if p6 == u2 then
        return u3.GetData();
    end;

    return u3.GetPublic(p6);
end;

function u5.Wait(p7, p8) -- Line: 49
    -- upvalues: u1 (copy), u4 (ref), Players (copy), u2 (copy), u3 (copy)
    if not u1 then
        if p7 == u2 then
            return u3.WaitForLoaded();
        end;

        return u3.WaitForPublic(p7, p8);
    end;

    if u4 == nil then
        u4 = require(game:GetService("ServerStorage").Modules.PlayerDataService);
    end;

    local v9 = u4;
    local v10 = os.clock() + (p8 or 120);

    while v9.Get(p7) == nil and (os.clock() < v10 and p7.Parent == Players) do
        task.wait(0.1);
    end;

    return v9.Get(p7);
end;

function u5.GetValue(p11, ...) -- Line: 66
    -- upvalues: u5 (copy)
    local v12 = u5.Get(p11);

    for i = 1, select("#", ...) do
        if type(v12) ~= "table" then
            return nil;
        end;

        v12 = v12[select(i, ...)];
        local _ = i;
    end;

    return v12;
end;

function u5.IsLocal(p13) -- Line: 78
    -- upvalues: u1 (copy), u2 (copy)
    return not u1 and p13 == u2;
end;

return u5;  -  Edit
  02:36:02.184  
========== FULL SOURCE: ReplicatedStorage.SharedModules.PetsService ==========  -  Edit
  02:36:02.184  SOURCE LENGTH: 10629  -  Edit
  02:36:02.184  -- Decompiled with Potassium's decompiler.

local ReplicatedStorage = game:GetService("ReplicatedStorage");
local RunService = game:GetService("RunService");
local SharedModules = ReplicatedStorage.SharedModules;
local ExtraFunctions = require(SharedModules.ExtraFunctions);
local BoostModule = require(SharedModules.BoostModule);
local DataAccess = require(SharedModules.DataAccess);
local ShadowStats = require(ReplicatedStorage.Indexer.ShadowStats);
local __Pets = workspace.__Main:WaitForChild("__Pets");
local u1 = RunService:IsServer();
local Buffs = ShadowStats.AtkSpeed.Buffs;
local u2 = {
    AttackDelay = 0.5,
    MinAttackDelay = 0.1,
    SwiftnessBonus = 0.07,
    AbyssalFocusHits = 1,
    PreUltPause = 0.1,
    PostUltPause = 0.5,
    DamageDelay = 0.1,
    MinUltDelay = 0.1,
    MaxUltDelay = 3,
    Frame = 0.016666666666666666
};
local u3 = setmetatable({}, {
    __mode = "k"
});
local u4 = {
    TELEPORT_MIN_SPEED = 170
};

local function GetPlayerFolder(p5) -- Line: 74
    -- upvalues: __Pets (copy)
    if p5 then
        p5 = __Pets:FindFirstChild((tostring(p5.UserId)));
    end;

    return p5;
end;

local function GetBuffedRange(p6) -- Line: 78
    -- upvalues: u3 (copy), ExtraFunctions (copy), BoostModule (copy)
    local os_clock_ret = os.clock();
    local v7 = u3[p6];

    if v7 and os_clock_ret - v7.At < 0.5 then
        return v7.Value;
    end;

    local v8 = 60 * ExtraFunctions.GetStatsBuff(p6, "ShadowRange");
    local v9 = BoostModule.GuildBoost(p6);

    if v9 and v9.PetRange then
        v8 = v8 + v9.PetRange * 2;
    end;

    local v10 = v8 + BoostModule.GuildUpgradeBonus(p6, "Pathfinders", v9);
    u3[p6] = {
        Value = v10,
        At = os_clock_ret
    };

    return v10;
end;

function u4.GetRange(p11, p12) -- Line: 96
    -- upvalues: ReplicatedStorage (copy), GetBuffedRange (copy)
    if ReplicatedStorage:GetAttribute("RangeCurse") == true then
        return 45;
    end;

    local __Infos = ReplicatedStorage:FindFirstChild("__Infos");

    if __Infos then
        __Infos = __Infos:FindFirstChild("__TrialModifiers");
    end;

    if __Infos and __Infos:GetAttribute("SealRange") ~= nil then
        return 30;
    end;

    local v13 = GetBuffedRange(p12);

    if ReplicatedStorage:GetAttribute("InTimeTrial") == true then
        v13 = math.clamp(v13, 0, 250);
    end;

    return v13;
end;

function u4.GetPetSpeed(p14, p15) -- Line: 111
    -- upvalues: ShadowStats (copy)
    local v16 = 32 * (p15 or 1);

    if type(p14) ~= "table" then
        return v16;
    end;

    local Stats = p14.Stats;

    if type(Stats) == "table" then
        v16 = v16 * (ShadowStats.Speed.Buffs[Stats.Speed] or 1);
    end;

    if p14.Enchanted == true and type(p14.Enchants) == "table" then
        v16 = v16 * (1 + 0.05 * (p14.Enchants.SpecterAgility or 0));
    end;

    return v16;
end;

function u4.GetTravelSpeed(p17, p18) -- Line: 128
    -- upvalues: u4 (copy)
    local PetSpeed = u4.GetPetSpeed(p17, p18);

    return math.clamp(PetSpeed, 50, 450);
end;

function u4.GetTravelTime(p19, p20) -- Line: 133
    return math.max(p19 - 5, 0) / p20 + 0.05 + p20 * 0.00025;
end;

function u4.GetPetsEquipped(p21, p22) -- Line: 137
    -- upvalues: DataAccess (copy)
    local v23 = DataAccess.Get(p22);
    local v24 = v23 and v23.Equips and v23.Equips.Pets;

    if type(v24) ~= "table" then
        return 0;
    end;

    local v25 = 0;

    for _ in v24 do
        v25 = v25 + 1;
    end;

    return v25;
end;

function u4.IsANewTarget(p26, p27, p28) -- Line: 150
    -- upvalues: __Pets (copy)
    if p27 then
        p27 = __Pets:FindFirstChild((tostring(p27.UserId)));
    end;

    if p27 == nil then
        return true;
    end;

    for _, child in p27:GetChildren() do
        if child:GetAttribute("Target") == p28 then
            return false;
        end;
    end;

    return true;
end;

function u4.GetPetList(p29, p30, p31, p32) -- Line: 162
    -- upvalues: __Pets (copy)
    if p30 then
        p30 = __Pets:FindFirstChild((tostring(p30.UserId)));
    end;

    if p30 == nil then
        return {};
    end;

    local v33 = {};

    for _, child in p30:GetChildren() do
        local Attribute = child:GetAttribute("Target");

        if p31 == "All" or p31 == "EquippedWithoutTarget" and Attribute == nil or p31 == "AttackingThisEnemy" and Attribute == p32 then
            table.insert(v33, child.Name);
        end;
    end;

    return v33;
end;

function u4.GetCurrentTargets(p34, p35) -- Line: 176
    -- upvalues: __Pets (copy)
    if p35 then
        p35 = __Pets:FindFirstChild((tostring(p35.UserId)));
    end;

    if p35 == nil then
        return {};
    end;

    local v36 = {};
    local v37 = {};

    for _, child in p35:GetChildren() do
        local Attribute = child:GetAttribute("Target");

        if Attribute and not v36[Attribute] then
            v36[Attribute] = true;
            table.insert(v37, Attribute);
        end;
    end;

    return v37;
end;

local function NearestTarget(p38, p39) -- Line: 193
    local Parent = p39.Parent;
    local Position = p39.Position;
    local v40 = (1 / 0);
    local v41 = nil;

    for i in p38 do
        if i ~= p39.Name then
            local v42;

            if Parent then
                v42 = Parent:FindFirstChild(i);
            else
                v42 = Parent;
            end;

            if v42 then
                local Magnitude = (v42.Position - Position).Magnitude;

                if Magnitude < v40 then
                    v41 = v42;
                    v40 = Magnitude;
                end;
            end;
        end;
    end;

    return v41;
end;

function u4.GetNearestEnemy(p43, p44, p45) -- Line: 211
    -- upvalues: u4 (copy), NearestTarget (copy)
    local v46 = {};

    for _, v in u4:GetCurrentTargets(p44) do
        v46[v] = true;
    end;

    return NearestTarget(v46, p45);
end;

function u4.GetPetAttackingThisEnemy(p47, p48, p49) -- Line: 219
    -- upvalues: u4 (copy)
    local NearestEnemy = u4:GetNearestEnemy(p48, p49);

    return NearestEnemy == nil and {} or u4:GetPetList(p48, "AttackingThisEnemy", NearestEnemy.Name);
end;

function u4.GetPetToAttack(p50, p51, p52) -- Line: 226
    -- upvalues: __Pets (copy), NearestTarget (copy)
    if p51 then
        p51 = __Pets:FindFirstChild((tostring(p51.UserId)));
    end;

    if p51 == nil then
        return true, {};
    end;

    local Name = p52.Name;
    local v53 = {};
    local v54 = {};
    local v55 = {};

    for _, child in p51:GetChildren() do
        local Attribute = child:GetAttribute("Target");

        if Attribute == nil then
            table.insert(v55, child.Name);
        else
            local v56 = v53[Attribute];

            if v56 == nil then
                v56 = {};
                v53[Attribute] = v56;
            end;

            table.insert(v56, child.Name);

            if Attribute == Name then
                table.insert(v54, child.Name);
            end;
        end;
    end;

    if #v55 > 0 then
        return true, v55;
    end;

    if v53[Name] ~= nil then
        return false, v54;
    end;

    local v57 = NearestTarget(v53, p52);

    return true, v57 and v53[v57.Name] or {};
end;

function u4.RetreatPet(p58, p59, p60, p61) -- Line: 267
    -- upvalues: u1 (copy)
    if u1 and p61 then
        require(game:GetService("ServerStorage").Modules.EnemyModule):RemovePet(p61, p60);
    end;

    if p59 then
        p59:SetAttribute("Target", nil);
    end;
end;

function u4.AttackingThisEnemy(p62, p63) -- Line: 278
    -- upvalues: __Pets (copy)
    if p62 then
        p62 = __Pets:FindFirstChild((tostring(p62.UserId)));
    end;

    if p62 == nil then
        return false;
    end;

    for _, child in p62:GetChildren() do
        if child:GetAttribute("Target") == p63 then
            return true;
        end;
    end;

    return false;
end;

function u4.AllPetsAttacking(p64) -- Line: 290
    -- upvalues: u4 (copy), __Pets (copy)
    local PetsEquipped = u4:GetPetsEquipped(p64);

    if PetsEquipped == 0 then
        return false;
    end;

    if p64 then
        p64 = __Pets:FindFirstChild((tostring(p64.UserId)));
    end;

    if p64 == nil then
        return false;
    end;

    local v65 = 0;

    for _, child in p64:GetChildren() do
        if child:GetAttribute("Target") == nil then
            return false;
        end;

        v65 = v65 + 1;
    end;

    return PetsEquipped <= v65;
end;

function u4.MaxPetsEquipped(p66) -- Line: 307
    -- upvalues: u4 (copy)
    return u4:GetPetsEquipped(p66) >= (p66:GetAttribute("MaxPetEquips") or 0);
end;

u4.HIT_TIMING = u2;

function u4.GetAttackDelay(p67) -- Line: 316
    -- upvalues: u2 (copy), Buffs (copy)
    local v68 = type(p67) == "table" and type(p67.Stats) == "table" and (p67.Stats or {}) or {};
    local v69 = type(p67) == "table" and type(p67.Enchants) == "table" and (p67.Enchants or {}) or {};
    local math_max_ret = math.max(u2.AttackDelay / (Buffs[v68.AtkSpeed] or 1), u2.MinAttackDelay);

    if v69.PhantomSwiftness ~= nil then
        local v70 = math_max_ret / (1 + u2.SwiftnessBonus * (tonumber(v69.PhantomSwiftness) or 0));
        math_max_ret = math.max(v70, u2.MinAttackDelay);
    end;

    return math_max_ret;
end;

function u4.GetUltHits(p71, p72, p73) -- Line: 327
    -- upvalues: u2 (copy)
    local v74 = 0;

    if type(p73) == "number" then
        v74 = v74 + math.abs(p73);
    elseif p73 == true then
        v74 = v74 + 1;
    end;

    local v75 = type(p72) == "table" and type(p72.Enchants) == "table" and (p72.Enchants or {}) or {};

    if (tonumber(v75.AbyssalFocus) or 0) >= 1 then
        v74 = v74 + u2.AbyssalFocusHits;
    end;

    return math.max(1, (p71 and p71.HitsToUlt or 1) - v74);
end;

function u4.GetHitsPerSecond(p76, p77, p78) -- Line: 347
    -- upvalues: u2 (copy), u4 (copy)
    local Frame = u2.Frame;
    local AttackDelay = u4.GetAttackDelay(p77);
    local math_max_ret = math.max(AttackDelay, Frame);
    local UltHits = u4.GetUltHits(p76, p77, p78);
    local math_max_ret2 = math.max(1, p76 and (p76.UltTicks or 1) or 1);
    local math_max_ret3 = math.max(p76 and (p76.TickDelay or 0) or 0, Frame);
    local v79 = math.clamp(p76 and p76.DamageDelay or u2.DamageDelay, u2.MinUltDelay, u2.MaxUltDelay) + math_max_ret2 * math_max_ret3;
    local v80 = UltHits * math_max_ret + v79 + u2.PostUltPause;
    local v81 = UltHits + math_max_ret2;

    return v81 / v80, {
        AtkDelay = math_max_ret,
        UltHits = UltHits,
        UltTicks = math_max_ret2,
        UltTime = v79,
        Cycle = v80,
        Hits = v81
    };
end;

return u4;  -  Edit
  02:36:02.186  
========== BRANCH CONTEXT: ReplicatedStorage.SharedModules.DamageFunctions ==========  -  Edit
  02:36:02.186    ...  -  Edit
  02:36:02.186  L15: local ThirdWeapon = require(SharedModules.ThirdWeapon);  -  Edit
  02:36:02.186  L16: local v3;  -  Edit
  02:36:02.186  L17:   -  Edit
  02:36:02.186  L18: if v2 then  -  Edit
  02:36:02.186  L19:     v3 = require(game:GetService("ServerStorage").Modules.PlayerDataService);  -  Edit
  02:36:02.186  L20: else  -  Edit
  02:36:02.186  L21:     v3 = nil;  -  Edit
  02:36:02.186  L22: end;  -  Edit
  02:36:02.186  L23:   -  Edit
  02:36:02.186  L24: local BalanceInfo = require(Indexer.BalanceInfo);  -  Edit
  02:36:02.186  L25: local Info = require(Indexer.StatsInfo).Info;  -  Edit
  02:36:02.186  L26: local Titles = require(Indexer.TitleInfo).Titles;  -  Edit
  02:36:02.186  L27: local WeaponsInfo = require(Indexer.WeaponsInfo);  -  Edit
  02:36:02.186  L28: local PetsInfo = require(Indexer.PetsInfo);  -  Edit
  02:36:02.186  L29: local ShadowStats = require(Indexer.ShadowStats);  -  Edit
  02:36:02.186  L30: local Talents = require(Indexer.Talents);  -  Edit
  02:36:02.186    ...  -  Edit
  02:36:02.186  L70:         end;  -  Edit
  02:36:02.186  L71:     end;  -  Edit
  02:36:02.186  L72:   -  Edit
  02:36:02.186  L73:     if not v17 then  -  Edit
  02:36:02.186  L74:         table.insert(v6, v16);  -  Edit
  02:36:02.186  L75:     end;  -  Edit
  02:36:02.186  L76: end;  -  Edit
  02:36:02.186  L77:   -  Edit
  02:36:02.186  L78: local table_freeze_ret = table.freeze({});  -  Edit
  02:36:02.186  L79: local u18 = InfiniteMath.new(0);  -  Edit
  02:36:02.186  L80: local table_freeze_ret2 = table.freeze({  -  Edit
  02:36:02.186  L81:     Weapon = 1,  -  Edit
  02:36:02.187  L82:     Shadow = 1,  -  Edit
  02:36:02.187  L83:     WeaponLevel = 0,  -  Edit
  02:36:02.187  L84:     LevelsPet = 0,  -  Edit
  02:36:02.187  L85:     Awaken = 1,  -  Edit
  02:36:02.187    ...  -  Edit
  02:36:02.187  L189:     local v34 = u24[p33];  -  Edit
  02:36:02.187  L190:   -  Edit
  02:36:02.187  L191:     if v34 ~= nil then  -  Edit
  02:36:02.187  L192:         return v34;  -  Edit
  02:36:02.187  L193:     end;  -  Edit
  02:36:02.187  L194:   -  Edit
  02:36:02.187  L195:     local v35;  -  Edit
  02:36:02.187  L196:   -  Edit
  02:36:02.187  L197:     if p33 >= 15 then  -  Edit
  02:36:02.187  L198:         v35 = 2.45 + p33 * 0.45;  -  Edit
  02:36:02.187  L199:     else  -  Edit
  02:36:02.187  L200:         v35 = p33 >= 13 and 9 or (p33 >= 11 and 6 or (p33 >= 9 and 4 or (p33 == 8 and 2.8 or 2.45)));  -  Edit
  02:36:02.187  L201:     end;  -  Edit
  02:36:02.187  L202:   -  Edit
  02:36:02.187  L203:     local v36 = InfiniteMath.new(v35) ^ (p33 - 1);  -  Edit
  02:36:02.187  L204:     u20 = u20 + 1;  -  Edit
  02:36:02.187    ...  -  Edit
  02:36:02.187  L212:   -  Edit
  02:36:02.187  L213:     u24[p33] = v36;  -  Edit
  02:36:02.187  L214:   -  Edit
  02:36:02.187  L215:     return v36;  -  Edit
  02:36:02.187  L216: end;  -  Edit
  02:36:02.187  L217:   -  Edit
  02:36:02.187  L218: local function PowWeaponUp(p37) -- Line: 231  -  Edit
  02:36:02.187  L219:     -- upvalues: u21 (copy), InfiniteMath (copy), WeaponDamagePow (copy), u20 (ref), u24 (copy), u25 (copy)  -  Edit
  02:36:02.187  L220:     local v38 = u21[p37];  -  Edit
  02:36:02.187  L221:   -  Edit
  02:36:02.187  L222:     if v38 ~= nil then  -  Edit
  02:36:02.187  L223:         return v38;  -  Edit
  02:36:02.187  L224:     end;  -  Edit
  02:36:02.187  L225:   -  Edit
  02:36:02.187  L226:     local v39;  -  Edit
  02:36:02.187  L227:   -  Edit
  02:36:02.187  L228:     if p37 <= 0 then  -  Edit
  02:36:02.187  L229:         v39 = InfiniteMath.new(1);  -  Edit
  02:36:02.187  L230:     elseif p37 < 2500 then  -  Edit
  02:36:02.187  L231:         v39 = InfiniteMath.new(WeaponDamagePow) ^ p37;  -  Edit
  02:36:02.187  L232:     else  -  Edit
  02:36:02.187  L233:         v39 = InfiniteMath.new(WeaponDamagePow) ^ 2500 * InfiniteMath.new(1.0357) ^ (p37 - 2500);  -  Edit
  02:36:02.187  L234:     end;  -  Edit
  02:36:02.187  L235:   -  Edit
  02:36:02.187    ...  -  Edit
  02:36:02.187  L244:   -  Edit
  02:36:02.187  L245:     u21[p37] = v39;  -  Edit
  02:36:02.187  L246:   -  Edit
  02:36:02.188  L247:     return v39;  -  Edit
  02:36:02.188  L248: end;  -  Edit
  02:36:02.188  L249:   -  Edit
  02:36:02.188  L250: local function PowShadow(p40, p41) -- Line: 251  -  Edit
  02:36:02.188  L251:     -- upvalues: u25 (copy), InfiniteMath (copy), u20 (ref), u24 (copy), u21 (copy)  -  Edit
  02:36:02.188  L252:     local v42 = u25[p41];  -  Edit
  02:36:02.188  L253:   -  Edit
  02:36:02.188  L254:     if v42 then  -  Edit
  02:36:02.188  L255:         v42 = v42[p40];  -  Edit
  02:36:02.188  L256:     end;  -  Edit
  02:36:02.188  L257:   -  Edit
  02:36:02.188  L258:     if v42 ~= nil then  -  Edit
  02:36:02.188  L259:         return v42;  -  Edit
  02:36:02.188  L260:     end;  -  Edit
  02:36:02.188  L261:   -  Edit
  02:36:02.188  L262:     local v43 = p41 * 3 / 8000;  -  Edit
  02:36:02.188  L263:     local v44;  -  Edit
  02:36:02.188  L264:   -  Edit
  02:36:02.188  L265:     if p40 < 4100 then  -  Edit
  02:36:02.188  L266:         v44 = InfiniteMath.new(1.08713 + v43) ^ (p40 - 1);  -  Edit
  02:36:02.188  L267:     else  -  Edit
  02:36:02.188  L268:         v44 = InfiniteMath.new(1.08713 + v43) ^ 4099 * InfiniteMath.new(1.03 + v43) ^ (p40 - 4100);  -  Edit
  02:36:02.188  L269:     end;  -  Edit
  02:36:02.188  L270:   -  Edit
  02:36:02.188  L271:     u20 = u20 + 1;  -  Edit
  02:36:02.188    ...  -  Edit
  02:36:02.188  L286:   -  Edit
  02:36:02.188  L287:     v45[p40] = v44;  -  Edit
  02:36:02.188  L288:   -  Edit
  02:36:02.188  L289:     return v44;  -  Edit
  02:36:02.188  L290: end;  -  Edit
  02:36:02.188  L291:   -  Edit
  02:36:02.188  L292: local function RarityShadow(p46) -- Line: 275  -  Edit
  02:36:02.188  L293:     -- upvalues: u26 (copy), PetsInfo (copy), RarityDamageMultiplier (copy)  -  Edit
  02:36:02.188  L294:     local v47 = u26[p46];  -  Edit
  02:36:02.188  L295:   -  Edit
  02:36:02.188  L296:     if v47 == nil then  -  Edit
  02:36:02.188  L297:         local v48 = PetsInfo[p46];  -  Edit
  02:36:02.188  L298:   -  Edit
  02:36:02.188  L299:         if v48 == nil then  -  Edit
  02:36:02.188  L300:             return 1;  -  Edit
  02:36:02.188  L301:         end;  -  Edit
  02:36:02.188    ...  -  Edit
  02:36:02.188  L304:         u26[p46] = v47;  -  Edit
  02:36:02.188  L305:     end;  -  Edit
  02:36:02.188  L306:   -  Edit
  02:36:02.188  L307:     return v47;  -  Edit
  02:36:02.188  L308: end;  -  Edit
  02:36:02.188  L309:   -  Edit
  02:36:02.188  L310: local function RarityWeapon(p49) -- Line: 288  -  Edit
  02:36:02.188  L311:     -- upvalues: u22 (copy), WeaponsInfo (copy), RarityDamageMultiplierWeapons (copy)  -  Edit
  02:36:02.189  L312:     local v50 = u22[p49];  -  Edit
  02:36:02.189  L313:   -  Edit
  02:36:02.189  L314:     if v50 == nil then  -  Edit
  02:36:02.189  L315:         local v51 = WeaponsInfo[p49];  -  Edit
  02:36:02.189  L316:   -  Edit
  02:36:02.189  L317:         if v51 == nil then  -  Edit
  02:36:02.189  L318:             return 1;  -  Edit
  02:36:02.189  L319:         end;  -  Edit
  02:36:02.189    ...  -  Edit
  02:36:02.189  L322:         u22[p49] = v50;  -  Edit
  02:36:02.189  L323:     end;  -  Edit
  02:36:02.189  L324:   -  Edit
  02:36:02.189  L325:     return v50;  -  Edit
  02:36:02.189  L326: end;  -  Edit
  02:36:02.189  L327:   -  Edit
  02:36:02.189  L328: local function CatalogDamage(p52) -- Line: 302  -  Edit
  02:36:02.189  L329:     -- upvalues: WeaponsInfo (copy), ForgeRules (copy)  -  Edit
  02:36:02.189  L330:     local v53 = WeaponsInfo[p52];  -  Edit
  02:36:02.189  L331:   -  Edit
  02:36:02.189  L332:     return v53 == nil and 1 or (v53.ForgeDamage ~= true and (v53.Damage or 1) or ForgeRules.CatalogDamage(v53));  -  Edit
  02:36:02.189  L333: end;  -  Edit
  02:36:02.189  L334:   -  Edit
  02:36:02.189  L335: local function SharpenedBase(p54, p55, p56) -- Line: 314  -  Edit
  02:36:02.189  L336:     -- upvalues: u8 (copy), u7 (copy), InfiniteMath (copy)  -  Edit
  02:36:02.189  L337:     local Enchants = p54.Enchants;  -  Edit
  02:36:02.189  L338:   -  Edit
  02:36:02.189  L339:     if not p54.Enchanted or type(Enchants) ~= "table" then  -  Edit
  02:36:02.189  L340:         return p55, nil;  -  Edit
  02:36:02.189  L341:     end;  -  Edit
  02:36:02.189  L342:   -  Edit
  02:36:02.189  L343:     local v57 = Enchants.Sharpness or 0;  -  Edit
  02:36:02.189  L344:     local v58;  -  Edit
  02:36:02.189    ...  -  Edit
  02:36:02.189  L359: local function AffinityMult(p59) -- Line: 330  -  Edit
  02:36:02.189  L360:     -- upvalues: u10 (copy)  -  Edit
  02:36:02.189  L361:     if type(p59) == "number" and p59 > 0 then  -  Edit
  02:36:02.189  L362:         return u10[p59];  -  Edit
  02:36:02.189  L363:     end;  -  Edit
  02:36:02.189  L364:   -  Edit
  02:36:02.189  L365:     return nil;  -  Edit
  02:36:02.189  L366: end;  -  Edit
  02:36:02.189  L367:   -  Edit
  02:36:02.189  L368: local function Log10(p60) -- Line: 338  -  Edit
  02:36:02.189  L369:     if type(p60) == "number" then  -  Edit
  02:36:02.189  L370:         return p60 <= 0 and (-1 / 0) or math.log10(p60);  -  Edit
  02:36:02.189  L371:     end;  -  Edit
  02:36:02.189  L372:   -  Edit
  02:36:02.189  L373:     local first = p60.first;  -  Edit
  02:36:02.189  L374:     local second = p60.second;  -  Edit
  02:36:02.189    ...  -  Edit
  02:36:02.190  L398:         return BoostCap;  -  Edit
  02:36:02.190  L399:     end;  -  Edit
  02:36:02.190  L400:   -  Edit
  02:36:02.190  L401:     return v66;  -  Edit
  02:36:02.190  L402: end;  -  Edit
  02:36:02.190  L403:   -  Edit
  02:36:02.190  L404: local function WeaponRaw(p67, p68, p69, p70) -- Line: 372  -  Edit
  02:36:02.190  L405:     -- upvalues: InfiniteMath (copy), PowWeapon (copy), PowWeaponUp (copy)  -  Edit
  02:36:02.190  L406:     local v71;  -  Edit
  02:36:02.190  L407:   -  Edit
  02:36:02.190  L408:     if type(p67) == "number" then  -  Edit
  02:36:02.190  L409:         local v72 = p67 * p70;  -  Edit
  02:36:02.190  L410:   -  Edit
  02:36:02.190  L411:         if v72 == v72 and (v72 < (1 / 0) and v72 > (-1 / 0)) then  -  Edit
  02:36:02.190  L412:             v71 = InfiniteMath.new(v72);  -  Edit
  02:36:02.190  L413:   -  Edit
  02:36:02.190  L414:             return v71 * PowWeapon(p68) * PowWeaponUp(p69);  -  Edit
  02:36:02.190  L415:         end;  -  Edit
  02:36:02.190  L416:   -  Edit
  02:36:02.190  L417:         if type(p67) ~= "table" then  -  Edit
  02:36:02.190  L418:             if type(p67) == "number" then  -  Edit
  02:36:02.190  L419:                 if p67 == (1 / 0) then  -  Edit
  02:36:02.190  L420:                     p67 = InfiniteMath.new("1.79e308");  -  Edit
  02:36:02.190  L421:                 elseif p67 == p67 then  -  Edit
  02:36:02.190  L422:                     p67 = InfiniteMath.new(p67);  -  Edit
  02:36:02.190  L423:                 else  -  Edit
  02:36:02.190  L424:                     p67 = InfiniteMath.new(0);  -  Edit
  02:36:02.190  L425:                 end;  -  Edit
  02:36:02.190  L426:             else  -  Edit
  02:36:02.190    ...  -  Edit
  02:36:02.190  L443:   -  Edit
  02:36:02.190  L444:     v71 = p67 * p70;  -  Edit
  02:36:02.190  L445:   -  Edit
  02:36:02.190  L446:     return v71 * PowWeapon(p68) * PowWeaponUp(p69);  -  Edit
  02:36:02.190  L447: end;  -  Edit
  02:36:02.190  L448:   -  Edit
  02:36:02.190  L449: local function PetRaw(p73, p74, p75, p76, p77, p78, p79, p80) -- Line: 377  -  Edit
  02:36:02.190  L450:     -- upvalues: Buffs2 (copy), Buffs (copy), u26 (copy), PetsInfo (copy), RarityDamageMultiplier (copy), BoostModule (copy), RankDamageMultiplier (copy), InfiniteMath (copy), PowShadow (copy)  -  Edit
  02:36:02.190  L451:     local v81 = p78 or (p76.Rank or 1);  -  Edit
  02:36:02.190  L452:     local v82 = (p77 or (p76.Level or 1)) + p74.LevelsPet;  -  Edit
  02:36:02.190  L453:     local v83 = 1;  -  Edit
  02:36:02.190  L454:     local Stats = p76.Stats;  -  Edit
  02:36:02.190  L455:     local v84, v85;  -  Edit
  02:36:02.190  L456:   -  Edit
  02:36:02.190  L457:     if type(Stats) == "table" then  -  Edit
  02:36:02.190  L458:         if p79 then  -  Edit
  02:36:02.190    ...  -  Edit
  02:36:02.190  L502:     if type(v90) == "number" then  -  Edit
  02:36:02.190  L503:         local v103 = v90 * v88;  -  Edit
  02:36:02.190  L504:   -  Edit
  02:36:02.191  L505:         if v103 == v103 and (v103 < (1 / 0) and v103 > (-1 / 0)) then  -  Edit
  02:36:02.191  L506:             v91 = InfiniteMath.new(v103);  -  Edit
  02:36:02.191  L507:             v92 = v91 * PowShadow(v82, v81);  -  Edit
  02:36:02.191  L508:   -  Edit
  02:36:02.191  L509:             if not p79 then  -  Edit
  02:36:02.191  L510:                 v93 = p74.BoostCap;  -  Edit
  02:36:02.191  L511:   -  Edit
  02:36:02.191  L512:                 if v93 == nil or (v82 <= 0 or v82 >= 4100) then  -  Edit
  02:36:02.191  L513:                     return v92;  -  Edit
  02:36:02.191  L514:                 end;  -  Edit
  02:36:02.191  L515:   -  Edit
  02:36:02.191  L516:                 if v92 >= v93 then  -  Edit
  02:36:02.191  L517:                     return v92;  -  Edit
  02:36:02.191  L518:                 end;  -  Edit
  02:36:02.191  L519:   -  Edit
  02:36:02.191  L520:                 v94 = v82 / 4100;  -  Edit
  02:36:02.191  L521:                 v95 = v92 * 10 ^ (80 * v94 * (1 - v94));  -  Edit
  02:36:02.191  L522:   -  Edit
  02:36:02.191  L523:                 if v93 < v95 then  -  Edit
  02:36:02.191  L524:                     return v93;  -  Edit
  02:36:02.191  L525:                 end;  -  Edit
  02:36:02.191  L526:   -  Edit
  02:36:02.191  L527:                 return v95;  -  Edit
  02:36:02.191  L528:             end;  -  Edit
  02:36:02.191  L529:   -  Edit
  02:36:02.191  L530:             v96 = (p75.HitDMG or 1) * (RankDamageMultiplier[v81] or 1);  -  Edit
  02:36:02.191  L531:             v97 = type(Stats) == "table" and (Buffs[Stats.Power] or 1) or 1;  -  Edit
  02:36:02.191  L532:             v98 = v90 * v84 * 2 / (v96 * v97);  -  Edit
  02:36:02.191  L533:             v99 = p74.BoostCap;  -  Edit
  02:36:02.191  L534:   -  Edit
  02:36:02.191  L535:             if v99 == nil or (v82 <= 0 or v82 >= 4100) then  -  Edit
  02:36:02.191  L536:                 return v92;  -  Edit
  02:36:02.191  L537:             end;  -  Edit
  02:36:02.191  L538:   -  Edit
  02:36:02.191  L539:             if v98 ~= 1 then  -  Edit
  02:36:02.191  L540:                 v99 = v99 * v98;  -  Edit
  02:36:02.191  L541:             end;  -  Edit
  02:36:02.191  L542:   -  Edit
  02:36:02.191  L543:             if v92 >= v99 then  -  Edit
  02:36:02.191  L544:                 return v92;  -  Edit
  02:36:02.191  L545:             end;  -  Edit
  02:36:02.191  L546:   -  Edit
  02:36:02.191  L547:             v100 = v82 / 4100;  -  Edit
  02:36:02.191  L548:             v101 = v92 * 10 ^ (80 * v100 * (1 - v100));  -  Edit
  02:36:02.191  L549:   -  Edit
  02:36:02.191  L550:             if v99 < v101 then  -  Edit
  02:36:02.191  L551:                 return v99;  -  Edit
  02:36:02.191  L552:             end;  -  Edit
  02:36:02.191  L553:   -  Edit
  02:36:02.191  L554:             return v101;  -  Edit
  02:36:02.191  L555:         end;  -  Edit
  02:36:02.191  L556:   -  Edit
  02:36:02.192  L557:         if type(v90) == "table" then  -  Edit
  02:36:02.192  L558:             v102 = v90;  -  Edit
  02:36:02.192  L559:         elseif type(v90) == "number" then  -  Edit
  02:36:02.192  L560:             if v90 == (1 / 0) then  -  Edit
  02:36:02.192  L561:                 v102 = InfiniteMath.new("1.79e308");  -  Edit
  02:36:02.192  L562:             elseif v90 == v90 then  -  Edit
  02:36:02.192  L563:                 v102 = InfiniteMath.new(v90);  -  Edit
  02:36:02.192  L564:             else  -  Edit
  02:36:02.192  L565:                 v102 = InfiniteMath.new(0);  -  Edit
  02:36:02.192  L566:             end;  -  Edit
  02:36:02.192    ...  -  Edit
  02:36:02.192  L588:         v93 = p74.BoostCap;  -  Edit
  02:36:02.192  L589:   -  Edit
  02:36:02.192  L590:         if v93 == nil or (v82 <= 0 or v82 >= 4100) then  -  Edit
  02:36:02.192  L591:             return v92;  -  Edit
  02:36:02.192  L592:         end;  -  Edit
  02:36:02.192  L593:   -  Edit
  02:36:02.192  L594:         if v92 >= v93 then  -  Edit
  02:36:02.192  L595:             return v92;  -  Edit
  02:36:02.192  L596:         end;  -  Edit
  02:36:02.192  L597:   -  Edit
  02:36:02.192  L598:         v94 = v82 / 4100;  -  Edit
  02:36:02.192  L599:         v95 = v92 * 10 ^ (80 * v94 * (1 - v94));  -  Edit
  02:36:02.192  L600:   -  Edit
  02:36:02.192  L601:         if v93 < v95 then  -  Edit
  02:36:02.192  L602:             return v93;  -  Edit
  02:36:02.192  L603:         end;  -  Edit
  02:36:02.192  L604:   -  Edit
  02:36:02.192  L605:         return v95;  -  Edit
  02:36:02.192  L606:     end;  -  Edit
  02:36:02.192  L607:   -  Edit
  02:36:02.192  L608:     v96 = (p75.HitDMG or 1) * (RankDamageMultiplier[v81] or 1);  -  Edit
  02:36:02.192  L609:     v97 = type(Stats) == "table" and (Buffs[Stats.Power] or 1) or 1;  -  Edit
  02:36:02.192  L610:     v98 = v90 * v84 * 2 / (v96 * v97);  -  Edit
  02:36:02.192  L611:     v99 = p74.BoostCap;  -  Edit
  02:36:02.192  L612:   -  Edit
  02:36:02.192  L613:     if v99 == nil or (v82 <= 0 or v82 >= 4100) then  -  Edit
  02:36:02.192  L614:         return v92;  -  Edit
  02:36:02.192  L615:     end;  -  Edit
  02:36:02.192  L616:   -  Edit
  02:36:02.192  L617:     if v98 ~= 1 then  -  Edit
  02:36:02.192  L618:         v99 = v99 * v98;  -  Edit
  02:36:02.192  L619:     end;  -  Edit
  02:36:02.192  L620:   -  Edit
  02:36:02.192  L621:     if v92 >= v99 then  -  Edit
  02:36:02.192  L622:         return v92;  -  Edit
  02:36:02.192  L623:     end;  -  Edit
  02:36:02.192  L624:   -  Edit
  02:36:02.192  L625:     v100 = v82 / 4100;  -  Edit
  02:36:02.192  L626:     v101 = v92 * 10 ^ (80 * v100 * (1 - v100));  -  Edit
  02:36:02.192  L627:   -  Edit
  02:36:02.192  L628:     if v99 < v101 then  -  Edit
  02:36:02.193  L629:         return v99;  -  Edit
  02:36:02.193  L630:     end;  -  Edit
  02:36:02.193  L631:   -  Edit
  02:36:02.193  L632:     return v101;  -  Edit
  02:36:02.193  L633: end;  -  Edit
  02:36:02.193  L634:   -  Edit
  02:36:02.193  L635: local function AddBuffs(p104, p105, p106) -- Line: 420  -  Edit
  02:36:02.193  L636:     -- upvalues: u15 (copy)  -  Edit
  02:36:02.193  L637:     for _, v in ipairs(u15) do  -  Edit
  02:36:02.193  L638:         local v107 = p105[v];  -  Edit
  02:36:02.193  L639:   -  Edit
  02:36:02.193  L640:         if v107 then  -  Edit
  02:36:02.193  L641:             if p106 then  -  Edit
  02:36:02.193  L642:                 v107 = v107 * p106;  -  Edit
  02:36:02.193  L643:             end;  -  Edit
  02:36:02.193  L644:   -  Edit
  02:36:02.193  L645:             p104[v] = p104[v] + v107;  -  Edit
  02:36:02.193  L646:         end;  -  Edit
  02:36:02.193  L647:     end;  -  Edit
  02:36:02.193  L648: end;  -  Edit
  02:36:02.193  L649:   -  Edit
  02:36:02.193  L650: local function ReadTalents(p108) -- Line: 431  -  Edit
  02:36:02.193  L651:     -- upvalues: Talents (copy)  -  Edit
  02:36:02.193  L652:     local TalentsLoads = p108.TalentsLoads;  -  Edit
  02:36:02.193    ...  -  Edit
  02:36:02.193  L657:   -  Edit
  02:36:02.193  L658:     local v109 = p108.Equips and p108.Equips.Talents;  -  Edit
  02:36:02.193  L659:   -  Edit
  02:36:02.193  L660:     if v109 then  -  Edit
  02:36:02.193  L661:         v109 = TalentsLoads[v109];  -  Edit
  02:36:02.193  L662:     end;  -  Edit
  02:36:02.193  L663:   -  Edit
  02:36:02.193  L664:     if type(v109) ~= "table" then  -  Edit
  02:36:02.193  L665:         return nil;  -  Edit
  02:36:02.193  L666:     end;  -  Edit
  02:36:02.193  L667:   -  Edit
  02:36:02.193  L668:     local v110 = {};  -  Edit
  02:36:02.193  L669:   -  Edit
  02:36:02.193  L670:     for i, v in pairs(v109) do  -  Edit
  02:36:02.193  L671:         if type(v) == "string" then  -  Edit
  02:36:02.193  L672:             local v111 = Talents[i];  -  Edit
  02:36:02.193  L673:             local v112 = v111 and v111.Skills and v111.Skills[v];  -  Edit
  02:36:02.193  L674:             local v113;  -  Edit
  02:36:02.193  L675:   -  Edit
  02:36:02.193  L676:             if v112 then  -  Edit
  02:36:02.193  L677:                 v113 = v112.Buff;  -  Edit
  02:36:02.193  L678:             else  -  Edit
  02:36:02.193  L679:                 v113 = v112;  -  Edit
  02:36:02.193  L680:             end;  -  Edit
  02:36:02.193  L681:   -  Edit
  02:36:02.193  L682:             if v113 ~= nil and v110[v113] ~= true then  -  Edit
  02:36:02.194  L683:                 if v112.Value == true then  -  Edit
  02:36:02.194  L684:                     v110[v113] = true;  -  Edit
  02:36:02.194  L685:                 else  -  Edit
  02:36:02.194  L686:                     v110[v113] = (v110[v113] or 1) + (tonumber(v112.Value) or 1);  -  Edit
  02:36:02.194  L687:                 end;  -  Edit
  02:36:02.194  L688:             end;  -  Edit
  02:36:02.194  L689:   -  Edit
  02:36:02.194  L690:             if v112 and type(v112.Bonus) == "table" then  -  Edit
  02:36:02.194  L691:                 for i2, v4 in v112.Bonus do  -  Edit
  02:36:02.194  L692:                     if v110[i2] ~= true and tonumber(v4) then  -  Edit
  02:36:02.194  L693:                         v110[i2] = (v110[i2] or 1) + tonumber(v4);  -  Edit
  02:36:02.194  L694:                     end;  -  Edit
  02:36:02.194  L695:                 end;  -  Edit
  02:36:02.194  L696:             end;  -  Edit
  02:36:02.194  L697:         end;  -  Edit
  02:36:02.194  L698:     end;  -  Edit
  02:36:02.194  L699:   -  Edit
  02:36:02.194  L700:     return v110;  -  Edit
  02:36:02.194  L701: end;  -  Edit
  02:36:02.194  L702:   -  Edit
  02:36:02.194  L703: local function TalentValue(p114, p115) -- Line: 471  -  Edit
  02:36:02.194  L704:     return p114 ~= nil and (p114[p115] or 1) or false;  -  Edit
  02:36:02.194  L705: end;  -  Edit
  02:36:02.194  L706:   -  Edit
  02:36:02.194  L707: local function TalentNumber(p116, p117, p118) -- Line: 478  -  Edit
  02:36:02.194  L708:     local v119 = p116 ~= nil and (p116[p117] or 1) or false;  -  Edit
  02:36:02.194  L709:   -  Edit
  02:36:02.194  L710:     if type(v119) == "number" then  -  Edit
  02:36:02.194  L711:         return v119;  -  Edit
  02:36:02.194  L712:     end;  -  Edit
  02:36:02.194  L713:   -  Edit
  02:36:02.194  L714:     return p118;  -  Edit
  02:36:02.194  L715: end;  -  Edit
  02:36:02.194  L716:   -  Edit
  02:36:02.194  L717: local function SlotsOf(p120) -- Line: 484  -  Edit
  02:36:02.194  L718:     -- upvalues: ThirdWeapon (copy), u5 (copy), u14 (copy)  -  Edit
  02:36:02.194  L719:     if ThirdWeapon.InTalents(p120.Talents) then  -  Edit
  02:36:02.194  L720:         return u5;  -  Edit
  02:36:02.194  L721:     end;  -  Edit
  02:36:02.194  L722:   -  Edit
  02:36:02.194  L723:     return u14;  -  Edit
  02:36:02.194  L724: end;  -  Edit
  02:36:02.194  L725:   -  Edit
  02:36:02.194  L726: local function GemPoints(p121) -- Line: 489  -  Edit
  02:36:02.194  L727:     -- upvalues: ThirdWeapon (copy), u5 (copy), u14 (copy), GemsInfo (copy), u9 (copy)  -  Edit
  02:36:02.194  L728:     local v122 = {};  -  Edit
  02:36:02.194  L729:     local Weapons = p121.Inventory.Weapons;  -  Edit
  02:36:02.194  L730:   -  Edit
  02:36:02.194  L731:     if p121.Data.Equips == nil or Weapons == nil then  -  Edit
  02:36:02.194  L732:         return v122;  -  Edit
  02:36:02.195  L733:     end;  -  Edit
  02:36:02.195  L734:   -  Edit
  02:36:02.195  L735:     local l_ipairs = ipairs;  -  Edit
  02:36:02.195  L736:     local v123;  -  Edit
  02:36:02.195  L737:   -  Edit
  02:36:02.195  L738:     if ThirdWeapon.InTalents(p121.Talents) then  -  Edit
  02:36:02.195  L739:         v123 = u5;  -  Edit
  02:36:02.195  L740:     else  -  Edit
  02:36:02.195  L741:         v123 = u14;  -  Edit
  02:36:02.195  L742:     end;  -  Edit
  02:36:02.195  L743:   -  Edit
  02:36:02.195  L744:     for _, v in l_ipairs(v123) do  -  Edit
  02:36:02.195  L745:         local v124 = p121.Equips[v];  -  Edit
  02:36:02.195  L746:   -  Edit
  02:36:02.195  L747:         if v124 then  -  Edit
  02:36:02.195  L748:             if v124 == "" then  -  Edit
  02:36:02.195  L749:                 v124 = false;  -  Edit
  02:36:02.195  L750:             else  -  Edit
  02:36:02.195  L751:                 v124 = Weapons[v124];  -  Edit
  02:36:02.195  L752:             end;  -  Edit
  02:36:02.195  L753:         end;  -  Edit
  02:36:02.195  L754:   -  Edit
  02:36:02.195  L755:         if v124 then  -  Edit
  02:36:02.195  L756:             v124 = v124.Gems;  -  Edit
  02:36:02.195  L757:         end;  -  Edit
  02:36:02.195  L758:   -  Edit
  02:36:02.195  L759:         if type(v124) == "table" then  -  Edit
  02:36:02.195  L760:             for _, v4 in next, v124 do  -  Edit
  02:36:02.195  L761:                 local v125 = GemsInfo[v4];  -  Edit
  02:36:02.195  L762:   -  Edit
  02:36:02.195  L763:                 if v125 then  -  Edit
  02:36:02.195  L764:                     v125 = v125.Buff;  -  Edit
  02:36:02.195  L765:                 end;  -  Edit
  02:36:02.195  L766:   -  Edit
  02:36:02.195  L767:                 if v125 then  -  Edit
  02:36:02.195  L768:                     for _, v5 in pairs(u9) do  -  Edit
  02:36:02.195  L769:                         local v126 = v125[v5];  -  Edit
  02:36:02.195  L770:   -  Edit
  02:36:02.195  L771:                         if type(v126) == "number" then  -  Edit
  02:36:02.195  L772:                             v122[v5] = (v122[v5] or 0) + v126;  -  Edit
  02:36:02.195  L773:                         end;  -  Edit
  02:36:02.195  L774:                     end;  -  Edit
  02:36:02.195  L775:                 end;  -  Edit
  02:36:02.195  L776:             end;  -  Edit
  02:36:02.195  L777:         end;  -  Edit
  02:36:02.195  L778:     end;  -  Edit
  02:36:02.195  L779:   -  Edit
  02:36:02.195  L780:     return v122;  -  Edit
  02:36:02.195  L781: end;  -  Edit
  02:36:02.195  L782:   -  Edit
  02:36:02.195  L783: local function UpgradeStat(p127, p128) -- Line: 520  -  Edit
  02:36:02.195  L784:     -- upvalues: u19 (copy), table_freeze_ret (copy)  -  Edit
  02:36:02.196  L785:     local v129 = 1;  -  Edit
  02:36:02.196  L786:     local v130 = 0;  -  Edit
  02:36:02.196  L787:   -  Edit
  02:36:02.196  L788:     for _, v in ipairs(u19[p128] or table_freeze_ret) do  -  Edit
  02:36:02.196  L789:         local v131 = p127[v.Upgrade];  -  Edit
  02:36:02.196  L790:         local v132 = type(v131) == "table" and (v131[v.Target] or 0) or 0;  -  Edit
  02:36:02.196  L791:   -  Edit
  02:36:02.196  L792:         if v132 > 0 then  -  Edit
  02:36:02.196  L793:             local Info2 = v.Info;  -  Edit
  02:36:02.196  L794:             local v133 = Info2.Gain or table_freeze_ret;  -  Edit
  02:36:02.196  L795:   -  Edit
  02:36:02.196  L796:             if Info2.Mode == "mul" then  -  Edit
  02:36:02.196  L797:                 v129 = v129 * ((v133.Base or 1) * (v133.FactorPerLevel or 1) ^ (v132 - 1));  -  Edit
  02:36:02.196  L798:             else  -  Edit
  02:36:02.196  L799:                 v130 = v130 + ((v133.PerLevel or 0) * v132 + (v133.Base or 0));  -  Edit
  02:36:02.196  L800:             end;  -  Edit
  02:36:02.196  L801:         end;  -  Edit
  02:36:02.196  L802:     end;  -  Edit
  02:36:02.196  L803:   -  Edit
  02:36:02.196  L804:     if v130 > 0 then  -  Edit
  02:36:02.196  L805:         return v130 * v129;  -  Edit
  02:36:02.196  L806:     end;  -  Edit
  02:36:02.196  L807:   -  Edit
  02:36:02.196  L808:     return v129 == 1 and 1 or v129;  -  Edit
  02:36:02.196  L809: end;  -  Edit
  02:36:02.196  L810:   -  Edit
  02:36:02.196  L811: local u199 = {  -  Edit
  02:36:02.196  L812:     {  -  Edit
  02:36:02.196  L813:         Name = "Rank",  -  Edit
  02:36:02.196  L814:   -  Edit
  02:36:02.196  L815:         Collect = function(p134, p135) -- Line: 557, Name: Collect  -  Edit
  02:36:02.196  L816:             -- upvalues: RanksBuffs (copy), RanksBuffsShadows (copy)  -  Edit
  02:36:02.196  L817:             local Rank = p134.Data.Rank;  -  Edit
  02:36:02.196  L818:             p135.WeaponsDamage = RanksBuffs[Rank] or 1;  -  Edit
  02:36:02.196  L819:             p135.ShadowDamage = RanksBuffsShadows[Rank] or 1;  -  Edit
  02:36:02.196  L820:         end  -  Edit
  02:36:02.196    ...  -  Edit
  02:36:02.196  L830:             for i, v in pairs(u9) do  -  Edit
  02:36:02.196  L831:                 local v139 = Info[v];  -  Edit
  02:36:02.196  L832:   -  Edit
  02:36:02.196  L833:                 if v139 then  -  Edit
  02:36:02.196  L834:                     p137[i] = 1 + v139.Buff * math.clamp((PlayerStats and (PlayerStats[v] or 0) or 0) + (v138[v] or 0), 0, 9999);  -  Edit
  02:36:02.196  L835:                 end;  -  Edit
  02:36:02.196  L836:             end;  -  Edit
  02:36:02.196  L837:         end  -  Edit
  02:36:02.196  L838:     },  -  Edit
  02:36:02.196  L839:     {  -  Edit
  02:36:02.196  L840:         Name = "Relics",  -  Edit
  02:36:02.196  L841:   -  Edit
  02:36:02.196  L842:         Collect = function(p140, p141) -- Line: 584, Name: Collect  -  Edit
  02:36:02.197  L843:             -- upvalues: AddBuffs (copy), GearBonus (copy)  -  Edit
  02:36:02.197  L844:             AddBuffs(p141, (GearBonus.RelicCodex(p140.Data)));  -  Edit
  02:36:02.197  L845:             local Relics = p140.Equips.Relics;  -  Edit
  02:36:02.197    ...  -  Edit
  02:36:02.197  L852:             for _, v in pairs(Relics) do  -  Edit
  02:36:02.197  L853:                 local v142 = Relics2[v];  -  Edit
  02:36:02.197  L854:   -  Edit
  02:36:02.197  L855:                 if v142 and type(v142.Buffs) == "table" then  -  Edit
  02:36:02.197  L856:                     AddBuffs(p141, v142.Buffs);  -  Edit
  02:36:02.197  L857:                 end;  -  Edit
  02:36:02.197  L858:             end;  -  Edit
  02:36:02.197  L859:         end  -  Edit
  02:36:02.197  L860:     },  -  Edit
  02:36:02.197  L861:     {  -  Edit
  02:36:02.197  L862:         Name = "Titles",  -  Edit
  02:36:02.197  L863:   -  Edit
  02:36:02.197  L864:         Collect = function(p143, p144) -- Line: 604, Name: Collect  -  Edit
  02:36:02.197  L865:             -- upvalues: Titles (copy), AddBuffs (copy), u15 (copy)  -  Edit
  02:36:02.197  L866:             if p143.Data.Equips == nil then  -  Edit
  02:36:02.197  L867:                 return;  -  Edit
  02:36:02.197    ...  -  Edit
  02:36:02.197  L885:                 v146 = DualTitle;  -  Edit
  02:36:02.197  L886:             end;  -  Edit
  02:36:02.197  L887:   -  Edit
  02:36:02.197  L888:             if v145 and (v145.Buffs and not (v145.IsOff and v145.IsOff())) then  -  Edit
  02:36:02.197  L889:                 AddBuffs(p144, v145.Buffs);  -  Edit
  02:36:02.197  L890:             end;  -  Edit
  02:36:02.197  L891:   -  Edit
  02:36:02.197  L892:             if v146 and (v146.Buffs and not (v146.IsOff and v146.IsOff())) then  -  Edit
  02:36:02.197  L893:                 AddBuffs(p144, v146.Buffs);  -  Edit
  02:36:02.197  L894:             end;  -  Edit
  02:36:02.197  L895:   -  Edit
  02:36:02.197  L896:             local Titles2 = p143.Data.Titles;  -  Edit
  02:36:02.197  L897:   -  Edit
  02:36:02.197  L898:             if type(Titles2) ~= "table" then  -  Edit
  02:36:02.197  L899:                 return;  -  Edit
  02:36:02.197  L900:             end;  -  Edit
  02:36:02.197  L901:   -  Edit
  02:36:02.197  L902:             for i in next, Titles2 do  -  Edit
  02:36:02.197  L903:                 local v147;  -  Edit
  02:36:02.197  L904:   -  Edit
  02:36:02.197    ...  -  Edit
  02:36:02.197  L910:   -  Edit
  02:36:02.197  L911:                 local v148;  -  Edit
  02:36:02.197  L912:   -  Edit
  02:36:02.197  L913:                 if v147 then  -  Edit
  02:36:02.197  L914:                     v148 = v147.Buffs;  -  Edit
  02:36:02.197  L915:                 else  -  Edit
  02:36:02.197  L916:                     v148 = v147;  -  Edit
  02:36:02.197  L917:                 end;  -  Edit
  02:36:02.197  L918:   -  Edit
  02:36:02.197  L919:                 if v148 and (v147.NoUnbuff ~= true and not (v147.IsOff and v147.IsOff())) and (v147.NoWork == nil or v147.NoWork ~= Title and v147.NoWork ~= DualTitle) then  -  Edit
  02:36:02.198  L920:                     local v149 = v147.OffM or 1;  -  Edit
  02:36:02.198  L921:   -  Edit
  02:36:02.198  L922:                     for _, v in ipairs(u15) do  -  Edit
  02:36:02.198  L923:                         local v150 = v148[v];  -  Edit
  02:36:02.198  L924:   -  Edit
  02:36:02.198  L925:                         if v150 ~= nil then  -  Edit
  02:36:02.198  L926:                             p144[v] = p144[v] + v150 / 10 * v149;  -  Edit
  02:36:02.198  L927:                         end;  -  Edit
  02:36:02.198  L928:                     end;  -  Edit
  02:36:02.198  L929:                 end;  -  Edit
  02:36:02.198  L930:             end;  -  Edit
  02:36:02.198  L931:         end  -  Edit
  02:36:02.198  L932:     },  -  Edit
  02:36:02.198  L933:     {  -  Edit
  02:36:02.198  L934:         Name = "Guild",  -  Edit
  02:36:02.198  L935:   -  Edit
  02:36:02.198  L936:         Collect = function(p151, p152) -- Line: 644, Name: Collect  -  Edit
  02:36:02.198  L937:             -- upvalues: BoostModule (copy)  -  Edit
  02:36:02.198    ...  -  Edit
  02:36:02.198  L993:                     v166 = nil;  -  Edit
  02:36:02.198  L994:                 end;  -  Edit
  02:36:02.198  L995:   -  Edit
  02:36:02.198  L996:                 if v166 ~= nil and v166 ~= false then  -  Edit
  02:36:02.198  L997:                     local v167 = Gachas[i];  -  Edit
  02:36:02.198  L998:                     local v168 = v167 and v167.Drops and v167.Drops[v166];  -  Edit
  02:36:02.198  L999:   -  Edit
  02:36:02.198  L1000:                     if v168 and v168.Buffs then  -  Edit
  02:36:02.198  L1001:                         AddBuffs(p165, v168.Buffs);  -  Edit
  02:36:02.198  L1002:                     end;  -  Edit
  02:36:02.198  L1003:                 end;  -  Edit
  02:36:02.198  L1004:             end;  -  Edit
  02:36:02.198  L1005:         end  -  Edit
  02:36:02.198  L1006:     },  -  Edit
  02:36:02.198  L1007:     {  -  Edit
  02:36:02.198  L1008:         Name = "Upgrades",  -  Edit
  02:36:02.198  L1009:   -  Edit
  02:36:02.198  L1010:         Collect = function(p169, p170) -- Line: 707, Name: Collect  -  Edit
  02:36:02.198  L1011:             -- upvalues: table_freeze_ret (copy), u15 (copy), UpgradeStat (copy)  -  Edit
  02:36:02.198  L1012:             local v171 = type(p169.Data.Upgrades) == "table" and p169.Data.Upgrades or table_freeze_ret;  -  Edit
  02:36:02.198    ...  -  Edit
  02:36:02.198  L1040:   -  Edit
  02:36:02.198  L1041:                 local v175;  -  Edit
  02:36:02.198  L1042:   -  Edit
  02:36:02.198  L1043:                 if v174 then  -  Edit
  02:36:02.198  L1044:                     v175 = Acessories[v174.Name];  -  Edit
  02:36:02.198  L1045:                 else  -  Edit
  02:36:02.198  L1046:                     v175 = v174;  -  Edit
  02:36:02.198  L1047:                 end;  -  Edit
  02:36:02.198  L1048:   -  Edit
  02:36:02.198  L1049:                 if v175 and v175.Buffs then  -  Edit
  02:36:02.198  L1050:                     AddBuffs(p173, v175.Buffs, 1 + (v174.Level or 1) * 0.01);  -  Edit
  02:36:02.198  L1051:                 end;  -  Edit
  02:36:02.198  L1052:             end;  -  Edit
  02:36:02.199  L1053:         end  -  Edit
  02:36:02.199  L1054:     },  -  Edit
  02:36:02.199  L1055:     {  -  Edit
  02:36:02.199  L1056:         Name = "ShadowPassives",  -  Edit
  02:36:02.199  L1057:   -  Edit
  02:36:02.199  L1058:         Collect = function(p176, p177) -- Line: 739, Name: Collect  -  Edit
  02:36:02.199  L1059:             -- upvalues: PetsInfo (copy), AddBuffs (copy)  -  Edit
  02:36:02.199  L1060:             local Pets = p176.Equips.Pets;  -  Edit
  02:36:02.199  L1061:             local Pets2 = p176.Inventory.Pets;  -  Edit
  02:36:02.199    ...  -  Edit
  02:36:02.199  L1077:   -  Edit
  02:36:02.199  L1078:                 local v180;  -  Edit
  02:36:02.199  L1079:   -  Edit
  02:36:02.199  L1080:                 if v179 then  -  Edit
  02:36:02.199  L1081:                     v180 = PetsInfo[v179.Name];  -  Edit
  02:36:02.199  L1082:                 else  -  Edit
  02:36:02.199  L1083:                     v180 = v179;  -  Edit
  02:36:02.199  L1084:                 end;  -  Edit
  02:36:02.199  L1085:   -  Edit
  02:36:02.199  L1086:                 if v180 then  -  Edit
  02:36:02.199  L1087:                     v180 = v180.Passive;  -  Edit
  02:36:02.199  L1088:                 end;  -  Edit
  02:36:02.199  L1089:   -  Edit
  02:36:02.199  L1090:                 if v180 and (v180.Buffs and not (v178 and v178[v179.Name])) then  -  Edit
  02:36:02.199  L1091:                     v178 = v178 or {};  -  Edit
  02:36:02.199  L1092:                     v178[v179.Name] = true;  -  Edit
  02:36:02.199  L1093:                     AddBuffs(p177, v180.Buffs);  -  Edit
  02:36:02.199  L1094:                 end;  -  Edit
  02:36:02.199  L1095:             end;  -  Edit
  02:36:02.199  L1096:         end  -  Edit
  02:36:02.199  L1097:     },  -  Edit
  02:36:02.199  L1098:     {  -  Edit
  02:36:02.199  L1099:         Name = "CelestialWins",  -  Edit
  02:36:02.199  L1100:   -  Edit
  02:36:02.199  L1101:         Collect = function(p181, p182) -- Line: 764, Name: Collect  -  Edit
  02:36:02.199  L1102:             -- upvalues: CelestialHost (copy), AddBuffs (copy)  -  Edit
  02:36:02.199    ...  -  Edit
  02:36:02.199  L1124:                     v185 = v;  -  Edit
  02:36:02.199  L1125:                 end;  -  Edit
  02:36:02.199  L1126:   -  Edit
  02:36:02.199  L1127:                 if v185 then  -  Edit
  02:36:02.199  L1128:                     v185 = v185.Name;  -  Edit
  02:36:02.199  L1129:                 end;  -  Edit
  02:36:02.199  L1130:   -  Edit
  02:36:02.199  L1131:                 if v185 ~= nil and not v183[v185] then  -  Edit
  02:36:02.199  L1132:                     v183[v185] = true;  -  Edit
  02:36:02.199  L1133:                     v184 = v184 + CelestialHost.WinBonus(GeneralStats, v185);  -  Edit
  02:36:02.200  L1134:                 end;  -  Edit
  02:36:02.200  L1135:             end;  -  Edit
  02:36:02.200  L1136:   -  Edit
  02:36:02.200  L1137:             if v184 > 0 then  -  Edit
  02:36:02.200  L1138:                 AddBuffs(p182, {  -  Edit
  02:36:02.200  L1139:                     ShadowLevel = v184,  -  Edit
  02:36:02.200  L1140:                     WeaponLevel = v184  -  Edit
  02:36:02.200  L1141:                 });  -  Edit
  02:36:02.200  L1142:             end;  -  Edit
  02:36:02.200  L1143:         end  -  Edit
  02:36:02.200  L1144:     },  -  Edit
  02:36:02.200  L1145:     {  -  Edit
  02:36:02.200  L1146:         Name = "HostWeapon",  -  Edit
  02:36:02.200  L1147:   -  Edit
  02:36:02.200  L1148:         Collect = function(p186, p187) -- Line: 795, Name: Collect  -  Edit
  02:36:02.200  L1149:             -- upvalues: CelestialHost (copy), ThirdWeapon (copy), u5 (copy), u14 (copy), WeaponsInfo (copy), AddBuffs (copy)  -  Edit
  02:36:02.200    ...  -  Edit
  02:36:02.200  L1166:             for _, v in l_ipairs(v189) do  -  Edit
  02:36:02.200  L1167:                 local v190 = p186.Equips[v];  -  Edit
  02:36:02.200  L1168:   -  Edit
  02:36:02.200  L1169:                 if v190 then  -  Edit
  02:36:02.200  L1170:                     if v190 == "" then  -  Edit
  02:36:02.200  L1171:                         v190 = false;  -  Edit
  02:36:02.200  L1172:                     else  -  Edit
  02:36:02.200  L1173:                         v190 = Weapons[v190];  -  Edit
  02:36:02.200  L1174:                     end;  -  Edit
  02:36:02.200  L1175:                 end;  -  Edit
  02:36:02.200  L1176:   -  Edit
  02:36:02.200  L1177:                 if v190 then  -  Edit
  02:36:02.200  L1178:                     v190 = WeaponsInfo[v190.Name];  -  Edit
  02:36:02.200  L1179:                 end;  -  Edit
  02:36:02.200  L1180:   -  Edit
  02:36:02.200  L1181:                 if v190 then  -  Edit
  02:36:02.200  L1182:                     v190 = v190.Passive;  -  Edit
  02:36:02.200  L1183:                 end;  -  Edit
  02:36:02.200  L1184:   -  Edit
  02:36:02.200  L1185:                 if type(v190) == "table" and v190.Type == "Host" then  -  Edit
  02:36:02.200  L1186:                     local v191 = CelestialHost.HostLevels(v190, p186.Equips.Pets, p186.Inventory.Pets);  -  Edit
  02:36:02.200  L1187:                     v188 = math.max(v188, v191);  -  Edit
  02:36:02.200  L1188:                 end;  -  Edit
  02:36:02.200  L1189:             end;  -  Edit
  02:36:02.200  L1190:   -  Edit
  02:36:02.200  L1191:             if v188 > 0 then  -  Edit
  02:36:02.200  L1192:                 AddBuffs(p187, {  -  Edit
  02:36:02.200  L1193:                     ShadowLevel = v188,  -  Edit
  02:36:02.200  L1194:                     WeaponLevel = v188  -  Edit
  02:36:02.200  L1195:                 });  -  Edit
  02:36:02.200  L1196:             end;  -  Edit
  02:36:02.200  L1197:         end  -  Edit
  02:36:02.200  L1198:     },  -  Edit
  02:36:02.201  L1199:     {  -  Edit
  02:36:02.201  L1200:         Name = "Achievements",  -  Edit
  02:36:02.201  L1201:   -  Edit
  02:36:02.201  L1202:         Collect = function(p192, p193) -- Line: 819, Name: Collect  -  Edit
  02:36:02.201  L1203:             -- upvalues: AchievementSwitches (copy)  -  Edit
  02:36:02.201    ...  -  Edit
  02:36:02.201  L1231:   -  Edit
  02:36:02.201  L1232: local function NewContext(p200, p201) -- Line: 846  -  Edit
  02:36:02.201  L1233:     -- upvalues: table_freeze_ret (copy), ReadTalents (copy)  -  Edit
  02:36:02.201  L1234:     return {  -  Edit
  02:36:02.201  L1235:         Player = p200,  -  Edit
  02:36:02.201  L1236:         Data = p201,  -  Edit
  02:36:02.201  L1237:         Equips = p201.Equips or table_freeze_ret,  -  Edit
  02:36:02.201  L1238:         Inventory = p201.Inventory or table_freeze_ret,  -  Edit
  02:36:02.201  L1239:         Talents = ReadTalents(p201)  -  Edit
  02:36:02.201  L1240:     };  -  Edit
  02:36:02.201  L1241: end;  -  Edit
  02:36:02.201  L1242:   -  Edit
  02:36:02.201  L1243: local function AffinityWeapon(p202, p203, p204, p205) -- Line: 858  -  Edit
  02:36:02.201  L1244:     -- upvalues: InfiniteMath (copy), WeaponsInfo (copy), ForgeRules (copy), u8 (copy), u7 (copy), PowWeapon (copy), PowWeaponUp (copy)  -  Edit
  02:36:02.201  L1245:     if not p202 then  -  Edit
  02:36:02.201  L1246:         return InfiniteMath.new(0), false;  -  Edit
  02:36:02.201    ...  -  Edit
  02:36:02.201  L1251:     if not Damage then  -  Edit
  02:36:02.201  L1252:         local v206 = WeaponsInfo[p202.Name];  -  Edit
  02:36:02.201  L1253:   -  Edit
  02:36:02.201  L1254:         if v206 == nil then  -  Edit
  02:36:02.201  L1255:             Damage = 1;  -  Edit
  02:36:02.201  L1256:         elseif v206.ForgeDamage == true then  -  Edit
  02:36:02.201  L1257:             Damage = ForgeRules.CatalogDamage(v206);  -  Edit
  02:36:02.201  L1258:         else  -  Edit
  02:36:02.201  L1259:             Damage = v206.Damage or 1;  -  Edit
  02:36:02.201  L1260:         end;  -  Edit
  02:36:02.201  L1261:     end;  -  Edit
  02:36:02.201  L1262:   -  Edit
  02:36:02.201  L1263:     local Enchants = p202.Enchants;  -  Edit
  02:36:02.201  L1264:   -  Edit
  02:36:02.201  L1265:     if p202.Enchanted and type(Enchants) == "table" then  -  Edit
  02:36:02.201  L1266:         local v207 = Enchants.Sharpness or 0;  -  Edit
  02:36:02.201  L1267:         local v208;  -  Edit
  02:36:02.201  L1268:   -  Edit
  02:36:02.201    ...  -  Edit
  02:36:02.201  L1288:     if type(Damage) == "number" then  -  Edit
  02:36:02.201  L1289:         local v212 = Damage * p203;  -  Edit
  02:36:02.201  L1290:   -  Edit
  02:36:02.201  L1291:         if v212 == v212 and (v212 < (1 / 0) and v212 > (-1 / 0)) then  -  Edit
  02:36:02.201  L1292:             v211 = InfiniteMath.new(v212);  -  Edit
  02:36:02.201  L1293:   -  Edit
  02:36:02.201  L1294:             return v211 * PowWeapon(v209) * PowWeaponUp(v210), Enchants and Enchants.Shadow or false;  -  Edit
  02:36:02.201  L1295:         end;  -  Edit
  02:36:02.201  L1296:   -  Edit
  02:36:02.201  L1297:         if type(Damage) ~= "table" then  -  Edit
  02:36:02.202  L1298:             if type(Damage) == "number" then  -  Edit
  02:36:02.202  L1299:                 if Damage == (1 / 0) then  -  Edit
  02:36:02.202  L1300:                     Damage = InfiniteMath.new("1.79e308");  -  Edit
  02:36:02.202  L1301:                 elseif Damage == Damage then  -  Edit
  02:36:02.202  L1302:                     Damage = InfiniteMath.new(Damage);  -  Edit
  02:36:02.202  L1303:                 else  -  Edit
  02:36:02.202  L1304:                     Damage = InfiniteMath.new(0);  -  Edit
  02:36:02.202  L1305:                 end;  -  Edit
  02:36:02.202  L1306:             else  -  Edit
  02:36:02.202    ...  -  Edit
  02:36:02.202  L1323:   -  Edit
  02:36:02.202  L1324:     v211 = Damage * p203;  -  Edit
  02:36:02.202  L1325:   -  Edit
  02:36:02.202  L1326:     return v211 * PowWeapon(v209) * PowWeaponUp(v210), Enchants and Enchants.Shadow or false;  -  Edit
  02:36:02.202  L1327: end;  -  Edit
  02:36:02.202  L1328:   -  Edit
  02:36:02.202  L1329: local function ComputeBuffs(p213, p214) -- Line: 867  -  Edit
  02:36:02.202  L1330:     -- upvalues: DataAccess (copy), table_freeze_ret (copy), ReadTalents (copy), u199 (copy), u4 (copy), ThirdWeapon (copy), u5 (copy), u14 (copy), WeaponsInfo (copy), AffinityWeapon (copy), InfiniteMath (copy), u10 (copy), u18 (copy), BoostModule (copy), u22 (copy), RarityDamageMultiplierWeapons (copy), PetsInfo (copy), PetRaw (copy), ForgeRules (copy)  -  Edit
  02:36:02.202  L1331:     local v215 = p214 or DataAccess.Get(p213);  -  Edit
  02:36:02.202  L1332:   -  Edit
  02:36:02.202  L1333:     if v215 == nil then  -  Edit
  02:36:02.202  L1334:         return nil;  -  Edit
  02:36:02.202  L1335:     end;  -  Edit
  02:36:02.202  L1336:   -  Edit
  02:36:02.202  L1337:     local v216 = {  -  Edit
  02:36:02.202  L1338:         Player = p213,  -  Edit
  02:36:02.202  L1339:         Data = v215,  -  Edit
  02:36:02.202  L1340:         Equips = v215.Equips or table_freeze_ret,  -  Edit
  02:36:02.202  L1341:         Inventory = v215.Inventory or table_freeze_ret,  -  Edit
  02:36:02.202  L1342:         Talents = ReadTalents(v215)  -  Edit
  02:36:02.202  L1343:     };  -  Edit
  02:36:02.202  L1344:     local Equips = v216.Equips;  -  Edit
  02:36:02.202  L1345:     local v217 = 0;  -  Edit
  02:36:02.202    ...  -  Edit
  02:36:02.202  L1401:     for _, v in v226 do  -  Edit
  02:36:02.202  L1402:         local v227 = Equips[v];  -  Edit
  02:36:02.202  L1403:   -  Edit
  02:36:02.202  L1404:         if v227 then  -  Edit
  02:36:02.202  L1405:             if Weapons then  -  Edit
  02:36:02.202  L1406:                 v227 = Weapons[Equips[v]];  -  Edit
  02:36:02.202  L1407:             else  -  Edit
  02:36:02.202  L1408:                 v227 = Weapons;  -  Edit
  02:36:02.202  L1409:             end;  -  Edit
  02:36:02.202  L1410:         end;  -  Edit
  02:36:02.202  L1411:   -  Edit
  02:36:02.202  L1412:         if v227 then  -  Edit
  02:36:02.202  L1413:             v227 = WeaponsInfo[v227.Name];  -  Edit
  02:36:02.203  L1414:         end;  -  Edit
  02:36:02.203  L1415:   -  Edit
  02:36:02.203  L1416:         if v227 then  -  Edit
  02:36:02.203  L1417:             v227 = v227.Passive;  -  Edit
  02:36:02.203  L1418:         end;  -  Edit
  02:36:02.203  L1419:   -  Edit
  02:36:02.203  L1420:         if v227 and v227.ForgedMult ~= nil then  -  Edit
  02:36:02.203  L1421:             v224.ForgeBoost = v227;  -  Edit
  02:36:02.203  L1422:             break;  -  Edit
  02:36:02.203  L1423:         end;  -  Edit
  02:36:02.203  L1424:     end;  -  Edit
  02:36:02.203  L1425:   -  Edit
  02:36:02.203  L1426:     local v228;  -  Edit
  02:36:02.203  L1427:   -  Edit
  02:36:02.203  L1428:     if ThirdWeapon.InTalents(v216.Talents) then  -  Edit
  02:36:02.203  L1429:         v228 = u5;  -  Edit
  02:36:02.203  L1430:     else  -  Edit
  02:36:02.203  L1431:         v228 = u14;  -  Edit
  02:36:02.203  L1432:     end;  -  Edit
  02:36:02.203    ...  -  Edit
  02:36:02.203  L1434:     for _, v in v228 do  -  Edit
  02:36:02.203  L1435:         local v229 = Equips[v];  -  Edit
  02:36:02.203  L1436:   -  Edit
  02:36:02.203  L1437:         if v229 then  -  Edit
  02:36:02.203  L1438:             if Weapons then  -  Edit
  02:36:02.203  L1439:                 v229 = Weapons[Equips[v]];  -  Edit
  02:36:02.203  L1440:             else  -  Edit
  02:36:02.203  L1441:                 v229 = Weapons;  -  Edit
  02:36:02.203  L1442:             end;  -  Edit
  02:36:02.203  L1443:         end;  -  Edit
  02:36:02.203  L1444:   -  Edit
  02:36:02.203  L1445:         if v229 then  -  Edit
  02:36:02.203  L1446:             v229 = WeaponsInfo[v229.Name];  -  Edit
  02:36:02.203  L1447:         end;  -  Edit
  02:36:02.203  L1448:   -  Edit
  02:36:02.203  L1449:         if v229 then  -  Edit
  02:36:02.203  L1450:             v229 = v229.Passive;  -  Edit
  02:36:02.203  L1451:         end;  -  Edit
  02:36:02.203  L1452:   -  Edit
  02:36:02.203  L1453:         if v229 and v229.Type == "Command" then  -  Edit
  02:36:02.203  L1454:             v224.CommandBoost = v224.CommandBoost or {};  -  Edit
  02:36:02.203  L1455:             table.insert(v224.CommandBoost, v229);  -  Edit
  02:36:02.203  L1456:         end;  -  Edit
  02:36:02.203  L1457:   -  Edit
  02:36:02.203  L1458:         if v229 and v229.Type == "Heat" then  -  Edit
  02:36:02.203  L1459:             v224.QuenchBoost = v229;  -  Edit
  02:36:02.203  L1460:         end;  -  Edit
  02:36:02.203  L1461:     end;  -  Edit
  02:36:02.203  L1462:   -  Edit
  02:36:02.203  L1463:     local Talents3 = v216.Talents;  -  Edit
  02:36:02.203  L1464:     local v230;  -  Edit
  02:36:02.203  L1465:   -  Edit
  02:36:02.203  L1466:     if (Talents3 ~= nil and (Talents3.DualSword or 1) or false) == true then  -  Edit
  02:36:02.203  L1467:         v230 = Equips.DualWeapon;  -  Edit
  02:36:02.204  L1468:   -  Edit
  02:36:02.204  L1469:         if v230 then  -  Edit
  02:36:02.204  L1470:             if Weapons then  -  Edit
  02:36:02.204  L1471:                 v230 = Weapons[Equips.DualWeapon];  -  Edit
  02:36:02.204  L1472:             else  -  Edit
  02:36:02.204  L1473:                 v230 = Weapons;  -  Edit
  02:36:02.204  L1474:             end;  -  Edit
  02:36:02.204  L1475:         end;  -  Edit
  02:36:02.204  L1476:     else  -  Edit
  02:36:02.204  L1477:         v230 = false;  -  Edit
  02:36:02.204  L1478:     end;  -  Edit
  02:36:02.204  L1479:   -  Edit
  02:36:02.204  L1480:     local v231, v232 = AffinityWeapon(Weapon, v225, v221, v223);  -  Edit
  02:36:02.204  L1481:     local v233, v234 = AffinityWeapon(v230, v225, v221, v223);  -  Edit
  02:36:02.204    ...  -  Edit
  02:36:02.204  L1496:         v237 = nil;  -  Edit
  02:36:02.204  L1497:     end;  -  Edit
  02:36:02.204  L1498:   -  Edit
  02:36:02.204  L1499:     if v236 then  -  Edit
  02:36:02.204  L1500:         v235 = v235 + v231 * v236;  -  Edit
  02:36:02.204  L1501:     end;  -  Edit
  02:36:02.204  L1502:   -  Edit
  02:36:02.204  L1503:     if v237 then  -  Edit
  02:36:02.204  L1504:         v235 = v235 + v233 * v237;  -  Edit
  02:36:02.204  L1505:     end;  -  Edit
  02:36:02.204  L1506:   -  Edit
  02:36:02.204  L1507:     local v238 = ThirdWeapon.InTalents(v216.Talents) and ThirdWeapon.Id(Equips);  -  Edit
  02:36:02.204  L1508:   -  Edit
  02:36:02.204  L1509:     if v238 and (Weapons and Weapons[v238]) then  -  Edit
  02:36:02.204  L1510:         local v239, v240 = AffinityWeapon(Weapons[v238], v225, v221, v223);  -  Edit
  02:36:02.204  L1511:         local v241;  -  Edit
  02:36:02.204  L1512:   -  Edit
  02:36:02.204  L1513:         if type(v240) == "number" and v240 > 0 then  -  Edit
  02:36:02.204  L1514:             v241 = u10[v240];  -  Edit
  02:36:02.204  L1515:         else  -  Edit
  02:36:02.204  L1516:             v241 = nil;  -  Edit
  02:36:02.204  L1517:         end;  -  Edit
  02:36:02.204  L1518:   -  Edit
  02:36:02.204  L1519:         if v241 then  -  Edit
  02:36:02.204  L1520:             v235 = v235 + v239 * v241;  -  Edit
  02:36:02.204  L1521:         end;  -  Edit
  02:36:02.204  L1522:     end;  -  Edit
  02:36:02.204  L1523:   -  Edit
  02:36:02.204  L1524:     local v242 = u18;  -  Edit
  02:36:02.204  L1525:   -  Edit
  02:36:02.204  L1526:     if Weapon then  -  Edit
  02:36:02.204  L1527:         local v243 = (v222 == 0 and 1 or v219 / v222) * BoostModule.GetBoost(p213, "SwordDamage");  -  Edit
  02:36:02.204  L1528:         local Name = Weapon.Name;  -  Edit
  02:36:02.204  L1529:         local v244 = u22[Name];  -  Edit
  02:36:02.204  L1530:   -  Edit
  02:36:02.204  L1531:         if v244 == nil then  -  Edit
  02:36:02.204  L1532:             local v245 = WeaponsInfo[Name];  -  Edit
  02:36:02.204  L1533:   -  Edit
  02:36:02.205  L1534:             if v245 == nil then  -  Edit
  02:36:02.205  L1535:                 v244 = 1;  -  Edit
  02:36:02.205  L1536:             else  -  Edit
  02:36:02.205  L1537:                 v244 = RarityDamageMultiplierWeapons[v245.Rarity] or 1;  -  Edit
  02:36:02.205  L1538:                 u22[Name] = v244;  -  Edit
  02:36:02.205  L1539:             end;  -  Edit
  02:36:02.205  L1540:         end;  -  Edit
  02:36:02.205  L1541:   -  Edit
  02:36:02.205  L1542:         v242 = v231 * (v243 * v244);  -  Edit
  02:36:02.205  L1543:         v224.BoostCap = v242 * 10;  -  Edit
  02:36:02.205  L1544:     end;  -  Edit
  02:36:02.205  L1545:   -  Edit
  02:36:02.205  L1546:     local v246 = InfiniteMath.new(0);  -  Edit
  02:36:02.205    ...  -  Edit
  02:36:02.205  L1552:             local v248 = Pets[v];  -  Edit
  02:36:02.205  L1553:             local v249;  -  Edit
  02:36:02.205  L1554:   -  Edit
  02:36:02.205  L1555:             if v248 then  -  Edit
  02:36:02.205  L1556:                 v249 = PetsInfo[v248.Name];  -  Edit
  02:36:02.205  L1557:             else  -  Edit
  02:36:02.205  L1558:                 v249 = v248;  -  Edit
  02:36:02.205  L1559:             end;  -  Edit
  02:36:02.205  L1560:   -  Edit
  02:36:02.205  L1561:             if v249 then  -  Edit
  02:36:02.205  L1562:                 local v250 = PetRaw(p213, v224, v249, v248, nil, nil, false, true);  -  Edit
  02:36:02.205  L1563:   -  Edit
  02:36:02.205  L1564:                 if v246 < v250 then  -  Edit
  02:36:02.205  L1565:                     v246 = v250;  -  Edit
  02:36:02.205  L1566:                 end;  -  Edit
  02:36:02.205  L1567:   -  Edit
  02:36:02.205  L1568:                 local v251 = ForgeRules.PetMult(v248) * ForgeRules.ShadowBoost(v224.ForgeBoost, v248) * ForgeRules.CommandBoost(v224.CommandBoost, v248);  -  Edit
  02:36:02.205  L1569:   -  Edit
  02:36:02.205  L1570:                 if v251 ~= 1 then  -  Edit
  02:36:02.205  L1571:                     v250 = v250 * v251;  -  Edit
  02:36:02.205  L1572:                 end;  -  Edit
  02:36:02.205  L1573:   -  Edit
  02:36:02.205  L1574:                 if v247 < v250 then  -  Edit
  02:36:02.205  L1575:                     v247 = v250;  -  Edit
  02:36:02.205  L1576:                 end;  -  Edit
  02:36:02.205  L1577:             end;  -  Edit
  02:36:02.205  L1578:         end;  -  Edit
  02:36:02.205  L1579:     end;  -  Edit
  02:36:02.205  L1580:   -  Edit
  02:36:02.205  L1581:     local v252;  -  Edit
  02:36:02.205  L1582:   -  Edit
  02:36:02.205  L1583:     if type(v242) == "number" then  -  Edit
  02:36:02.205  L1584:         v252 = v242 <= 0 and (-1 / 0) or math.log10(v242);  -  Edit
  02:36:02.205  L1585:     else  -  Edit
  02:36:02.205  L1586:         local first = v242.first;  -  Edit
  02:36:02.205    ...  -  Edit
  02:36:02.205  L1606:     v224.HasAffinity = u18 < v235;  -  Edit
  02:36:02.206  L1607:     v224.Resonance = math_min_ret <= 0 and 1 or 10 ^ (math_min_ret * 0.03);  -  Edit
  02:36:02.206  L1608:   -  Edit
  02:36:02.206  L1609:     return v224;  -  Edit
  02:36:02.206  L1610: end;  -  Edit
  02:36:02.206  L1611:   -  Edit
  02:36:02.206  L1612: local function GetBuffs(p254) -- Line: 1003  -  Edit
  02:36:02.206  L1613:     -- upvalues: u27 (copy), u11 (copy), ComputeBuffs (copy), table_freeze_ret2 (copy)  -  Edit
  02:36:02.206  L1614:     local v255 = u27[p254];  -  Edit
  02:36:02.206  L1615:   -  Edit
  02:36:02.206  L1616:     if v255 ~= nil and os.clock() - v255.t < u11 then  -  Edit
  02:36:02.206  L1617:         return v255;  -  Edit
  02:36:02.206  L1618:     end;  -  Edit
  02:36:02.206  L1619:   -  Edit
  02:36:02.206  L1620:     local v256 = ComputeBuffs(p254);  -  Edit
  02:36:02.206  L1621:   -  Edit
  02:36:02.206  L1622:     if v256 == nil then  -  Edit
  02:36:02.206  L1623:         return table_freeze_ret2;  -  Edit
  02:36:02.206  L1624:     end;  -  Edit
  02:36:02.206  L1625:   -  Edit
  02:36:02.206  L1626:     u27[p254] = v256;  -  Edit
  02:36:02.206  L1627:   -  Edit
  02:36:02.206  L1628:     return v256;  -  Edit
  02:36:02.206  L1629: end;  -  Edit
  02:36:02.206  L1630:   -  Edit
  02:36:02.206  L1631: local function PetDamage(p257, p258, p259, p260, p261, p262, p263, p264) -- Line: 1018  -  Edit
  02:36:02.206  L1632:     -- upvalues: u27 (copy), u11 (copy), ComputeBuffs (copy), table_freeze_ret2 (copy), PetRaw (copy), ForgeRules (copy), InfiniteMath (copy)  -  Edit
  02:36:02.206  L1633:     if not p259 then  -  Edit
  02:36:02.206  L1634:         return 1;  -  Edit
  02:36:02.206  L1635:     end;  -  Edit
  02:36:02.206  L1636:   -  Edit
  02:36:02.206  L1637:     local v265 = u27[p257];  -  Edit
  02:36:02.206  L1638:   -  Edit
  02:36:02.206  L1639:     if v265 == nil or os.clock() - v265.t >= u11 then  -  Edit
  02:36:02.206  L1640:         v265 = ComputeBuffs(p257);  -  Edit
  02:36:02.206  L1641:   -  Edit
  02:36:02.206  L1642:         if v265 == nil then  -  Edit
  02:36:02.206  L1643:             v265 = table_freeze_ret2;  -  Edit
  02:36:02.206  L1644:         else  -  Edit
  02:36:02.206  L1645:             u27[p257] = v265;  -  Edit
  02:36:02.206  L1646:         end;  -  Edit
  02:36:02.206  L1647:     end;  -  Edit
  02:36:02.206  L1648:   -  Edit
  02:36:02.206  L1649:     local v266 = PetRaw(p257, v265, p258, p259, p260, p261, p262, p264 ~= true);  -  Edit
  02:36:02.206  L1650:     local v267 = p264 == true and 1 or (v265.Resonance or 1);  -  Edit
  02:36:02.206  L1651:     local v268 = ForgeRules.PetMult(p259) * ForgeRules.ShadowBoost(v265.ForgeBoost, p259) * ForgeRules.CommandBoost(v265.CommandBoost, p259) * ForgeRules.QuenchBoost(v265.QuenchBoost, p257, p259);  -  Edit
  02:36:02.206  L1652:   -  Edit
  02:36:02.206  L1653:     if p263 == true or not v265.HasAffinity then  -  Edit
  02:36:02.206  L1654:         if v267 ~= 1 then  -  Edit
  02:36:02.206  L1655:             v266 = v266 * v267;  -  Edit
  02:36:02.206  L1656:         end;  -  Edit
  02:36:02.207  L1657:   -  Edit
  02:36:02.207  L1658:         if v268 ~= 1 then  -  Edit
  02:36:02.207  L1659:             v266 = v266 * v268;  -  Edit
  02:36:02.207  L1660:         end;  -  Edit
  02:36:02.207  L1661:   -  Edit
  02:36:02.207  L1662:         return InfiniteMath.ceil(v266), InfiniteMath.new(0);  -  Edit
  02:36:02.207  L1663:     end;  -  Edit
  02:36:02.207  L1664:   -  Edit
  02:36:02.207  L1665:     local ShadowAffinityBonus = v265.ShadowAffinityBonus;  -  Edit
  02:36:02.207  L1666:     local v269 = v266 + ShadowAffinityBonus;  -  Edit
  02:36:02.207  L1667:   -  Edit
  02:36:02.207  L1668:     if v267 ~= 1 then  -  Edit
  02:36:02.207  L1669:         v269 = v269 * v267;  -  Edit
  02:36:02.207  L1670:     end;  -  Edit
  02:36:02.207  L1671:   -  Edit
  02:36:02.207  L1672:     if v268 ~= 1 then  -  Edit
  02:36:02.207  L1673:         v269 = v269 * v268;  -  Edit
  02:36:02.207  L1674:     end;  -  Edit
  02:36:02.207  L1675:   -  Edit
  02:36:02.207  L1676:     return InfiniteMath.ceil(v269), ShadowAffinityBonus;  -  Edit
  02:36:02.207  L1677: end;  -  Edit
  02:36:02.207  L1678:   -  Edit
  02:36:02.207  L1679: local function PushTop(p270, p271, p272) -- Line: 1054  -  Edit
  02:36:02.207  L1680:     local v273 = #p270;  -  Edit
  02:36:02.207  L1681:   -  Edit
  02:36:02.207  L1682:     if p271 <= v273 then  -  Edit
  02:36:02.207  L1683:         if p271 <= 0 or p270[v273] >= p272 then  -  Edit
  02:36:02.207  L1684:             return;  -  Edit
  02:36:02.207    ...  -  Edit
  02:36:02.207  L1706:     -- upvalues: u27 (copy), u11 (copy), ComputeBuffs (copy), table_freeze_ret2 (copy)  -  Edit
  02:36:02.207  L1707:     local v276 = u27[p275];  -  Edit
  02:36:02.207  L1708:   -  Edit
  02:36:02.207  L1709:     if v276 ~= nil and os.clock() - v276.t < u11 then  -  Edit
  02:36:02.207  L1710:         return v276;  -  Edit
  02:36:02.207  L1711:     end;  -  Edit
  02:36:02.207  L1712:   -  Edit
  02:36:02.207  L1713:     local v277 = ComputeBuffs(p275);  -  Edit
  02:36:02.207  L1714:   -  Edit
  02:36:02.207  L1715:     if v277 == nil then  -  Edit
  02:36:02.207  L1716:         return table_freeze_ret2;  -  Edit
  02:36:02.207  L1717:     end;  -  Edit
  02:36:02.207  L1718:   -  Edit
  02:36:02.207  L1719:     u27[p275] = v277;  -  Edit
  02:36:02.207  L1720:   -  Edit
  02:36:02.207  L1721:     return v277;  -  Edit
  02:36:02.207  L1722: end;  -  Edit
  02:36:02.207  L1723:   -  Edit
  02:36:02.207  L1724: function u23.GetBuffBreakdown(p278) -- Line: 1081  -  Edit
  02:36:02.207  L1725:     -- upvalues: DataAccess (copy), table_freeze_ret (copy), ReadTalents (copy), u199 (copy)  -  Edit
  02:36:02.207  L1726:     local v279 = DataAccess.Get(p278);  -  Edit
  02:36:02.207  L1727:   -  Edit
  02:36:02.207  L1728:     if v279 == nil then  -  Edit
  02:36:02.207  L1729:         return nil;  -  Edit
  02:36:02.208  L1730:     end;  -  Edit
  02:36:02.208  L1731:   -  Edit
  02:36:02.208  L1732:     local v280 = {  -  Edit
  02:36:02.208  L1733:         Player = p278,  -  Edit
  02:36:02.208  L1734:         Data = v279,  -  Edit
  02:36:02.208  L1735:         Equips = v279.Equips or table_freeze_ret,  -  Edit
  02:36:02.208  L1736:         Inventory = v279.Inventory or table_freeze_ret,  -  Edit
  02:36:02.208  L1737:         Talents = ReadTalents(v279)  -  Edit
  02:36:02.208  L1738:     };  -  Edit
  02:36:02.208  L1739:     local v281 = {};  -  Edit
  02:36:02.208  L1740:   -  Edit
  02:36:02.208    ...  -  Edit
  02:36:02.208  L1749:         v281[v.Name] = v282;  -  Edit
  02:36:02.208  L1750:     end;  -  Edit
  02:36:02.208  L1751:   -  Edit
  02:36:02.208  L1752:     return v281;  -  Edit
  02:36:02.208  L1753: end;  -  Edit
  02:36:02.208  L1754:   -  Edit
  02:36:02.208  L1755: function u23.GetWeaponDamage(p283, p284, p285, p286, p287) -- Line: 1098  -  Edit
  02:36:02.208  L1756:     -- upvalues: SafeBig (copy), ComputeBuffs (copy), u27 (copy), u11 (copy), table_freeze_ret2 (copy), u22 (copy), WeaponsInfo (copy), RarityDamageMultiplierWeapons (copy), DataAccess (copy), ForgeRules (copy), u8 (copy), u7 (copy), InfiniteMath (copy), u10 (copy), BoostModule (copy), PowWeapon (copy), PowWeaponUp (copy)  -  Edit
  02:36:02.208  L1757:     if not p284 then  -  Edit
  02:36:02.208  L1758:         return SafeBig(1);  -  Edit
  02:36:02.208  L1759:     end;  -  Edit
  02:36:02.208  L1760:   -  Edit
  02:36:02.208  L1761:     local v288;  -  Edit
  02:36:02.208  L1762:   -  Edit
  02:36:02.208  L1763:     if p287 then  -  Edit
  02:36:02.208  L1764:         v288 = ComputeBuffs(p283, p287);  -  Edit
  02:36:02.208  L1765:     else  -  Edit
  02:36:02.208  L1766:         v288 = u27[p283];  -  Edit
  02:36:02.208  L1767:   -  Edit
  02:36:02.208  L1768:         if v288 == nil or os.clock() - v288.t >= u11 then  -  Edit
  02:36:02.208  L1769:             v288 = ComputeBuffs(p283);  -  Edit
  02:36:02.208  L1770:   -  Edit
  02:36:02.208  L1771:             if v288 == nil then  -  Edit
  02:36:02.208  L1772:                 v288 = table_freeze_ret2;  -  Edit
  02:36:02.208  L1773:             else  -  Edit
  02:36:02.208  L1774:                 u27[p283] = v288;  -  Edit
  02:36:02.208  L1775:             end;  -  Edit
  02:36:02.208  L1776:         end;  -  Edit
  02:36:02.208  L1777:     end;  -  Edit
  02:36:02.208  L1778:   -  Edit
  02:36:02.208  L1779:     local v289 = nil;  -  Edit
  02:36:02.208  L1780:     local v290 = 1;  -  Edit
  02:36:02.208  L1781:     local v291, v292, v293;  -  Edit
  02:36:02.208  L1782:   -  Edit
  02:36:02.208  L1783:     if p285 then  -  Edit
  02:36:02.208    ...  -  Edit
  02:36:02.208  L1792:             local Attribute = p284:GetAttribute("Name");  -  Edit
  02:36:02.208  L1793:             v290 = u22[Attribute];  -  Edit
  02:36:02.208  L1794:   -  Edit
  02:36:02.208  L1795:             if v290 == nil then  -  Edit
  02:36:02.209  L1796:                 local v294 = WeaponsInfo[Attribute];  -  Edit
  02:36:02.209  L1797:   -  Edit
  02:36:02.209  L1798:                 if v294 == nil then  -  Edit
  02:36:02.209  L1799:                     v290 = 1;  -  Edit
  02:36:02.209  L1800:                 else  -  Edit
  02:36:02.209  L1801:                     v290 = RarityDamageMultiplierWeapons[v294.Rarity] or 1;  -  Edit
  02:36:02.209  L1802:                     u22[Attribute] = v290;  -  Edit
  02:36:02.209  L1803:                 end;  -  Edit
  02:36:02.209  L1804:             end;  -  Edit
  02:36:02.209  L1805:         end;  -  Edit
  02:36:02.209  L1806:     else  -  Edit
  02:36:02.209  L1807:         local v295 = p287 or DataAccess.Get(p283);  -  Edit
  02:36:02.209  L1808:         local v296 = v295 and v295.Inventory and v295.Inventory.Weapons;  -  Edit
  02:36:02.209  L1809:   -  Edit
  02:36:02.209  L1810:         if v296 then  -  Edit
  02:36:02.209  L1811:             v296 = v296[p284];  -  Edit
  02:36:02.209  L1812:         end;  -  Edit
  02:36:02.209  L1813:   -  Edit
  02:36:02.209  L1814:         if v296 then  -  Edit
  02:36:02.209  L1815:             v291 = v296.Damage;  -  Edit
  02:36:02.209  L1816:   -  Edit
  02:36:02.209  L1817:             if not v291 then  -  Edit
  02:36:02.209  L1818:                 local v297 = WeaponsInfo[v296.Name];  -  Edit
  02:36:02.209  L1819:   -  Edit
  02:36:02.209  L1820:                 if v297 == nil then  -  Edit
  02:36:02.209  L1821:                     v291 = 1;  -  Edit
  02:36:02.209  L1822:                 elseif v297.ForgeDamage == true then  -  Edit
  02:36:02.209  L1823:                     v291 = ForgeRules.CatalogDamage(v297);  -  Edit
  02:36:02.209  L1824:                 else  -  Edit
  02:36:02.209  L1825:                     v291 = v297.Damage or 1;  -  Edit
  02:36:02.209  L1826:                 end;  -  Edit
  02:36:02.209  L1827:             end;  -  Edit
  02:36:02.209  L1828:   -  Edit
  02:36:02.209  L1829:             local SharpTalent = v288.SharpTalent;  -  Edit
  02:36:02.209  L1830:             v289 = v296.Enchants;  -  Edit
  02:36:02.209  L1831:   -  Edit
  02:36:02.209  L1832:             if v296.Enchanted and type(v289) == "table" then  -  Edit
  02:36:02.209  L1833:                 local v298 = v289.Sharpness or 0;  -  Edit
  02:36:02.209  L1834:                 local v299;  -  Edit
  02:36:02.209  L1835:   -  Edit
  02:36:02.209  L1836:                 if SharpTalent then  -  Edit
  02:36:02.209  L1837:                     v299 = u8[v298 + 3];  -  Edit
  02:36:02.209  L1838:                 else  -  Edit
  02:36:02.209  L1839:                     v299 = u7[v298];  -  Edit
  02:36:02.209  L1840:                 end;  -  Edit
  02:36:02.209  L1841:   -  Edit
  02:36:02.209  L1842:                 if type(v291) == "table" then  -  Edit
  02:36:02.209  L1843:                     v291 = InfiniteMath.floor(v291 * v299);  -  Edit
  02:36:02.209  L1844:                 else  -  Edit
  02:36:02.209    ...  -  Edit
  02:36:02.209  L1851:             v292 = v296.Level or 1;  -  Edit
  02:36:02.209  L1852:             v293 = v296.Up or 0;  -  Edit
  02:36:02.210  L1853:   -  Edit
  02:36:02.210  L1854:             if v289 then  -  Edit
  02:36:02.210  L1855:                 local ShadowAspect = v289.ShadowAspect;  -  Edit
  02:36:02.210  L1856:   -  Edit
  02:36:02.210  L1857:                 if type(ShadowAspect) == "number" and ShadowAspect > 0 then  -  Edit
  02:36:02.210  L1858:                     v289 = u10[ShadowAspect];  -  Edit
  02:36:02.210  L1859:                 else  -  Edit
  02:36:02.210  L1860:                     v289 = nil;  -  Edit
  02:36:02.210  L1861:                 end;  -  Edit
  02:36:02.210  L1862:             end;  -  Edit
  02:36:02.210  L1863:   -  Edit
  02:36:02.210  L1864:             local Name = v296.Name;  -  Edit
  02:36:02.210  L1865:             v290 = u22[Name];  -  Edit
  02:36:02.210  L1866:   -  Edit
  02:36:02.210  L1867:             if v290 == nil then  -  Edit
  02:36:02.210  L1868:                 local v300 = WeaponsInfo[Name];  -  Edit
  02:36:02.210  L1869:   -  Edit
  02:36:02.210  L1870:                 if v300 == nil then  -  Edit
  02:36:02.210  L1871:                     v290 = 1;  -  Edit
  02:36:02.210  L1872:                 else  -  Edit
  02:36:02.210  L1873:                     v290 = RarityDamageMultiplierWeapons[v300.Rarity] or 1;  -  Edit
  02:36:02.210  L1874:                     u22[Name] = v290;  -  Edit
  02:36:02.210  L1875:                 end;  -  Edit
  02:36:02.210  L1876:             end;  -  Edit
  02:36:02.210  L1877:         else  -  Edit
  02:36:02.210  L1878:             local v301 = WeaponsInfo[p284];  -  Edit
  02:36:02.210  L1879:   -  Edit
  02:36:02.210    ...  -  Edit
  02:36:02.210  L1895:             v293 = v301.Up or 0;  -  Edit
  02:36:02.210  L1896:             v290 = u22[p284];  -  Edit
  02:36:02.210  L1897:   -  Edit
  02:36:02.210  L1898:             if v290 == nil then  -  Edit
  02:36:02.210  L1899:                 local v303 = WeaponsInfo[p284];  -  Edit
  02:36:02.210  L1900:   -  Edit
  02:36:02.210  L1901:                 if v303 == nil then  -  Edit
  02:36:02.210  L1902:                     v290 = 1;  -  Edit
  02:36:02.210  L1903:                 else  -  Edit
  02:36:02.210  L1904:                     v290 = RarityDamageMultiplierWeapons[v303.Rarity] or 1;  -  Edit
  02:36:02.210  L1905:                     u22[p284] = v290;  -  Edit
  02:36:02.210  L1906:                 end;  -  Edit
  02:36:02.210  L1907:             end;  -  Edit
  02:36:02.210  L1908:         end;  -  Edit
  02:36:02.210  L1909:     end;  -  Edit
  02:36:02.210  L1910:   -  Edit
  02:36:02.210    ...  -  Edit
  02:36:02.210  L1920:             v307 = InfiniteMath.new(v309);  -  Edit
  02:36:02.210  L1921:             v308 = v307 * PowWeapon(v292) * PowWeaponUp(v306);  -  Edit
  02:36:02.210  L1922:   -  Edit
  02:36:02.210  L1923:             if v289 then  -  Edit
  02:36:02.210  L1924:                 v308 = v308 + v288.MaxShadowBase * (v289 * v304 * (v288.TreeWeapon or 1));  -  Edit
  02:36:02.210  L1925:             end;  -  Edit
  02:36:02.210  L1926:   -  Edit
  02:36:02.210  L1927:             if p285 then  -  Edit
  02:36:02.211  L1928:                 return InfiniteMath.floor(v308);  -  Edit
  02:36:02.211  L1929:             end;  -  Edit
  02:36:02.211  L1930:   -  Edit
  02:36:02.211  L1931:             return InfiniteMath.ceil(v308);  -  Edit
  02:36:02.211  L1932:         end;  -  Edit
  02:36:02.211  L1933:   -  Edit
  02:36:02.211  L1934:         if type(v291) ~= "table" then  -  Edit
  02:36:02.211  L1935:             if type(v291) == "number" then  -  Edit
  02:36:02.211  L1936:                 if v291 == (1 / 0) then  -  Edit
  02:36:02.211  L1937:                     v291 = InfiniteMath.new("1.79e308");  -  Edit
  02:36:02.211  L1938:                 elseif v291 == v291 then  -  Edit
  02:36:02.211  L1939:                     v291 = InfiniteMath.new(v291);  -  Edit
  02:36:02.211  L1940:                 else  -  Edit
  02:36:02.211  L1941:                     v291 = InfiniteMath.new(0);  -  Edit
  02:36:02.211  L1942:                 end;  -  Edit
  02:36:02.211  L1943:             else  -  Edit
  02:36:02.211  L1944:                 v291 = InfiniteMath.new(v291);  -  Edit
  02:36:02.211  L1945:             end;  -  Edit
  02:36:02.211  L1946:         end;  -  Edit
  02:36:02.211  L1947:     elseif type(v291) ~= "table" then  -  Edit
  02:36:02.211  L1948:         if type(v291) == "number" then  -  Edit
  02:36:02.211  L1949:             if v291 == (1 / 0) then  -  Edit
  02:36:02.211  L1950:                 v291 = InfiniteMath.new("1.79e308");  -  Edit
  02:36:02.211  L1951:             elseif v291 == v291 then  -  Edit
  02:36:02.211  L1952:                 v291 = InfiniteMath.new(v291);  -  Edit
  02:36:02.211  L1953:             else  -  Edit
  02:36:02.211  L1954:                 v291 = InfiniteMath.new(0);  -  Edit
  02:36:02.211  L1955:             end;  -  Edit
  02:36:02.211  L1956:         else  -  Edit
  02:36:02.211  L1957:             v291 = InfiniteMath.new(v291);  -  Edit
  02:36:02.211  L1958:         end;  -  Edit
  02:36:02.211  L1959:     end;  -  Edit
  02:36:02.211  L1960:   -  Edit
  02:36:02.211  L1961:     v307 = v291 * v305;  -  Edit
  02:36:02.211  L1962:     v308 = v307 * PowWeapon(v292) * PowWeaponUp(v306);  -  Edit
  02:36:02.211  L1963:   -  Edit
  02:36:02.211  L1964:     if v289 then  -  Edit
  02:36:02.211  L1965:         v308 = v308 + v288.MaxShadowBase * (v289 * v304 * (v288.TreeWeapon or 1));  -  Edit
  02:36:02.211  L1966:     end;  -  Edit
  02:36:02.211  L1967:   -  Edit
  02:36:02.211  L1968:     if p285 then  -  Edit
  02:36:02.211  L1969:         return InfiniteMath.floor(v308);  -  Edit
  02:36:02.211  L1970:     end;  -  Edit
  02:36:02.211  L1971:   -  Edit
  02:36:02.211  L1972:     return InfiniteMath.ceil(v308);  -  Edit
  02:36:02.211  L1973: end;  -  Edit
  02:36:02.212  L1974:   -  Edit
  02:36:02.212  L1975: function u23.GetPetDamage(p310, p311, p312, p313, p314, p315, p316) -- Line: 1168  -  Edit
  02:36:02.212  L1976:     -- upvalues: PetDamage (copy)  -  Edit
  02:36:02.212    ...  -  Edit
  02:36:02.212  L1992:     end;  -  Edit
  02:36:02.212  L1993:   -  Edit
  02:36:02.212  L1994:     if #p324 <= p325 or p325 <= 0 then  -  Edit
  02:36:02.212  L1995:         return v326;  -  Edit
  02:36:02.212  L1996:     end;  -  Edit
  02:36:02.212  L1997:   -  Edit
  02:36:02.212  L1998:     local v327 = {};  -  Edit
  02:36:02.212  L1999:   -  Edit
  02:36:02.212  L2000:     for _, v in ipairs(v326) do  -  Edit
  02:36:02.212  L2001:         v327[v.Folder.Name] = (v327[v.Folder.Name] or 0) + 1;  -  Edit
  02:36:02.212  L2002:     end;  -  Edit
  02:36:02.212  L2003:   -  Edit
  02:36:02.212  L2004:     local v328 = {};  -  Edit
  02:36:02.212  L2005:   -  Edit
  02:36:02.212  L2006:     for i = p325 + 1, #p324 do  -  Edit
  02:36:02.212  L2007:         local v329 = p324[i];  -  Edit
  02:36:02.212    ...  -  Edit
  02:36:02.212  L2022:     end;  -  Edit
  02:36:02.212  L2023:   -  Edit
  02:36:02.212  L2024:     if #v328 == 0 then  -  Edit
  02:36:02.212  L2025:         return v326;  -  Edit
  02:36:02.212  L2026:     end;  -  Edit
  02:36:02.212  L2027:   -  Edit
  02:36:02.212  L2028:     table.sort(v328, function(p332, p333) -- Line: 1207  -  Edit
  02:36:02.212  L2029:         return p332.Bonus > p333.Bonus;  -  Edit
  02:36:02.212  L2030:     end);  -  Edit
  02:36:02.212  L2031:     u12 = u12 or require(SharedModules.PetsService);  -  Edit
  02:36:02.212  L2032:     local v334 = u27[u323];  -  Edit
  02:36:02.212  L2033:   -  Edit
  02:36:02.212  L2034:     if v334 == nil or os.clock() - v334.t >= u11 then  -  Edit
  02:36:02.212  L2035:         v334 = ComputeBuffs(u323);  -  Edit
  02:36:02.212  L2036:   -  Edit
  02:36:02.212  L2037:         if v334 == nil then  -  Edit
  02:36:02.212    ...  -  Edit
  02:36:02.212  L2072:         local v343 = ForgeRules.PetMult(Folder);  -  Edit
  02:36:02.212  L2073:   -  Edit
  02:36:02.212  L2074:         if v343 == 1 then  -  Edit
  02:36:02.212  L2075:             return v342;  -  Edit
  02:36:02.212  L2076:         end;  -  Edit
  02:36:02.212  L2077:   -  Edit
  02:36:02.212  L2078:         return v342 * v343;  -  Edit
  02:36:02.212  L2079:     end;  -  Edit
  02:36:02.212  L2080:   -  Edit
  02:36:02.212  L2081:     local function Team(p344, p345, p346, p347) -- Line: 1232  -  Edit
  02:36:02.212  L2082:         -- upvalues: u18 (ref), Value (copy)  -  Edit
  02:36:02.212  L2083:         local v348 = u18;  -  Edit
  02:36:02.212  L2084:   -  Edit
  02:36:02.212  L2085:         for _, v in ipairs(p345) do  -  Edit
  02:36:02.212  L2086:             if v ~= p346 then  -  Edit
  02:36:02.213  L2087:                 v348 = v348 + Value(p344, v);  -  Edit
  02:36:02.213  L2088:             end;  -  Edit
  02:36:02.213  L2089:         end;  -  Edit
  02:36:02.213  L2090:   -  Edit
  02:36:02.213  L2091:         if p347 then  -  Edit
  02:36:02.213  L2092:             return v348 + Value(p344, p347);  -  Edit
  02:36:02.213  L2093:         end;  -  Edit
  02:36:02.213  L2094:   -  Edit
  02:36:02.213  L2095:         return v348;  -  Edit
  02:36:02.213  L2096:     end;  -  Edit
  02:36:02.213  L2097:   -  Edit
  02:36:02.213  L2098:     local v349 = nil;  -  Edit
  02:36:02.213  L2099:     local v350 = nil;  -  Edit
  02:36:02.213  L2100:     local v351 = {};  -  Edit
  02:36:02.213  L2101:     local v352 = nil;  -  Edit
  02:36:02.213  L2102:     local v353 = nil;  -  Edit
  02:36:02.213  L2103:   -  Edit
  02:36:02.213  L2104:     for _, v in ipairs(v326) do  -  Edit
  02:36:02.213  L2105:         local v354 = PetRaw(u323, v334, v.Info, v.Folder, nil, nil, false, true);  -  Edit
  02:36:02.213  L2106:         local v355 = ForgeRules.PetMult(v.Folder);  -  Edit
  02:36:02.213  L2107:         local v356;  -  Edit
  02:36:02.213    ...  -  Edit
  02:36:02.213  L2165:         end;  -  Edit
  02:36:02.213  L2166:     end;  -  Edit
  02:36:02.213  L2167:   -  Edit
  02:36:02.213  L2168:     return v326;  -  Edit
  02:36:02.213  L2169: end;  -  Edit
  02:36:02.213  L2170:   -  Edit
  02:36:02.213  L2171: function u23.GetTopDamage(p363) -- Line: 1288  -  Edit
  02:36:02.213  L2172:     -- upvalues: u13 (ref), SharedModules (copy), InfiniteMath (copy), Players (copy), DataAccess (copy), table_freeze_ret (copy), PetsInfo (copy), PushTop (copy), u23 (copy), WeaponsInfo (copy)  -  Edit
  02:36:02.213  L2173:     u13 = u13 or require(SharedModules.ExtraFunctions);  -  Edit
  02:36:02.213  L2174:     local v364 = InfiniteMath.new(1000000);  -  Edit
  02:36:02.213  L2175:   -  Edit
  02:36:02.213  L2176:     for _, v in ipairs(Players:GetPlayers()) do  -  Edit
  02:36:02.213  L2177:         local v365 = DataAccess.Wait(v, 120);  -  Edit
  02:36:02.213  L2178:         local v366 = {};  -  Edit
  02:36:02.213  L2179:         local v367 = nil;  -  Edit
  02:36:02.213  L2180:   -  Edit
  02:36:02.213    ...  -  Edit
  02:36:02.213  L2230:     return InfiniteMath.floor(v364 * 2);  -  Edit
  02:36:02.213  L2231: end;  -  Edit
  02:36:02.213  L2232:   -  Edit
  02:36:02.213  L2233: if v2 then  -  Edit
  02:36:02.213  L2234:     local function Invalidate(p371) -- Line: 1353  -  Edit
  02:36:02.213  L2235:         -- upvalues: u27 (copy), BoostModule (copy)  -  Edit
  02:36:02.213  L2236:         u27[p371] = nil;  -  Edit
  02:36:02.213  L2237:         BoostModule.RemoveBuff(p371);  -  Edit
  02:36:02.213  L2238:     end;  -  Edit
  02:36:02.213  L2239:   -  Edit
  02:36:02.213  L2240:     for _, v in ipairs(v6) do  -  Edit
  02:36:02.214  L2241:         v3.OnChange(v, Invalidate);  -  Edit
  02:36:02.214  L2242:     end;  -  Edit
  02:36:02.214  L2243: end;  -  Edit
  02:36:02.214  L2244:   -  Edit
  02:36:02.214  L2245: Players.PlayerRemoving:Connect(function(p372) -- Line: 1362  -  Edit
  02:36:02.214    ...  -  Edit
  02:36:02.214  L2265:     end);  -  Edit
  02:36:02.214  L2266: end);  -  Edit
  02:36:02.214  L2267:   -  Edit
  02:36:02.214  L2268: return u23;  -  Edit
  02:36:02.214  
========== SCAN 15: ALL REQUIRE CALLERS ==========  -  Edit
  02:36:02.325  CALLER: ReplicatedStorage.SharedModules.BoostModule | CLASS: ModuleScript | L13 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.326  CALLER: ReplicatedStorage.SharedModules.ExtraFunctions | CLASS: ModuleScript | L18 | local DataAccess = require(ReplicatedStorage.SharedModules.DataAccess);  -  Edit
  02:36:02.329  CALLER: ReplicatedStorage.SharedModules.PetsService | CLASS: ModuleScript | L8 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.329  CALLER: ReplicatedStorage.SharedModules.WeaponsModule | CLASS: ModuleScript | L12 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.329  CALLER: ReplicatedStorage.SharedModules.WeaponsModule | CLASS: ModuleScript | L16 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.330  CALLER: ReplicatedStorage.SharedModules.DamageFunctions | CLASS: ModuleScript | L12 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.331  CALLER: ReplicatedStorage.SharedModules.DamageFunctions | CLASS: ModuleScript | L2031 |     u12 = u12 or require(SharedModules.PetsService);  -  Edit
  02:36:02.334  CALLER: ReplicatedStorage.SharedModules.ButtonsModule.Common | CLASS: ModuleScript | L26 |     DAMAGE_FUNCTIONS = require(SharedModules.DamageFunctions),  -  Edit
  02:36:02.334  CALLER: ReplicatedStorage.SharedModules.ButtonsModule.Common | CLASS: ModuleScript | L31 |     DATA_ACCESS = require(SharedModules.DataAccess),  -  Edit
  02:36:02.341  CALLER: ReplicatedStorage.SharedModules.ButtonsModule.Systems.Buffs | CLASS: ModuleScript | L10 | local DataAccess = require(game:GetService("ReplicatedStorage").SharedModules.DataAccess);  -  Edit
  02:36:02.348  CALLER: ReplicatedStorage.SharedModules.ThirdWeaponVisual | CLASS: ModuleScript | L8 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.349  CALLER: ReplicatedStorage.SharedModules.Others.GuiFunctions | CLASS: ModuleScript | L12 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.349  CALLER: ReplicatedStorage.SharedModules.Others.GuiFunctions | CLASS: ModuleScript | L13 | local DamageFunctions = require(SharedModules.DamageFunctions);  -  Edit
  02:36:02.349  CALLER: ReplicatedStorage.SharedModules.Others.GuiFunctions | CLASS: ModuleScript | L14 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.349  CALLER: ReplicatedStorage.SharedModules.Others.KeyModule | CLASS: ModuleScript | L13 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.349  CALLER: ReplicatedStorage.SharedModules.Others.MusicModule | CLASS: ModuleScript | L7 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.351  CALLER: ReplicatedStorage.SharedModules.Others.GuiClassic | CLASS: ModuleScript | L14 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.351  CALLER: ReplicatedStorage.SharedModules.Others.GuiClassic | CLASS: ModuleScript | L15 | local DamageFunctions = require(SharedModules.DamageFunctions);  -  Edit
  02:36:02.352  CALLER: ReplicatedStorage.SharedModules.Pets.PetClass | CLASS: ModuleScript | L18 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.353  CALLER: ReplicatedStorage.SharedModules.Pets.PetsController | CLASS: ModuleScript | L14 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.353  CALLER: ReplicatedStorage.SharedModules.Pets.PetsController | CLASS: ModuleScript | L23 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.354  CALLER: ReplicatedStorage.SharedModules.Enemies.EnemyController | CLASS: ModuleScript | L13 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.357  CALLER: ReplicatedStorage.SharedModules.Mounts.Rider | CLASS: ModuleScript | L9 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.358  CALLER: ReplicatedStorage.Effects.GenericEffects | CLASS: ModuleScript | L54 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.359  CALLER: ReplicatedStorage.Effects.RocksModule | CLASS: ModuleScript | L14 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.359  CALLER: ReplicatedStorage.Effects.UtilityEffects | CLASS: ModuleScript | L11 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.360  CALLER: ReplicatedStorage.Effects.HallPower | CLASS: ModuleScript | L30 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.361  CALLER: ReplicatedStorage.Effects.UltKit | CLASS: ModuleScript | L14 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.362  CALLER: ReplicatedStorage.Effects.TelegraphFX | CLASS: ModuleScript | L7 | local DataAccess = require(ReplicatedStorage.SharedModules.DataAccess);  -  Edit
  02:36:02.366  CALLER: ReplicatedStorage.Effects.Ults.Ulquiorra | CLASS: ModuleScript | L17 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.367  CALLER: ReplicatedStorage.Effects.Ults.Noelle | CLASS: ModuleScript | L17 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.376  CALLER: ReplicatedStorage.Effects.Ults.Mere | CLASS: ModuleScript | L17 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.381  CALLER: ReplicatedStorage.Effects.Ults.Antares | CLASS: ModuleScript | L13 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.413  CALLER: ReplicatedStorage.Effects.Ults.Alucard | CLASS: ModuleScript | L13 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.464  CALLER: ReplicatedStorage.__OthersModules.SkillKitArise | CLASS: ModuleScript | L33 |             Data = require(SharedModules:WaitForChild("DataAccess", 10))  -  Edit
  02:36:02.482  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.ChatTags | CLASS: LocalScript | L11 | local DataAccess = require(ReplicatedStorage.SharedModules.DataAccess);  -  Edit
  02:36:02.484  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.PetClient | CLASS: LocalScript | L12 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.484  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.SkillTester | CLASS: LocalScript | L18 | local DataAccess = require(SharedModules:WaitForChild("DataAccess"));  -  Edit
  02:36:02.485  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.WeaponHandler | CLASS: LocalScript | L9 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.486  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.AutoFarm | CLASS: LocalScript | L8 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.486  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.ManorClient | CLASS: LocalScript | L13 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.488  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Common | CLASS: ModuleScript | L27 |     DAMAGE_FUNCTIONS = require(SharedModules.DamageFunctions),  -  Edit
  02:36:02.495  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.TipModels | CLASS: ModuleScript | L30 | local DataAccess = require(Common.SHARED_MODULES.DataAccess);  -  Edit
  02:36:02.500  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.GameData | CLASS: ModuleScript | L38 |     DATA_ACCESS = require(SharedModules.DataAccess),  -  Edit
  02:36:02.500  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.GameData.Buffs | CLASS: ModuleScript | L9 | local DamageFunctions = require(SharedModules.DamageFunctions);  -  Edit
  02:36:02.500  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.GameData.Buffs | CLASS: ModuleScript | L10 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.505  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.PowerGain | CLASS: ModuleScript | L40 |         u3 = require(SharedModules.DamageFunctions);  -  Edit
  02:36:02.505  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.PowerGain | CLASS: ModuleScript | L41 |         u4 = require(SharedModules.PetsService);  -  Edit
  02:36:02.505  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.PowerGain | CLASS: ModuleScript | L45 |         u8 = require(SharedModules.DataAccess);  -  Edit
  02:36:02.556  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.NewUI.Screens.Expeditions.Shared | CLASS: ModuleScript | L321 |     local ShadowBonus, v47 = ExpeditionCore.GetShadowBonus(v46, require(Common.SHARED_MODULES.DataAccess).Get(game:GetService("Players").LocalPlayer));  -  Edit
  02:36:02.576  CALLER: StarterPlayer.StarterPlayerScripts.PlayerScripts.ThirdWeaponHandler | CLASS: LocalScript | L8 | local DataAccess = require(SharedModules.DataAccess);  -  Edit
  02:36:02.576  CALLER: StarterPlayer.StarterCharacterScripts.CharacterScripts.RangeController | CLASS: LocalScript | L11 | local PetsService = require(SharedModules.PetsService);  -  Edit
  02:36:02.577  
========== SCAN 15 COMPLETE ==========  -  Edit
  02:36:02.577  Static source inspection only.  -  Edit
