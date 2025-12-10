-- Compatível com Xeno / Synapse (gethui / syn.protect_gui / CoreGui) e verificação segura de Drawing
pcall(function() game.Players.LocalPlayer.Kick = function() end end)

local Players = game:GetService("Players")
local Player = Players.LocalPlayer or Players:WaitForChild("LocalPlayer")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local TweenService = game:GetService("TweenService")
local isMobile = UserInputService.TouchEnabled
local scaleMultiplier = isMobile and 0.8 or 1
local buttonHeight = isMobile and 50 or 40
local fontSize = isMobile and 16 or 14

-- Colors inspired by provided image
local COLOR_BG = Color3.fromRGB(0, 0, 0)           -- black background
local COLOR_MAIN = Color3.fromRGB(255, 255, 255)   -- white main panels
local COLOR_ACCENT = Color3.fromRGB(105, 201, 255) -- light blue accent (eyes)
local COLOR_ACCENT_DARK = Color3.fromRGB(0, 100, 200)
local COLOR_SUB = Color3.fromRGB(230, 230, 235)    -- subtle gray panels

-- Notifications on/off
local notificationsEnabled = true

-- Create ScreenGui safely and parent depending on executor capabilities (Xeno, Synapse, etc.)
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "StoppedMenu"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local function safeSetGuiParent(gui)
    -- Try gethui()
    if type(gethui) == "function" then
        local ok = pcall(function() gui.Parent = gethui() end)
        if ok and gui.Parent then return true end
    end

    -- Try syn.protect_gui + CoreGui
    if syn and syn.protect_gui then
        local ok = pcall(function()
            syn.protect_gui(gui)
            gui.Parent = game:GetService("CoreGui")
        end)
        if ok and gui.Parent then return true end
    end

    -- Try to parent to CoreGui
    local ok = pcall(function() gui.Parent = game:GetService("CoreGui") end)
    if ok and gui.Parent then return true end

    -- Fallback to PlayerGui
    local success = pcall(function()
        local pg = Player:WaitForChild("PlayerGui")
        gui.Parent = pg
    end)
    return success
end

safeSetGuiParent(screenGui)

-- UI construction (STOPPED theme)
local reopenButton = nil
local lastReopenButtonPosition = nil

local mainContainer = Instance.new("Frame")
mainContainer.Name = "MainContainer"
mainContainer.Parent = screenGui
mainContainer.BackgroundColor3 = COLOR_MAIN
mainContainer.BackgroundTransparency = 0.03
mainContainer.Position = UDim2.new(0.5, 0, 0.5, 0)
mainContainer.Size = UDim2.new(0, 750 * scaleMultiplier, 0, 500 * scaleMultiplier)
mainContainer.AnchorPoint = Vector2.new(0.5, 0.5)
mainContainer.ClipsDescendants = true
local uic = Instance.new("UICorner")
uic.CornerRadius = UDim.new(0, 12)
uic.Parent = mainContainer

local mainStroke = Instance.new("UIStroke")
mainStroke.Parent = mainContainer
mainStroke.Color = COLOR_ACCENT_DARK
mainStroke.Thickness = 2
mainStroke.Transparency = 0.7

local dragFrame = Instance.new("Frame")
dragFrame.Name = "DragFrame"
dragFrame.Parent = mainContainer
dragFrame.BackgroundTransparency = 1
dragFrame.Size = UDim2.new(1, 0, 0, 60)

local tabContainer = Instance.new("ScrollingFrame")
tabContainer.Name = "TabContainer"
tabContainer.Parent = mainContainer
tabContainer.BackgroundColor3 = COLOR_SUB
tabContainer.BackgroundTransparency = 0.08
tabContainer.Position = UDim2.new(0, 0, 0, 80)
tabContainer.Size = UDim2.new(0, 150 * scaleMultiplier, 0, 340 * scaleMultiplier)
tabContainer.CanvasSize = UDim2.new(0, 0, 0, 0)
tabContainer.ScrollBarThickness = 4
tabContainer.ScrollBarImageColor3 = COLOR_ACCENT_DARK
local tabCorner = Instance.new("UICorner")
tabCorner.CornerRadius = UDim.new(0, 8)
tabCorner.Parent = tabContainer

local tabLayout = Instance.new("UIListLayout")
tabLayout.Parent = tabContainer
tabLayout.SortOrder = Enum.SortOrder.LayoutOrder
tabLayout.Padding = UDim.new(0, 5)

local header = Instance.new("Frame")
header.Parent = mainContainer
header.BackgroundColor3 = COLOR_SUB
header.BackgroundTransparency = 0.06
header.Position = UDim2.new(0, 0, 0, 0)
header.Size = UDim2.new(0, 150 * scaleMultiplier, 0, 80 * scaleMultiplier)
local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 8)
headerCorner.Parent = header

local logo = Instance.new("ImageButton")
logo.Parent = header
logo.BackgroundTransparency = 1
logo.Position = UDim2.new(0.1, 0, 0.1, 0)
logo.Size = UDim2.new(0, 50 * scaleMultiplier, 0, 50 * scaleMultiplier)
logo.Image = "rbxassetid://117130789916072"
logo.ScaleType = Enum.ScaleType.Fit

local title = Instance.new("TextLabel")
title.Parent = header
title.BackgroundTransparency = 1
title.Position = UDim2.new(0, 0, 0.65, 0)
title.Size = UDim2.new(1, 0, 0, 25 * scaleMultiplier)
title.Font = Enum.Font.GothamBold
title.Text = "STOPPED"
title.TextColor3 = COLOR_ACCENT_DARK
title.TextSize = 16

local tabHeader = Instance.new("Frame")
tabHeader.Parent = mainContainer
tabHeader.BackgroundColor3 = COLOR_SUB
tabHeader.BackgroundTransparency = 0.06
tabHeader.Position = UDim2.new(0.2, 0, 0, 0)
tabHeader.Size = UDim2.new(0, 600 * scaleMultiplier, 0, 60 * scaleMultiplier)
local tabHeaderCorner = Instance.new("UICorner")
tabHeaderCorner.CornerRadius = UDim.new(0, 8)
tabHeaderCorner.Parent = tabHeader

local tabName = Instance.new("TextLabel")
tabName.Parent = tabHeader
tabName.BackgroundTransparency = 1
tabName.Position = UDim2.new(0.02, 0, 0.1, 0)
tabName.Size = UDim2.new(0, 150 * scaleMultiplier, 0, 40 * scaleMultiplier)
tabName.Font = Enum.Font.GothamBold
tabName.Text = "Inicio"
tabName.TextColor3 = COLOR_ACCENT_DARK
tabName.TextSize = 18
tabName.TextXAlignment = Enum.TextXAlignment.Left

local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Parent = tabHeader
minimizeBtn.BackgroundColor3 = COLOR_SUB
minimizeBtn.Position = UDim2.new(0.78, 0, 0.15, 0)
minimizeBtn.Size = UDim2.new(0, 30 * scaleMultiplier, 0, 30 * scaleMultiplier)
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.Text = "-"
minimizeBtn.TextColor3 = Color3.fromRGB(0, 180, 0)
minimizeBtn.TextSize = 14
local minCorner = Instance.new("UICorner")
minCorner.CornerRadius = UDim.new(0, 6)
minCorner.Parent = minimizeBtn

local closeBtn = Instance.new("TextButton")
closeBtn.Parent = tabHeader
closeBtn.BackgroundColor3 = COLOR_SUB
closeBtn.Position = UDim2.new(0.85, 0, 0.15, 0)
closeBtn.Size = UDim2.new(0, 30 * scaleMultiplier, 0, 30 * scaleMultiplier)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(200, 50, 50)
closeBtn.TextSize = 14
local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 6)
closeCorner.Parent = closeBtn

local contentFrame = Instance.new("ScrollingFrame")
contentFrame.Parent = mainContainer
contentFrame.BackgroundColor3 = COLOR_SUB
contentFrame.BackgroundTransparency = 0.06
contentFrame.Position = UDim2.new(0.2, 0, 0.12, 0)
contentFrame.Size = UDim2.new(0, 600 * scaleMultiplier, 0, 370 * scaleMultiplier)
contentFrame.CanvasSize = UDim2.new(0, 0, 0, 0)
contentFrame.ScrollBarThickness = 4
contentFrame.ScrollBarImageColor3 = COLOR_ACCENT_DARK
local contentCorner = Instance.new("UICorner")
contentCorner.CornerRadius = UDim.new(0, 8)
contentCorner.Parent = contentFrame

local contentLayout = Instance.new("UIListLayout")
contentLayout.Parent = contentFrame
contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
contentLayout.Padding = UDim.new(0, 8)

local notifContainer = Instance.new("Frame")
notifContainer.Name = "NotificationContainer"
notifContainer.Parent = screenGui
notifContainer.BackgroundTransparency = 1
notifContainer.Position = UDim2.new(1, -320, 0, 20)
notifContainer.Size = UDim2.new(0, 300, 1, -40)
notifContainer.ZIndex = 1000
local notifLayout = Instance.new("UIListLayout")
notifLayout.Parent = notifContainer
notifLayout.SortOrder = Enum.SortOrder.LayoutOrder
notifLayout.Padding = UDim.new(0, 10)
notifLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right

local function notify(titleText, text, duration)
    if not notificationsEnabled then return end
    duration = duration or 3
    local success, err = pcall(function()
        local notifFrame = Instance.new("Frame")
        notifFrame.Parent = notifContainer
        notifFrame.BackgroundColor3 = COLOR_MAIN
        notifFrame.BorderSizePixel = 0
        notifFrame.Size = UDim2.new(1, 0, 0, 90)
        notifFrame.ClipsDescendants = true
        notifFrame.Position = UDim2.new(1, 50, 0, 0)
        notifFrame.ZIndex = 1000
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 10)
        corner.Parent = notifFrame
        local gradient = Instance.new("UIGradient")
        gradient.Color = ColorSequence.new{
            ColorSequenceKeypoint.new(0, COLOR_SUB),
            ColorSequenceKeypoint.new(1, Color3.fromRGB(210,210,215))
        }
        gradient.Rotation = 45
        gradient.Parent = notifFrame
        local barra = Instance.new("Frame")
        barra.Parent = notifFrame
        barra.BackgroundColor3 = COLOR_ACCENT_DARK
        barra.BorderSizePixel = 0
        barra.Size = UDim2.new(0, 5, 1, 0)
        barra.ZIndex = 1001
        local barraCorner = Instance.new("UICorner")
        barraCorner.CornerRadius = UDim.new(0, 10)
        barraCorner.Parent = barra
        local barraGradient = Instance.new("UIGradient")
        barraGradient.Color = ColorSequence.new{
            ColorSequenceKeypoint.new(0, COLOR_ACCENT_DARK),
            ColorSequenceKeypoint.new(1, COLOR_ACCENT)
        }
        barraGradient.Rotation = 90
        barraGradient.Parent = barra
        local iconFrame = Instance.new("Frame")
        iconFrame.Parent = notifFrame
        iconFrame.BackgroundColor3 = COLOR_ACCENT_DARK
        iconFrame.Position = UDim2.new(0, 15, 0, 12)
        iconFrame.Size = UDim2.new(0, 40, 0, 40)
        iconFrame.ZIndex = 1001
        local iconCorner = Instance.new("UICorner")
        iconCorner.CornerRadius = UDim.new(0, 8)
        iconCorner.Parent = iconFrame
        local iconLabel = Instance.new("TextLabel")
        iconLabel.Parent = iconFrame
        iconLabel.BackgroundTransparency = 1
        iconLabel.Size = UDim2.new(1, 0, 1, 0)
        iconLabel.Font = Enum.Font.GothamBold
        iconLabel.Text = "⛔"
        iconLabel.TextColor3 = COLOR_MAIN
        iconLabel.TextSize = 24
        iconLabel.ZIndex = 1002
        local tituloLabel = Instance.new("TextLabel")
        tituloLabel.Parent = notifFrame
        tituloLabel.BackgroundTransparency = 1
        tituloLabel.Position = UDim2.new(0, 65, 0, 12)
        tituloLabel.Size = UDim2.new(1, -75, 0, 22)
        tituloLabel.Font = Enum.Font.GothamBold
        tituloLabel.Text = titleText
        tituloLabel.TextColor3 = Color3.fromRGB(0,0,0)
        tituloLabel.TextSize = 15
        tituloLabel.TextXAlignment = Enum.TextXAlignment.Left
        tituloLabel.ZIndex = 1002
        local textoLabel = Instance.new("TextLabel")
        textoLabel.Parent = notifFrame
        textoLabel.BackgroundTransparency = 1
        textoLabel.Position = UDim2.new(0, 65, 0, 38)
        textoLabel.Size = UDim2.new(1, -75, 0, 40)
        textoLabel.Font = Enum.Font.Gotham
        textoLabel.Text = text
        textoLabel.TextColor3 = Color3.fromRGB(80, 80, 90)
        textoLabel.TextSize = 13
        textoLabel.TextXAlignment = Enum.TextXAlignment.Left
        textoLabel.TextYAlignment = Enum.TextYAlignment.Top
        textoLabel.TextWrapped = true
        textoLabel.ZIndex = 1002
        local progressBar = Instance.new("Frame")
        progressBar.Parent = notifFrame
        progressBar.BackgroundColor3 = COLOR_ACCENT_DARK
        progressBar.BorderSizePixel = 0
        progressBar.Position = UDim2.new(0, 10, 1, -4)
        progressBar.Size = UDim2.new(1, -20, 0, 3)
        progressBar.ZIndex = 1001
        local progressCorner = Instance.new("UICorner")
        progressCorner.CornerRadius = UDim.new(1, 0)
        progressCorner.Parent = progressBar

        notifFrame:TweenPosition(
            UDim2.new(1, 0, 0, 0),
            Enum.EasingDirection.Out,
            Enum.EasingStyle.Back,
            0.6,
            true
        )

        progressBar:TweenSize(
            UDim2.new(0, 0, 0, 3),
            Enum.EasingDirection.InOut,
            Enum.EasingStyle.Linear,
            duration,
            true
        )

        task.delay(duration, function()
            pcall(function()
                notifFrame:TweenPosition(
                    UDim2.new(1, 350, 0, 0),
                    Enum.EasingDirection.In,
                    Enum.EasingStyle.Quad,
                    0.4,
                    true,
                    function()
                        if notifFrame and notifFrame.Parent then
                            notifFrame:Destroy()
                        end
                    end
                )
            end)
        end)
    end)
    if not success then
        -- silent fallback
    end
end

-- Options and UI helpers
local options = {}
local toggleStates = {}
local currentTab = "Inicio"

local function createToggle(name, callback)
    local toggleFrame = Instance.new("Frame")
    toggleFrame.Parent = contentFrame
    toggleFrame.BackgroundColor3 = COLOR_SUB
    toggleFrame.BackgroundTransparency = 0.08
    toggleFrame.Size = UDim2.new(0.95, 0, 0, buttonHeight)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = toggleFrame

    local label = Instance.new("TextLabel")
    label.Parent = toggleFrame
    label.BackgroundTransparency = 1
    label.Position = UDim2.new(0.03, 0, 0, 0)
    label.Size = UDim2.new(0.7, 0, 1, 0)
    label.Font = Enum.Font.Gotham
    label.Text = name
    label.TextColor3 = Color3.fromRGB(0, 0, 0)
    label.TextSize = fontSize
    label.TextXAlignment = Enum.TextXAlignment.Left

    local btn = Instance.new("TextButton")
    btn.Parent = toggleFrame
    btn.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
    btn.Position = UDim2.new(0.82, 0, 0.15, 0)
    btn.Size = UDim2.new(0, 45 * scaleMultiplier, 0, 22 * scaleMultiplier)
    btn.Font = Enum.Font.GothamBold
    btn.Text = "OFF"
    btn.TextColor3 = COLOR_MAIN
    btn.TextSize = 11
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 10)
    btnCorner.Parent = btn

    local toggleKey = currentTab .. "_" .. name
    local state = toggleStates[toggleKey] or false
    if state then
        btn.BackgroundColor3 = COLOR_ACCENT
        btn.Text = "ON"
    end
    local enabled = state
    btn.MouseButton1Click:Connect(function()
        enabled = not enabled
        btn.BackgroundColor3 = enabled and COLOR_ACCENT or Color3.fromRGB(200, 60, 60)
        btn.Text = enabled and "ON" or "OFF"
        toggleStates[toggleKey] = enabled
        if callback then pcall(callback, enabled) end
    end)
    table.insert(options, {frame = toggleFrame, name = name, tab = currentTab})
    contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)
end

local function createSlider(name, min, max, callback)
    local sliderFrame = Instance.new("Frame")
    sliderFrame.Parent = contentFrame
    sliderFrame.BackgroundColor3 = COLOR_SUB
    sliderFrame.BackgroundTransparency = 0.08
    sliderFrame.Size = UDim2.new(0.95, 0, 0, 70 * scaleMultiplier)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = sliderFrame

    local label = Instance.new("TextLabel")
    label.Parent = sliderFrame
    label.BackgroundTransparency = 1
    label.Position = UDim2.new(0.03, 0, 0, 5)
    label.Size = UDim2.new(0.7, 0, 0, 20)
    label.Font = Enum.Font.Gotham
    label.Text = name
    label.TextColor3 = Color3.fromRGB(0, 0, 0)
    label.TextSize = fontSize

    local valueLabel = Instance.new("TextLabel")
    valueLabel.Parent = sliderFrame
    valueLabel.BackgroundTransparency = 1
    valueLabel.Position = UDim2.new(0.75, 0, 0, 5)
    valueLabel.Size = UDim2.new(0.22, 0, 0, 20)
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.Text = tostring(min)
    valueLabel.TextColor3 = COLOR_ACCENT_DARK
    valueLabel.TextSize = fontSize

    local sliderBack = Instance.new("Frame")
    sliderBack.Parent = sliderFrame
    sliderBack.BackgroundColor3 = Color3.fromRGB(220, 220, 225)
    sliderBack.Position = UDim2.new(0.05, 0, 0.5, 0)
    sliderBack.Size = UDim2.new(0.9, 0, 0, 6)
    local sbCorner = Instance.new("UICorner")
    sbCorner.CornerRadius = UDim.new(1, 0)
    sbCorner.Parent = sliderBack

    local sliderFill = Instance.new("Frame")
    sliderFill.Parent = sliderBack
    sliderFill.BackgroundColor3 = COLOR_ACCENT_DARK
    sliderFill.Size = UDim2.new(0, 0, 1, 0)
    local sfCorner = Instance.new("UICorner")
    sfCorner.CornerRadius = UDim.new(1, 0)
    sfCorner.Parent = sliderFill

    local sliderButton = Instance.new("TextButton")
    sliderButton.Parent = sliderBack
    sliderButton.BackgroundColor3 = COLOR_MAIN
    sliderButton.Position = UDim2.new(0, -6, 0.5, -6)
    sliderButton.Size = UDim2.new(0, 12 * scaleMultiplier, 0, 12 * scaleMultiplier)
    sliderButton.Text = ""
    local sbtnCorner = Instance.new("UICorner")
    sbtnCorner.CornerRadius = UDim.new(1, 0)
    sbtnCorner.Parent = sliderButton

    local dragging = false
    sliderButton.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
        end
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local mousePos = UserInputService:GetMouseLocation().X
            local sliderPos = sliderBack.AbsolutePosition.X
            local sliderSize = sliderBack.AbsoluteSize.X
            local relativePos = math.clamp((mousePos - sliderPos) / sliderSize, 0, 1)
            local value = math.floor(min + (max - min) * relativePos)
            sliderFill.Size = UDim2.new(relativePos, 0, 1, 0)
            sliderButton.Position = UDim2.new(relativePos, -6, 0.5, -6)
            valueLabel.Text = tostring(value)
            if callback then pcall(callback, value) end
        end
    end)
    table.insert(options, {frame = sliderFrame, name = name, tab = currentTab})
    contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)
end

local function createDropdown(name, items, callback)
    local dropdownFrame = Instance.new("Frame")
    dropdownFrame.Parent = contentFrame
    dropdownFrame.BackgroundColor3 = COLOR_SUB
    dropdownFrame.BackgroundTransparency = 0.08
    dropdownFrame.Size = UDim2.new(0.95, 0, 0, 50 * scaleMultiplier)
    dropdownFrame.ClipsDescendants = true
    local dcCorner = Instance.new("UICorner")
    dcCorner.CornerRadius = UDim.new(0, 8)
    dcCorner.Parent = dropdownFrame

    local label = Instance.new("TextLabel")
    label.Parent = dropdownFrame
    label.BackgroundTransparency = 1
    label.Position = UDim2.new(0.03, 0, 0, 5)
    label.Size = UDim2.new(0.6, 0, 0, 35)
    label.Font = Enum.Font.Gotham
    label.Text = name
    label.TextColor3 = Color3.fromRGB(0, 0, 0)
    label.TextSize = fontSize

    local btn = Instance.new("TextButton")
    btn.Parent = dropdownFrame
    btn.BackgroundColor3 = Color3.fromRGB(220, 220, 225)
    btn.Position = UDim2.new(0.55, 0, 0.15, 0)
    btn.Size = UDim2.new(0.4, 0, 0, 30 * scaleMultiplier)
    btn.Font = Enum.Font.Gotham
    btn.Text = items[1] or "Selecione"
    btn.TextColor3 = Color3.fromRGB(60, 60, 70)
    btn.TextSize = 12
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = btn

    local open = false
    btn.MouseButton1Click:Connect(function()
        open = not open
        dropdownFrame.Size = open and UDim2.new(0.95, 0, 0, 50 + (#items * 35 * scaleMultiplier)) or UDim2.new(0.95, 0, 0, 50 * scaleMultiplier)
        for i, itemBtn in ipairs(dropdownFrame:GetChildren()) do
            if itemBtn:IsA("TextButton") and itemBtn ~= btn then
                itemBtn.Visible = open
            end
        end
        contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)
    end)

    for i, item in ipairs(items) do
        local itemBtn = Instance.new("TextButton")
        itemBtn.Parent = dropdownFrame
        itemBtn.BackgroundColor3 = Color3.fromRGB(230, 230, 235)
        itemBtn.Position = UDim2.new(0.55, 0, 0, 50 + ((i-1) * 35 * scaleMultiplier))
        itemBtn.Size = UDim2.new(0.4, 0, 0, 30 * scaleMultiplier)
        itemBtn.Font = Enum.Font.Gotham
        itemBtn.Text = item
        itemBtn.TextColor3 = Color3.fromRGB(60, 60, 70)
        itemBtn.TextSize = 12
        itemBtn.Visible = false
        local itCorner = Instance.new("UICorner")
        itCorner.CornerRadius = UDim.new(0, 6)
        itCorner.Parent = itemBtn
        itemBtn.MouseButton1Click:Connect(function()
            btn.Text = item
            open = false
            dropdownFrame.Size = UDim2.new(0.95, 0, 0, 50 * scaleMultiplier)
            for _, otherBtn in ipairs(dropdownFrame:GetChildren()) do
                if otherBtn:IsA("TextButton") and otherBtn ~= btn then
                    otherBtn.Visible = false
                end
            end
            if callback then pcall(callback, item, i) end
            contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)
        end)
    end
    table.insert(options, {frame = dropdownFrame, name = name, tab = currentTab})
    contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)
end

local function makeDraggable(frame)
    local dragging, dragStart, startPos
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
        end
    end)
    frame.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
end

makeDraggable(dragFrame)

local function createTabButton(name, iconId)
    local button = Instance.new("TextButton")
    button.Parent = tabContainer
    button.BackgroundColor3 = Color3.fromRGB(230, 230, 235)
    button.BackgroundTransparency = 0.12
    button.Size = UDim2.new(0.9, 0, 0, 35 * scaleMultiplier)
    button.Font = Enum.Font.Gotham
    button.Text = name
    button.TextColor3 = Color3.fromRGB(60, 60, 70)
    button.TextSize = fontSize - 1
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 6)
    btnCorner.Parent = button

    local icon = Instance.new("ImageLabel")
    icon.Parent = button
    icon.BackgroundTransparency = 1
    icon.Position = UDim2.new(0.05, 0, 0.2, 0)
    icon.Size = UDim2.new(0, 20 * scaleMultiplier, 0, 20 * scaleMultiplier)
    icon.Image = iconId or "rbxassetid://117130789916072"
    icon.ImageColor3 = COLOR_ACCENT_DARK

    button.MouseButton1Click:Connect(function()
        currentTab = name
        tabName.Text = name
        for _, opt in ipairs(options) do
            opt.frame.Visible = (opt.tab == currentTab)
        end
        contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)
        notify("Tab", "Selected tab: " .. name, 1.8)
    end)

    tabContainer.CanvasSize = UDim2.new(0, 0, 0, tabLayout.AbsoluteContentSize.Y)
    return button
end

-- Vehicle nitro and related functions
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer and (LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait())
local HRP = Character and Character:FindFirstChild("HumanoidRootPart")
local nitroForce = 50
local nitroConnection

local function getCurrentVehicleSeat()
    local character = Players.LocalPlayer and Players.LocalPlayer.Character
    if not character or not character:FindFirstChild("Humanoid") then return nil end
    local humanoid = character.Humanoid
    if humanoid.SeatPart and humanoid.SeatPart:IsA("VehicleSeat") then
        return humanoid.SeatPart
    end
    return nil
end

local function getCarFromSeat(seat)
    if not seat then return nil end
    local car = seat.Parent
    while car and car ~= workspace do
        local seats, parts = 0, 0
        for _, child in pairs(car:GetChildren()) do
            if child:IsA("VehicleSeat") or child:IsA("Seat") then
                seats = seats + 1
            elseif child:IsA("BasePart") then
                parts = parts + 1
            end
        end
        if seats >= 1 and parts >= 3 then
            return car
        end
        car = car.Parent
    end
    return seat.Parent
end

local function nitroMethod1(seat)
    local car = getCarFromSeat(seat)
    if not car then return false end
    local success = pcall(function()
        local mainPart = nil
        local maxSize = 0
        for _, part in pairs(car:GetChildren()) do
            if part:IsA("BasePart") and part ~= seat then
                local size = part.Size.Magnitude
                if size > maxSize then
                    maxSize = size
                    mainPart = part
                end
            end
        end
        if not mainPart then mainPart = seat end
        for _, obj in pairs(mainPart:GetChildren()) do
            if obj:IsA("BodyVelocity") then obj:Destroy() end
        end
        local bodyVel = Instance.new("BodyVelocity")
        bodyVel.MaxForce = Vector3.new(4000, 0, 4000)
        bodyVel.Velocity = mainPart.CFrame.LookVector * nitroForce
        bodyVel.Parent = mainPart
        game:GetService("Debris"):AddItem(bodyVel, 0.5)
    end)
    return success
end

local function nitroMethod2(seat)
    local car = getCarFromSeat(seat)
    if not car then return false end
    local success = pcall(function()
        for _, part in pairs(car:GetChildren()) do
            if part:IsA("BasePart") then
                local currentVel = part.AssemblyLinearVelocity
                part.AssemblyLinearVelocity = currentVel + (part.CFrame.LookVector * nitroForce)
            end
        end
    end)
    return success
end

local function nitroMethod3(seat)
    local success = pcall(function()
        local bodyVel = Instance.new("BodyVelocity")
        bodyVel.MaxForce = Vector3.new(math.huge, 0, math.huge)
        bodyVel.Velocity = seat.CFrame.LookVector * nitroForce
        bodyVel.Parent = seat
        game:GetService("Debris"):AddItem(bodyVel, 0.3)
    end)
    return success
end

local function activateNitro()
    local seat = getCurrentVehicleSeat()
    if not seat then
        notify("Nitro", "Entre em um veículo primeiro!", 3)
        return
    end
    nitroMethod1(seat)
    task.wait(0.1)
    nitroMethod2(seat)
    task.wait(0.1)
    nitroMethod3(seat)
    notify("Nitro", "Nitro ativado!", 2)
end

local function toggleNitro(state)
    if state then
        if nitroConnection then
            if isMobile and nitroConnection:IsA and nitroConnection:IsA("TextButton") then
                nitroConnection:Destroy()
            elseif not isMobile and nitroConnection.Disconnect then
                nitroConnection:Disconnect()
            end
        end
        if isMobile then
            local nitroButton = Instance.new("TextButton")
            nitroButton.Name = "NitroButtonMobile"
            safeSetGuiParent(nitroButton)
            nitroButton.Size = UDim2.new(0, 80, 0, 80)
            nitroButton.Position = UDim2.new(1, -100, 1, -100)
            nitroButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
            nitroButton.Text = "NITRO"
            nitroButton.TextColor3 = COLOR_MAIN
            nitroButton.TextSize = 16
            nitroButton.ZIndex = 1000
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(0, 20)
            corner.Parent = nitroButton
            nitroButton.MouseButton1Click:Connect(function()
                activateNitro()
            end)
            nitroConnection = nitroButton
        else
            nitroConnection = UserInputService.InputBegan:Connect(function(input, gameProcessed)
                if gameProcessed then return end
                if input.KeyCode == Enum.KeyCode.N then
                    activateNitro()
                end
            end)
        end
        notify("Nitro", "Nitro automático ativado!", 3)
    else
        if nitroConnection then
            if isMobile and nitroConnection:IsA and nitroConnection:IsA("TextButton") then
                nitroConnection:Destroy()
            elseif nitroConnection.Disconnect then
                nitroConnection:Disconnect()
            end
            nitroConnection = nil
        end
        notify("Nitro", "Nitro automático desativado!", 3)
    end
end

-- Teleport locations
local function teleportTo(x, y, z)
    local player = Players.LocalPlayer
    local char = player.Character or player.CharacterAdded:Wait()
    local hrp = char:WaitForChild("HumanoidRootPart")
    hrp.CFrame = CFrame.new(x, y, z)
end

local locations = {
    {nome = "Praça", coords = Vector3.new(78.81835174560547, 440.23663330078125, 73.40168762207031)},
    {nome = "Venda de Carros", coords = Vector3.new(72.61282348632812, 443.0106201171875, -83.07221984863281)},
    {nome = "Garagem", coords = Vector3.new(310.7814025878906, 440.0667724609375, 87.86703491210938)},
    {nome = "Ilegal de Rua", coords = Vector3.new(500.7127990722656, 440.6731262207031, 389.0328369140625)},
    {nome = "Mecânica", coords = Vector3.new(541.42626953125, 440.0038757324219, 587.8919677734375)},
    {nome = "Mercadinho", coords = Vector3.new(73.50846099853516, 440.34564208984375, 236.1553497314453)},
    {nome = "Banco", coords = Vector3.new(86.18805694580078, 440.23004150390625, 534.4178466796875)},
    {nome = "Prefeitura", coords = Vector3.new(-45.148475646972656, 442.5613708496094, 99.92353820800781)},
}

-- Aimbot & Drawing compatibility
local FOV_RADIUS = 35
local FOV_COLOR = COLOR_ACCENT_DARK
local AIM_PART = "Head"
local TEAM_CHECK = true
local AimbotActive = false

-- Check Drawing availability safely
local DrawingAvailable = false
do
    local ok = pcall(function()
        if typeof(Drawing) == "table" or typeof(Drawing) == "userdata" then
            local c = Drawing.new and Drawing.new("Circle")
            if c and c.Remove then
                c:Remove()
            end
            DrawingAvailable = true
        end
    end)
    if not ok then DrawingAvailable = false end
end

local fovCircle
if DrawingAvailable then
    fovCircle = Drawing.new("Circle")
    fovCircle.Visible = false
    fovCircle.Color = FOV_COLOR
    fovCircle.Radius = FOV_RADIUS
    fovCircle.Thickness = 2
    fovCircle.Filled = false
    fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
else
    fovCircle = {Visible = false, Radius = FOV_RADIUS, Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)}
end

local function getClosestTarget()
    local closest, minDist = nil, FOV_RADIUS
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= LocalPlayer and p.Character and p.Character:FindFirstChild(AIM_PART) then
            if not TEAM_CHECK or p.Team ~= LocalPlayer.Team then
                local part = p.Character[AIM_PART]
                local pos, onscreen = Camera:WorldToViewportPoint(part.Position)
                if onscreen then
                    local dist = (Vector2.new(pos.X, pos.Y) - fovCircle.Position).Magnitude
                    if dist < minDist then
                        minDist = dist
                        closest = part
                    end
                end
            end
        end
    end
    return closest
end

local function aimAt(part)
    if not part then return end
    local camPos = Camera.CFrame.Position
    local dir = (part.Position - camPos).Unit
    Camera.CFrame = CFrame.new(camPos, camPos + dir)
end

local aimbotConn
local function startAimbot()
    if aimbotConn then aimbotConn:Disconnect() end
    aimbotConn = RunService.RenderStepped:Connect(function()
        if AimbotActive then
            if DrawingAvailable and fovCircle and fovCircle.Position then
                fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
            else
                fovCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
            end
            local target = getClosestTarget()
            if target then aimAt(target) end
        end
    end)
end
startAimbot()

-- ESP (safely handle absence of Drawing)
local espEnabled = false
local espBoxColor = Color3.fromRGB(255, 0, 0)
local espHealthColorFull = Color3.fromRGB(0, 255, 0)
local espHealthColorEmpty = Color3.fromRGB(255, 0, 0)
local espTextColor = Color3.fromRGB(255, 255, 255)
local ESPs = {}

local function createESP(player)
    if not DrawingAvailable then return end
    if player == LocalPlayer then return end
    local function OnCharacterAdded(character)
        local humanoid = character:WaitForChild("Humanoid")
        local rootPart = character:WaitForChild("HumanoidRootPart")
        if ESPS[player] then
            for _, drawing in pairs(ESPs[player]) do
                pcall(function() drawing:Remove() end)
            end
        end
        local box = Drawing.new("Square")
        box.Visible = false
        box.Filled = false
        box.Thickness = 2
        box.Color = espBoxColor
        local healthBar = Drawing.new("Square")
        healthBar.Visible = false
        healthBar.Filled = true
        healthBar.Color = espHealthColorFull
        local nameText = Drawing.new("Text")
        nameText.Visible = false
        nameText.Color = espTextColor
        nameText.Size = 16
        nameText.Center = true
        nameText.Outline = true
        nameText.Font = 2
        local healthText = Drawing.new("Text")
        healthText.Visible = false
        healthText.Color = espTextColor
        healthText.Size = 14
        healthText.Center = true
        healthText.Outline = true
        healthText.Font = 2
        ESPs[player] = {
            box = box,
            healthBar = healthBar,
            nameText = nameText,
            healthText = healthText
        }
    end
    if player.Character then
        OnCharacterAdded(player.Character)
    end
    player.CharacterAdded:Connect(OnCharacterAdded)
end

local function updateESP()
    if not DrawingAvailable then return end
    if not espEnabled then
        for _, drawings in pairs(ESPs) do
            for _, drawing in pairs(drawings) do
                drawing.Visible = false
            end
        end
        return
    end
    local localCharacter = LocalPlayer.Character
    local localRootPart = localCharacter and localCharacter:FindFirstChild("HumanoidRootPart")
    for player, drawings in pairs(ESPs) do
        local character = player.Character
        if character and character:FindFirstChild("HumanoidRootPart") and character:FindFirstChild("Humanoid") then
            local humanoid = character.Humanoid
            local rootPart = character.HumanoidRootPart
            local health = humanoid.Health
            local maxHealth = humanoid.MaxHealth
            local healthPercent = (maxHealth > 0) and (health / maxHealth) or 0
            local distance = localRootPart and (localRootPart.Position - rootPart.Position).Magnitude or math.huge
            local screenPos, onScreen = Camera:WorldToViewportPoint(rootPart.Position)
            if onScreen and distance <= 150 then
                local boxSize = math.clamp(1000 / distance, 10, 50)
                local boxHeight = boxSize * 1.5
                drawings.box.Size = Vector2.new(boxSize, boxHeight)
                drawings.box.Position = Vector2.new(screenPos.X - boxSize / 2, screenPos.Y - boxHeight / 2)
                drawings.box.Visible = true
                local barX = screenPos.X - boxSize / 2 - 6
                local barY = screenPos.Y - boxHeight / 2
                local healthBarHeight = boxHeight * healthPercent
                drawings.healthBar.Size = Vector2.new(6, healthBarHeight)
                drawings.healthBar.Position = Vector2.new(barX, barY + boxHeight * (1 - healthPercent))
                drawings.healthBar.Color = espHealthColorFull:lerp(espHealthColorEmpty, 1 - healthPercent)
                drawings.healthBar.Visible = true
                drawings.nameText.Text = player.Name
                drawings.nameText.Position = Vector2.new(screenPos.X, screenPos.Y - boxHeight / 2 - 25)
                drawings.nameText.Visible = true
                drawings.healthText.Text = math.floor(health) .. "/" .. math.floor(maxHealth)
                drawings.healthText.Position = Vector2.new(screenPos.X, screenPos.Y - boxHeight / 2 - 45)
                drawings.healthText.Visible = true
            else
                for _, drawing in pairs(drawings) do
                    drawing.Visible = false
                end
            end
        else
            for _, drawing in pairs(drawings) do
                drawing.Visible = false
            end
        end
    end
end

-- Tracers
local tracerEnabled = false
local tracerColor = Color3.fromRGB(0, 255, 0)
local tracers = {}

local function createTracer(player)
    if not DrawingAvailable then return end
    if player == LocalPlayer or tracers[player] then return end
    local line = Drawing.new("Line")
    line.Visible = false
    line.Color = tracerColor
    line.Thickness = 2
    tracers[player] = line
end

local function removeTracer(player)
    if tracers[player] then
        pcall(function() tracers[player]:Remove() end)
        tracers[player] = nil
    end
end

local function updateTracers()
    if not DrawingAvailable then return end
    if not tracerEnabled then
        for _, line in pairs(tracers) do
            line.Visible = false
        end
        return
    end
    local viewportCenter = Camera.ViewportSize / 2
    for player, line in pairs(tracers) do
        local char = player.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            local hrp = char.HumanoidRootPart
            local pos, onScreen = Camera:WorldToViewportPoint(hrp.Position)
            if onScreen then
                line.From = Vector2.new(viewportCenter.X, viewportCenter.Y)
                line.To = Vector2.new(pos.X, pos.Y)
                line.Color = tracerColor
                line.Visible = true
            else
                line.Visible = false
            end
        else
            line.Visible = false
        end
    end
end

-- Infinite ammo toggles (safe)
local infiniteAmmoFuzilConn
local infiniteAmmoFuzilConns = {}
local function toggleInfiniteAmmoFuzil(state)
    if state then
        local function checkValue(obj)
            if obj:IsA("IntValue") or obj:IsA("NumberValue") then
                if obj.Value == 30 then
                    obj.Value = 999
                end
                local conn = obj.Changed:Connect(function()
                    if obj.Value == 30 then
                        obj.Value = 999
                    end
                end)
                table.insert(infiniteAmmoFuzilConns, conn)
            end
        end
        for _, descendant in ipairs(workspace:GetDescendants()) do
            pcall(function() checkValue(descendant) end)
        end
        infiniteAmmoFuzilConn = workspace.DescendantAdded:Connect(function(obj)
            pcall(function() checkValue(obj) end)
        end)
        LocalPlayer.CharacterAdded:Connect(function()
            task.wait(1)
            for _, descendant in ipairs(workspace:GetDescendants()) do
                pcall(function() checkValue(descendant) end)
            end
        end)
        notify("Munição Infinita", "Munição infinita (Fuzil) ATIVADA!", 3)
    else
        if infiniteAmmoFuzilConn then
            infiniteAmmoFuzilConn:Disconnect()
            infiniteAmmoFuzilConn = nil
        end
        for _, conn in ipairs(infiniteAmmoFuzilConns) do
            conn:Disconnect()
        end
        infiniteAmmoFuzilConns = {}
        notify("Munição Infinita", "Munição infinita (Fuzil) DESATIVADA!", 3)
    end
end

local infiniteAmmoOitaoConn
local infiniteAmmoOitaoConns = {}
local function toggleInfiniteAmmoOitao(state)
    if state then
        local function checkValue(obj)
            if obj:IsA("IntValue") or obj:IsA("NumberValue") then
                if obj.Value == 10 then
                    obj.Value = 999
                end
                local conn = obj.Changed:Connect(function()
                    if obj.Value == 10 then
                        obj.Value = 999
                    end
                end)
                table.insert(infiniteAmmoOitaoConns, conn)
            end
        end
        for _, descendant in ipairs(workspace:GetDescendants()) do
            pcall(function() checkValue(descendant) end)
        end
        infiniteAmmoOitaoConn = workspace.DescendantAdded:Connect(function(obj)
            pcall(function() checkValue(obj) end)
        end)
        LocalPlayer.CharacterAdded:Connect(function()
            task.wait(1)
            for _, descendant in ipairs(workspace:GetDescendants()) do
                pcall(function() checkValue(descendant) end)
            end
        end)
        notify("Munição Infinita", "Munição infinita (Oitão) ATIVADA!", 3)
    else
        if infiniteAmmoOitaoConn then
            infiniteAmmoOitaoConn:Disconnect()
            infiniteAmmoOitaoConn = nil
        end
        for _, conn in ipairs(infiniteAmmoOitaoConns) do
            conn:Disconnect()
        end
        infiniteAmmoOitaoConns = {}
        notify("Munição Infinita", "Munição infinita (Oitão) DESATIVADA!", 3)
    end
end

-- Auto farm
local autoFarmEnabled = false
local function farmLoop()
    if not autoFarmEnabled then return end
    task.spawn(function()
        local player = Players.LocalPlayer
        local character = player.Character or player.CharacterAdded:Wait()
        local hrp = character:WaitForChild("HumanoidRootPart")
        local destinations = {
            CFrame.new(-58.496, 441.087, 138.503),
            CFrame.new(193.740, 439.146, 297.125),
            CFrame.new(24.716, 439.146, 1.296),
            CFrame.new(110.960, 438.382, 204.496),
            CFrame.new(27.037, 439.146, 203.228),
            CFrame.new(-32.853, 438.382, 206.738),
            CFrame.new(-27.927, 439.146, 194.463),
            CFrame.new(-34.799, 439.437, -62.107),
        }
        local tweenInfo = TweenInfo.new(12, Enum.EasingStyle.Linear)
        for _, dest in ipairs(destinations) do
            if not autoFarmEnabled then break end
            local tween = TweenService:Create(hrp, tweenInfo, {CFrame = dest})
            tween:Play()
            tween.Completed:Wait()
            task.wait(1)
        end
    end)
end

-- Fly Mobile & Fly PC (safe)
local flyEnabled = false
local flyConnection
local function toggleFlyMobile(state)
    if state then
        local player = Players.LocalPlayer
        local character = player.Character or player.CharacterAdded:Wait()
        local humanoid = character:WaitForChild("Humanoid")
        local hrp = character:WaitForChild("HumanoidRootPart")
        local cam = workspace.CurrentCamera
        local speed = 60
        local vertical = 0
        local bv = Instance.new("BodyVelocity")
        bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
        bv.Velocity = Vector3.zero
        local bg = Instance.new("BodyGyro")
        bg.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
        bg.CFrame = hrp.CFrame
        bg.P = 1e5

        local flyGui = Instance.new("ScreenGui")
        flyGui.Name = "FlyGui"
        flyGui.ResetOnSpawn = false
        safeSetGuiParent(flyGui)

        local toggleButton = Instance.new("TextButton")
        toggleButton.Size = UDim2.new(0, 120, 0, 45)
        toggleButton.Position = UDim2.new(0, 10, 1, -60)
        toggleButton.Text = "🚀 Fly ON"
        toggleButton.Font = Enum.Font.GothamBold
        toggleButton.TextSize = 20
        toggleButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        toggleButton.TextColor3 = COLOR_MAIN
        toggleButton.BackgroundTransparency = 0.2
        toggleButton.Parent = flyGui

        local function createRoundButton(text, pos)
            local button = Instance.new("TextButton")
            button.Size = UDim2.new(0, 60, 0, 60)
            button.Position = pos
            button.Text = text
            button.Font = Enum.Font.GothamBold
            button.TextSize = 32
            button.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
            button.TextColor3 = COLOR_MAIN
            button.BackgroundTransparency = 0.25
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(1, 0)
            corner.Parent = button
            button.Parent = flyGui
            return button
        end

        local upButton = createRoundButton("▲", UDim2.new(1, -150, 1, -150))
        local downButton = createRoundButton("▼", UDim2.new(1, -70, 1, -80))
        upButton.MouseButton1Down:Connect(function() vertical = 1 end)
        upButton.MouseButton1Up:Connect(function() vertical = 0 end)
        downButton.MouseButton1Down:Connect(function() vertical = -1 end)
        downButton.MouseButton1Up:Connect(function() vertical = 0 end)

        flyConnection = RunService.RenderStepped:Connect(function()
            if flyEnabled then
                if bv and hrp then bv.Parent = hrp end
                if bg and hrp then bg.Parent = hrp end
                local moveDir = humanoid.MoveDirection
                bv.Velocity = (moveDir * speed) + Vector3.new(0, vertical * speed, 0)
                bg.CFrame = cam.CFrame
            end
        end)

        player.CharacterAdded:Connect(function(newChar)
            character = newChar
            humanoid = newChar:WaitForChild("Humanoid")
            hrp = newChar:WaitForChild("HumanoidRootPart")
            if flyEnabled then
                if bv then bv.Parent = hrp end
                if bg then bg.Parent = hrp end
            end
        end)

        toggleButton.MouseButton1Click:Connect(function()
            flyEnabled = not flyEnabled
            toggleButton.Text = flyEnabled and "🚀 Fly ON" or "🚀 Fly OFF"
            if not flyEnabled then
                if bv then bv.Velocity = Vector3.zero; bv.Parent = nil end
                if bg then bg.CFrame = hrp.CFrame; bg.Parent = nil end
                vertical = 0
            end
            notify("Fly Mobile", flyEnabled and "Fly Mobile ATIVADO!" or "Fly Mobile DESATIVADO!", 3)
        end)
        notify("Fly Mobile", "Fly Mobile ATIVADO!", 3)
    else
        flyEnabled = false
        if flyConnection then
            flyConnection:Disconnect()
            flyConnection = nil
        end
        local flyGui = Player.PlayerGui:FindFirstChild("FlyGui")
        if flyGui then flyGui:Destroy() end
        notify("Fly Mobile", "Fly Mobile DESATIVADO!", 3)
    end
end

local flyPCEnabled = false
local flyPCConnection
local function toggleFlyPC(state)
    if state then
        local player = Players.LocalPlayer
        local character = player.Character or player.CharacterAdded:Wait()
        local humanoid = character:WaitForChild("Humanoid")
        local hrp = character:WaitForChild("HumanoidRootPart")
        local cam = workspace.CurrentCamera
        local speed = 60
        local vertical = 0
        local bv = Instance.new("BodyVelocity")
        bv.MaxForce = Vector3.new(1e5, 1e5, 1e5)
        bv.Velocity = Vector3.zero
        local bg = Instance.new("BodyGyro")
        bg.MaxTorque = Vector3.new(1e5, 1e5, 1e5)
        bg.CFrame = hrp.CFrame
        bg.P = 1e5
        flyPCConnection = RunService.RenderStepped:Connect(function()
            if flyPCEnabled then
                bv.Parent = hrp
                bg.Parent = hrp
                local moveDir = humanoid.MoveDirection
                bv.Velocity = (moveDir * speed) + Vector3.new(0, vertical * speed, 0)
                bg.CFrame = cam.CFrame
            end
        end)
        UserInputService.InputBegan:Connect(function(input, gameProcessed)
            if gameProcessed then return end
            if input.KeyCode == Enum.KeyCode.E then
                vertical = 1
            elseif input.KeyCode == Enum.KeyCode.Q then
                vertical = -1
            end
        end)
        UserInputService.InputEnded:Connect(function(input)
            if input.KeyCode == Enum.KeyCode.E or input.KeyCode == Enum.KeyCode.Q then
                vertical = 0
            end
        end)
        player.CharacterAdded:Connect(function(newChar)
            character = newChar
            humanoid = newChar:WaitForChild("Humanoid")
            hrp = newChar:WaitForChild("HumanoidRootPart")
            if flyPCEnabled then
                bv.Parent = hrp
                bg.Parent = hrp
            end
        end)
        notify("Fly PC", "Fly PC ATIVADO!", 3)
    else
        flyPCEnabled = false
        if flyPCConnection then
            flyPCConnection:Disconnect()
            flyPCConnection = nil
        end
        if HRP then
            for _, obj in ipairs(HRP:GetChildren()) do
                if obj:IsA("BodyVelocity") or obj:IsA("BodyGyro") then
                    obj:Destroy()
                end
            end
        end
        notify("Fly PC", "Fly PC DESATIVADO!", 3)
    end
end

-- Setup ESP/Tracers for existing players (no-ops if Drawing not available)
for _, p in ipairs(Players:GetPlayers()) do
    pcall(function() createESP(p) end)
    pcall(function() createTracer(p) end)
end

Players.PlayerAdded:Connect(function(player)
    pcall(function() createESP(player) end)
    pcall(function() createTracer(player) end)
end)

Players.PlayerRemoving:Connect(function(player)
    if ESPs[player] then
        for _, drawing in pairs(ESPs[player]) do
            pcall(function() drawing:Remove() end)
        end
        ESPs[player] = nil
    end
    removeTracer(player)
end)

-- Render updates
RunService.RenderStepped:Connect(function()
    updateESP()
    updateTracers()
end)

-- Tabs creation (icons use stopped asset by default for a consistent look)
createTabButton("Inicio", "rbxassetid://117130789916072")
createTabButton("Combate", "rbxassetid://117130789916072")
createTabButton("Aimbots", "rbxassetid://117130789916072")
createTabButton("Visual", "rbxassetid://117130789916072")
createTabButton("Teleporte", "rbxassetid://117130789916072")
createTabButton("Outros", "rbxassetid://117130789916072")

-- Default tab & options (same functionality, labels unchanged except UI branding)
currentTab = "Inicio"
createToggle("Bem-vindo", function(state)
    if state then
        notify("Bem-vindo!", "Obrigado por usar o STOPPED!", 5)
    end
end)
createToggle("Mostrar Notificações", function(state)
    notificationsEnabled = state
end)

currentTab = "Combate"
createToggle("Nitro Automático", toggleNitro)
createSlider("Força do Nitro", 20, 150, function(value)
    nitroForce = value
    notify("Nitro", "Força ajustada para: " .. value, 2)
end)
createToggle("Munição Infinita (Fuzil)", toggleInfiniteAmmoFuzil)
createToggle("Munição Infinita (Oitão)", toggleInfiniteAmmoOitao)

currentTab = "Aimbots"
createToggle("Aimbot Ativo", function(state)
    AimbotActive = state
    if DrawingAvailable and fovCircle then
        fovCircle.Visible = state
    end
    notify("Aimbot", state and "Aimbot ATIVADO!" or "Aimbot DESATIVADO!", 3)
end)
createToggle("Team Check", function(state)
    TEAM_CHECK = state
    notify("Aimbot", "Team Check: " .. (state and "ATIVADO" or "DESATIVADO"), 3)
end)
createToggle("Trocar Parte", function(state)
    AIM_PART = state and "Torso" or "Head"
    notify("Aimbot", "Mirando no: " .. AIM_PART, 3)
end)
createSlider("FOV", 10, 500, function(value)
    FOV_RADIUS = value
    if DrawingAvailable and fovCircle then
        fovCircle.Radius = value
    else
        fovCircle.Radius = value
    end
    notify("Aimbot", "FOV ajustado para: " .. value, 2)
end)

currentTab = "Visual"
createToggle("ESP Box com Vida", function(state)
    espEnabled = state
    notify("ESP", state and "ESP Box ATIVADO!" or "ESP Box DESATIVADO!", 3)
end)
createToggle("ESP Tracer", function(state)
    tracerEnabled = state
    notify("ESP Tracer", state and "ESP Tracer ATIVADO!" or "ESP Tracer DESATIVADO!", 3)
end)

currentTab = "Teleporte"
createDropdown("Locais de Teleporte", {"Praça", "Venda de Carros", "Garagem", "Ilegal de Rua", "Mecânica", "Mercadinho", "Banco", "Prefeitura"}, function(item, index)
    local loc = locations[index]
    if loc then
        teleportTo(loc.coords.X, loc.coords.Y, loc.coords.Z)
        notify("Teleport", "Teleportado para: " .. loc.nome, 3)
    end
end)

currentTab = "Outros"
createToggle("Auto Farm Gari", function(state)
    autoFarmEnabled = state
    notify("Auto Farm", state and "Auto Farm Gari ATIVADO!" or "Auto Farm Gari DESATIVADO!", 3)
    if state then farmLoop() end
end)
createToggle("Fly Mobile", toggleFlyMobile)
createToggle("Fly PC", function(state)
    flyPCEnabled = state
    toggleFlyPC(state)
end)

-- Set visibility according to selected tab
for _, opt in ipairs(options) do
    opt.frame.Visible = (opt.tab == currentTab)
end
contentFrame.CanvasSize = UDim2.new(0, 0, 0, contentLayout.AbsoluteContentSize.Y)

-- Minimize / reopen logic (uses stopped asset for reopen image)
minimizeBtn.MouseButton1Click:Connect(function()
    if mainContainer.Visible then
        mainContainer.Visible = false
        minimizeBtn.Text = "-"
        if reopenButton then
            reopenButton:Destroy()
            reopenButton = nil
        end
        reopenButton = Instance.new("ImageButton")
        reopenButton.Parent = screenGui
        reopenButton.BackgroundColor3 = COLOR_SUB
        reopenButton.BackgroundTransparency = 0.08
        reopenButton.Size = UDim2.new(0, 100 * scaleMultiplier, 0, 100 * scaleMultiplier)
        reopenButton.Position = lastReopenButtonPosition or mainContainer.Position
        reopenButton.Image = "rbxassetid://117130789916072"
        reopenButton.ImageColor3 = COLOR_ACCENT_DARK
        reopenButton.ScaleType = Enum.ScaleType.Fit
        local rc = Instance.new("UICorner")
        rc.CornerRadius = UDim.new(0, 12)
        rc.Parent = reopenButton
        local stroke = Instance.new("UIStroke", reopenButton)
        stroke.Color = COLOR_ACCENT_DARK
        stroke.Thickness = 2
        stroke.Transparency = 0.7
        reopenButton.ZIndex = 10
        local dragging, dragStart, startPos
        local isClicking = false
        local clickStartTime = 0
        local clickStartPos = Vector2.new(0, 0)
        local CLICK_THRESHOLD = 0.2
        local MOVE_THRESHOLD = 5

        reopenButton.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragging = true
                isClicking = true
                dragStart = input.Position
                startPos = reopenButton.Position
                clickStartTime = tick()
                clickStartPos = Vector2.new(input.Position.X, input.Position.Y)
            end
        end)

        reopenButton.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragging = false
                local clickDuration = tick() - clickStartTime
                local endPos = Vector2.new(input.Position.X, input.Position.Y)
                local moveDistance = (endPos - clickStartPos).Magnitude
                if isClicking and clickDuration < CLICK_THRESHOLD and moveDistance < MOVE_THRESHOLD then
                    mainContainer.Visible = true
                    mainContainer.Size = UDim2.new(0, 750 * scaleMultiplier, 0, 500 * scaleMultiplier)
                    minimizeBtn.Size = UDim2.new(0, 30 * scaleMultiplier, 0, 30 * scaleMultiplier)
                    minimizeBtn.Position = UDim2.new(0.78, 0, 0.15, 0)
                    minimizeBtn.Text = "-"
                    if reopenButton then
                        lastReopenButtonPosition = reopenButton.Position
                        reopenButton:Destroy()
                        reopenButton = nil
                    end
                    local flyGui = Player.PlayerGui:FindFirstChild("FlyGui")
                    if flyGui then flyGui.Visible = true end
                    notify("Janela", "Restaurado", 1.6)
                end
                isClicking = false
            end
        end)

        UserInputService.InputChanged:Connect(function(input)
            if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                local delta = input.Position - dragStart
                reopenButton.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                local currentPos = Vector2.new(input.Position.X, input.Position.Y)
                if (currentPos - clickStartPos).Magnitude > MOVE_THRESHOLD then
                    isClicking = false
                end
            end
        end)

        local flyGui = Player.PlayerGui:FindFirstChild("FlyGui")
        if flyGui then flyGui.Visible = false end
        notify("Janela", "Minimizado", 1.6)
    else
        mainContainer.Visible = true
        mainContainer.Size = UDim2.new(0, 750 * scaleMultiplier, 0, 500 * scaleMultiplier)
        minimizeBtn.Size = UDim2.new(0, 30 * scaleMultiplier, 0, 30 * scaleMultiplier)
        minimizeBtn.Position = UDim2.new(0.78, 0, 0.15, 0)
        minimizeBtn.Text = "-"
        if reopenButton then
            lastReopenButtonPosition = reopenButton.Position
            reopenButton:Destroy()
            reopenButton = nil
        end
        local flyGui = Player.PlayerGui:FindFirstChild("FlyGui")
        if flyGui then flyGui.Visible = true end
        notify("Janela", "Restaurado", 1.6)
    end
end)

closeBtn.MouseButton1Click:Connect(function()
    pcall(function() screenGui:Destroy() end)
end)

-- Initial notification
notify("STOPPED", "GUI loaded successfully!", 2.5)
