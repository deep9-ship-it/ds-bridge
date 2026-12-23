
---BEGIN SCRIPT 1: APL_AlgoPresets.luau---
--!optimize 2
-- ============================================================================
-- APL_AlgoPresets.luau  [Script 1 of 2 — Remote Strategy, Indicators & Quant]
-- Host this on GitHub (Raw URL) and point APL_ExchangeKernel's ALGO_URL to it,
-- or place it directly in your executor workspace as "APL_AlgoPresets.luau".
-- ============================================================================

local Algo = {}
Algo.VERSION = "5.0.0"

-- ============================================================================
-- Official Rarity Palette & Ordering
-- ============================================================================
Algo.RARITY_LIST = { "DIVINE", "SECRET", "LIMITED", "MYTHIC", "LEGENDARY", "EPIC", "RARE", "COMMON", "VANITY" }
Algo.RARITY_COLORS = {
	DIVINE    = Color3.fromRGB(255, 150, 220),
	SECRET    = Color3.fromRGB(210, 175, 255),
	LIMITED   = Color3.fromRGB(255, 98, 120),
	MYTHIC    = Color3.fromRGB(255, 118, 84),
	LEGENDARY = Color3.fromRGB(246, 198, 72),
	EPIC      = Color3.fromRGB(178, 108, 255),
	RARE      = Color3.fromRGB(88, 182, 255),
	COMMON    = Color3.fromRGB(198, 205, 218),
	VANITY    = Color3.fromRGB(110, 235, 190),
}

function Algo.ResolveRarity(info: any, PetsMod: any, EquipMod: any, DefsMod: any, MetaMod: any): (string, Color3)
	if not info then return "COMMON", Algo.RARITY_COLORS.COMMON end
	local rName = nil
	if info.Type == "unit" and PetsMod and DefsMod then
		if PetsMod.LimitedStacks and PetsMod.LimitedStacks[info.Id] then
			rName = "MYTHIC"
		elseif type(DefsMod.RarityOf) == "function" then
			local ok, rObj = pcall(DefsMod.RarityOf, info.Id)
			if ok and type(rObj) == "table" and rObj.name then rName = string.upper(rObj.name) end
		end
	elseif info.Type == "gear" and EquipMod and MetaMod then
		local okD, def = pcall(EquipMod.Def, info.Id)
		if okD and type(def) == "table" and MetaMod.GearRarities and MetaMod.GearRarities[def.r] then
			rName = string.upper(MetaMod.GearRarities[def.r].name)
		end
	elseif info.Type == "pet" and PetsMod then
		local okD, def = pcall(PetsMod.Def, info.Id)
		if okD and type(def) == "table" and PetsMod.Rarities and PetsMod.Rarities[def.rarity] then
			rName = string.upper(PetsMod.Rarities[def.rarity].name)
		end
	elseif info.Type == "pskin" and PetsMod and PetsMod.Skins then
		local sk = PetsMod.Skins[info.Id]
		if sk and PetsMod.Rarities and PetsMod.Rarities[sk.r] then
			rName = string.upper(PetsMod.Rarities[sk.r].name)
		end
	elseif info.Type == "fskin" then
		rName = "VANITY"
	else
		local sk = info.StackKey
		if info.Type == "voucher" or sk == "beast" or sk == "winter_egg" or sk == "mtoken" then
			rName = "MYTHIC"
		elseif sk == "lootbag" or sk == "wbbag" or sk == "captoken" or sk == "ekey" or sk == "christmasCapsules" or sk == "aticket" then
			rName = "LEGENDARY"
		elseif sk == "scroll_l" or sk == "crest" or sk == "revive" then
			rName = "EPIC"
		elseif sk == "egg" or sk == "scroll_m" then
			rName = "RARE"
		end
	end
	if not rName or not Algo.RARITY_COLORS[rName] then
		local fc = info.FeeClass
		if fc == "divine" then rName = "DIVINE"
		elseif fc == "secret" then rName = "SECRET"
		elseif fc == "limited" then rName = "LIMITED"
		elseif fc == "mythic" then rName = "MYTHIC"
		else rName = "COMMON" end
	end
	return rName, Algo.RARITY_COLORS[rName] or Algo.RARITY_COLORS.COMMON
end

-- ============================================================================
-- Hot High-Liquidity Keys & Online Valuation Priors
-- ============================================================================
Algo.HOT_KEYS = {
	["stack:ekey"] = true, ["stack:egg"] = true, ["stack:mtoken"] = true,
	["stack:beast"] = true, ["stack:wbbag"] = true, ["stack:lootbag"] = true,
	["stack:capsule"] = true, ["stack:christmasCapsules"] = true,
	["stack:aticket"] = true, ["stack:crest"] = true, ["stack:scroll_l"] = true,
	["voucher:drops"] = true, ["voucher:vip"] = true, ["voucher:bag"] = true,
	["voucher:speed"] = true, ["voucher:petbag"] = true,
	["voucher:autoskip"] = true, ["voucher:instantcrest"] = true,
}

Algo.ONLINE_REF = {
	["dark krampus charm"] = 450000000, ["hellfire fang"] = 292670000,
	["golden dragon cannon"] = 259370000, ["frost chimera"] = 162050000,
	["lance of the first"] = 149530000, ["wish dragon"] = 130100000,
	["heavenly dragon mantle"] = 121000000, ["cloud lotus throne"] = 90000000,
	["abyssal carapace"] = 75640000, ["beast's end scythe"] = 50250000,
	["soul king"] = 38500000, ["devilbreaker"] = 36920000,
	["absolute despair"] = 34600000, ["contract queen"] = 33710000,
	["mad clown scythe"] = 33300000, ["event horizon"] = 31070000,
	["thousand-hand fan"] = 28000000, ["2x drops voucher"] = 23090000,
	["eclipse scepter"] = 20000000, ["time emperor charm"] = 16680000,
	["blazing bat"] = 16430000, ["yule king skin"] = 16140000,
	["vip voucher"] = 15350000, ["bigger bag voucher"] = 15310000,
	["three-section staff"] = 13480000, ["aurora wolf"] = 12670000,
	["3x speed voucher"] = 12600000, ["judgment flail"] = 11950000,
	["more pet storage voucher"] = 11090000, ["ten-tails"] = 11010000,
	["frost lioness skin"] = 10820000, ["instant crest roll voucher"] = 9770000,
	["slime lord's katana"] = 9680000, ["dragon emperor robe"] = 9530000,
	["skip summon animation voucher"] = 8980000, ["mistletoe queen skin"] = 7570000,
	["yule lion skin"] = 7090000, ["pilot duck"] = 6920000,
	["cursed queen"] = 6520000, ["fused devil scythe"] = 6290000,
	["staff of seven jewels"] = 5700000, ["white cloak skin"] = 5310000,
	["crown of the black eclipse"] = 5100000, ["undying rose bulwark"] = 5100000,
	["light elf charm"] = 4350000, ["arsenal horror's maw"] = 4220000,
	["number one hero"] = 3990000, ["wind prodigy charm"] = 3680000,
	["frost devil skin"] = 3540000, ["sage cat"] = 3310000,
	["frost union skin"] = 3160000, ["boss toad"] = 3100000,
	["frost despair skin"] = 3040000, ["frost overlord skin"] = 2970000,
	["core plate"] = 2950000, ["final moon fang"] = 2890000,
	["green rookie charm"] = 2700000, ["night blade charm"] = 2700000,
	["crimson lioness"] = 2510000, ["cosmos shroud"] = 2370000,
	["charm capsule"] = 2350000, ["rose valkyrie charm"] = 2160000,
	["feather mask charm"] = 2130000, ["witch's hat"] = 2020000,
	["firework belle charm"] = 2020000, ["nutcracker knight skin"] = 1900000,
	["santa saw pup charm"] = 1870000, ["flame captain charm"] = 1850000,
	["silver kitsune tails charm"] = 1840000, ["sky cat"] = 1650000,
	["snow angel skin"] = 1510000, ["water princess charm"] = 1500000,
	["horned girl charm"] = 1450000, ["glacier leash"] = 1440000,
	["mantis blades charm"] = 1380000, ["hellmouth revolver"] = 1380000,
	["krampus hunter skin"] = 1280000, ["pink sniper charm"] = 1200000,
	["flower girl charm"] = 1190000, ["thousand hand halo"] = 1150000,
	["idol's crown"] = 1050000, ["crimson fate stone"] = 1000000,
	["crown of the void"] = 1000000, ["crown of thorns"] = 1000000,
	["hand of god charm"] = 1000000, ["skeleton knight gauntlet"] = 1000000,
	["skeleton knight shroud"] = 1000000, ["void mantle"] = 1000000,
	["sleigh doctor skin"] = 937671, ["nervous elf charm"] = 920000,
	["headphone girl charm"] = 800000, ["iron pompadour charm"] = 800000,
	["three-blade hunter charm"] = 800000, ["wire trickster charm"] = 800000,
	["high shaman crown"] = 792929, ["lanza del relampago"] = 723687,
	["fate-eater sword"] = 714542, ["hunter's book"] = 693053,
	["dragon knuckle"] = 656755, ["flame lord's helm"] = 651248,
	["six-tail slug"] = 594462, ["sun palm gauntlet"] = 553727,
	["magician's aces"] = 524535, ["cinder insect core"] = 522569,
	["glacier serpent"] = 493296, ["hero's mask"] = 487890,
	["wheel guardian"] = 476305, ["shukaku sand mantle"] = 453668,
	["mane of the beast"] = 428170, ["rose shield"] = 426809,
	["arsenal horror rifle"] = 415274, ["twin soul pendant"] = 385638,
	["sealing cube"] = 385466, ["thousand hands mantle"] = 365360,
	["frostfire bow"] = 354651, ["labyrinth cube"] = 348035,
	["emperor nova core"] = 344150, ["twin devil mantle"] = 338458,
	["black headband"] = 337448, ["reversal blade"] = 326269,
	["nine-tail chakra fox"] = 323912, ["kishin madness wrap"] = 283498,
	["twin devil claws"] = 281830, ["darkquake ring"] = 262965,
	["darkness pact mantle"] = 259766, ["arsenal horror heart"] = 244756,
	["hundred-hand gauntlet"] = 222222, ["blizzard owl"] = 200024,
	["frostbite katana"] = 193454, ["five-tail horse"] = 192763,
	["beast egg"] = 188518, ["holly commander charm"] = 179598,
	["sleigh deer"] = 179542, ["topknot agent charm"] = 177777,
	["world boss loot bag"] = 169689, ["guild loot bag"] = 136715,
	["mythic token"] = 102910, ["drift hare"] = 100235,
	["snowfang tiger"] = 85668, ["icebreaker ox"] = 80000,
	["frost mammoth"] = 50724, ["four-tail ape"] = 49394,
	["eight-tail ox"] = 39956, ["two-tail cat"] = 30313,
	["seven-tail beetle"] = 26858, ["pet egg"] = 25480,
	["nine-tailed fox"] = 25000, ["three-tail turtle"] = 21916,
	["monkey king"] = 21185, ["elemental key"] = 18211,
	["one-tail tanuki"] = 17882, ["candy horn fiend charm"] = 15428,
	["tinsel angel charm"] = 9767, ["stocking stray charm"] = 9585,
	["shark sledder charm"] = 9287, ["jingle princess charm"] = 3924,
	["snow day student charm"] = 3037, ["octo caroler charm"] = 2834,
	["mistletoe ghost charm"] = 2783, ["sky bison"] = 1000, ["storm wolf"] = 1000,
	["captain pig"] = 300, ["moon cat"] = 300, ["chainsaw pup"] = 100,
	["ninja hound"] = 100, ["snow pup"] = 100, ["twin-tail cat"] = 100, ["winged cat"] = 100,
}

function Algo.GetOnlinePrior(info: any): number
	if not info or type(info.Name) ~= "string" then return 0 end
	local low = info.Name:lower():gsub("%s+", " ")
	if Algo.ONLINE_REF[low] then return Algo.ONLINE_REF[low] end
	local stripped = low:gsub(" skin$", ""):gsub(" charm$", "")
	return Algo.ONLINE_REF[stripped] or Algo.ONLINE_REF[low .. " charm"] or Algo.ONLINE_REF[low .. " skin"] or 0
end

function Algo.IsHot(key: string, info: any?): boolean
	return Algo.HOT_KEYS[key] == true or (info ~= nil and Algo.HOT_KEYS[info.Key] == true)
end

-- ============================================================================
-- Strategy Presets + Closed-Loop Self-Modifier
-- ============================================================================
Algo.BASE_PRESETS = {
	SAFE = {
		bidDisc = 0.80, sellMult = 0.95, snipeMaxRatio = 0.82, undercutCushion = 0.08,
		minRoiPct = 15, tLiqMin = 75, maxStopLossPct = 4, bidTtlSec = 660,
		maxListed = 300, reserveSlot = 1, requireMarket = true, allowDualSide = false,
	},
	PROFIT = {
		bidDisc = 0.77, sellMult = 1.02, snipeMaxRatio = 0.85, undercutCushion = 0.07,
		minRoiPct = 16, tLiqMin = 60, maxStopLossPct = 6, bidTtlSec = 420,
		maxListed = 1800, reserveSlot = 1, requireMarket = false, allowDualSide = false,
	},
	FAST = {
		bidDisc = 0.83, sellMult = 0.97, snipeMaxRatio = 0.88, undercutCushion = 0.06,
		minRoiPct = 8, tLiqMin = 24, maxStopLossPct = 7, bidTtlSec = 210,
		maxListed = 180000, reserveSlot = 0, requireMarket = false, allowDualSide = true,
	},
	SCALPER = {
		bidDisc = 0.85, sellMult = 0.95, snipeMaxRatio = 0.90, undercutCushion = 0.05,
		minRoiPct = 6, tLiqMin = 16, maxStopLossPct = 8, bidTtlSec = 150,
		maxListed = 250000, reserveSlot = 0, requireMarket = false, allowDualSide = true,
	},
	SNIPER = {
		bidDisc = 0.74, sellMult = 0.98, snipeMaxRatio = 0.81, undercutCushion = 0.08,
		minRoiPct = 12, tLiqMin = 30, maxStopLossPct = 6, bidTtlSec = 240,
		maxListed = 10000, reserveSlot = 1, requireMarket = false, allowDualSide = false,
	},
}

function Algo.GetEffectivePreset(modeName: string, learningDb: any?): any
	local base = Algo.BASE_PRESETS[modeName] or Algo.BASE_PRESETS.PROFIT
	local out = table.clone(base)
	local deltas = learningDb and learningDb.presetDeltas and learningDb.presetDeltas[modeName] or nil
	if type(deltas) == "table" then
		out.bidDisc = math.clamp(out.bidDisc + (tonumber(deltas.bidDisc) or 0), 0.68, 0.89)
		out.sellMult = math.clamp(out.sellMult + (tonumber(deltas.sellMult) or 0), 0.90, 1.08)
		out.undercutCushion = math.clamp(out.undercutCushion + (tonumber(deltas.undercutCushion) or 0), 0.04, 0.13)
		out.minRoiPct = math.clamp(out.minRoiPct + (tonumber(deltas.minRoiPct) or 0), 4, 30)
		out.tLiqMin = math.clamp(out.tLiqMin + (tonumber(deltas.tLiqMin) or 0), 10, 120)
	end
	out.timeScale = (learningDb and tonumber(learningDb.timeCalibration)) or 1.0
	return out
end

-- Runs every N closed trades to adaptively improve strategy presets in JSON #2
function Algo.SelfModifyPresets(learningDb: any): { string }
	local changes = {}
	if type(learningDb) ~= "table" then return changes end
	local ledger = type(learningDb.ledger) == "table" and learningDb.ledger or {}
	if #ledger < 6 then return changes end

	if type(learningDb.presetDeltas) ~= "table" then learningDb.presetDeltas = {} end
	if type(learningDb.presetAuditLog) ~= "table" then learningDb.presetAuditLog = {} end

	local recentStart = math.max(1, #ledger - 11)
	local wins, losses, timeRatios, sumRatio, nRatio = 0, 0, {}, 0, 0
	local byMode = {}

	for i = recentStart, #ledger do
		local tr = ledger[i]
		local m = tr.mode or "PROFIT"
		if not byMode[m] then byMode[m] = { w = 0, l = 0, reprice = 0 } end
		if (tr.net or 0) >= 0 then
			wins = wins + 1; byMode[m].w = byMode[m].w + 1
		else
			losses = losses + 1; byMode[m].l = byMode[m].l + 1
		end
		if tr.repriced then byMode[m].reprice = byMode[m].reprice + 1 end
		if (tr.predSellSec or 0) > 30 and (tr.holdSec or 0) > 10 then
			local r = math.clamp(tr.holdSec / tr.predSellSec, 0.35, 3.0)
			sumRatio = sumRatio + r; nRatio = nRatio + 1
		end
	end

	-- 1) Calibrate Time Prediction Scale
	if nRatio >= 4 then
		local avgErr = sumRatio / nRatio
		local prevScale = tonumber(learningDb.timeCalibration) or 1.0
		local nextScale = math.clamp(prevScale * 0.70 + avgErr * 0.30, 0.55, 2.20)
		if math.abs(nextScale - prevScale) >= 0.03 then
			learningDb.timeCalibration = math.floor(nextScale * 100 + 0.5) / 100
			local note = string.format("Sell-time model calibrated %.2fx -> %.2fx", prevScale, learningDb.timeCalibration)
			changes[#changes + 1] = note
		end
	end

	-- 2) Per-Mode Self-Modification of Bid Discount, Sell Mult & Undercut Cushion
	for mName, ms in pairs(byMode) do
		local tot = ms.w + ms.l
		if tot >= 4 and Algo.BASE_PRESETS[mName] then
			if not learningDb.presetDeltas[mName] then learningDb.presetDeltas[mName] = {} end
			local d = learningDb.presetDeltas[mName]
			local wr = ms.w / tot
			local repriceRate = ms.reprice / tot

			if wr < 0.60 then
				d.undercutCushion = math.clamp((d.undercutCushion or 0) + 0.01, -0.02, 0.05)
				d.bidDisc = math.clamp((d.bidDisc or 0) - 0.015, -0.08, 0.05)
				d.minRoiPct = math.clamp((d.minRoiPct or 0) + 2, -3, 8)
				changes[#changes + 1] = string.format("%s WR %.0f%% -> deepened Bid discount & cushion", mName, wr * 100)
			elseif wr >= 0.85 and repriceRate <= 0.15 then
				d.bidDisc = math.clamp((d.bidDisc or 0) + 0.01, -0.08, 0.05)
				changes[#changes + 1] = string.format("%s WR %.0f%% -> nudged Bid +1%% to capture more fills", mName, wr * 100)
			end

			if repriceRate > 0.30 then
				d.sellMult = math.clamp((d.sellMult or 0) - 0.015, -0.06, 0.03)
				changes[#changes + 1] = string.format("%s reprice %.0f%% -> trimmed Ask target -1.5%%", mName, repriceRate * 100)
			end
		end
	end

	-- 3) Calibrate Bid Acceptance across itemPerf
	local totalBids, totalBidFills = 0, 0
	for _, p in pairs(learningDb.itemPerf or {}) do
		totalBids = totalBids + (p.bidCount or 0)
		totalBidFills = totalBidFills + (p.bidFills or 0)
	end
	if totalBids >= 10 then
		local fillRate = totalBidFills / totalBids
		if fillRate < 0.32 then
			for _, mName in ipairs({ "PROFIT", "FAST", "SCALPER" }) do
				if not learningDb.presetDeltas[mName] then learningDb.presetDeltas[mName] = {} end
				local d = learningDb.presetDeltas[mName]
				d.bidDisc = math.clamp((d.bidDisc or 0) + 0.015, -0.08, 0.06)
			end
			changes[#changes + 1] = string.format("Low Bid Fill Rate (%.0f%%) -> raised Bid competitiveness +1.5%%", fillRate * 100)
		end
	end

	for _, c in ipairs(changes) do
		table.insert(learningDb.presetAuditLog, 1, { ts = os.time(), text = c })
	end
	while #learningDb.presetAuditLog > 30 do table.remove(learningDb.presetAuditLog) end
	return changes
end

-- ============================================================================
-- Quantitative Technical & Order-Book Indicators
-- ============================================================================
local function calcEMA(arr: { number }, period: number): number
	if #arr == 0 then return 0 end
	local k = 2 / (period + 1)
	local e = arr[1]
	for i = 2, #arr do e = arr[i] * k + e * (1 - k) end
	return e
end

local function calcRSI(arr: { number }, period: number): number
	if #arr < 3 then return 50 end
	local startIdx = math.max(2, #arr - period + 1)
	local gains, losses = 0, 0
	for i = startIdx, #arr do
		local diff = arr[i] - arr[i - 1]
		if diff > 0 then gains = gains + diff else losses = losses - diff end
	end
	if gains + losses == 0 then return 50 end
	if losses == 0 then return 100 end
	local rs = gains / losses
	return 100 - (100 / (1 + rs))
end

local function calcKaufmanER(arr: { number }, win: number): number
	if #arr < 3 then return 0.35 end
	local sIdx = math.max(1, #arr - win + 1)
	local netMove = math.abs(arr[#arr] - arr[sIdx])
	local pathSum = 0
	for i = sIdx + 1, #arr do pathSum = pathSum + math.abs(arr[i] - arr[i - 1]) end
	return (pathSum > 0) and math.clamp(netMove / pathSum, 0, 1) or 0.35
end

function Algo.ComputeIndicators(st: any, fairRef: number): any
	local ah = type(st.askHist) == "table" and st.askHist or {}
	local mh = type(st.mktHist) == "table" and st.mktHist or {}
	local lh = type(st.listedHist) == "table" and st.listedHist or {}
	local ask = st.ask or 0
	local bid = st.bid or 0
	local mkt = st.market or 0
	local listed = st.listed or 0
	local forSale = st.forSale or 0

	local priceSeries = (#ah >= 2) and ah or mh
	local ema3 = calcEMA(priceSeries, 3)
	local ema10 = calcEMA(priceSeries, 10)
	local trend = (ema10 > 0) and ((ema3 > ema10 * 1.015 and "UP") or (ema3 < ema10 * 0.975 and "DOWN") or "FLAT") or "FLAT"

	-- Bollinger Bands (1.8 sigma over recent series)
	local mean, sumSq = 0, 0
	local n = #priceSeries
	if n > 0 then
		for _, v in ipairs(priceSeries) do mean = mean + v end
		mean = mean / n
		for _, v in ipairs(priceSeries) do sumSq = sumSq + (v - mean) ^ 2 end
	else
		mean = fairRef
	end
	local stdDev = (n >= 2) and math.sqrt(sumSq / n) or (fairRef * 0.05)
	local bbUp = mean + 1.8 * stdDev
	local bbLo = math.max(1, mean - 1.8 * stdDev)
	local refNow = (ask > 0) and ask or fairRef
	local pctB = (bbUp > bbLo) and math.clamp((refNow - bbLo) / (bbUp - bbLo), -0.2, 1.2) or 0.5

	local rsi = calcRSI(priceSeries, 8)
	local er = calcKaufmanER(priceSeries, 8)

	-- ATR% average tick swing
	local atrSum, atrCnt = 0, 0
	for i = 2, n do
		if priceSeries[i - 1] > 0 then
			atrSum = atrSum + math.abs(priceSeries[i] - priceSeries[i - 1]) / priceSeries[i - 1]
			atrCnt = atrCnt + 1
		end
	end
	local atrPct = (atrCnt > 0) and (atrSum / atrCnt * 100) or (st.volPct or 4)

	-- Supply & Falling-Knife checks
	local dropStreak = (#ah >= 3 and ah[#ah] < ah[#ah - 1] * 0.985 and ah[#ah - 1] <= ah[#ah - 2])
	local supplyRising = (#lh >= 2 and lh[#lh] > lh[#lh - 1])
	local isDropping = dropStreak or (#ah >= 3 and ah[#ah] < ah[#ah - 2] * 0.90 and supplyRising)
	local squeeze = (#lh >= 3 and lh[1] >= 4 and listed <= lh[1] * 0.65 and #ah >= 2 and ah[#ah] >= ah[#ah - 1] * 1.06)

	local spreadPct = (ask > 0 and bid > 0) and ((ask - bid) / ask * 100) or 0
	local mktAskDiv = (mkt > 0 and ask > 0) and ((mkt - ask) / mkt * 100) or 0
	local gradeShare = (forSale > 0) and (listed / forSale) or 1.0
	local weightedMid = (ask > 0 and bid > 0) and math.floor(bid + (ask - bid) * (listed > 25 and 0.38 or 0.55)) or fairRef

	local plainSummary = string.format(
		"Trend:%s | RSI:%d (%s) | Band:%d%% | Range/Trend:%.2f | Swing:%.1f%%",
		trend, math.floor(rsi),
		(rsi < 30 and "Oversold" or (rsi > 75 and "Spiked" or "Normal")),
		math.floor(pctB * 100), er, atrPct
	)

	return {
		ema3 = ema3, ema10 = ema10, trend = trend,
		stdDev = stdDev, bbUp = bbUp, bbLo = bbLo, pctB = pctB,
		rsi = rsi, er = er, atrPct = atrPct,
		isDropping = isDropping, supplyRising = supplyRising, squeeze = squeeze,
		spreadPct = spreadPct, mktAskDiv = mktAskDiv, gradeShare = gradeShare,
		weightedMid = weightedMid, plainSummary = plainSummary,
	}
end

function Algo.ClassifyThought(st: any, ind: any, fairRef: number, hot: boolean, netOk: boolean): (string, Color3, string, boolean)
	local listed = st.listed or 0
	local ask = st.ask or 0
	local churn = st.churnPerHr or 0

	if st.bid > 0 and ask > 0 and st.bid > ask and netOk then
		return "INSTANT WIN", Color3.fromRGB(56, 230, 140), "Top Buyer already pays more than Cheapest Seller!", false
	elseif listed == 0 and ask == 0 and fairRef > 0 then
		return "NO SELLERS", Color3.fromRGB(190, 130, 255), "Zero sellers right now — bid low or set high Ask", false
	elseif ind.squeeze then
		return "SUPPLY SQUEEZE", Color3.fromRGB(255, 212, 84), "Supply dropping fast while price climbs!", false
	elseif ind.isDropping or (ind.rsi < 28 and ind.trend == "DOWN" and listed >= 12) then
		return "PRICE DROPPING", Color3.fromRGB(255, 148, 68), "Sellers are dumping cheaper — waiting for bottom", true
	elseif ind.rsi > 78 and ind.pctB > 0.95 then
		return "OVERPRICED SPIKE", Color3.fromRGB(240, 92, 96), "Recent price spike (overbought) — skipping", true
	elseif ask > 0 and fairRef > 0 and (ask <= fairRef * 0.85 or ind.pctB <= 0.14) and not ind.isDropping then
		return "CHEAP DEAL", Color3.fromRGB(72, 220, 140), "Below normal range / lower Bollinger band", false
	elseif (hot or churn >= 8 or st.bid > 0) and ind.atrPct <= 9 and netOk then
		return "HOT & STEADY", Color3.fromRGB(90, 215, 145), "Steady frequent trades & clean flips", false
	elseif (hot or churn >= 5) and ind.atrPct > 9 then
		return "FAST • SWINGING", Color3.fromRGB(255, 206, 74), "Moves fast with wider price swings", false
	elseif listed > 0 and listed <= 14 and churn < 5 then
		return "RARE • SLOW SELL", Color3.fromRGB(95, 175, 255), "Low supply; strong margin, slower hold", false
	else
		return "OVERSUPPLIED", Color3.fromRGB(240, 92, 96), "Too much supply or sluggish demand", false
	end
end

-- ============================================================================
-- Adaptive Policy & Sortino/UCB1 Opportunity Evaluation
-- ============================================================================
function Algo.ComputeAdaptivePolicy(pd: any, ex: any, memCfg: any, learningDb: any): any
	local liquid = tonumber(pd.gems) or 0
	local manualCap = tonumber(memCfg.manualGemBudget) or 0
	local effCap = (manualCap > 0) and math.min(liquid, manualCap) or liquid
	local slotCap = (ex and tonumber(ex.SlotCap)) or 3
	local slotsUsed = (ex and tonumber(ex.SlotsUsed)) or 0
	local freeSlots = math.max(0, slotCap - slotsUsed)

	local ledger = (learningDb and type(learningDb.ledger) == "table") and learningDb.ledger or {}
	local recentLosses = 0
	for i = math.max(1, #ledger - 4), #ledger do
		if ledger[i] and (ledger[i].net or 0) < 0 then recentLosses = recentLosses + 1 end
	end

	local rawMode = memCfg.mode or "AUTO"
	local resolvedMode = rawMode
	if rawMode == "AUTO" then
		if recentLosses >= 2 or effCap < 40000 then
			resolvedMode = "SAFE"
		elseif slotCap <= 3 or (freeSlots >= 2 and effCap >= 40000) then
			resolvedMode = "FAST"
		else
			resolvedMode = "PROFIT"
		end
	end

	local preset = Algo.GetEffectivePreset(resolvedMode, learningDb)
	local allowHighFee = (effCap >= 500000)
	local reserveFloor = math.clamp(math.floor(effCap * 0.08), 2500, allowHighFee and 60000 or 20000)

	local denom = (resolvedMode == "FAST" or resolvedMode == "SCALPER") and math.max(1.8, slotCap - 0.5) or math.max(2, slotCap)
	local maxPctPerSlot = math.clamp(math.floor(100 / denom), 18, (resolvedMode == "FAST" or resolvedMode == "SCALPER") and 45 or 36)
	if recentLosses >= 2 then maxPctPerSlot = math.min(maxPctPerSlot, 22) end

	local minRoi = preset.minRoiPct
	if freeSlots == slotCap and (resolvedMode == "FAST" or resolvedMode == "SCALPER") then
		minRoi = math.max(5, minRoi - 2)
	elseif recentLosses >= 2 then
		minRoi = minRoi + 5
	end

	-- Inventory skew factor: 0.0 (all slots free) -> 1.0 (slots nearly full)
	local slotPressure = math.clamp(slotsUsed / math.max(1, slotCap), 0, 1)

	return {
		rawMode = rawMode,
		resolvedMode = resolvedMode,
		preset = preset,
		reserveFloor = reserveFloor,
		maxPctPerSlot = maxPctPerSlot,
		minRoiPct = minRoi,
		allowHighFee = allowHighFee,
		slotPressure = slotPressure,
		tLiqMin = (slotsUsed >= slotCap) and math.max(12, math.floor(preset.tLiqMin * 0.78)) or preset.tLiqMin,
		maxStopLossPct = preset.maxStopLossPct,
		sessionStopPct = 14,
		maxListed = preset.maxListed,
		bidDisc = preset.bidDisc,
		sellMult = preset.sellMult - (slotPressure * 0.03), -- Avellaneda-Stoikov inventory skew
		snipeMaxRatio = preset.snipeMaxRatio,
		undercutCushion = preset.undercutCushion,
		bidTtlSec = preset.bidTtlSec,
		reserveSlot = preset.reserveSlot,
		requireMarket = preset.requireMarket,
		allowDualSide = preset.allowDualSide and slotCap >= 4,
	}
end

function Algo.EvaluateOpportunity(tag: string, st: any, ex: any?, pol: any, memCfg: any, learningDb: any, ctx: any): any?
	local info = ctx.parseKey(st.key)
	if not info then return nil end

	local rarity, rarCol = Algo.ResolveRarity(info, ctx.PetsMod, ctx.EquipMod, ctx.DefsMod, ctx.MetaMod)
	if memCfg.rarityAllowBuy and memCfg.rarityAllowBuy[rarity] == false then return nil end

	local fState = memCfg.itemFilter and memCfg.itemFilter[st.key] or nil
	if fState == "BLACKLIST" then return nil end
	if memCfg.whitelistOnly and fState ~= "WHITELIST" then return nil end
	if not pol.allowHighFee and (info.FeeClass == "unit" or info.FeeClass == "divine") then return nil end

	local remLimit = ctx.getRemainingGroupLimit(info, ex)
	if remLimit <= 0 then return nil end

	local perf = ctx.getPerf(st.key)
	if os.time() < (perf.cooldownUntil or 0) then return nil end

	local hot = Algo.IsHot(st.key, info)
	local onlineRef = Algo.GetOnlinePrior(info)
	local liveRef = (st.market > 0 and st.market) or (st.recent > 0 and st.recent) or (st.guide > 0 and st.guide) or (st.emaMarket > 0 and st.emaMarket) or 0
	local bGuide = ctx.getBatchGuide(st.key, info.Kind, st.g)
	local fairRef = (liveRef > 0) and liveRef or bGuide

	if fairRef <= 0 and info.Kind == "fungible" and onlineRef > 0 then
		if st.ask > 0 and (st.listed or 0) >= 25 then fairRef = math.min(st.ask, onlineRef)
		elseif (st.listed or 0) < 25 then fairRef = math.floor(onlineRef * 0.70) end
	end
	if st.ask > 0 and onlineRef > 0 and st.ask > (onlineRef * 2.5) then return nil end

	local unitFee = ctx.getSellFee(info, 1, ex)
	local minPrice = math.max(unitFee * 4.5, (pol.resolvedMode == "SAFE") and 8000 or 4000)
	if fairRef <= 0 or fairRef < minPrice then return nil end

	local ind = Algo.ComputeIndicators(st, fairRef)
	local thought, thoughtCol, thoughtDesc, blockSnipe = Algo.ClassifyThought(st, ind, fairRef, hot, true)
	local hasDemandProof = (st.bid > 0) or (st.market > 0 and st.recent > 0) or (hot and (st.churnPerHr or 0) >= 1) or (fState == "WHITELIST")

	-- Confidence sizing + UCB1 exploration bonus
	local totalTrades = (perf.sellFills or 0) + (perf.sellLiqs or 0)
	local itemWR = (totalTrades > 0) and (perf.sellFills / totalTrades) or 0.55
	local confPct = pol.maxPctPerSlot
	if totalTrades < 2 and fState ~= "WHITELIST" then confPct = math.min(confPct, 18)
	elseif totalTrades >= 3 and itemWR >= 0.75 then confPct = math.min(48, math.floor(confPct * 1.15))
	elseif (perf.consecLoss or 0) == 1 then confPct = math.floor(confPct * 0.5) end
	local maxSlotSpend = math.max(1000, math.floor((ctx.usableBudget or 0) * (confPct / 100)))

	local totalGlobalTrades = math.max(2, (learningDb.totals.wins or 0) + (learningDb.totals.losses or 0))
	local ucbExplore = 1.0 + math.min(0.25, 0.12 * math.sqrt(math.log(totalGlobalTrades + 2) / math.max(1, totalTrades)))
	local wlBoost = (fState == "WHITELIST") and 1.45 or 1.0

	local function pickBundleQty(unitBuy: number, isInstant: boolean): number
		if info.Kind ~= "fungible" or info.FeeClass == "unit" or unitBuy <= 0 then return 1 end
		local afford = math.floor(maxSlotSpend / unitBuy)
		local liqCap = isInstant and math.max(1, math.min(3, math.floor((st.listed or 1) * 0.1))) or math.max(1, math.min(25, math.floor((st.listed or 20) * 0.05)))
		if st.key == "stack:ekey" and not isInstant then liqCap = math.min(25, remLimit) end
		return math.clamp(math.min(afford, remLimit, liqCap), 1, 25)
	end

	local effMinRoi = hot and math.max(5.5, pol.minRoiPct - 4) or pol.minRoiPct
	local cushion = math.max(pol.undercutCushion, math.min(0.11, ind.atrPct / 100 * 0.9))
	local bestCand: any = nil

	-- 0) Instant Win (BestBid > Ask after Fee+Tax)
	if st.ask > 0 and st.bid > st.ask then
		local qty = pickBundleQty(st.ask, true)
		local net, fee, tax = ctx.calcNetProfit(st.ask, st.bid, qty, info, ex)
		local roi = (net / math.max(1, st.ask * qty)) * 100
		if net > 0 and roi >= 2 then
			bestCand = {
				tag = tag, key = st.key, name = info.Name, kind = info.Kind, feeClass = info.FeeClass,
				rarity = rarity, rarCol = rarCol, thought = thought, thoughtCol = thoughtCol, thoughtDesc = thoughtDesc,
				ind = ind, g = st.g, l = st.l, qty = qty, hot = hot, whitelisted = (fState == "WHITELIST"),
				action = "ARB", actionLabel = "INSTANT WIN", buyPrice = st.ask, sellPrice = st.bid,
				fairRef = fairRef, market = st.market, ask = st.ask, bid = st.bid, listed = st.listed,
				netProfit = net, fee = fee, tax = tax, roiPct = roi, pFill = 0.97, estCycleSec = 60,
				scorePerHr = ((net * 0.97) / 0.04) * wlBoost, maxAllowedSpend = maxSlotSpend, isSlow = false,
			}
		end
	end

	-- 1) Cheap Deal Snipe (Bollinger / Market divergence, blocked if PRICE DROPPING or SPIKED)
	local snipeTarget = math.min(math.floor(fairRef * pol.snipeMaxRatio), math.floor(ind.bbLo * 1.03))
	if not blockSnipe and hasDemandProof and st.ask > 0 and st.ask <= math.max(math.floor(fairRef * pol.snipeMaxRatio), snipeTarget) then
		local qty = pickBundleQty(st.ask, true)
		local sellTarget = math.floor(fairRef * pol.sellMult)
		local net, fee, tax = ctx.calcNetProfit(st.ask, sellTarget, qty, info, ex)
		local cushionNet = ctx.calcNetProfit(st.ask, math.floor(sellTarget * (1 - cushion)), qty, info, ex)
		local roi = (net / math.max(1, st.ask * qty)) * 100
		if net > 0 and roi >= effMinRoi and cushionNet >= 0 then
			local pSell, estSellSec = ctx.estimateSellTime(st, perf, sellTarget, fairRef, hot, pol.preset.timeScale)
			local downside = math.max(1, math.abs(math.min(0, cushionNet)) + st.ask * qty * 0.03)
			local sortino = (net * 0.94 * pSell) / math.max(estSellSec / 3600, 0.06) * (1 + math.min(0.4, net / downside * 0.05))
			local score = sortino * wlBoost * ucbExplore
			if not bestCand or score > bestCand.scorePerHr then
				bestCand = {
					tag = tag, key = st.key, name = info.Name, kind = info.Kind, feeClass = info.FeeClass,
					rarity = rarity, rarCol = rarCol, thought = thought, thoughtCol = thoughtCol, thoughtDesc = thoughtDesc,
					ind = ind, g = st.g, l = st.l, qty = qty, hot = hot, whitelisted = (fState == "WHITELIST"),
					action = "SNIPE", actionLabel = "CHEAP DEAL", buyPrice = st.ask, sellPrice = sellTarget,
					fairRef = fairRef, market = st.market, ask = st.ask, bid = st.bid, listed = st.listed,
					netProfit = net, fee = fee, tax = tax, roiPct = roi, pFill = pSell, estCycleSec = estSellSec,
					scorePerHr = score, maxAllowedSpend = maxSlotSpend, isSlow = (estSellSec >= 2400),
				}
			end
		end
	end

	-- 2) Buy Offer (Mean-Reversion / Spread Market-Making)
	if hasDemandProof and (not pol.requireMarket or st.market > 0 or hot or fState == "WHITELIST") then
		local exitRef = (st.ask > 1 and (st.listed or 0) >= 25) and (st.ask - 1) or ind.weightedMid
		local exitSell = (st.ask > 1) and math.min(st.ask - 1, math.floor(exitRef * pol.sellMult)) or math.floor(exitRef * pol.sellMult)
		local disc = blockSnipe and math.min(pol.bidDisc, 0.74) or pol.bidDisc
		if ind.er < 0.35 then disc = math.min(disc + 0.02, 0.87) end -- tighter spread on sideways range items!
		local estBid = math.floor(exitSell * disc)
		if st.bid > 0 then estBid = math.max(estBid, st.bid + math.max(1, math.floor((exitSell - st.bid) * 0.02))) end
		if st.ask > 1 then estBid = math.min(estBid, st.ask - 1) end

		local qty = pickBundleQty(math.max(1, estBid), false)
		local sellFeeQty = ctx.getSellFee(info, qty, ex)
		local maxSafeBid = math.floor(((exitSell * qty * (1 - ctx.getTaxRate(ex)) - sellFeeQty) / (1 + effMinRoi / 100)) / qty)
		local targetBid = math.min(estBid, maxSafeBid)

		if targetBid >= 1 and exitSell > targetBid then
			local net, fee, tax = ctx.calcNetProfit(targetBid, exitSell, qty, info, ex)
			local cushionNet = ctx.calcNetProfit(targetBid, math.floor(exitSell * (1 - cushion)), qty, info, ex)
			local roi = (net / math.max(1, targetBid * qty)) * 100
			if net > 0 and roi >= effMinRoi and cushionNet >= 0 then
				local pBid, estBidSec = ctx.estimateBidAccept(st, perf, targetBid, fairRef, hot)
				local pSell, estSellSec = ctx.estimateSellTime(st, perf, exitSell, fairRef, hot, pol.preset.timeScale)
				local totalSec = estBidSec + estSellSec
				local safetyMult = (st.bid > 0 and targetBid > 0 and (st.bid / targetBid) >= 0.90) and 1.18 or 1.0
				local score = ((net * pBid * pSell * safetyMult) / math.max(totalSec / 3600, 0.08)) * wlBoost * ucbExplore
				if not bestCand or score > bestCand.scorePerHr then
					bestCand = {
						tag = tag, key = st.key, name = info.Name, kind = info.Kind, feeClass = info.FeeClass,
						rarity = rarity, rarCol = rarCol, thought = thought, thoughtCol = thoughtCol, thoughtDesc = thoughtDesc,
						ind = ind, g = st.g, l = st.l, qty = qty, hot = hot, whitelisted = (fState == "WHITELIST"),
						action = "BID", actionLabel = "BUY OFFER", buyPrice = targetBid, sellPrice = exitSell,
						fairRef = fairRef, market = st.market, ask = st.ask, bid = st.bid, listed = st.listed,
						netProfit = net, fee = fee, tax = tax, roiPct = roi, pFill = pBid * pSell, estCycleSec = totalSec,
						scorePerHr = score, maxAllowedSpend = maxSlotSpend, isSlow = (totalSec >= 2700),
					}
				end
			end
		end
	end

	return bestCand
end

return Algo
