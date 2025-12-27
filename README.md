
--[[ 
    Super Rings By Urobini V3
    Game: Natural Disaster Survival
    UI: Rayfield
    Version: Ultimate V3
]]

-- =========================
-- LOAD RAYFIELD UI
-- =========================
local Rayfield = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/shlexware/Rayfield/main/source"
))()

local Window = Rayfield:CreateWindow({
    Name = "🌪️ Super Rings By Urobini V3",
    LoadingTitle = "Natural Disaster Survival",
    LoadingSubtitle = "Ultimate Physics Control",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "SuperRingsV3",
        FileName = "Config"
    },
    KeySystem = false
})

-- =========================
-- SERVICES
-- =========================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer

-- =========================
-- VARIABLES
-- =========================
local RingEnabled = false
local LaunchMode = false
local TornadoMode = false

local Radius = 18
local Height = 3
local Speed = 2.5
local Angle = 0

local Parts = {}

-- =========================
-- CHARACTER
-- =========================
local function GetHRP()
    return LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
end

-- =========================
-- COLLECT UNANCHORED PARTS
-- =========================
local function CollectUnanchoredParts()
    Parts = {}
    for _, v in ipairs(workspace:GetDescendants()) do
        if v:IsA("BasePart")
        and not v.Anchored
        and v.CanCollide
        and v.Parent ~= LocalPlayer.Character then
            table.insert(Parts, v)
        end
    end
end

-- =========================
-- FIND NEAREST PLAYER
-- =========================
local function GetNearestPlayer()
    local closest, dist = nil, math.huge
    if not GetHRP() then return end

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer
        and plr.Character
        and plr.Character:FindFirstChild("HumanoidRootPart") then
            local d = (plr.Character.HumanoidRootPart.Position - GetHRP().Position).Magnitude
            if d < dist then
                dist = d
                closest = plr
            end
        end
    end
    return closest
end

-- =========================
-- CORE RING LOOP
-- =========================
RunService.RenderStepped:Connect(function()
    if not RingEnabled or not GetHRP() then return end

    Angle += Speed * 0.03

    for i, part in ipairs(Parts) do
        if part and part.Parent then
            local x = math.cos(Angle + i) * Radius
            local z = math.sin(Angle + i) * Radius
            local y = Height

            if TornadoMode then
                y = (i % 10) + Height
            end

            if LaunchMode then
                local target = GetNearestPlayer()
                if target then
                    part.AssemblyLinearVelocity =
                        (target.Character.HumanoidRootPart.Position - part.Position).Unit * 120
                end
            else
                part.CFrame = GetHRP().CFrame * CFrame.new(x, y, z)
            end
        end
    end
end)

-- =========================
-- UI TABS
-- =========================
local MainTab = Window:CreateTab("🌪️ Ring", 4483362458)
local ControlTab = Window:CreateTab("⚙️ Control", 4483362458)
local ModeTab = Window:CreateTab("🔥 Modes", 4483362458)

-- =========================
-- MAIN CONTROLS
-- =========================
MainTab:CreateToggle({
    Name = "Enable Super Ring",
    CurrentValue = false,
    Callback = function(v)
        RingEnabled = v
        if v then
            CollectUnanchoredParts()
        end
    end
})

MainTab:CreateButton({
    Name = "Refresh Map Parts",
    Callback = function()
        CollectUnanchoredParts()
    end
})

-- =========================
-- MODES
-- =========================
ModeTab:CreateToggle({
    Name = "Launch Nearest Player",
    CurrentValue = false,
    Callback = function(v)
        LaunchMode = v
    end
})

ModeTab:CreateToggle({
    Name = "Tornado Mode",
    CurrentValue = false,
    Callback = function(v)
        TornadoMode = v
    end
})

-- =========================
-- ADVANCED CONTROLS
-- =========================
ControlTab:CreateSlider({
    Name = "Ring Radius",
    Range = {5, 50},
    Increment = 1,
    CurrentValue = Radius,
    Callback = function(v)
        Radius = v
    end
})

ControlTab:CreateSlider({
    Name = "Ring Height",
    Range = {0, 25},
    Increment = 1,
    CurrentValue = Height,
    Callback = function(v)
        Height = v
    end
})

ControlTab:CreateSlider({
    Name = "Rotation Speed",
    Range = {1, 10},
    Increment = 0.5,
    CurrentValue = Speed,
    Callback = function(v)
        Speed = v
    end
})

-- =========================
-- NOTIFICATION
-- =========================
Rayfield:Notify({
    Title = "Super Rings V3 Loaded",
    Content = "Ultimate control enabled 🌪️",
    Duration = 6
})
