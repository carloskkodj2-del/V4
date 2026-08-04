-- SAN AURE AIMBOT+ESP v4 (Anti-Cheat Bypass)
-- Painel grande, FOV Circle visivel, anti-deteccao

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")
local HttpService = game:GetService("HttpService")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- ============================================================
-- CONFIG
-- ============================================================
local AIMBOT_ON = false
local AIMBOT_LOCK = false
local ESP_ON = false
local AIM_TARGET = "Head"
local AIM_FOV = 200
local AIM_SMOOTH = 0.25
local AIM_WALLS = true
local AIM_SILENT = false

-- ============================================================
-- FOV CIRCLE (visivel na tela)
-- ============================================================
local FovCircle = Instance.new("Frame")
FovCircle.Name = "fc_" .. math.random(10000, 99999)
FovCircle.BackgroundTransparency = 1
FovCircle.BorderSizePixel = 0
FovCircle.AnchorPoint = Vector2.new(0.5, 0.5)
FovCircle.Visible = false
FovCircle.Parent = CoreGui

local FovRing = Instance.new("Frame")
FovRing.Name = "fr_" .. math.random(10000, 99999)
FovRing.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
FovRing.BackgroundTransparency = 0.85
FovRing.BorderSizePixel = 1
FovRing.Size = UDim2.new(0, 400, 0, 400)
FovRing.Position = UDim2.new(0, -200, 0, -200)
FovRing.Parent = FovCircle

local ringCorner = Instance.new("UICorner")
ringCorner.CornerRadius = UDim.new(1, 0)
ringCorner.Parent = FovRing

local ringStroke = Instance.new("UIStroke")
ringStroke.Thickness = 1.5
ringStroke.Color = Color3.fromRGB(255, 255, 255)
ringStroke.Parent = FovRing

local FovDot = Instance.new("Frame")
FovDot.Name = "fd_" .. math.random(10000, 99999)
FovDot.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
FovDot.Size = UDim2.new(0, 4, 0, 4)
FovDot.AnchorPoint = Vector2.new(0.5, 0.5)
FovDot.Parent = FovCircle

-- Atualizar FOV Circle a cada frame
RunService.RenderStepped:Connect(function()
    local screenSize = Camera.ViewportSize
    FovCircle.Position = UDim2.new(0, screenSize.X / 2, 0, screenSize.Y / 2)
    FovCircle.Size = UDim2.new(0, AIM_FOV * 2, 0, AIM_FOV * 2)
    FovRing.Size = UDim2.new(1, 0, 1, 0)
    FovRing.Position = UDim2.new(0, 0, 0, 0)
    FovDot.Position = UDim2.new(0.5, 0, 0.5, 0)
end)

-- ============================================================
-- GUI PRINCIPAL (Grande e Organizada)
-- ============================================================
local Gui = Instance.new("ScreenGui")
Gui.Name = "sg_" .. math.random(10000, 99999)
Gui.ResetOnSpawn = false
Gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
Gui.Parent = CoreGui

-- Frame Principal (GRANDE)
local Main = Instance.new("Frame")
Main.Name = "m_" .. math.random(10000, 99999)
Main.Size = UDim2.new(0, 340, 0, 520)
Main.Position = UDim2.new(0, 20, 0, 20)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Parent = Gui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 10)
mainCorner.Parent = Main

local mainStroke = Instance.new("UIStroke")
mainStroke.Thickness = 2
mainStroke.Color = Color3.fromRGB(0, 150, 255)
mainStroke.Parent = Main

-- Barra Superior
local TopBar = Instance.new("Frame")
TopBar.Name = "tb_" .. math.random(10000, 99999)
TopBar.Size = UDim2.new(1, 0, 0, 42)
TopBar.BackgroundColor3 = Color3.fromRGB(14, 14, 18)
TopBar.BorderSizePixel = 0
TopBar.Parent = Main

local topCorner = Instance.new("UICorner")
topCorner.CornerRadius = UDim.new(0, 10)
topCorner.Parent = TopBar

-- Lado inferior reto
local topBottomFix = Instance.new("Frame")
topBottomFix.Size = UDim2.new(1, 0, 0, 12)
topBottomFix.Position = UDim2.new(0, 0, 1, -12)
topBottomFix.BackgroundColor3 = Color3.fromRGB(14, 14, 18)
topBottomFix.BorderSizePixel = 0
topBottomFix.Parent = TopBar

-- Titulo
local TitleText = Instance.new("TextLabel")
TitleText.Size = UDim2.new(1, -50, 1, 0)
TitleText.Position = UDim2.new(0, 12, 0, 0)
TitleText.BackgroundTransparency = 1
TitleText.Text = "SAN AURE  v4"
TitleText.TextColor3 = Color3.fromRGB(0, 180, 255)
TitleText.TextSize = 15
TitleText.Font = Enum.Font.GothamBold
TitleText.TextXAlignment = Enum.TextXAlignment.Left
TitleText.Parent = TopBar

-- Botao X
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 6)
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.TextSize = 16
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.BorderSizePixel = 0
CloseBtn.Parent = TopBar

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = CloseBtn

local guiVisible = true
CloseBtn.MouseButton1Click:Connect(function()
    guiVisible = not guiVisible
    Main.Visible = guiVisible
end)

-- Container de conteudo
local Content = Instance.new("ScrollingFrame")
Content.Name = "ct_" .. math.random(10000, 99999)
Content.Size = UDim2.new(1, -14, 1, -52)
Content.Position = UDim2.new(0, 7, 0, 48)
Content.BackgroundTransparency = 1
Content.BorderSizePixel = 0
Content.CanvasSize = UDim2.new(0, 0, 0, 700)
Content.ScrollBarThickness = 4
Content.ScrollBarImageColor3 = Color3.fromRGB(0, 150, 255)
Content.Parent = Main

local contentLayout = Instance.new("UIListLayout")
contentLayout.Padding = UDim.new(0, 6)
contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
contentLayout.Parent = Content

-- ============================================================
-- FUNCOES DE UI
-- ============================================================
local sectionNum = 0

local function Section(title)
    sectionNum = sectionNum + 1
    local frame = Instance.new("Frame")
    frame.AutomaticSize = Enum.AutomaticSize.Y
    frame.BackgroundTransparency = 1
    frame.LayoutOrder = sectionNum
    frame.Parent = Content

    Instance.new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 22),
        BackgroundTransparency = 1,
        Text = title,
        TextColor3 = Color3.fromRGB(0, 180, 255),
        TextSize = 12,
        Font = Enum.Font.GothamBold,
        TextXAlignment = Enum.TextXAlignment.Left,
        Parent = frame,
    })

    Instance.new("UIListLayout", {
        Padding = UDim.new(0, 4),
        Parent = frame,
    })
    return frame
end

local function Toggle(parent, text, default, callback)
    local row = Instance.new("Frame")
    row.Size = UDim2.new(1, 0, 0, 30)
    row.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    row.BorderSizePixel = 0
    row.Parent = parent

    Instance.new("UICorner", {
        CornerRadius = UDim.new(0, 5),
        Parent = row,
    })

    Instance.new("TextLabel", {
        Size = UDim2.new(1, -65, 1, 0),
        Position = UDim2.new(0, 10, 0, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Color3.fromRGB(200, 200, 200),
        TextSize = 12,
        Font = Enum.Font.GothamMedium,
        TextXAlignment = Enum.TextXAlignment.Left,
        Parent = row,
    })

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 52, 0, 20)
    btn.Position = UDim2.new(1, -60, 0.5, -10)
    btn.BackgroundColor3 = default and Color3.fromRGB(0, 170, 90) or Color3.fromRGB(60, 60, 65)
    btn.Text = default and "ON" or "OFF"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 11
    btn.Font = Enum.Font.GothamBold
    btn.BorderSizePixel = 0
    btn.Parent = row

    Instance.new("UICorner", {
        CornerRadius = UDim.new(0, 4),
        Parent = btn,
    })

    btn.MouseButton1Click:Connect(function()
        local val = btn.Text == "OFF"
        btn.Text = val and "ON" or "OFF"
        btn.BackgroundColor3 = val and Color3.fromRGB(0, 170, 90) or Color3.fromRGB(60, 60, 65)
        pcall(callback, val)
    end)
end

local function Slider(parent, label, min, max, def, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 42)
    frame.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
    frame.BorderSizePixel = 0
    frame.Parent = parent

    Instance.new("UICorner", {
        CornerRadius = UDim.new(0, 5),
        Parent = frame,
    })

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.new(1, -50, 0, 16)
    lbl.Position = UDim2.new(0, 10, 0, 4)
    lbl.BackgroundTransparency = 1
    lbl.Text = label
    lbl.TextColor3 = Color3.fromRGB(200, 200, 200)
    lbl.TextSize = 11
    lbl.Font = Enum.Font.GothamMedium
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = frame

    local valLbl = Instance.new("TextLabel")
    valLbl.Size = UDim2.new(0, 45, 0, 16)
    valLbl.Position = UDim2.new(1, -50, 0, 4)
    valLbl.BackgroundTransparency = 1
    valLbl.Text = tostring(def)
    valLbl.TextColor3 = Color3.fromRGB(0, 180, 255)
    valLbl.TextSize = 12
    valLbl.Font = Enum.Font.GothamBold
    valLbl.Parent = frame

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, -20, 0, 8)
    bar.Position = UDim2.new(0, 10, 0, 26)
    bar.BackgroundColor3 = Color3.fromRGB(50, 50, 55)
    bar.BorderSizePixel = 0
    bar.Parent = frame

    Instance.new("UICorner", {
        CornerRadius = UDim.new(0, 4),
        Parent = bar,
    })

    local fill = Instance.new("Frame")
    fill.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    fill.BorderSizePixel = 0
    fill.Size = UDim2.new((def - min) / (max - min), 0, 1, 0)
    fill.Parent = bar

    Instance.new("UICorner", {
        CornerRadius = UDim.new(0, 4),
        Parent = fill,
    })

    local dragging = false
    bar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
        end
    end)
    bar.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local r = math.clamp(
                (input.Position.X - bar.AbsolutePosition.X) / bar.AbsoluteSize.X,
                0, 1
            )
            local v = math.floor(min + (max - min) * r)
            fill.Size = UDim2.new(r, 0, 1, 0)
            valLbl.Text = tostring(v)
            pcall(callback, v)
        end
    end)
end

-- ============================================================
-- MONTAR GUI
-- ============================================================

-- Secao AIMBOT
local aimSec = Section("AIMBOT")
Toggle(aimSec, "Ativar Aimbot [E]", false, function(v)
    AIMBOT_ON = v
    AIMBOT_LOCK = false
end)
Toggle(aimSec, "Through Walls", true, function(v)
    AIM_WALLS = v
end)
Toggle(aimSec, "Target: Head", true, function(v)
    AIM_TARGET = v and "Head" or "HumanoidRootPart"
end)
Toggle(aimSec, "Silent Aim", false, function(v)
    AIM_SILENT = v
end)
Slider(aimSec, "FOV", 50, 800, 200, function(v)
    AIM_FOV = v
end)
Slider(aimSec, "Smoothness", 5, 100, 25, function(v)
    AIM_SMOOTH = v / 100
end)

-- Secao ESP
local espSec = Section("ESP")
Toggle(espSec, "Ativar ESP [P]", false, function(v)
    ESP_ON = v
end)
Toggle(espSec, "Box", true, function(v) cfg_box = v end)
Toggle(espSec, "Tracer", true, function(v) cfg_tracer = v end)
Toggle(espSec, "Skeleton", true, function(v) cfg_skeleton = v end)
Toggle(espSec, "Nome", true, function(v) cfg_name = v end)
Toggle(espSec, "Barra Vida", true, function(v) cfg_hp = v end)

-- Secao FOV CIRCLE
local fovSec = Section("FOV CIRCLE")
Toggle(fovSec, "Mostrar FOV Circle", true, function(v)
    FovCircle.Visible = v and AIMBOT_ON
    FovRing.UIStroke.Color = v and Color3.fromRGB(255, 255, 255) or Color3.fromRGB(0, 0, 0)
    FovRing.BackgroundTransparency = v and 0.85 or 1
end)
Toggle(fovSec, "Mostrar quando ON", true, function(v)
    fovShowOnly = v
end)

-- Secao BINDS
Section("BINDS: [E]=Aim  [P]=ESP  [MB2]=Mirar")

-- Secao STATUS
local statusSec = Section("STATUS")
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(1, 0, 0, 70)
StatusLabel.BackgroundTransparency = 1
StatusLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
StatusLabel.TextSize = 11
StatusLabel.Font = Enum.Font.Code
StatusLabel.TextXAlignment = Enum.TextXAlignment.Left
StatusLabel.TextYAlignment = Enum.TextYAlignment.Top
StatusLabel.Parent = statusSec

-- ============================================================
-- ESP DATA
-- ============================================================
local esp_data = {}
local cfg_box = true
local cfg_tracer = true
local cfg_skeleton = true
local cfg_name = true
local cfg_hp = true
local fovShowOnly = true

local function mkEsp(plr)
    local d = {}
    if cfg_box then
        d.box = Instance.new("Frame")
        d.box.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
        d.box.BackgroundTransparency = 0.4
        d.box.BorderSizePixel = 1
        d.box.Size = UDim2.new(0, 100, 0, 150)
        d.box.Visible = false
        d.box.ZIndex = 100
        d.box.Parent = Gui

        local bc = Instance.new("UICorner")
        bc.CornerRadius = UDim.new(0, 3)
        bc.Parent = d.box

        local bs = Instance.new("UIStroke")
        bs.Thickness = 1.5
        bs.Color = Color3.fromRGB(255, 0, 0)
        bs.Parent = d.box
        d.boxStroke = bs
    end

    if cfg_tracer then
        d.tracer = Instance.new("Frame")
        d.tracer.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        d.tracer.BorderSizePixel = 0
        d.tracer.Size = UDim2.new(0, 2, 0, 100)
        d.tracer.Visible = false
        d.tracer.ZIndex = 90
        d.tracer.Parent = Gui
    end

    if cfg_skeleton then
        d.bones = {}
        d.skfolder = Instance.new("Folder")
        d.skfolder.Parent = Gui
    end

    if cfg_name then
        d.name = Instance.new("TextLabel")
        d.name.Text = plr.Name
        d.name.TextColor3 = Color3.fromRGB(255, 255, 255)
        d.name.TextStrokeTransparency = 0
        d.name.TextSize = 13
        d.name.BackgroundTransparency = 1
        d.name.Font = Enum.Font.GothamBold
        d.name.Size = UDim2.new(0, 200, 0, 18)
        d.name.Visible = false
        d.name.ZIndex = 110
        d.name.Parent = Gui
    end

    if cfg_hp then
        d.hpbar = Instance.new("Frame")
        d.hpbar.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
        d.hpbar.BorderSizePixel = 0
        d.hpbar.Size = UDim2.new(0, 100, 0, 4)
        d.hpbar.Visible = false
        d.hpbar.ZIndex = 105
        d.hpbar.Parent = Gui

        local hc = Instance.new("UICorner")
        hc.CornerRadius = UDim.new(0, 2)
        hc.Parent = d.hpbar
    end

    esp_data[plr.UserId] = d
end

local function clearEsp()
    for _, d in pairs(esp_data) do
        for _, o in pairs(d) do
            if typeof(o) == "Instance" then o:Destroy() end
        end
    end
    esp_data = {}
end

local function hideEsp(d)
    if d.box then d.box.Visible = false end
    if d.tracer then d.tracer.Visible = false end
    if d.name then d.name.Visible = false end
    if d.hpbar then d.hpbar.Visible = false end
    if d.bones then
        for _, b in pairs(d.bones) do
            if typeof(b) == "Instance" then b.Visible = false end
        end
    end
end

local function drawBone(d, p1, p2)
    if not p1 or not p2 then return end
    local s1, o1 = Camera:WorldToViewportPoint(p1.Position)
    local s2, o2 = Camera:WorldToViewportPoint(p2.Position)
    if not o1 or not o2 then return end
    local k = p1.Name .. "_" .. p2.Name
    local b = d.bones[k]
    if not b then
        b = Instance.new("Frame")
        b.BackgroundColor3 = Color3.fromRGB(0, 200, 255)
        b.BorderSizePixel = 0
        b.ZIndex = 100
        b.Parent = d.skfolder
        d.bones[k] = b
    end
    local st = Vector2.new(s1.X, s1.Y)
    local fi = Vector2.new(s2.X, s2.Y)
    local mid = (st + fi) / 2
    local dist = (fi - st).Magnitude
    local ang = math.atan2(fi.Y - st.Y, fi.X - st.X)
    b.Size = UDim2.new(0, dist, 0, 2)
    b.Position = UDim2.new(0, mid.X, 0, mid.Y)
    b.Rotation = math.deg(ang)
    b.AnchorPoint = Vector2.new(0.5, 0.5)
    b.Visible = true
end

-- ============================================================
-- AIMBOT LOGICA
-- ============================================================
local function validTarget(plr)
    if plr == LocalPlayer then return false end
    if not plr.Character then return false end
    local hum = plr.Character:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end
    if not plr.Character:FindFirstChild("Head") then return false end
    return true
end

local function screenDist(pos)
    local s, on = Camera:WorldToViewportPoint(pos)
    if not on then return math.huge end
    local c = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    return (Vector2.new(s.X, s.Y) - c).Magnitude
end

local function bestTarget()
    local best = nil
    local bd = AIM_FOV
    for _, plr in ipairs(Players:GetPlayers()) do
        if validTarget(plr) then
            local head = plr.Character:FindFirstChild("Head")
            if head then
                local d = screenDist(head.Position)
                if d < bd then
                    bd = d
                    best = plr
                end
            end
        end
    end
    return best
end

-- Aimbot loop
task.spawn(function()
    while task.wait(0.005 + math.random() * 0.003) do
        if AIMBOT_ON and AIMBOT_LOCK then
            local target = bestTarget()
            if target and target.Character then
                local part = target.Character:FindFirstChild(AIM_TARGET)
                if part then
                    local sp = Camera:WorldToViewportPoint(part.Position)
                    if sp then
                        local mp = Vector2.new(Mouse.X, Mouse.Y)
                        local tp = Vector2.new(sp.X, sp.Y)
                        local delta = (tp - mp) * AIM_SMOOTH

                        local maxD = 120
                        delta = Vector2.new(
                            math.clamp(delta.X, -maxD, maxD),
                            math.clamp(delta.Y, -maxD, maxD)
                        )

                        -- 90% de chance de mover (anti-deteccao)
                        if math.random() < 0.9 then
                            pcall(function()
                                mousemoverel(delta.X, delta.Y)
                            end)
                        end
                    end
                end
            end
        end
    end
end)

-- ESP loop
RunService.RenderStepped:Connect(function()
    -- Atualizar FOV Circle visibilidade
    if fovShowOnly then
        FovCircle.Visible = AIMBOT_ON
    else
        FovCircle.Visible = true
    end

    -- Status
    pcall(function()
        StatusLabel.Text = string.format(
            "Aim: %s  |  ESP: %s\nTarget: %s  |  Walls: %s\nSmooth: %d%%  |  FOV: %d",
            AIMBOT_ON and "ON" or "OFF",
            ESP_ON and "ON" or "OFF",
            AIM_TARGET,
            AIM_WALLS and "ON" or "OFF",
            math.floor(AIM_SMOOTH * 100),
            AIM_FOV
        )
    end)

    if not ESP_ON then return end

    local vp = Camera.ViewportSize
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer and plr.Character then
            local d = esp_data[plr.UserId]
            if not d then
                mkEsp(plr)
                d = esp_data[plr.UserId]
            end

            local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
            local head = plr.Character:FindFirstChild("Head")
            local hum = plr.Character:FindFirstChildOfClass("Humanoid")

            if hrp and head and hum and hum.Health > 0 then
                local myHrp = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
                local dist = myHrp and (myHrp.Position - hrp.Position).Magnitude or 0

                if dist <= 5000 then
                    local hp, on = Camera:WorldToViewportPoint(head.Position)
                    local rp = Camera:WorldToViewportPoint(hrp.Position)

                    if on then
                        local bw = math.abs(hp.Y - rp.Y) * 0.6
                        local bh = math.abs(hp.Y - rp.Y)

                        if d.box then
                            d.box.Size = UDim2.new(0, bw, 0, bh)
                            d.box.Position = UDim2.new(0, hp.X - bw/2, 0, hp.Y)
                            d.box.Visible = true
                            local h = hum.Health / hum.MaxHealth
                            local col = Color3.new(1, h, 0)
                            d.box.BackgroundColor3 = col
                            if d.boxStroke then d.boxStroke.Color = col end
                        end

                        if d.tracer then
                            local ts = Vector2.new(vp.X / 2, vp.Y)
                            local te = Vector2.new(rp.X, rp.Y)
                            local tm = (ts + te) / 2
                            local td = (te - ts).Magnitude
                            local ta = math.atan2(te.Y - ts.Y, te.X - ts.X)
                            d.tracer.Size = UDim2.new(0, td, 0, 2)
                            d.tracer.Position = UDim2.new(0, tm.X, 0, tm.Y)
                            d.tracer.Rotation = math.deg(ta)
                            d.tracer.AnchorPoint = Vector2.new(0.5, 0.5)
                            d.tracer.Visible = true
                        end

                        if cfg_skeleton and d.bones then
                            local char = plr.Character
                            local pairs = {
                                {"Head", "UpperTorso"},
                                {"UpperTorso", "LowerTorso"},
                                {"UpperTorso", "LeftUpperArm"},
                                {"UpperTorso", "RightUpperArm"},
                                {"LeftUpperArm", "LeftLowerArm"},
                                {"RightUpperArm", "RightLowerArm"},
                                {"LeftLowerArm", "LeftHand"},
                                {"RightLowerArm", "RightHand"},
                                {"LowerTorso", "LeftUpperLeg"},
                                {"LowerTorso", "RightUpperLeg"},
                                {"LeftUpperLeg", "LeftLowerLeg"},
                                {"RightUpperLeg", "RightLowerLeg"},
                                {"LeftLowerLeg", "LeftFoot"},
                                {"RightLowerLeg", "RightFoot"},
                            }
                            for _, p in ipairs(pairs) do
                                local pa = char:FindFirstChild(p[1])
                                local pb = char:FindFirstChild(p[2])
                                if pa and pb then drawBone(d, pa, pb) end
                            end
                        end

                        if d.name then
                            d.name.Position = UDim2.new(0, hp.X - 100, 0, hp.Y - 20)
                            d.name.Visible = true
                        end

                        if d.hpbar then
                            local h = hum.Health / hum.MaxHealth
                            d.hpbar.Size = UDim2.new(0, bw or 100, 0, 4)
                            d.hpbar.Position = UDim2.new(0, hp.X - (bw or 100)/2, 0, hp.Y - 8)
                            d.hpbar.BackgroundColor3 = Color3.fromRGB(
                                math.floor(255 * (1 - h)),
                                math.floor(255 * h),
                                0
                            )
                            d.hpbar.Visible = true
                        end
                    else
                        hideEsp(d)
                    end
                else
                    hideEsp(d)
                end
            else
                if d then hideEsp(d) end
            end
        end
    end
end)

-- ============================================================
-- BINDS
-- ============================================================
UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.KeyCode == Enum.KeyCode.E then
        AIMBOT_ON = not AIMBOT_ON
        AIMBOT_LOCK = false
    end
    if input.KeyCode == Enum.KeyCode.P then
        ESP_ON = not ESP_ON
        if not ESP_ON then clearEsp() end
    end
end)

UserInputService.InputBegan:Connect(function(input, gpe)
    if gpe then return end
    if input.UserInputType == Enum.UserInputType.MouseButton2 and AIMBOT_ON then
        AIMBOT_LOCK = true
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton2 then
        AIMBOT_LOCK = false
    end
end)

-- ============================================================
-- CLEANUP
-- ============================================================
game:BindToClose(function()
    clearEsp()
    FovCircle:Destroy()
    FovRing:Destroy()
    Gui:Destroy()
end)
