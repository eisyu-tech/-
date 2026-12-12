local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- 既存のUIがあれば削除
local oldGui = playerGui:FindFirstChild("KeystrokesUI")
if oldGui then oldGui:Destroy() end

-- 設定
local COLOR_IDLE = Color3.fromRGB(28, 28, 34)
local COLOR_ACTIVE = Color3.fromRGB(0, 170, 255)
local COLOR_BODY = Color3.fromRGB(20, 20, 25)
local TRANS_IDLE = 0.25
local TRANS_ACTIVE = 0.05

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "KeystrokesUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.Parent = playerGui

-- 全体コンテナ（左下配置）
local mainContainer = Instance.new("Frame")
mainContainer.Name = "MainContainer"
mainContainer.Size = UDim2.new(0, 420, 0, 225)
mainContainer.Position = UDim2.new(0, 20, 1, -20)
mainContainer.AnchorPoint = Vector2.new(0, 1)
mainContainer.BackgroundTransparency = 1
mainContainer.Parent = screenGui

-- キーボードエリア
local kbFrame = Instance.new("Frame")
kbFrame.Name = "Keyboard"
kbFrame.Size = UDim2.new(0, 315, 0, 225)
kbFrame.Position = UDim2.new(0, 0, 0, 0)
kbFrame.BackgroundTransparency = 1
kbFrame.Parent = mainContainer

-- キー生成関数
local function createKey(parent, name, text, x, y, w, h, textSize, radius)
	local frame = Instance.new("Frame")
	frame.Name = name
	frame.Position = UDim2.new(0, x, 0, y)
	frame.Size = UDim2.new(0, w, 0, h)
	frame.BackgroundColor3 = COLOR_IDLE
	frame.BackgroundTransparency = TRANS_IDLE
	frame.BorderSizePixel = 0
	frame.Parent = parent

	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, radius or 5)
	corner.Parent = frame

	local stroke = Instance.new("UIStroke")
	stroke.Color = Color3.fromRGB(255, 255, 255)
	stroke.Transparency = 0.82
	stroke.Thickness = 1
	stroke.Parent = frame

	local label = Instance.new("TextLabel")
	label.Size = UDim2.new(1, 0, 1, 0)
	label.BackgroundTransparency = 1
	label.Text = text
	label.TextColor3 = Color3.fromRGB(255, 255, 255)
	label.Font = Enum.Font.GothamBold
	label.TextSize = textSize or 12
	label.Parent = frame

	return frame
end

local keyMap = {}
local U = 34 -- 1キーの基本幅
local G = 4  -- キー同士の隙間
local H = 33 -- 1段の高さ

-- Row 0 (Y = 0): ESC, F1〜F4
local y0 = 0
keyMap[Enum.KeyCode.Escape] = createKey(kbFrame, "ESC", "ESC", 0, y0, 42, 26, 10)
keyMap[Enum.KeyCode.F1] = createKey(kbFrame, "F1", "F1", 56, y0, 32, 26, 10)
keyMap[Enum.KeyCode.F2] = createKey(kbFrame, "F2", "F2", 92, y0, 32, 26, 10)
keyMap[Enum.KeyCode.F3] = createKey(kbFrame, "F3", "F3", 128, y0, 32, 26, 10)
keyMap[Enum.KeyCode.F4] = createKey(kbFrame, "F4", "F4", 164, y0, 32, 26, 10)

-- Row 1 (Y = 34): `, 1, 2, 3, 4, 5, 6
local y1 = 34
local r1Keys = {
	{Enum.KeyCode.Backquote, "`", 28},
	{Enum.KeyCode.One, "1", U},
	{Enum.KeyCode.Two, "2", U},
	{Enum.KeyCode.Three, "3", U},
	{Enum.KeyCode.Four, "4", U},
	{Enum.KeyCode.Five, "5", U},
	{Enum.KeyCode.Six, "6", U},
}
local curX = 0
for _, info in ipairs(r1Keys) do
	keyMap[info[1]] = createKey(kbFrame, info[2], info[2], curX, y1, info[3], H, 12)
	curX = curX + info[3] + G
end

-- Row 2 (Y = 71): TAB, Q, W, E, R, T
local y2 = y1 + H + G
local r2Keys = {
	{Enum.KeyCode.Tab, "TAB", 46},
	{Enum.KeyCode.Q, "Q", U},
	{Enum.KeyCode.W, "W", U},
	{Enum.KeyCode.E, "E", U},
	{Enum.KeyCode.R, "R", U},
	{Enum.KeyCode.T, "T", U},
}
curX = 0
for _, info in ipairs(r2Keys) do
	keyMap[info[1]] = createKey(kbFrame, info[2], info[2], curX, y2, info[3], H, info[3] > U and 10 or 13)
	curX = curX + info[3] + G
end

-- Row 3 (Y = 108): CAPS, A, S, D, F, G
local y3 = y2 + H + G
local r3Keys = {
	{Enum.KeyCode.CapsLock, "CAPS", 56},
	{Enum.KeyCode.A, "A", U},
	{Enum.KeyCode.S, "S", U},
	{Enum.KeyCode.D, "D", U},
	{Enum.KeyCode.F, "F", U},
	{Enum.KeyCode.G, "G", U},
}
curX = 0
for _, info in ipairs(r3Keys) do
	keyMap[info[1]] = createKey(kbFrame, info[2], info[2], curX, y3, info[3], H, info[3] > U and 10 or 13)
	curX = curX + info[3] + G
end

-- Row 4 (Y = 145): SHIFT, Z, X, C, V, B
local y4 = y3 + H + G
local r4Keys = {
	{Enum.KeyCode.LeftShift, "SHIFT", 72},
	{Enum.KeyCode.Z, "Z", U},
	{Enum.KeyCode.X, "X", U},
	{Enum.KeyCode.C, "C", U},
	{Enum.KeyCode.V, "V", U},
	{Enum.KeyCode.B, "B", U},
}
curX = 0
for _, info in ipairs(r4Keys) do
	keyMap[info[1]] = createKey(kbFrame, info[2], info[2], curX, y4, info[3], H, info[3] > U and 10 or 13)
	curX = curX + info[3] + G
end

-- Row 5 (Y = 182): CTRL, WIN, ALT, SPACE
local y5 = y4 + H + G
keyMap[Enum.KeyCode.LeftControl] = createKey(kbFrame, "CTRL", "CTRL", 0, y5, 46, H, 10)
keyMap[Enum.KeyCode.LeftSuper] = createKey(kbFrame, "WIN", "WIN", 50, y5, 38, H, 10)
keyMap[Enum.KeyCode.LeftAlt] = createKey(kbFrame, "ALT", "ALT", 92, y5, 42, H, 10)
keyMap[Enum.KeyCode.Space] = createKey(kbFrame, "SPACE", "SPACE", 138, y5, 130, H, 11)

----------------------------------------------------------------
-- マウスエリア（一体型・流線形カプセルシルエット）
----------------------------------------------------------------
local MOUSE_W = 88
local MOUSE_H = 152

-- 外枠のマウスシェル（丸みを帯びた縦長カプセル形状 + 外周ストローク）
local mouseShell = Instance.new("Frame")
mouseShell.Name = "Mouse"
mouseShell.Size = UDim2.new(0, MOUSE_W, 0, MOUSE_H)
mouseShell.Position = UDim2.new(0, 322, 0, 63)
mouseShell.BackgroundColor3 = COLOR_BODY
mouseShell.BackgroundTransparency = TRANS_IDLE
mouseShell.BorderSizePixel = 0
mouseShell.ClipsDescendants = true
mouseShell.Parent = mainContainer

local shellCorner = Instance.new("UICorner")
shellCorner.CornerRadius = UDim.new(0, 42)
shellCorner.Parent = mouseShell

local shellStroke = Instance.new("UIStroke")
shellStroke.Color = Color3.fromRGB(255, 255, 255)
shellStroke.Transparency = 0.78
shellStroke.Thickness = 1.5
shellStroke.Parent = mouseShell

-- クリック部とパーム部の境界ライン（横線）
local hDivider = Instance.new("Frame")
hDivider.Name = "HorizontalDivider"
hDivider.Size = UDim2.new(1, 0, 0, 2)
hDivider.Position = UDim2.new(0, 0, 0, 64)
hDivider.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
hDivider.BackgroundTransparency = 0.85
hDivider.BorderSizePixel = 0
hDivider.ZIndex = 3
hDivider.Parent = mouseShell

-- 左右クリックの境界ライン（縦線）
local vDivider = Instance.new("Frame")
vDivider.Name = "VerticalDivider"
vDivider.Size = UDim2.new(0, 2, 0, 64)
vDivider.Position = UDim2.new(0.5, -1, 0, 0)
vDivider.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
vDivider.BackgroundTransparency = 0.85
vDivider.BorderSizePixel = 0
vDivider.ZIndex = 3
vDivider.Parent = mouseShell

-- 左クリック（シェル内側でクリップされるため上部左カーブにぴったり沿う）
local lmbKey = Instance.new("Frame")
lmbKey.Name = "LMB"
lmbKey.Size = UDim2.new(0.5, -1, 0, 64)
lmbKey.Position = UDim2.new(0, 0, 0, 0)
lmbKey.BackgroundColor3 = COLOR_IDLE
lmbKey.BackgroundTransparency = TRANS_IDLE
lmbKey.BorderSizePixel = 0
lmbKey.ZIndex = 2
lmbKey.Parent = mouseShell

local lmbLabel = Instance.new("TextLabel")
lmbLabel.Size = UDim2.new(1, -6, 1, 8)
lmbLabel.Position = UDim2.new(0, 0, 0, 4)
lmbLabel.BackgroundTransparency = 1
lmbLabel.Text = "LMB"
lmbLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
lmbLabel.Font = Enum.Font.GothamBold
lmbLabel.TextSize = 10
lmbLabel.ZIndex = 3
lmbLabel.Parent = lmbKey

-- 右クリック（シェル内側でクリップされるため上部右カーブにぴったり沿う）
local rmbKey = Instance.new("Frame")
rmbKey.Name = "RMB"
rmbKey.Size = UDim2.new(0.5, -1, 0, 64)
rmbKey.Position = UDim2.new(0.5, 1, 0, 0)
rmbKey.BackgroundColor3 = COLOR_IDLE
rmbKey.BackgroundTransparency = TRANS_IDLE
rmbKey.BorderSizePixel = 0
rmbKey.ZIndex = 2
rmbKey.Parent = mouseShell

local rmbLabel = Instance.new("TextLabel")
rmbLabel.Size = UDim2.new(1, -6, 1, 8)
rmbLabel.Position = UDim2.new(0, 6, 0, 4)
rmbLabel.BackgroundTransparency = 1
rmbLabel.Text = "RMB"
rmbLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
rmbLabel.Font = Enum.Font.GothamBold
rmbLabel.TextSize = 10
rmbLabel.ZIndex = 3
rmbLabel.Parent = rmbKey

-- ホイール（中央の縦長ピル型）
local wheelKey = Instance.new("Frame")
wheelKey.Name = "Wheel"
wheelKey.Size = UDim2.new(0, 14, 0, 34)
wheelKey.Position = UDim2.new(0.5, -7, 0, 16)
wheelKey.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
wheelKey.BackgroundTransparency = 0.05
wheelKey.BorderSizePixel = 0
wheelKey.ZIndex = 4
wheelKey.Parent = mouseShell

local wheelCorner = Instance.new("UICorner")
wheelCorner.CornerRadius = UDim.new(1, 0)
wheelCorner.Parent = wheelKey

local wheelStroke = Instance.new("UIStroke")
wheelStroke.Color = Color3.fromRGB(255, 255, 255)
wheelStroke.Transparency = 0.65
wheelStroke.Thickness = 1.2
wheelStroke.Parent = wheelKey

local wheelLabel = Instance.new("TextLabel")
wheelLabel.Size = UDim2.new(1, 0, 1, 0)
wheelLabel.BackgroundTransparency = 1
wheelLabel.Text = "•"
wheelLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
wheelLabel.Font = Enum.Font.GothamBold
wheelLabel.TextSize = 11
wheelLabel.ZIndex = 5
wheelLabel.Parent = wheelKey

local mouseMap = {
	[Enum.UserInputType.MouseButton1] = lmbKey,
	[Enum.UserInputType.MouseButton2] = rmbKey,
	[Enum.UserInputType.MouseButton3] = wheelKey,
}

-- 点灯・消灯処理（即時反映・ゼロ遅延）
local function setHighlight(frame, isActive)
	if not frame then return end
	if isActive then
		frame.BackgroundColor3 = COLOR_ACTIVE
		frame.BackgroundTransparency = TRANS_ACTIVE
	else
		if frame == wheelKey then
			frame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
			frame.BackgroundTransparency = 0.05
		else
			frame.BackgroundColor3 = COLOR_IDLE
			frame.BackgroundTransparency = TRANS_IDLE
		end
	end
end

-- 入力開始
UserInputService.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Keyboard then
		setHighlight(keyMap[input.KeyCode], true)
	else
		setHighlight(mouseMap[input.UserInputType], true)
	end
end)

-- 入力終了
UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Keyboard then
		setHighlight(keyMap[input.KeyCode], false)
	else
		setHighlight(mouseMap[input.UserInputType], false)
	end
end)

-- ホイールスクロール検知
local wheelResetThread = nil
UserInputService.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseWheel then
		if input.Position.Z > 0 then
			wheelLabel.Text = "▲"
		elseif input.Position.Z < 0 then
			wheelLabel.Text = "▼"
		end

		setHighlight(wheelKey, true)

		if wheelResetThread then
			task.cancel(wheelResetThread)
		end
		wheelResetThread = task.delay(0.12, function()
			setHighlight(wheelKey, false)
			wheelLabel.Text = "•"
		end)
	end
end)
