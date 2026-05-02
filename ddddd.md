local Players = game:GetService("Players")
local RS = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local TS = game:GetService("TweenService")
local Cam = workspace.CurrentCamera
local LP = Players.LocalPlayer
local Workspace = workspace

getgenv().Settings = getgenv().Settings or {
    Aimbot = false, FOV = 150, ShowFOV = true, Smooth = 5, 
    Predict = false, PredictPower = 0.15, Headshot = true, VerificarTime = true,
    DistanciaMax = 1000, NoRecoil = false,
    InfJump = false, Fly = false, FlySpeed = 100,
    NoClip = false, SpeedHack = false, SpeedValue = 16, AntiVoid = false,
    Amigos = {}, GodMode = false, InstantCollect = false,
    MenuKey = "RightShift"
}

local Target, Locked, Flying, FlyBody = nil, false, false, nil
local AimbotConnection, FlyConnection = nil, nil
local GodModeConnections = {}
local AmigosLista = getgenv().Settings.Amigos
local AguardandoTecla = false

local Circle = Drawing.new("Circle")
Circle.Thickness = 2
Circle.NumSides = 64
Circle.Radius = getgenv().Settings.FOV
Circle.Filled = false
Circle.Visible = false
Circle.Color = Color3.fromRGB(157, 0, 255)

local KeyNames = {RightShift="SHIFT DIREITO",LeftShift="SHIFT ESQUERDO",RightAlt="ALT DIREITO",T="T",Insert="INSERT",Home="HOME",Space="ESPAÇO",F1="F1",F2="F2",F3="F3",F4="F4",F5="F5",F6="F6",F7="F7",F8="F8",F9="F9",F10="F10",F11="F11",F12="F12"}

local function Notif(txt) pcall(function() game.StarterGui:SetCore("SendNotification", {Title = "⚡ MVP PRO", Text = txt, Duration = 2}) end) end

local function MesmoTime(jogador)
    if not getgenv().Settings.VerificarTime then return false end
    if not jogador.Team or not LP.Team then return false end
    return jogador.Team == LP.Team
end

local function EhAmigo(jogador) return AmigosLista[jogador.Name] == true end

local function PodeMirar(jogador)
    if jogador == LP or EhAmigo(jogador) or MesmoTime(jogador) then return false end
    if not jogador.Character then return false end
    local hum = jogador.Character:FindFirstChild("Humanoid")
    return hum and hum.Health > 0
end

local function GetTarget()
    local closest, dist = nil, getgenv().Settings.FOV
    local center = Vector2.new(Cam.ViewportSize.X/2, Cam.ViewportSize.Y/2)
    local minhaPos = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
    if not minhaPos then return nil end
    for _, plr in pairs(Players:GetPlayers()) do
        if PodeMirar(plr) then
            local head = plr.Character:FindFirstChild("Head")
            if head then
                local distancia3D = (minhaPos.Position - head.Position).Magnitude
                if distancia3D > getgenv().Settings.DistanciaMax then continue end
                local screen, vis = Cam:WorldToViewportPoint(head.Position)
                if vis then
                    local mag = (center - Vector2.new(screen.X, screen.Y)).Magnitude
                    if mag < dist then dist, closest = mag, plr end
                end
            end
        end
    end
    return closest
end

local function TeleportTo(location)
    if not LP.Character or not LP.Character:FindFirstChild("HumanoidRootPart") then return end
    local locations = {
        Banco = Vector3.new(-2332.44, 3.54, 126.29), Discoteca = Vector3.new(-1170.28, -12.83, -111.50),
        Cassino = Vector3.new(-2351.27, -24.52, -729.67), Deposito = Vector3.new(-1617.85, -24.64, -843.28),
        STB = Vector3.new(-1798.51, -8.25, 597.20), FNO = Vector3.new(-1100.42, 16.24, -903.57),
        YGG = Vector3.new(-1631.59, 3.45, -560.89), Policia = Vector3.new(-2382.64, 3.49, 629.45),
        CIA = Vector3.new(-1428.35, -82.54, 216.94), Garagem = Vector3.new(-1415.49, 3.49, -131.47),
        Grama = Vector3.new(-1994.25, 3.49, 190.09), LojaArma1 = Vector3.new(-1640.87, 3.51, -84.56),
        LojaArma2 = Vector3.new(-1894.24, 3.51, -756.00), Mochila = Vector3.new(-1940.26, 3.51, -860.86)
    }
    if locations[location] then
        LP.Character.HumanoidRootPart.CFrame = CFrame.new(locations[location]) * CFrame.new(0, 5, 0)
        Notif("TP " .. location)
    end
end

local function StartAimbot()
    if AimbotConnection then return end
    AimbotConnection = RS.RenderStepped:Connect(function()
        if not getgenv().Settings.Aimbot then
            if AimbotConnection then AimbotConnection:Disconnect() AimbotConnection = nil end
            return
        end
        Circle.Position = Vector2.new(Cam.ViewportSize.X/2, Cam.ViewportSize.Y/2)
        Circle.Radius = getgenv().Settings.FOV
        Circle.Visible = getgenv().Settings.ShowFOV
        local mirando = UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) or UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
        if not mirando then Locked, Target = false, nil; return end
        if Locked and Target and Target.Character then
            local part = getgenv().Settings.Headshot and Target.Character:FindFirstChild("Head") or Target.Character:FindFirstChild("HumanoidRootPart")
            if part and PodeMirar(Target) then
                local pos = part.Position
                if getgenv().Settings.Predict and Target.Character:FindFirstChild("HumanoidRootPart") then
                    pos = pos + (Target.Character.HumanoidRootPart.Velocity * getgenv().Settings.PredictPower)
                end
                local smooth = 1 - (getgenv().Settings.Smooth / 10)
                Cam.CFrame = Cam.CFrame:Lerp(CFrame.new(Cam.CFrame.Position, pos), smooth)
                return
            else Locked, Target = false, nil end
        end
        local novoAlvo = GetTarget()
        if novoAlvo then Target, Locked = novoAlvo, true end
    end)
end

local function StartFly()
    if FlyConnection then return end
    FlyConnection = RS.RenderStepped:Connect(function()
        if not getgenv().Settings.Fly then
            if FlyConnection then FlyConnection:Disconnect() FlyConnection = nil end
            if FlyBody then FlyBody:Destroy() FlyBody = nil end
            Flying = false
            return
        end
        if LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
            local root = LP.Character.HumanoidRootPart
            if not Flying then
                Flying = true
                FlyBody = Instance.new("BodyVelocity", root)
                FlyBody.MaxForce = Vector3.new(9e9, 9e9, 9e9)
            end
            if FlyBody then
                local dir = Vector3.new(0, 0, 0)
                if UIS:IsKeyDown(Enum.KeyCode.W) then dir = dir + Cam.CFrame.LookVector end
                if UIS:IsKeyDown(Enum.KeyCode.S) then dir = dir - Cam.CFrame.LookVector end
                if UIS:IsKeyDown(Enum.KeyCode.A) then dir = dir - Cam.CFrame.RightVector end
                if UIS:IsKeyDown(Enum.KeyCode.D) then dir = dir + Cam.CFrame.RightVector end
                if UIS:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.new(0, 1, 0) end
                if UIS:IsKeyDown(Enum.KeyCode.LeftShift) then dir = dir - Vector3.new(0, 1, 0) end
                if dir.Magnitude > 0 then dir = dir.Unit end
                FlyBody.Velocity = dir * getgenv().Settings.FlySpeed
            end
        end
    end)
end

local function EnableGodMode()
    if not LP.Character then return end
    local hum = LP.Character:FindFirstChild("Humanoid")
    if not hum then return end
    for _, conn in pairs(GodModeConnections) do pcall(function() conn:Disconnect() end) end
    GodModeConnections = {}
    local healthConn = hum:GetPropertyChangedSignal("Health"):Connect(function()
        if getgenv().Settings.GodMode and hum.Health < hum.MaxHealth then hum.Health = hum.MaxHealth end
    end)
    table.insert(GodModeConnections, healthConn)
    pcall(function()
        for _, ff in pairs(LP.Character:GetChildren()) do if ff:IsA("ForceField") then ff:Destroy() end end
        local ff = Instance.new("ForceField")
        ff.Visible = false
        ff.Parent = LP.Character
    end)
    hum.Health = hum.MaxHealth
end

local function DisableGodMode()
    for _, conn in pairs(GodModeConnections) do pcall(function() conn:Disconnect() end) end
    GodModeConnections = {}
    if LP.Character then
        for _, ff in pairs(LP.Character:GetChildren()) do if ff:IsA("ForceField") then ff:Destroy() end end
    end
end

local Gui = Instance.new("ScreenGui")
Gui.Name = "MVPHub"
Gui.ResetOnSpawn = false
Gui.Parent = game:GetService("CoreGui")

local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 680, 0, 560)
Main.Position = UDim2.new(0.5, -340, 0.5, -280)
Main.BackgroundColor3 = Color3.fromRGB(5, 5, 10)
Main.BackgroundTransparency = 0.1
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Visible = true
Main.Parent = Gui

local MainCorner = Instance.new("UICorner", Main)
MainCorner.CornerRadius = UDim.new(0, 20)

local MainStroke = Instance.new("UIStroke", Main)
MainStroke.Thickness = 2
MainStroke.Color = Color3.fromRGB(157, 0, 255)
MainStroke.Transparency = 0.4

local Glow = Instance.new("Frame", Main)
Glow.Size = UDim2.new(1, 30, 1, 30)
Glow.Position = UDim2.new(0, -15, 0, -15)
Glow.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
Glow.BackgroundTransparency = 0.92
Glow.BorderSizePixel = 0
Glow.ZIndex = 0
GlowCorner = Instance.new("UICorner", Glow)
GlowCorner.CornerRadius = UDim.new(0, 30)

local Header = Instance.new("Frame", Main)
Header.Size = UDim2.new(1, -40, 0, 65)
Header.Position = UDim2.new(0, 20, 0, 15)
Header.BackgroundColor3 = Color3.fromRGB(10, 10, 18)
Header.BackgroundTransparency = 0.5
Header.BorderSizePixel = 0
local HeaderCorner = Instance.new("UICorner", Header)
HeaderCorner.CornerRadius = UDim.new(0, 15)

local HeaderStroke = Instance.new("UIStroke", Header)
HeaderStroke.Thickness = 1.5
HeaderStroke.Color = Color3.fromRGB(157, 0, 255)
HeaderStroke.Transparency = 0.5

local Logo = Instance.new("Frame", Header)
Logo.Size = UDim2.new(0, 45, 0, 45)
Logo.Position = UDim2.new(0, 15, 0.5, -22)
Logo.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
Logo.BackgroundTransparency = 0.2
Logo.BorderSizePixel = 0
local LogoCorner = Instance.new("UICorner", Logo)
LogoCorner.CornerRadius = UDim.new(0, 12)

local LogoIcon = Instance.new("TextLabel", Logo)
LogoIcon.Size = UDim2.new(1, 0, 1, 0)
LogoIcon.BackgroundTransparency = 1
LogoIcon.Text = "⚡"
LogoIcon.TextSize = 26
LogoIcon.Font = Enum.Font.GothamBlack
LogoIcon.TextColor3 = Color3.fromRGB(157, 0, 255)

local Title = Instance.new("TextLabel", Header)
Title.Size = UDim2.new(0.5, 0, 0, 28)
Title.Position = UDim2.new(0, 75, 0, 8)
Title.BackgroundTransparency = 1
Title.Text = "MVP PRO HUB"
Title.Font = Enum.Font.GothamBlack
Title.TextSize = 20
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextXAlignment = Enum.TextXAlignment.Left

local Subtitle = Instance.new("TextLabel", Header)
Subtitle.Size = UDim2.new(0.5, 0, 0, 16)
Subtitle.Position = UDim2.new(0, 75, 0, 36)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "FUTURISTIC EDITION"
Subtitle.Font = Enum.Font.Gotham
Subtitle.TextSize = 11
Subtitle.TextColor3 = Color3.fromRGB(157, 0, 255)
Subtitle.TextXAlignment = Enum.TextXAlignment.Left

local CloseBtn = Instance.new("TextButton", Header)
CloseBtn.Size = UDim2.new(0, 36, 0, 36)
CloseBtn.Position = UDim2.new(1, -46, 0.5, -18)
CloseBtn.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
CloseBtn.Text = "✕"
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 18
CloseBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
CloseBtn.BorderSizePixel = 0
CloseBtn.AutoButtonColor = false
local CloseCorner = Instance.new("UICorner", CloseBtn)
CloseCorner.CornerRadius = UDim.new(0, 10)
CloseBtn.MouseButton1Click:Connect(function() Main.Visible = false end)

local Categories = {"🎯 AIMBOT", "⚡ MOVIMENTO", "📍 TELEPORT", "⭐ AMIGOS", "🛡️ OUTROS", "⚙️ CONFIG"}
local CategoryButtons = {}

local CatContainer = Instance.new("Frame", Main)
CatContainer.Size = UDim2.new(0, 160, 1, -95)
CatContainer.Position = UDim2.new(0, 20, 0, 90)
CatContainer.BackgroundColor3 = Color3.fromRGB(10, 10, 18)
CatContainer.BackgroundTransparency = 0.5
CatContainer.BorderSizePixel = 0
local CatCorner = Instance.new("UICorner", CatContainer)
CatCorner.CornerRadius = UDim.new(0, 15)

local ContentContainer = Instance.new("Frame", Main)
ContentContainer.Size = UDim2.new(0, 470, 1, -95)
ContentContainer.Position = UDim2.new(0, 190, 0, 90)
ContentContainer.BackgroundColor3 = Color3.fromRGB(10, 10, 18)
ContentContainer.BackgroundTransparency = 0.5
ContentContainer.BorderSizePixel = 0
local ContentCorner = Instance.new("UICorner", ContentContainer)
ContentCorner.CornerRadius = UDim.new(0, 15)

local Scroll = Instance.new("ScrollingFrame", ContentContainer)
Scroll.Size = UDim2.new(1, -10, 1, -10)
Scroll.Position = UDim2.new(0, 5, 0, 5)
Scroll.BackgroundTransparency = 1
Scroll.BorderSizePixel = 0
Scroll.ScrollBarThickness = 4
Scroll.ScrollBarImageColor3 = Color3.fromRGB(157, 0, 255)

local ScrollList = Instance.new("UIListLayout", Scroll)
ScrollList.Padding = UDim.new(0, 12)
ScrollList.HorizontalAlignment = Enum.HorizontalAlignment.Center
ScrollList:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    Scroll.CanvasSize = UDim2.new(0, 0, 0, ScrollList.AbsoluteContentSize.Y + 20)
end)

for i, cat in ipairs(Categories) do
    local btn = Instance.new("TextButton", CatContainer)
    btn.Size = UDim2.new(1, -20, 0, 48)
    btn.Position = UDim2.new(0, 10, 0, 8 + (i-1) * 56)
    btn.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
    btn.BackgroundTransparency = 0.5
    btn.Text = cat
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 13
    btn.TextColor3 = Color3.fromRGB(180, 180, 200)
    btn.BorderSizePixel = 0
    btn.AutoButtonColor = false
    local btnCorner = Instance.new("UICorner", btn)
    btnCorner.CornerRadius = UDim.new(0, 10)
    local btnStroke = Instance.new("UIStroke", btn)
    btnStroke.Thickness = 1
    btnStroke.Color = Color3.fromRGB(157, 0, 255)
    btnStroke.Transparency = 0.6
    CategoryButtons[cat] = btn
end

local function ClearContent()
    for _, child in pairs(Scroll:GetChildren()) do
        if child:IsA("Frame") or child:IsA("TextButton") then child:Destroy() end
    end
end

local function CreateSection(text)
    local section = Instance.new("Frame", Scroll)
    section.Size = UDim2.new(1, -20, 0, 38)
    section.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
    section.BackgroundTransparency = 0.85
    section.BorderSizePixel = 0
    local sectionCorner = Instance.new("UICorner", section)
    sectionCorner.CornerRadius = UDim.new(0, 10)
    local label = Instance.new("TextLabel", section)
    label.Size = UDim2.new(1, -25, 1, 0)
    label.Position = UDim2.new(0, 15, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.Font = Enum.Font.GothamBold
    label.TextSize = 13
    label.TextColor3 = Color3.new(1, 1, 1)
    label.TextXAlignment = Enum.TextXAlignment.Left
end

local function CreateToggle(text, setting)
    local frame = Instance.new("Frame", Scroll)
    frame.Size = UDim2.new(1, -20, 0, 48)
    frame.BackgroundColor3 = Color3.fromRGB(12, 12, 20)
    frame.BackgroundTransparency = 0.4
    frame.BorderSizePixel = 0
    local frameCorner = Instance.new("UICorner", frame)
    frameCorner.CornerRadius = UDim.new(0, 12)
    local frameStroke = Instance.new("UIStroke", frame)
    frameStroke.Thickness = 1
    frameStroke.Color = Color3.fromRGB(157, 0, 255)
    frameStroke.Transparency = 0.7
    local label = Instance.new("TextLabel", frame)
    label.Size = UDim2.new(0.7, 0, 1, 0)
    label.Position = UDim2.new(0, 15, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = text
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextColor3 = Color3.fromRGB(230, 230, 240)
    label.TextXAlignment = Enum.TextXAlignment.Left
    local switch = Instance.new("Frame", frame)
    switch.Size = UDim2.new(0, 50, 0, 26)
    switch.Position = UDim2.new(1, -65, 0.5, -13)
    switch.BackgroundColor3 = getgenv().Settings[setting] and Color3.fromRGB(157, 0, 255) or Color3.fromRGB(40, 40, 55)
    switch.BorderSizePixel = 0
    local switchCorner = Instance.new("UICorner", switch)
    switchCorner.CornerRadius = UDim.new(1, 0)
    local knob = Instance.new("Frame", switch)
    knob.Size = UDim2.new(0, 22, 0, 22)
    knob.Position = getgenv().Settings[setting] and UDim2.new(1, -25, 0.5, -11) or UDim2.new(0, 3, 0.5, -11)
    knob.BackgroundColor3 = Color3.new(1, 1, 1)
    knob.BorderSizePixel = 0
    local knobCorner = Instance.new("UICorner", knob)
    knobCorner.CornerRadius = UDim.new(1, 0)
    local btn = Instance.new("TextButton", frame)
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.MouseButton1Click:Connect(function()
        getgenv().Settings[setting] = not getgenv().Settings[setting]
        local enabled = getgenv().Settings[setting]
        TS:Create(switch, TweenInfo.new(0.2), {BackgroundColor3 = enabled and Color3.fromRGB(157, 0, 255) or Color3.fromRGB(40, 40, 55)}):Play()
        TS:Create(knob, TweenInfo.new(0.2), {Position = enabled and UDim2.new(1, -25, 0.5, -11) or UDim2.new(0, 3, 0.5, -11)}):Play()
        if setting == "GodMode" then if enabled then EnableGodMode() else DisableGodMode() end end
    end)
end

local function CreateSlider(text, setting, min, max)
    local frame = Instance.new("Frame", Scroll)
    frame.Size = UDim2.new(1, -20, 0, 78)
    frame.BackgroundColor3 = Color3.fromRGB(12, 12, 20)
    frame.BackgroundTransparency = 0.4
    frame.BorderSizePixel = 0
    local frameCorner = Instance.new("UICorner", frame)
    frameCorner.CornerRadius = UDim.new(0, 12)
    local frameStroke = Instance.new("UIStroke", frame)
    frameStroke.Thickness = 1
    frameStroke.Color = Color3.fromRGB(157, 0, 255)
    frameStroke.Transparency = 0.7
    local label = Instance.new("TextLabel", frame)
    label.Size = UDim2.new(1, -80, 0, 24)
    label.Position = UDim2.new(0, 15, 0, 8)
    label.BackgroundTransparency = 1
    label.Text = text .. ": " .. getgenv().Settings[setting]
    label.Font = Enum.Font.Gotham
    label.TextSize = 13
    label.TextColor3 = Color3.fromRGB(230, 230, 240)
    label.TextXAlignment = Enum.TextXAlignment.Left
    local valueLabel = Instance.new("TextLabel", frame)
    valueLabel.Size = UDim2.new(0, 60, 0, 30)
    valueLabel.Position = UDim2.new(1, -75, 0, 4)
    valueLabel.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
    valueLabel.BackgroundTransparency = 0.2
    valueLabel.Text = tostring(getgenv().Settings[setting])
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.TextSize = 13
    valueLabel.TextColor3 = Color3.new(1, 1, 1)
    local valueCorner = Instance.new("UICorner", valueLabel)
    valueCorner.CornerRadius = UDim.new(0, 8)
    local track = Instance.new("Frame", frame)
    track.Size = UDim2.new(1, -30, 0, 8)
    track.Position = UDim2.new(0, 15, 1, -20)
    track.BackgroundColor3 = Color3.fromRGB(40, 40, 55)
    track.BorderSizePixel = 0
    local trackCorner = Instance.new("UICorner", track)
    trackCorner.CornerRadius = UDim.new(1, 0)
    local fill = Instance.new("Frame", track)
    fill.Size = UDim2.new((getgenv().Settings[setting] - min) / (max - min), 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
    fill.BorderSizePixel = 0
    local fillCorner = Instance.new("UICorner", fill)
    fillCorner.CornerRadius = UDim.new(1, 0)
    local dragging = false
    track.InputBegan:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = true end end)
    UIS.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 then dragging = false end end)
    RS.RenderStepped:Connect(function()
        if dragging then
            local mouse = UIS:GetMouseLocation()
            local percent = math.clamp((mouse.X - track.AbsolutePosition.X) / track.AbsoluteSize.X, 0, 1)
            local value = math.floor(min + ((max - min) * percent))
            getgenv().Settings[setting] = value
            fill.Size = UDim2.new(percent, 0, 1, 0)
            label.Text = text .. ": " .. value
            valueLabel.Text = tostring(value)
            if setting == "FOV" and Circle then Circle.Radius = value end
        end
    end)
end

local function CreateButton(text, callback)
    local btn = Instance.new("TextButton", Scroll)
    btn.Size = UDim2.new(1, -20, 0, 44)
    btn.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
    btn.BackgroundTransparency = 0.75
    btn.Text = text
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 13
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.BorderSizePixel = 0
    local btnCorner = Instance.new("UICorner", btn)
    btnCorner.CornerRadius = UDim.new(0, 10)
    btn.MouseEnter:Connect(function() TS:Create(btn, TweenInfo.new(0.2), {BackgroundTransparency = 0.5}):Play() end)
    btn.MouseLeave:Connect(function() TS:Create(btn, TweenInfo.new(0.2), {BackgroundTransparency = 0.75}):Play() end)
    btn.MouseButton1Click:Connect(callback)
end

local function CreateTeleportButton(text, location)
    CreateButton(text, function() TeleportTo(location) end)
end

local function CriarConfigTecla()
    local frame = Instance.new("Frame", Scroll)
    frame.Size = UDim2.new(1, -20, 0, 90)
    frame.BackgroundColor3 = Color3.fromRGB(12, 12, 20)
    frame.BackgroundTransparency = 0.4
    frame.BorderSizePixel = 0
    local frameCorner = Instance.new("UICorner", frame)
    frameCorner.CornerRadius = UDim.new(0, 12)
    local label = Instance.new("TextLabel", frame)
    label.Size = UDim2.new(1, -30, 0, 28)
    label.Position = UDim2.new(0, 15, 0, 10)
    label.BackgroundTransparency = 1
    label.Text = "🔑 TECLA DO MENU"
    label.Font = Enum.Font.GothamBold
    label.TextSize = 13
    label.TextColor3 = Color3.fromRGB(255, 255, 255)
    label.TextXAlignment = Enum.TextXAlignment.Left
    local teclaBtn = Instance.new("TextButton", frame)
    teclaBtn.Size = UDim2.new(0, 180, 0, 42)
    teclaBtn.Position = UDim2.new(0.5, -90, 0, 48)
    teclaBtn.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
    teclaBtn.BackgroundTransparency = 0.3
    teclaBtn.Text = KeyNames[getgenv().Settings.MenuKey] or getgenv().Settings.MenuKey
    teclaBtn.Font = Enum.Font.GothamBold
    teclaBtn.TextSize = 14
    teclaBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    teclaBtn.BorderSizePixel = 0
    teclaBtn.AutoButtonColor = false
    local teclaCorner = Instance.new("UICorner", teclaBtn)
    teclaCorner.CornerRadius = UDim.new(0, 25)
    teclaBtn.MouseButton1Click:Connect(function()
        teclaBtn.Text = "..."
        teclaBtn.BackgroundColor3 = Color3.fromRGB(200, 100, 0)
        local conn
        conn = UIS.InputBegan:Connect(function(input, gpe)
            if gpe then return end
            if input.KeyCode ~= Enum.KeyCode.Unknown then
                local nomeTecla = input.KeyCode.Name
                getgenv().Settings.MenuKey = nomeTecla
                teclaBtn.Text = KeyNames[nomeTecla] or nomeTecla
                teclaBtn.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
                Notif("✅ Tecla: " .. (KeyNames[nomeTecla] or nomeTecla))
                conn:Disconnect()
            end
        end)
        task.delay(5, function()
            if teclaBtn.Text == "..." then
                teclaBtn.Text = KeyNames[getgenv().Settings.MenuKey] or getgenv().Settings.MenuKey
                teclaBtn.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
                conn:Disconnect()
            end
        end)
    end)
end

local function CriarListaAmigos()
    local container = Instance.new("Frame", Scroll)
    container.Size = UDim2.new(1, -20, 0, 400)
    container.BackgroundColor3 = Color3.fromRGB(12, 12, 20)
    container.BackgroundTransparency = 0.4
    container.BorderSizePixel = 0
    local containerCorner = Instance.new("UICorner", container)
    containerCorner.CornerRadius = UDim.new(0, 12)
    local scroll = Instance.new("ScrollingFrame", container)
    scroll.Size = UDim2.new(1, -10, 1, -10)
    scroll.Position = UDim2.new(0, 5, 0, 5)
    scroll.BackgroundTransparency = 1
    scroll.BorderSizePixel = 0
    scroll.ScrollBarThickness = 3
    local layout = Instance.new("UIListLayout", scroll)
    layout.Padding = UDim.new(0, 8)
    local function Atualizar()
        for _, child in pairs(scroll:GetChildren()) do if child:IsA("Frame") then child:Destroy() end end
        for _, plr in pairs(Players:GetPlayers()) do
            if plr ~= LP then
                local ehAmigo = AmigosLista[plr.Name] == true
                local item = Instance.new("Frame", scroll)
                item.Size = UDim2.new(1, -10, 0, 52)
                item.BackgroundColor3 = ehAmigo and Color3.fromRGB(157, 0, 255) or Color3.fromRGB(18, 18, 28)
                item.BackgroundTransparency = ehAmigo and 0.8 or 0.5
                item.BorderSizePixel = 0
                local itemCorner = Instance.new("UICorner", item)
                itemCorner.CornerRadius = UDim.new(0, 10)
                local avatar = Instance.new("Frame", item)
                avatar.Size = UDim2.new(0, 38, 0, 38)
                avatar.Position = UDim2.new(0, 10, 0.5, -19)
                avatar.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
                avatar.BackgroundTransparency = 0.3
                avatar.BorderSizePixel = 0
                local avatarCorner = Instance.new("UICorner", avatar)
                avatarCorner.CornerRadius = UDim.new(1, 0)
                local inicial = Instance.new("TextLabel", avatar)
                inicial.Size = UDim2.new(1, 0, 1, 0)
                inicial.BackgroundTransparency = 1
                inicial.Text = plr.Name:sub(1, 1):upper()
                inicial.Font = Enum.Font.GothamBold
                inicial.TextSize = 18
                inicial.TextColor3 = Color3.new(1, 1, 1)
                local nome = Instance.new("TextLabel", item)
                nome.Size = UDim2.new(0.4, 0, 0, 22)
                nome.Position = UDim2.new(0, 60, 0, 8)
                nome.BackgroundTransparency = 1
                nome.Text = plr.Name
                nome.Font = Enum.Font.GothamSemibold
                nome.TextSize = 13
                nome.TextColor3 = Color3.fromRGB(255, 255, 255)
                nome.TextXAlignment = Enum.TextXAlignment.Left
                local time = Instance.new("TextLabel", item)
                time.Size = UDim2.new(0.35, 0, 0, 16)
                time.Position = UDim2.new(0, 60, 0, 30)
                time.BackgroundTransparency = 1
                time.Text = MesmoTime(plr) and "⚡ MESMO TIME" or (plr.Team and plr.Team.Name or "SEM TIME")
                time.Font = Enum.Font.Gotham
                time.TextSize = 10
                time.TextColor3 = MesmoTime(plr) and Color3.fromRGB(255, 100, 100) or Color3.fromRGB(157, 0, 255)
                time.TextXAlignment = Enum.TextXAlignment.Left
                local btnAmigo = Instance.new("TextButton", item)
                btnAmigo.Size = UDim2.new(0, 75, 0, 32)
                btnAmigo.Position = UDim2.new(1, -85, 0.5, -16)
                btnAmigo.BackgroundColor3 = ehAmigo and Color3.fromRGB(200, 50, 50) or Color3.fromRGB(157, 0, 255)
                btnAmigo.BackgroundTransparency = 0.7
                btnAmigo.Text = ehAmigo and "REMOVER" or "AMIGO"
                btnAmigo.Font = Enum.Font.GothamBold
                btnAmigo.TextSize = 11
                btnAmigo.TextColor3 = Color3.new(1, 1, 1)
                btnAmigo.BorderSizePixel = 0
                local btnCorner = Instance.new("UICorner", btnAmigo)
                btnCorner.CornerRadius = UDim.new(0, 8)
                btnAmigo.MouseButton1Click:Connect(function()
                    if AmigosLista[plr.Name] then AmigosLista[plr.Name] = nil else AmigosLista[plr.Name] = true end
                    Atualizar()
                end)
                local btnTp = Instance.new("TextButton", item)
                btnTp.Size = UDim2.new(0, 55, 0, 32)
                btnTp.Position = UDim2.new(1, -150, 0.5, -16)
                btnTp.BackgroundColor3 = Color3.fromRGB(157, 0, 255)
                btnTp.BackgroundTransparency = 0.5
                btnTp.Text = "TP"
                btnTp.Font = Enum.Font.GothamBold
                btnTp.TextSize = 11
                btnTp.TextColor3 = Color3.new(1, 1, 1)
                btnTp.BorderSizePixel = 0
                local btnTpCorner = Instance.new("UICorner", btnTp)
                btnTpCorner.CornerRadius = UDim.new(0, 8)
                btnTp.MouseButton1Click:Connect(function()
                    if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
                        local root = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
                        if root then root.CFrame = plr.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, -3); Notif("TP para " .. plr.Name) end
                    end
                end)
            end
        end
        layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            scroll.CanvasSize = UDim2.new(0, 0, 0, layout.AbsoluteContentSize.Y + 10)
        end)
    end
    Players.PlayerAdded:Connect(Atualizar)
    Players.PlayerRemoving:Connect(Atualizar)
    Atualizar()
    return container
end

local function LoadCategory(cat)
    ClearContent()
    if cat == "🎯 AIMBOT" then
        CreateSection("CONFIGURAÇÕES")
        CreateToggle("Ativar Aimbot", "Aimbot")
        CreateToggle("Mostrar FOV", "ShowFOV")
        CreateToggle("Headshot", "Headshot")
        CreateToggle("Verificar Time", "VerificarTime")
        CreateToggle("Sem Recuo", "NoRecoil")
        CreateSlider("FOV Radius", "FOV", 50, 400)
        CreateSlider("Suavidade", "Smooth", 1, 10)
        CreateSlider("Distância Max", "DistanciaMax", 0, 1000)
        CreateSection("PREDIÇÃO")
        CreateToggle("Predição", "Predict")
        CreateSlider("Força da Predição", "PredictPower", 0.05, 0.5)
    elseif cat == "⚡ MOVIMENTO" then
        CreateSection("CONTROLES")
        CreateToggle("Pulo Infinito", "InfJump")
        CreateToggle("Modo Voar", "Fly")
        CreateSlider("Velocidade de Voo", "FlySpeed", 50, 300)
        CreateToggle("NoClip", "NoClip")
        CreateToggle("Speed Hack", "SpeedHack")
        CreateSlider("Velocidade", "SpeedValue", 16, 200)
        CreateToggle("Anti Void", "AntiVoid")
    elseif cat == "📍 TELEPORT" then
        CreateSection("ROUBOS")
        CreateTeleportButton("🏦 Banco", "Banco")
        CreateTeleportButton("🎵 Discoteca", "Discoteca")
        CreateTeleportButton("🎰 Cassino", "Cassino")
        CreateTeleportButton("💰 Depósito", "Deposito")
        CreateSection("GANGUES")
        CreateTeleportButton("🔴 STB", "STB")
        CreateTeleportButton("🟢 FNO", "FNO")
        CreateTeleportButton("🟡 YGG", "YGG")
        CreateSection("IMPORTANTES")
        CreateTeleportButton("👮 Polícia", "Policia")
        CreateTeleportButton("🕵️ CIA", "CIA")
        CreateTeleportButton("🚗 Garagem", "Garagem")
        CreateTeleportButton("🌿 Grama", "Grama")
        CreateSection("LOJAS")
        CreateTeleportButton("🔫 Loja Arma 1", "LojaArma1")
        CreateTeleportButton("🔫 Loja Arma 2", "LojaArma2")
        CreateTeleportButton("🎒 Mochila", "Mochila")
    elseif cat == "⭐ AMIGOS" then
        CreateSection("LISTA DE JOGADORES")
        CreateButton("🗑️ LIMPAR AMIGOS", function()
            AmigosLista = {}
            getgenv().Settings.Amigos = AmigosLista
            Notif("Lista de amigos limpa")
            LoadCategory("⭐ AMIGOS")
        end)
        CriarListaAmigos()
    elseif cat == "🛡️ OUTROS" then
        CreateSection("PROTEÇÃO")
        CreateToggle("God Mode", "GodMode")
        CreateToggle("Coleta Rápida", "InstantCollect")
    elseif cat == "⚙️ CONFIG" then
        CreateSection("CONFIGURAÇÕES")
        CriarConfigTecla()
    end
end

for cat, btn in pairs(CategoryButtons) do
    btn.MouseButton1Click:Connect(function()
        for _, b in pairs(CategoryButtons) do
            b.BackgroundTransparency = 0.5
            b.TextColor3 = Color3.fromRGB(180, 180, 200)
        end
        btn.BackgroundTransparency = 0.15
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        LoadCategory(cat)
    end)
end

if CategoryButtons["🎯 AIMBOT"] then
    CategoryButtons["🎯 AIMBOT"].BackgroundTransparency = 0.15
    CategoryButtons["🎯 AIMBOT"].TextColor3 = Color3.fromRGB(255, 255, 255)
    LoadCategory("🎯 AIMBOT")
end

task.spawn(function()
    while true do
        task.wait(0.3)
        if LP.Character then
            local hum = LP.Character:FindFirstChild("Humanoid")
            local root = LP.Character:FindFirstChild("HumanoidRootPart")
            if hum then
                if getgenv().Settings.SpeedHack then hum.WalkSpeed = getgenv().Settings.SpeedValue end
                if getgenv().Settings.NoClip then
                    for _, v in pairs(LP.Character:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide = false end end
                end
            end
            if root and getgenv().Settings.AntiVoid and root.Position.Y < -50 then
                root.CFrame = CFrame.new(root.Position.X, 100, root.Position.Z)
                root.Velocity = Vector3.new(0, 0, 0)
            end
        end
        if getgenv().Settings.Aimbot then StartAimbot() end
        if getgenv().Settings.Fly then StartFly() end
        if getgenv().Settings.GodMode and not GodModeConnections[1] then EnableGodMode() end
    end
end)

task.spawn(function()
    while true do
        task.wait(2)
        if LP.Character and getgenv().Settings.NoRecoil then
            local tool = LP.Character:FindFirstChildOfClass("Tool")
            if tool then
                for _, v in pairs(tool:GetDescendants()) do
                    if v:IsA("NumberValue") then
                        local n = v.Name:lower()
                        if n:find("recoil") or n:find("kick") then v.Value = 0 end
                    end
                end
            end
        end
        if getgenv().Settings.InstantCollect then
            for _, v in pairs(Workspace:GetDescendants()) do if v:IsA("ProximityPrompt") and v.Enabled then v.HoldDuration = 0 end end
        end
    end
end)

LP.CharacterAdded:Connect(function(char)
    task.wait(1)
    if getgenv().Settings.GodMode then EnableGodMode() end
end)

UIS.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == Enum.KeyCode[getgenv().Settings.MenuKey] then Main.Visible = not Main.Visible end
    if getgenv().Settings.InfJump and input.KeyCode == Enum.KeyCode.Space and LP.Character then
        local hum = LP.Character:FindFirstChild("Humanoid")
        if hum and hum:GetState() ~= Enum.HumanoidStateType.Jumping then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)

Notif("⚡ MVP PRO HUB - " .. (KeyNames[getgenv().Settings.MenuKey] or getgenv().Settings.MenuKey))
