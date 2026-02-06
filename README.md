# zen-yokai-hub



--// Services
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

------------------------------------------------
-- GUI
------------------------------------------------
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
ScreenGui.Name = "ZenYokaiHub"

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.fromScale(0.25, 0.38)
Main.Position = UDim2.fromScale(0.37, 0.3)
Main.BackgroundColor3 = Color3.fromRGB(20,20,25)
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true

Instance.new("UICorner", Main).CornerRadius = UDim.new(0,12)

local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1,0,0,40)
Title.BackgroundTransparency = 1
Title.Text = "Zen x Yokai Hub"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.TextColor3 = Color3.fromRGB(255,255,255)

------------------------------------------------
-- Button Helper
------------------------------------------------
local function createButton(text, y)
    local b = Instance.new("TextButton", Main)
    b.Size = UDim2.new(0.85,0,0,35)
    b.Position = UDim2.new(0.075,0,0,y)
    b.BackgroundColor3 = Color3.fromRGB(35,35,40)
    b.Text = text
    b.Font = Enum.Font.Gotham
    b.TextSize = 14
    b.TextColor3 = Color3.fromRGB(255,255,255)
    b.BorderSizePixel = 0
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,8)
    return b
end

------------------------------------------------
-- STATES
------------------------------------------------
local AimbotEnabled = false
local Mode = "Yokai"

------------------------------------------------
-- AIMBOT MODE BUTTON
------------------------------------------------
local ModeBtn = createButton("Mode: Yokai", 55)
ModeBtn.MouseButton1Click:Connect(function()
    Mode = (Mode == "Yokai") and "Zen" or "Yokai"
    ModeBtn.Text = "Mode: "..Mode
end)

------------------------------------------------
-- AIMBOT
------------------------------------------------
local YokaiLoaded = false
local YokaiAimbot
local Locking, Target = false, nil

local function getTarget()
    local closest, dist = nil, math.huge
    for _,plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer
        and plr.Character
        and plr.Character:FindFirstChild("Head")
        and plr.Character:FindFirstChild("Humanoid")
        and plr.Character.Humanoid.Health > 0 then

            local pos, vis = Camera:WorldToViewportPoint(plr.Character.Head.Position)
            if vis then
                local mag = (Vector2.new(pos.X,pos.Y) - UIS:GetMouseLocation()).Magnitude
                if mag < dist then
                    dist = mag
                    closest = plr.Character.Head
                end
            end
        end
    end
    return closest
end

local AimBtn = createButton("Aimbot: OFF", 100)
AimBtn.MouseButton1Click:Connect(function()
    AimbotEnabled = not AimbotEnabled
    AimBtn.Text = "Aimbot: "..(AimbotEnabled and "ON" or "OFF")

    if AimbotEnabled and Mode == "Yokai" and not YokaiLoaded then
        YokaiAimbot = loadstring(game:HttpGet(
            "https://raw.githubusercontent.com/Exunys/Aimbot-V3/main/src/Aimbot.lua"
        ))()
        YokaiAimbot.Load()
        YokaiLoaded = true
    end

    if not AimbotEnabled then
        Locking = false
        Target = nil
    end
end)

UIS.InputBegan:Connect(function(i)
    if AimbotEnabled and Mode == "Zen"
    and i.UserInputType == Enum.UserInputType.MouseButton2 then
        Locking = true
        Target = getTarget()
    end
end)

UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton2 then
        Locking = false
        Target = nil
    end
end)

RunService.RenderStepped:Connect(function()
    if AimbotEnabled and Mode == "Zen" and Locking and Target then
        Camera.CFrame = CFrame.new(Camera.CFrame.Position, Target.Position)
    end
end)

------------------------------------------------
-- ESP GARIS + JARAK (ANTI BUG)
------------------------------------------------
local ESPEnabled = false
local ESPObjects = {} 
-- ESPObjects[player] = { line = Drawing, text = Drawing }

local function clearESP()
    for _,obj in pairs(ESPObjects) do
        if obj.line then obj.line:Remove() end
        if obj.text then obj.text:Remove() end
    end
    table.clear(ESPObjects)
end

local ESPBtn = createButton("ESP: OFF", 145)
ESPBtn.MouseButton1Click:Connect(function()
    ESPEnabled = not ESPEnabled
    ESPBtn.Text = "ESP: "..(ESPEnabled and "ON" or "OFF")

    if not ESPEnabled then
        clearESP()
    end
end)

RunService.RenderStepped:Connect(function()
    if not ESPEnabled then return end

    -- cleanup invalid
    for plr,obj in pairs(ESPObjects) do
        if not plr
        or not plr.Character
        or not plr.Character:FindFirstChild("HumanoidRootPart")
        or plr.Character.Humanoid.Health <= 0 then
            if obj.line then obj.line:Remove() end
            if obj.text then obj.text:Remove() end
            ESPObjects[plr] = nil
        end
    end

    for _,plr in pairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer
        and plr.Character
        and plr.Character:FindFirstChild("HumanoidRootPart")
        and plr.Character:FindFirstChild("Humanoid")
        and plr.Character.Humanoid.Health > 0 then

            if not ESPObjects[plr] then
                local line = Drawing.new("Line")
                line.Color = Color3.fromRGB(255,0,0)
                line.Thickness = 1
                line.Transparency = 1

                local text = Drawing.new("Text")
                text.Color = Color3.fromRGB(255,255,255)
                text.Size = 13
                text.Center = true
                text.Outline = true
                text.Font = 2

                ESPObjects[plr] = { line = line, text = text }
            end

            local hrp = plr.Character.HumanoidRootPart
            local pos, vis = Camera:WorldToViewportPoint(hrp.Position)
            local obj = ESPObjects[plr]

            if vis then
                obj.line.Visible = true
                obj.line.From = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y)
                obj.line.To = Vector2.new(pos.X, pos.Y)

                local dist = (Camera.CFrame.Position - hrp.Position).Magnitude
                obj.text.Text = string.format("%.1fm", dist)
                obj.text.Position = Vector2.new(pos.X, pos.Y - 15)
                obj.text.Visible = true
            else
                obj.line.Visible = false
                obj.text.Visible = false
            end
        end
    end
end)

