-- SCREEN GUI SERVER-SIDE (SEM REMOTE EVENT)
-- Créditos: Power Hub • Aura Hub • Star X Hub
-- Canal: https://youtube.com/@theomexendoemtudo

local Players = game:GetService("Players")

local function criarGUI(player)
    local gui = Instance.new("ScreenGui")
    gui.Name = "AdminVisual"
    gui.ResetOnSpawn = false
    gui.Parent = player:WaitForChild("PlayerGui")

    local frame = Instance.new("Frame", gui)
    frame.Size = UDim2.new(0, 320, 0, 420)
    frame.Position = UDim2.new(0, 40, 0, 80)
    frame.BackgroundColor3 = Color3.fromRGB(25,25,25)
    frame.BorderSizePixel = 0

    local title = Instance.new("TextLabel", frame)
    title.Size = UDim2.new(1,0,0,35)
    title.BackgroundTransparency = 1
    title.Text = "ADMIN FREE (VISUAL)"
    title.TextColor3 = Color3.new(1,1,1)
    title.Font = Enum.Font.SourceSansBold
    title.TextScaled = true

    local scroll = Instance.new("ScrollingFrame", frame)
    scroll.Position = UDim2.new(0,5,0,40)
    scroll.Size = UDim2.new(1,-10,1,-90)
    scroll.CanvasSize = UDim2.new(0,0,0,0)
    scroll.ScrollBarImageTransparency = 0
    scroll.BackgroundTransparency = 1

    local layout = Instance.new("UIListLayout", scroll)
    layout.Padding = UDim.new(0,5)

    for _,plr in pairs(Players:GetPlayers()) do
        local holder = Instance.new("Frame", scroll)
        holder.Size = UDim2.new(1,0,0,40)
        holder.BackgroundTransparency = 1

        local name = Instance.new("TextLabel", holder)
        name.Size = UDim2.new(0.5,0,1,0)
        name.BackgroundTransparency = 1
        name.Text = plr.Name
        name.TextColor3 = Color3.new(1,1,1)
        name.Font = Enum.Font.SourceSans
        name.TextScaled = true

        local kill = Instance.new("TextButton", holder)
        kill.Size = UDim2.new(0.25,0,1,0)
        kill.Position = UDim2.new(0.5,0,0,0)
        kill.Text = "Kill"
        kill.BackgroundColor3 = Color3.fromRGB(90,0,0)
        kill.TextColor3 = Color3.new(1,1,1)
        kill.Font = Enum.Font.SourceSansBold
        kill.TextScaled = true

        local kick = Instance.new("TextButton", holder)
        kick.Size = UDim2.new(0.25,0,1,0)
        kick.Position = UDim2.new(0.75,0,0,0)
        kick.Text = "Kick"
        kick.BackgroundColor3 = Color3.fromRGB(60,0,0)
        kick.TextColor3 = Color3.new(1,1,1)
        kick.Font = Enum.Font.SourceSansBold
        kick.TextScaled = true
    end

    task.wait()
    scroll.CanvasSize = UDim2.new(0,0,0,layout.AbsoluteContentSize.Y + 10)

    local copy = Instance.new("TextLabel", frame)
    copy.Size = UDim2.new(1,0,0,40)
    copy.Position = UDim2.new(0,0,1,-40)
    copy.BackgroundTransparency = 1
    copy.Text = "youtube.com/@theomexendoemtudo"
    copy.TextColor3 = Color3.new(1,1,1)
    copy.Font = Enum.Font.SourceSans
    copy.TextScaled = true
end

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Wait()
    criarGUI(player)
end)
