--[[
    Nubank Panel — P
    custom UI framework (Nubank aesthetic)
    header image: rbxassetid://73233650637705
    features: ESP suite, aim suite, spinbot, safes, rages, texture/FPS boost
    + minimize to floating ball, + scroll, + full-range ESP, + fixed draggable sliders
]]

if game.PlaceId == 0 then return end

-- ============================================================
-- SERVICES
-- ============================================================
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService     = game:GetService("TweenService")
local CoreGui          = game:GetService("CoreGui")
local Lighting         = game:GetService("Lighting")
local Workspace        = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local Camera      = Workspace.CurrentCamera

-- ============================================================
-- THEME
-- ============================================================
local Theme = {
    Background   = Color3.fromRGB(13, 13, 18),
    Panel        = Color3.fromRGB(20, 20, 28),
    PanelAlt     = Color3.fromRGB(28, 28, 38),
    Accent       = Color3.fromRGB(130, 10, 209),
    AccentLight  = Color3.fromRGB(160, 60, 230),
    Text         = Color3.fromRGB(235, 235, 240),
    TextDim      = Color3.fromRGB(150, 150, 165),
    Border       = Color3.fromRGB(45, 45, 58),
    Danger       = Color3.fromRGB(220, 70, 70),
    Success      = Color3.fromRGB(80, 200, 120),
}
local FontUI     = Enum.Font.Gotham
local FontUIbold = Enum.Font.GothamBold
local FontMono   = Enum.Font.Code

-- ============================================================
-- STATE
-- ============================================================
local State = {
    ESP = {
        Enabled       = false,
        Box2D         = true,
        Box3D         = false,
        HeadDot       = true,
        Tracer        = true,
        Name          = true,
        Health        = true,
        Distance      = true,
        Skeleton      = false,
        TeamCheck     = true,
        MaxDistance   = 3000,
        BoxColor      = Color3.fromRGB(130, 10, 209),
        TracerColor   = Color3.fromRGB(160, 60, 230),
        HeadColor     = Color3.fromRGB(255, 100, 100),
    },
    Aim = {
        Enabled       = false,
        TargetPart    = "Head",
        FOV           = 120,
        Smoothing     = 8,
        ShowFOV       = true,
        FOVColor      = Color3.fromRGB(130, 10, 209),
        AimLine       = false,
        AimLineColor  = Color3.fromRGB(160, 60, 230),
        AimbotOnShoot = false,
        Aimlock       = false,
        Humanizer     = 0,
        SilentAim     = false,
        SilentRemote  = "",
        SilentArgIdx  = 1,
        TeamCheck     = true,
        WallCheck     = false,
        Keybind       = Enum.KeyCode.Q,
    },
    Spinbot = {
        Enabled       = false,
        Speed         = 40,
        RecoilRedux   = true,
        RecoilAmount  = 0.85,
    },
    Safes = {
        NoRecoil      = false,
        NoSpread      = false,
        SmallAimAssist = false,
        AimAssistFOV  = 35,
        AimAssistSmooth = 20,
    },
    Rages = {
        BigAim        = false,
        BigAimFOV     = 500,
        HitboxExpand  = false,
        HitboxSize    = 3,
        WallBypass    = false,
    },
    Texture = {
        Enabled       = false,
        Material      = Enum.Material.SmoothPlastic,
        Color         = Color3.fromRGB(130, 10, 209),
        FPSBoost      = false,
        NoParticles   = false,
        NoShadows     = false,
        LowGraphics   = false,
    },
    Menu = {
        Keybind       = Enum.KeyCode.RightShift,
        Visible       = true,
        Transparency  = 0.05,
    },
}

-- ============================================================
-- HELPERS
-- ============================================================
local function getChar(p)
    p = p or LocalPlayer
    return p.Character or p.CharacterAdded:Wait()
end

local function getHRP(p)
    local char = getChar(p)
    return char and char:FindFirstChild("HumanoidRootPart")
end

local function getHumanoid(p)
    local char = getChar(p)
    return char and char:FindFirstChildOfClass("Humanoid")
end

local function worldToViewport(pos)
    return Camera:WorldToViewportPoint(pos)
end

local function new(class, props, parent)
    local obj = Instance.new(class)
    for k, v in pairs(props or {}) do
        obj[k] = v
    end
    if parent then obj.Parent = parent end
    return obj
end

local function corner(parent, radius)
    return new("UICorner", { CornerRadius = UDim.new(0, radius or 6) }, parent)
end

local function stroke(parent, color, thickness, transparency)
    return new("UIStroke", {
        Color = color or Theme.Border,
        Thickness = thickness or 1,
        Transparency = transparency or 0.4,
        ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
    }, parent)
end

-- ============================================================
-- UI ROOT
-- ============================================================
local oldGui = CoreGui:FindFirstChild("P_NubankPanel")
if oldGui then oldGui:Destroy() end

local ScreenGui = new("ScreenGui", {
    Name = "P_NubankPanel",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    IgnoreGuiInset = true,
    DisplayOrder = 999,
}, CoreGui)

local Main = new("Frame", {
    Name = "Main",
    Size = UDim2.new(0, 620, 0, 480),
    Position = UDim2.new(0.5, -310, 0.5, -240),
    BackgroundColor3 = Theme.Background,
    BackgroundTransparency = State.Menu.Transparency,
    BorderSizePixel = 0,
    Active = true,
    Draggable = true,
}, ScreenGui)
corner(Main, 12)
stroke(Main, Theme.Accent, 1.5, 0.2)

-- ============================================================
-- HEADER
-- ============================================================
local Header = new("Frame", {
    Size = UDim2.new(1, 0, 0, 64),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0,
}, Main)
corner(Header, 12)

local HeaderImg = new("ImageLabel", {
    Size = UDim2.new(1, 0, 1, 0),
    BackgroundTransparency = 1,
    Image = "rbxassetid://73233650637705",
    ScaleType = Enum.ScaleType.Crop,
    ImageTransparency = 0.15,
}, Header)
corner(HeaderImg, 12)

new("Frame", {
    Size = UDim2.new(1, 0, 0, 2),
    Position = UDim2.new(0, 0, 1, -2),
    BackgroundColor3 = Theme.Accent,
    BorderSizePixel = 0,
}, Header)

new("TextLabel", {
    Size = UDim2.new(1, -140, 0, 24),
    Position = UDim2.new(0, 16, 0, 12),
    BackgroundTransparency = 1,
    Text = "NUBANK  //  P",
    TextColor3 = Theme.Text,
    Font = FontUIbold,
    TextSize = 18,
    TextXAlignment = Enum.TextXAlignment.Left,
}, Header)

new("TextLabel", {
    Size = UDim2.new(1, -140, 0, 14),
    Position = UDim2.new(0, 16, 1, -22),
    BackgroundTransparency = 1,
    Text = "painel premium  •  execution suite",
    TextColor3 = Theme.TextDim,
    Font = FontUI,
    TextSize = 10,
    TextXAlignment = Enum.TextXAlignment.Left,
}, Header)

local CloseBtn = new("TextButton", {
    Size = UDim2.new(0, 26, 0, 26),
    Position = UDim2.new(1, -36, 0, 18),
    BackgroundColor3 = Theme.Danger,
    Text = "×",
    TextColor3 = Theme.Text,
    Font = FontUIbold,
    TextSize = 16,
    BorderSizePixel = 0,
    AutoButtonColor = false,
}, Header)
corner(CloseBtn, 6)

local MinBtn = new("TextButton", {
    Size = UDim2.new(0, 26, 0, 26),
    Position = UDim2.new(1, -68, 0, 18),
    BackgroundColor3 = Theme.Accent,
    Text = "−",
    TextColor3 = Theme.Text,
    Font = FontUIbold,
    TextSize = 18,
    BorderSizePixel = 0,
    AutoButtonColor = false,
}, Header)
corner(MinBtn, 6)

CloseBtn.MouseEnter:Connect(function()
    TweenService:Create(CloseBtn, TweenInfo.new(0.15), { BackgroundColor3 = Theme.Danger:Lerp(Color3.new(1,1,1), 0.2) }):Play()
end)
CloseBtn.MouseLeave:Connect(function()
    TweenService:Create(CloseBtn, TweenInfo.new(0.15), { BackgroundColor3 = Theme.Danger }):Play()
end)
MinBtn.MouseEnter:Connect(function()
    TweenService:Create(MinBtn, TweenInfo.new(0.15), { BackgroundColor3 = Theme.AccentLight }):Play()
end)
MinBtn.MouseLeave:Connect(function()
    TweenService:Create(MinBtn, TweenInfo.new(0.15), { BackgroundColor3 = Theme.Accent }):Play()
end)

-- ============================================================
-- SIDEBAR + CONTENT
-- ============================================================
local Sidebar = new("Frame", {
    Size = UDim2.new(0, 130, 1, -120),
    Position = UDim2.new(0, 12, 0, 76),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0,
}, Main)
corner(Sidebar, 8)
new("UIListLayout", {
    Padding = UDim.new(0, 4),
    SortOrder = Enum.SortOrder.LayoutOrder,
}, Sidebar)
new("UIPadding", {
    PaddingTop = UDim.new(0, 8),
    PaddingLeft = UDim.new(0, 8),
    PaddingRight = UDim.new(0, 8),
}, Sidebar)

local Content = new("Frame", {
    Size = UDim2.new(1, -166, 1, -120),
    Position = UDim2.new(0, 154, 0, 76),
    BackgroundColor3 = Theme.Panel,
    BorderSizePixel = 0,
    ClipsDescendants = true,
}, Main)
corner(Content, 8)

-- ============================================================
-- TAB SYSTEM
-- ============================================================
local Tabs = {}
local CurrentTab = nil
local SidebarBtns = {}

local function switchTab(name)
    for tabName, frame in pairs(Tabs) do
        frame.Visible = (tabName == name)
    end
    for btnName, btn in pairs(SidebarBtns) do
        btn.BackgroundColor3 = (btnName == name) and Theme.Accent or Theme.PanelAlt
        btn.TextColor3 = (btnName == name) and Theme.Text or Theme.TextDim
    end
    CurrentTab = name
end

local function addTab(name)
    local btn = new("TextButton", {
        Size = UDim2.new(1, 0, 0, 32),
        BackgroundColor3 = Theme.PanelAlt,
        Text = "  " .. name,
        TextColor3 = Theme.TextDim,
        Font = FontUI,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        BorderSizePixel = 0,
        AutoButtonColor = false,
    }, Sidebar)
    corner(btn, 6)
    btn.MouseEnter:Connect(function()
        if CurrentTab ~= name then
            btn.BackgroundColor3 = Theme.PanelAlt:Lerp(Theme.Accent, 0.3)
        end
    end)
    btn.MouseLeave:Connect(function()
        if CurrentTab ~= name then
            btn.BackgroundColor3 = Theme.PanelAlt
        end
    end)
    btn.MouseButton1Click:Connect(function() switchTab(name) end)
    SidebarBtns[name] = btn

    local scroll = new("ScrollingFrame", {
        Size = UDim2.new(1, -16, 1, -16),
        Position = UDim2.new(0, 8, 0, 8),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        CanvasSize = UDim2.new(0, 0, 0, 0),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        ScrollingDirection = Enum.ScrollingDirection.Y,
        ScrollBarThickness = 6,
        ScrollBarImageColor3 = Theme.Accent,
        ScrollBarImageTransparency = 0.2,
        ScrollingEnabled = true,
        ElasticBehavior = Enum.ElasticBehavior.WhenScrollable,
        Visible = false,
    }, Content)
    local layout = new("UIListLayout", {
        Padding = UDim.new(0, 6),
        SortOrder = Enum.SortOrder.LayoutOrder,
    }, scroll)
    new("UIPadding", {
        PaddingBottom = UDim.new(0, 8),
        PaddingRight = UDim.new(0, 4),
    }, scroll)

    layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        scroll.CanvasSize = UDim2.new(0, 0, 0, layout.AbsoluteContentSize.Y + 8)
    end)

    scroll.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseWheel then
            local newPos = scroll.CanvasPosition.Y - input.Position.Z * 40
            scroll.CanvasPosition = Vector2.new(0, math.clamp(newPos, 0, math.max(0, layout.AbsoluteContentSize.Y - scroll.AbsoluteSize.Y + 8)))
        end
    end)
    scroll.MouseEnter:Connect(function()
        scroll.Active = true
    end)

    Tabs[name] = scroll
    return scroll
end

-- ============================================================
-- UI COMPONENTS
-- ============================================================
local function addSection(parent, title)
    local sec = new("Frame", {
        Size = UDim2.new(1, -8, 0, 24),
        BackgroundTransparency = 1,
    }, parent)
    new("TextLabel", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Text = title:upper(),
        TextColor3 = Theme.AccentLight,
        Font = FontUIbold,
        TextSize = 11,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, sec)
    return sec
end

local function addToggle(parent, text, default, callback)
    local frame = new("Frame", {
        Size = UDim2.new(1, -8, 0, 30),
        BackgroundColor3 = Theme.PanelAlt,
        BorderSizePixel = 0,
    }, parent)
    corner(frame, 6)

    new("TextLabel", {
        Size = UDim2.new(1, -60, 1, 0),
        Position = UDim2.new(0, 10, 0, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = FontUI,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, frame)

    local toggle = new("Frame", {
        Size = UDim2.new(0, 36, 0, 18),
        Position = UDim2.new(1, -46, 0.5, -9),
        BackgroundColor3 = default and Theme.Accent or Theme.Border,
        BorderSizePixel = 0,
    }, frame)
    corner(toggle, 9)
    local knob = new("Frame", {
        Size = UDim2.new(0, 14, 0, 14),
        Position = default and UDim2.new(1, -16, 0.5, -7) or UDim2.new(0, 2, 0.5, -7),
        BackgroundColor3 = Theme.Text,
        BorderSizePixel = 0,
    }, toggle)
    corner(knob, 7)

    local on = default
    local btnHit = new("TextButton", {
        Size = UDim2.new(1, 0, 1, 0),
        BackgroundTransparency = 1,
        Text = "",
    }, frame)
    btnHit.MouseButton1Click:Connect(function()
        on = not on
        TweenService:Create(toggle, TweenInfo.new(0.15), {
            BackgroundColor3 = on and Theme.Accent or Theme.Border,
        }):Play()
        TweenService:Create(knob, TweenInfo.new(0.15), {
            Position = on and UDim2.new(1, -16, 0.5, -7) or UDim2.new(0, 2, 0.5, -7),
        }):Play()
        if callback then callback(on) end
    end)
    return { set = function(v) on = v end, get = function() return on end }
end

local function addSlider(parent, text, min, max, default, callback)
    local frame = new("Frame", {
        Size = UDim2.new(1, -8, 0, 46),
        BackgroundColor3 = Theme.PanelAlt,
        BorderSizePixel = 0,
        ClipsDescendants = false,
    }, parent)
    corner(frame, 6)

    new("TextLabel", {
        Size = UDim2.new(1, -80, 0, 18),
        Position = UDim2.new(0, 10, 0, 6),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = FontUI,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, frame)

    local valLbl = new("TextLabel", {
        Size = UDim2.new(0, 70, 0, 18),
        Position = UDim2.new(1, -80, 0, 6),
        BackgroundTransparency = 1,
        Text = tostring(default),
        TextColor3 = Theme.AccentLight,
        Font = FontMono,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Right,
    }, frame)

    local barBg = new("Frame", {
        Size = UDim2.new(1, -20, 0, 6),
        Position = UDim2.new(0, 10, 0, 30),
        BackgroundColor3 = Theme.Border,
        BorderSizePixel = 0,
    }, frame)
    corner(barBg, 3)

    local fill = new("Frame", {
        Size = UDim2.new((default - min) / (max - min), 0, 1, 0),
        BackgroundColor3 = Theme.Accent,
        BorderSizePixel = 0,
    }, barBg)
    corner(fill, 3)

    local knob = new("Frame", {
        Size = UDim2.new(0, 14, 0, 14),
        Position = UDim2.new((default - min) / (max - min), -7, 0.5, -7),
        BackgroundColor3 = Theme.Text,
        BorderSizePixel = 0,
        ZIndex = 3,
    }, barBg)
    corner(knob, 7)
    stroke(knob, Theme.Accent, 1.5, 0.2)

    local hit = new("TextButton", {
        Size = UDim2.new(1, 20, 0, 28),
        Position = UDim2.new(0, -10, 0, 19),
        BackgroundTransparency = 1,
        Text = "",
        ZIndex = 5,
    }, frame)

    local dragging = false

    local function setFromX(x)
        local rel = (x - barBg.AbsolutePosition.X) / math.max(1, barBg.AbsoluteSize.X)
        rel = math.clamp(rel, 0, 1)
        local val = min + (max - min) * rel
        local step = (max - min) >= 100 and 1 or 0.01
        val = math.floor(val / step + 0.5) * step
        rel = (val - min) / (max - min)
        fill.Size = UDim2.new(rel, 0, 1, 0)
        knob.Position = UDim2.new(rel, -7, 0.5, -7)
        if step >= 1 then
            valLbl.Text = tostring(math.floor(val))
        else
            valLbl.Text = string.format("%.2f", val)
        end
        if callback then callback(val) end
    end

    hit.MouseButton1Down:Connect(function()
        dragging = true
        setFromX(UserInputService:GetMouseLocation().X)
    end)

    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch) then
            setFromX(input.Position.X)
        end
    end)

    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)

    hit.MouseEnter:Connect(function()
        TweenService:Create(knob, TweenInfo.new(0.1), { Size = UDim2.new(0, 16, 0, 16) }):Play()
        TweenService:Create(knob, TweenInfo.new(0.1), { Position = UDim2.new(knob.Position.X.Scale, -8, 0.5, -8) }):Play()
    end)
    hit.MouseLeave:Connect(function()
        if not dragging then
            TweenService:Create(knob, TweenInfo.new(0.1), { Size = UDim2.new(0, 14, 0, 14) }):Play()
            TweenService:Create(knob, TweenInfo.new(0.1), { Position = UDim2.new(knob.Position.X.Scale, -7, 0.5, -7) }):Play()
        end
    end)

    return { set = function(v) setFromX(barBg.AbsolutePosition.X + barBg.AbsoluteSize.X * ((v-min)/(max-min))) end }
end

local function addDropdown(parent, text, options, default, callback)
    local frame = new("Frame", {
        Size = UDim2.new(1, -8, 0, 30),
        BackgroundColor3 = Theme.PanelAlt,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }, parent)
    corner(frame, 6)

    new("TextLabel", {
        Size = UDim2.new(1, -100, 0, 30),
        Position = UDim2.new(0, 10, 0, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = Theme.Text,
        Font = FontUI,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
    }, frame)

    local valLbl = new("TextLabel", {
        Size = UDim2.new(0, 90, 0, 30),
        Position = UDim2.new(1, -100, 0, 0),
        BackgroundTransparency = 1,
        Text = default .. "  ▾",
        TextColor3 = Theme.AccentLight,
        Font = FontUI,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Right,
    }, frame)

    local expanded = false
    local list = new("Frame", {
        Size = UDim2.new(1, 0, 0, 0),
        Position = UDim2.new(0, 0, 0, 30),
        BackgroundColor3 = Theme.PanelAlt,
        BorderSizePixel = 0,
        ClipsDescendants = true,
    }, frame)
    new("UIListLayout", { Padding = UDim.new(0, 2) }, list)

    for _, opt in ipairs(options) do
        local ob = new("TextButton", {
            Size = UDim2.new(1, -12, 0, 24),
            BackgroundColor3 = Theme.Panel,
            Text = "  " .. opt,
            TextColor3 = Theme.Text,
            Font = FontUI,
            TextSize = 11,
            TextXAlignment = Enum.TextXAlignment.Left,
            BorderSizePixel = 0,
        }, list)
        corner(ob, 4)
        
