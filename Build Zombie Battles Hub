-- Build Zombie Battles Hub for RiftUI.
-- No external web requests are made by this script.

local Rift = loadstring(game:HttpGet("https://raw.githubusercontent.com/Naymmmm/riftui/main/public/Loader.luau"))()

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local FALL_HEIGHT = 20
local LANDING_TIME = 1

local POSTS = {
    Green = {
        Blocks = Vector3.new(-75.28536224365235, 11.551590919494629, -1.7787193059921265),
        Fast = Vector3.new(-134.83740234375, 10.99803638458252, 16.480812072753908),
        Basic = Vector3.new(-135.41986083984376, 10.99803638458252, -1.9556114673614503),
        Tank = Vector3.new(-136.58407592773438, 10.99803638458252, -22.031660079956056),
    },
    Red = {
        Blocks = Vector3.new(-249.62139892578126, 11.551590919494629, -176.61073303222657),
        Fast = Vector3.new(-230.96165466308595, 10.99803638458252, -116.65740966796875),
        Basic = Vector3.new(-247.86572265625, 10.99803638458252, -118.57408142089844),
        Tank = Vector3.new(-270.8538513183594, 10.99803638458252, -118.3459701538086),
    },
    Yellow = {
        Blocks = Vector3.new(-426.2332763671875, 11.551590919494629, -3.438368320465088),
        Fast = Vector3.new(-365.9183349609375, 10.99803638458252, -20.095909118652345),
        Basic = Vector3.new(-365.09478759765627, 10.99803638458252, -2.950899124145508),
        Tank = Vector3.new(-364.550537109375, 10.99803638458252, 17.22115707397461),
    },
    Blue = {
        Blocks = Vector3.new(-251.54856872558595, 11.551590919494629, 169.78292846679688),
        Fast = Vector3.new(-269.7121276855469, 10.99803638458252, 110.8096694946289),
        Basic = Vector3.new(-247.7137451171875, 10.99803638458252, 110.7430191040039),
        Tank = Vector3.new(-228.77919006347657, 10.99803638458252, 111.08419036865235),
    },
}

local Hub = Rift:CreateHub({
    Name = "Build Zombie Battles Hub",
    Id = "IUD-BZB!",
    Subtitle = "Team locked post routes",
    ToggleKey = Enum.KeyCode.RightShift,
})

local TeamsTab = Hub:Tab({ Name = "Teams", Icon = "users", Description = "Choose a route for your current team" })
local SettingsTab = Hub:Tab({ Name = "Settings", Icon = "settings", Description = "Teleport and movement settings" })
local activeLoop, controls, applyMovement = nil, {}, true

local function teamName()
    return LocalPlayer.Team and LocalPlayer.Team.Name or nil
end

local function rootPart()
    local character = LocalPlayer.Character
    return character and character:FindFirstChild("HumanoidRootPart")
end

local function teleportAbove(position)
    local root = rootPart()
    if not root then return false, "Your character is not ready." end
    root.CFrame = CFrame.new(position + Vector3.new(0, FALL_HEIGHT, 0))
    return true
end

local Movement = SettingsTab:Section({ Name = "Movement" })
local WaitInput = Movement:Input({ Name = "Time wait before target", Flag = "TeleportWait", Numeric = true, Default = "1", Placeholder = "Seconds" })
local SpeedInput = Movement:Input({ Name = "Speed", Flag = "WalkSpeed", Numeric = true, Default = "16", Placeholder = "WalkSpeed" })
local JumpInput = Movement:Input({ Name = "Jump", Flag = "JumpPower", Numeric = true, Default = "50", Placeholder = "JumpPower" })
local MovementStatus = Movement:Label("Movement values are applied every 0.5 seconds.")
Movement:Toggle({ Name = "Apply speed and jump", Flag = "ApplyMovement", Default = true, Callback = function(on) applyMovement = on end })

local function inputNumber(input, fallback)
    return math.max(0, tonumber(input:Get()) or fallback)
end

task.spawn(function()
    while task.wait(0.5) do
        if applyMovement then
            local character = LocalPlayer.Character
            local humanoid = character and character:FindFirstChildOfClass("Humanoid")
            if humanoid then
                humanoid.WalkSpeed = inputNumber(SpeedInput, 16)
                humanoid.UseJumpPower = true
                humanoid.JumpPower = inputNumber(JumpInput, 50)
                MovementStatus:Set(string.format("Applying Speed %s / Jump %s", SpeedInput:Get(), JumpInput:Get()))
            end
        end
    end
end)

local function stopLoop()
    local old = activeLoop
    activeLoop = nil
    if old and controls[old.team] and controls[old.team][old.route] then
        controls[old.team][old.route]:Set(false, true)
    end
end

local function beginLoop(team, route)
    if teamName() ~= team then
        Hub:Notify({ Title = "Wrong team", Content = "You must be on the " .. team .. " team to run this route.", Icon = "shield-alert", Duration = 4 })
        return false
    end

    stopLoop()
    local loop = { team = team, route = route }
    activeLoop = loop
    task.spawn(function()
        while activeLoop == loop do
            if teamName() ~= team then
                Hub:Notify({ Title = "Route stopped", Content = "Your team changed.", Icon = "shield-alert", Duration = 4 })
                stopLoop()
                break
            end

            local ok, err = teleportAbove(POSTS[team].Blocks)
            if not ok then
                Hub:Notify({ Title = "Route stopped", Content = err, Icon = "triangle-alert", Duration = 4 })
                stopLoop()
                break
            end
            task.wait(inputNumber(WaitInput, 1))
            if activeLoop ~= loop then break end

            ok, err = teleportAbove(POSTS[team][route])
            if not ok then
                Hub:Notify({ Title = "Route stopped", Content = err, Icon = "triangle-alert", Duration = 4 })
                stopLoop()
                break
            end
            task.wait(LANDING_TIME)
        end
    end)
    Hub:Notify({ Title = "Route started", Content = team .. " → Blocks → " .. route, Icon = "play", Duration = 3 })
    return true
end

for _, team in ipairs({ "Green", "Red", "Yellow", "Blue" }) do
    local section = TeamsTab:Section({ Name = team .. " team" })
    section:Paragraph({ Title = "Team lock", Content = "Available only while your Roblox team is " .. team .. ". Each route falls onto Blocks, then its selected post." })
    controls[team] = {}
    for _, route in ipairs({ "Basic", "Fast", "Tank" }) do
        controls[team][route] = section:Toggle({
            Name = "Loop " .. route,
            Flag = team .. "Loop" .. route,
            Default = false,
            Callback = function(on)
                local control = controls[team][route]
                if on then
                    if not beginLoop(team, route) then control:Set(false, true) end
                elseif activeLoop and activeLoop.team == team and activeLoop.route == route then
                    stopLoop()
                    Hub:Notify({ Title = "Route stopped", Content = team .. " " .. route .. " loop stopped.", Icon = "square", Duration = 3 })
                end
            end,
        })
    end
end

Hub:Notify({ Title = "Build Zombie Battles Hub ready", Content = "Open Teams and choose a route for your current team.", Icon = "map-pin", Duration = 4 })
