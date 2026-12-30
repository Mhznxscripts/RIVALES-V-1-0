-- MHZNX SCRIPTS (Delta Executor)
-- Aimbot mais forte, sem aba FARM, ESP LINE saindo de cima

local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local parent = (gethui and gethui()) or CoreGui

pcall(function()
    local old = parent:FindFirstChild("MHZNX_V7")
    if old then old:Destroy() end
end)

local gui = Instance.new("ScreenGui")
gui.Name = "MHZNX_V7"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = parent

local State = {
    EspBox = false,
    EspLine = false,
    Skeleton = false,
    Aimbot = false,
    FovEnabled = false,
    FovSize = 150,
    AimSmoothness = 0.65, -- mais forte / travamento mais rápido
    BlueEffect = false,
    MenuOpen = true,
}

local Theme = {
    Blue = Color3.fromRGB(0, 145, 255),
    Dark = Color3.fromRGB(13, 17, 27),
    Panel = Color3.fromRGB(22, 28, 42),
    On = Color3.fromRGB(40, 170, 90),
    Off = Color3.fromRGB(170, 50, 50),
}

local function corner(obj, radius)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, radius)
    c.Parent = obj
end

local function stroke(obj, thickness)
    local s = Instance.new("UIStroke")
    s.Color = Theme.Blue
    s.Thickness = thickness or 1
    s.Parent = obj
    return s
end

-- ==========================================
-- FOV AZUL
-- ==========================================
local fov = Instance.new("Frame")
fov.Name = "FOV_AZUL"
fov.AnchorPoint = Vector2.new(0.5, 0.5)
fov.Position = UDim2.fromScale(0.5, 0.5)
fov.Size = UDim2.fromOffset(State.FovSize, State.FovSize)
fov.BackgroundTransparency = 1
fov.Visible = false
fov.Parent = gui

corner(fov, 100)
stroke(fov, 2)

local function updateFov()
    fov.Size = UDim2.fromOffset(State.FovSize, State.FovSize)
end

-- ==========================================
-- EFEITO AZUL (ColorCorrection)
-- ==========================================
local colorEffect = Instance.new("ColorCorrectionEffect")
colorEffect.Name = "MHZNX_BlueEffect"
colorEffect.TintColor = Color3.fromRGB(190, 225, 255)
colorEffect.Contrast = 0.1
colorEffect.Enabled = false
colorEffect.Parent = game:GetService("Lighting")

-- ==========================================
-- BOTÃO FLUTUANTE (COM DETECÇÃO DE ARRASTE)
-- ==========================================
local open = Instance.new("TextButton")
open.Size = UDim2.fromOffset(48, 48)
open.Position = UDim2.new(0, 15, 0.5, 0)
open.Text = "M"
open.TextColor3 = Color3.new(1, 1, 1)
open.BackgroundColor3 = Theme.Dark
open.TextSize = 23
open.Font = Enum.Font.GothamBold
open.Parent = gui
corner(open, 50)
stroke(open, 1.5)

local iconDragging, iconDragStart, iconStartPos, iconMoved = false, nil, nil, false

open.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        iconDragging = true
        iconMoved = false
        iconDragStart = input.Position
        iconStartPos = open.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if iconDragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - iconDragStart
        if delta.Magnitude > 6 then
            iconMoved = true
        end
        open.Position = UDim2.new(
            iconStartPos.X.Scale,
            iconStartPos.X.Offset + delta.X,
            iconStartPos.Y.Scale,
            iconStartPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        iconDragging = false
    end
end)

-- ==========================================
-- PAINEL PRINCIPAL
-- ==========================================
local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(340, 270)
main.Position = UDim2.new(0.5, -170, 0.5, -135)
main.BackgroundColor3 = Theme.Dark
main.Visible = State.MenuOpen
main.Parent = gui
corner(main, 12)
stroke(main, 1)

local function setMenuState(isOpen)
    State.MenuOpen = isOpen
    main.Visible = isOpen
end

open.MouseButton1Click:Connect(function()
    if not iconMoved then
        setMenuState(not State.MenuOpen)
    end
end)

-- ARRASTAR PAINEL
local dragging, dragStart, startPos

main.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- TÍTULO E FECHAR
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -45, 0, 35)
title.Position = UDim2.fromOffset(10, 2)
title.BackgroundTransparency = 1
title.Text = "MHZNX SCRIPTS"
title.TextColor3 = Theme.Blue
title.TextSize = 17
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = main

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(30, 28)
close.Position = UDim2.new(1, -36, 0, 4)
close.Text = "X"
close.TextColor3 = Color3.new(1, 1, 1)
close.BackgroundColor3 = Theme.Panel
close.Font = Enum.Font.GothamBold
close.Parent = main
corner(close, 6)

close.MouseButton1Click:Connect(function()
    setMenuState(false)
end)

-- ABAS À ESQUERDA
local nav = Instance.new("Frame")
nav.Position = UDim2.fromOffset(8, 42)
nav.Size = UDim2.fromOffset(90, 218)
nav.BackgroundColor3 = Theme.Panel
nav.Parent = main
corner(nav, 8)

local navLayout = Instance.new("UIListLayout")
navLayout.Padding = UDim.new(0, 7)
navLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
navLayout.SortOrder = Enum.SortOrder.LayoutOrder
navLayout.Parent = nav

local navPad = Instance.new("UIPadding")
navPad.PaddingTop = UDim.new(0, 8)
navPad.Parent = nav

local pages = Instance.new("Frame")
pages.Position = UDim2.fromOffset(106, 42)
pages.Size = UDim2.fromOffset(226, 218)
pages.BackgroundColor3 = Theme.Panel
pages.Parent = main
corner(pages, 8)

local names = {"HOME", "VISUAL", "AIMBOT", "CONFIG"}
local pageObjects = {}
local buttons = {}

for _, name in ipairs(names) do
    local page = Instance.new("ScrollingFrame")
    page.Size = UDim2.fromScale(1, 1)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.CanvasSize = UDim2.fromOffset(0, 460)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = false
    page.Parent = pages

    local layout = Instance.new("UIListLayout")
    layout.Padding = UDim.new(0, 8)
    layout.SortOrder = Enum.SortOrder.LayoutOrder
    layout.Parent = page

    local padding = Instance.new("UIPadding")
    padding.PaddingTop = UDim.new(0, 10)
    padding.PaddingLeft = UDim.new(0, 9)
    padding.PaddingRight = UDim.new(0, 9)
    padding.PaddingBottom = UDim.new(0, 10)
    padding.Parent = page

    pageObjects[name] = page

    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -10, 0, 40)
    button.BackgroundColor3 = Theme.Dark
    button.Text = name
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 11
    button.Font = Enum.Font.GothamBold
    button.Parent = nav
    corner(button, 7)

    buttons[name] = button

    button.MouseButton1Click:Connect(function()
        for n, p in pairs(pageObjects) do
            p.Visible = (n == name)
            buttons[n].BackgroundColor3 = (n == name) and Theme.Blue or Theme.Dark
        end
    end)
end

local function addButton(pageName, text, initialState, callback)
    local enabled = initialState or false
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 36)
    b.BackgroundColor3 = enabled and Theme.On or Theme.Off
    b.TextColor3 = Color3.new(1, 1, 1)
    b.TextSize = 12
    b.Font = Enum.Font.GothamSemibold
    b.Text = text .. (enabled and " : ON" or " : OFF")
    b.Parent = pageObjects[pageName]
    corner(b, 7)

    b.MouseButton1Click:Connect(function()
        enabled = not enabled
        b.Text = text .. (enabled and " : ON" or " : OFF")
        b.BackgroundColor3 = enabled and Theme.On or Theme.Off
        if callback then callback(enabled) end
    end)

    return b
end

-- ==========================================
-- HOME
-- ==========================================
local homeText = Instance.new("TextLabel")
homeText.Size = UDim2.new(1, 0, 0, 120)
homeText.BackgroundTransparency = 1
homeText.Text = "BEM-VINDO AO MHZNX\n\nCriador: mhznx scripts\nTikTok: @mhznx_edits\nExecutor: Delta"
homeText.TextColor3 = Color3.new(1, 1, 1)
homeText.TextSize = 13
homeText.Font = Enum.Font.GothamBold
homeText.Parent = pageObjects.HOME

-- ==========================================
-- VISUAL (ESP FUNCIONAL COM FALLBACK)
-- ==========================================
local hasDrawing = (typeof(Drawing) == "table" and typeof(Drawing.new) == "function")
local espCache = {}

local function createEspEntry(player)
    local entry = { box = nil, line = nil, billboard = nil, label = nil }
    if hasDrawing then
        local box = Drawing.new("Square")
        box.Visible = false
        box.Color = Theme.Blue
        box.Thickness = 1.5
        box.Filled = false
        entry.box = box

        local line = Drawing.new("Line")
        line.Visible = false
        line.Color = Theme.Blue
        line.Thickness = 1.5
        entry.line = line
    end

    local bg = Instance.new("BillboardGui")
    bg.Name = "MHZNX_ESP"
    bg.Size = UDim2.fromOffset(120, 24)
    bg.StudsOffset = Vector3.new(0, 3.2, 0)
    bg.AlwaysOnTop = true
    bg.Enabled = false
    bg.Parent = gui

    local lbl = Instance.new("TextLabel")
    lbl.Size = UDim2.fromScale(1, 1)
    lbl.BackgroundTransparency = 1
    lbl.TextColor3 = Theme.Blue
    lbl.TextStrokeTransparency = 0.2
    lbl.Font = Enum.Font.GothamBold
    lbl.TextSize = 12
    lbl.Parent = bg

    entry.billboard = bg
    entry.label = lbl
    espCache[player] = entry
end

local function removeEspEntry(player)
    local entry = espCache[player]
    if not entry then return end
    if entry.box then pcall(function() entry.box:Remove() end) end
    if entry.line then pcall(function() entry.line:Remove() end) end
    if entry.billboard then pcall(function() entry.billboard:Destroy() end) end
    espCache[player] = nil
end

for _, p in ipairs(Players:GetPlayers()) do
    if p ~= LocalPlayer then createEspEntry(p) end
end
Players.PlayerAdded:Connect(function(p)
    if p ~= LocalPlayer then createEspEntry(p) end
end)
Players.PlayerRemoving:Connect(removeEspEntry)

addButton("VISUAL", "ESP BOX", false, function(v) State.EspBox = v end)
addButton("VISUAL", "ESP LINE", false, function(v) State.EspLine = v end)
addButton("VISUAL", "SKELETON", false, function(v) State.Skeleton = v end)

-- ==========================================
-- AIMBOT + FOV FUNCIONAL
-- ==========================================
addButton("AIMBOT", "AIMBOT", false, function(v) State.Aimbot = v end)
addButton("AIMBOT", "FOV", false, function(v)
    State.FovEnabled = v
    fov.Visible = v
end)

local sizeLabel = Instance.new("TextLabel")
sizeLabel.Size = UDim2.new(1, 0, 0, 26)
sizeLabel.BackgroundTransparency = 1
sizeLabel.TextColor3 = Theme.Blue
sizeLabel.Text = "TAMANHO FOV: " .. State.FovSize
sizeLabel.TextSize = 12
sizeLabel.Font = Enum.Font.GothamBold
sizeLabel.Parent = pageObjects.AIMBOT

local sizeRow = Instance.new("Frame")
sizeRow.Size = UDim2.new(1, 0, 0, 35)
sizeRow.BackgroundTransparency = 1
sizeRow.Parent = pageObjects.AIMBOT

local minus = Instance.new("TextButton")
minus.Size = UDim2.new(0.48, 0, 1, 0)
minus.Text = "-"
minus.TextSize = 20
minus.TextColor3 = Color3.new(1, 1, 1)
minus.BackgroundColor3 = Theme.Dark
minus.Parent = sizeRow
corner(minus, 6)

local plus = Instance.new("TextButton")
plus.Size = UDim2.new(0.48, 0, 1, 0)
plus.Position = UDim2.new(0.52, 0, 0, 0)
plus.Text = "+"
plus.TextSize = 20
plus.TextColor3 = Color3.new(1, 1, 1)
plus.BackgroundColor3 = Theme.Dark
plus.Parent = sizeRow
corner(plus, 6)

minus.MouseButton1Click:Connect(function()
    State.FovSize = math.max(30, State.FovSize - 10)
    updateFov()
    sizeLabel.Text = "TAMANHO FOV: " .. State.FovSize
end)

plus.MouseButton1Click:Connect(function()
    State.FovSize = math.min(500, State.FovSize + 10)
    updateFov()
    sizeLabel.Text = "TAMANHO FOV: " .. State.FovSize
end)

local function getClosestTargetInFov()
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    local radius = State.FovSize / 2
    local bestPart = nil
    local bestDist = radius

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then
            local hum = p.Character:FindFirstChildOfClass("Humanoid")
            local head = p.Character:FindFirstChild("Head") or p.Character:FindFirstChild("HumanoidRootPart")
            if hum and hum.Health > 0 and head then
                local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                    if dist < bestDist then
                        bestDist = dist
                        bestPart = head
                    end
                end
            end
        end
    end

    return bestPart
end

-- ==========================================
-- CONFIG
-- ==========================================
addButton("CONFIG", "EFEITO AZUL", false, function(v)
    State.BlueEffect = v
    colorEffect.Enabled = v
end)

-- ==========================================
-- LOOP PRINCIPAL (RENDERSTEPPED)
-- ==========================================
local skeletonHighlights = {}

local function syncSkeleton(enabled)
    if not enabled then
        for plr, hl in pairs(skeletonHighlights) do
            pcall(function() hl:Destroy() end)
            skeletonHighlights[plr] = nil
        end
        return
    end

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character then
            if not skeletonHighlights[p] then
                local hl = Instance.new("Highlight")
                hl.Name = "MHZNX_Skeleton"
                hl.FillTransparency = 0.85
                hl.OutlineColor = Theme.Blue
                hl.OutlineTransparency = 0
                hl.Adornee = p.Character
                hl.Parent = gui
                skeletonHighlights[p] = hl
            else
                skeletonHighlights[p].Adornee = p.Character
            end
        end
    end
end

RunService.RenderStepped:Connect(function()
    Camera = workspace.CurrentCamera or Camera
    local center = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)

    -- FOV centralizado
    if State.FovEnabled then
        fov.Visible = true
        fov.Position = UDim2.fromOffset(center.X, center.Y)
        updateFov()
    else
        fov.Visible = false
    end

    -- ESP
    for p, entry in pairs(espCache) do
        local char = p.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local valid = root and hum and hum.Health > 0

        if not valid then
            if entry.box then entry.box.Visible = false end
            if entry.line then entry.line.Visible = false end
            entry.billboard.Enabled = false
        else
            local pos, onScreen = Camera:WorldToViewportPoint(root.Position)
            entry.billboard.Adornee = root
            entry.billboard.Enabled = onScreen and (State.EspBox or State.EspLine or State.Skeleton)
            entry.label.Text = string.format("%s [%d]", p.Name, math.floor(hum.Health))

            if hasDrawing then
                if entry.line then
                    entry.line.Visible = State.EspLine and onScreen
                    if entry.line.Visible then
                        entry.line.From = Vector2.new(center.X, 0) -- vem de cima (topo central)
                        entry.line.To = Vector2.new(pos.X, pos.Y)
                    end
                end
                if entry.box then
                    entry.box.Visible = State.EspBox and onScreen
                    if entry.box.Visible then
                        local scale = math.clamp(1800 / math.max(pos.Z, 1), 24, 160)
                        entry.box.Size = Vector2.new(scale * 0.65, scale)
                        entry.box.Position = Vector2.new(pos.X - (scale * 0.325), pos.Y - (scale * 0.5))
                    end
                end
            end
        end
    end

    syncSkeleton(State.Skeleton)

    -- Aimbot mais forte dentro do FOV
    if State.Aimbot then
        local targetPart = getClosestTargetInFov()
        if targetPart then
            local desired = CFrame.new(Camera.CFrame.Position, targetPart.Position)
            Camera.CFrame = Camera.CFrame:Lerp(desired, State.AimSmoothness)
        end
    end
end)

-- Abrir HOME por padrão
pageObjects.HOME.Visible = true
buttons.HOME.BackgroundColor3 = Theme.Blue

print("MHZNX SCRIPTS atualizado carregado!")
