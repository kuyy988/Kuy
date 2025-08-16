--[[ 
🔥 โฟวิลเอง V2 — All-in-One (UI แดง + Lock Head + ESP + Speed/Jump Sliders + Base System)
รองรับ Delta / Arceus X / Mobile & PC
]]

-- สร้าง ScreenGui
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 250, 0, 330)
Frame.Position = UDim2.new(0.35, 0, 0.25, 0)
Frame.BackgroundColor3 = Color3.fromRGB(50, 0, 0)
Frame.Active = true
Frame.Draggable = true
Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 16)

-- Title
local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "🔥 โฟวิลเอง V2"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.TextColor3 = Color3.fromRGB(255, 80, 80)
Title.BackgroundColor3 = Color3.fromRGB(30, 0, 0)
Instance.new("UICorner", Title).CornerRadius = UDim.new(0, 12)

-- Body
local Body = Instance.new("Frame", Frame)
Body.Size = UDim2.new(1, 0, 1, -40)
Body.Position = UDim2.new(0, 0, 0, 40)
Body.BackgroundTransparency = 1
local Layout = Instance.new("UIListLayout", Body)
Layout.Padding = UDim.new(0, 6)

-- ฟังก์ชันสร้าง Toggle
local function makeToggle(name, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.9, 0, 0, 35)
    btn.Position = UDim2.new(0.05, 0, 0, 0)
    btn.Text = name.." ❌"
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    btn.TextColor3 = Color3.fromRGB(255,255,255)
    btn.BackgroundColor3 = Color3.fromRGB(80,0,0)
    btn.Parent = Body
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,12)
    local st = Instance.new("UIStroke", btn)
    st.Color = Color3.fromRGB(255,40,40)
    st.Thickness = 1

    local state = false
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.Text = name.." "..(state and "✅" or "❌")
        callback(state)
    end)
end

-- ฟังก์ชันสร้าง Slider
local function makeSlider(name, min, max, default, callback)
    local FrameS = Instance.new("Frame", Body)
    FrameS.Size = UDim2.new(0.9, 0, 0, 40)
    FrameS.Position = UDim2.new(0.05, 0, 0, 0)
    FrameS.BackgroundColor3 = Color3.fromRGB(80,0,0)
    Instance.new("UICorner", FrameS).CornerRadius = UDim.new(0,12)
    local st = Instance.new("UIStroke", FrameS)
    st.Color = Color3.fromRGB(255,40,40)

    local label = Instance.new("TextLabel", FrameS)
    label.Size = UDim2.new(1,0,0.5,0)
    label.Text = name..": "..default
    label.TextColor3 = Color3.fromRGB(255,255,255)
    label.Font = Enum.Font.GothamBold
    label.TextSize = 13
    label.BackgroundTransparency = 1

    local slider = Instance.new("TextButton", FrameS)
    slider.Size = UDim2.new(1,0,0.5,0)
    slider.Position = UDim2.new(0,0,0.5,0)
    slider.Text = "ปรับค่า"
    slider.BackgroundColor3 = Color3.fromRGB(120,0,0)
    Instance.new("UICorner", slider).CornerRadius = UDim.new(0,10)

    local value = default
    slider.MouseButton1Click:Connect(function()
        value = value + 5
        if value > max then value = min end
        label.Text = name..": "..value
        callback(value)
    end)
end

-- ฟังก์ชันปุ่มกดครั้งเดียว (Base System)
local function makeButton(name, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0.9, 0, 0, 38)
    btn.Position = UDim2.new(0.05, 0, 0, 0)
    btn.Text = name
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 14
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.BackgroundColor3 = Color3.fromRGB(100, 0, 0)
    btn.Parent = Body
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 12)
    local st = Instance.new("UIStroke", btn)
    st.Color = Color3.fromRGB(255, 40, 40)
    st.Thickness = 1

    btn.MouseButton1Click:Connect(function()
        if callback then
            task.spawn(callback)
        end
    end)
end

-- ====== ฟีเจอร์หลัก ======
local Players = game:GetService("Players")
local lp = Players.LocalPlayer
local camera = workspace.CurrentCamera
local basePos = nil

makeToggle("ล็อกหัว", function(state) _G.Aimlock = state end)
makeToggle("ESP", function(state) _G.ESP = state end)
makeSlider("WalkSpeed", 16, 100, 16, function(v) lp.Character.Humanoid.WalkSpeed = v end)
makeSlider("JumpPower", 50, 200, 50, function(v) lp.Character.Humanoid.JumpPower = v end)

makeButton("📍 Save Base", function() 
    if lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
        basePos = lp.Character.HumanoidRootPart.CFrame
    end
end)

makeButton("🚀 Teleport Base", function()
    if basePos and lp.Character and lp.Character:FindFirstChild("HumanoidRootPart") then
        lp.Character.HumanoidRootPart.CFrame = basePos
    end
end)

-- Toggle UI (RightAlt)
local UIS = game:GetService("UserInputService")
UIS.InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.RightAlt then
        Frame.Visible = not Frame.Visible
    end
end)
