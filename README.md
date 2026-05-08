local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local flying = false
local noclip = false 
local combatActive = false
local speed = 100 

-- Variáveis do Combate
local AlvoTRAVADO = nil
local Angulo = 0
local Tempo = 0
local TempoSoco = 0
local RAIO = 3.3
local VELOCIDADE_GIRO = 35
local SUAVIDADE = 0.12
local DISTANCIA_MAX = 22
local ALTURA_PULO = 3.4
local VELOCIDADE_PULO = 2.2
local VELOCIDADE_SOCO = 0.25

-- GUI PRINCIPAL
local gui = Instance.new("ScreenGui")
gui.Name = "FlyHeroV18_Fixed"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

-- BOTÃO DO MENU
local menuButton = Instance.new("ImageButton")
menuButton.Size = UDim2.new(0, 45, 0, 45)
menuButton.Position = UDim2.new(0, 50, 0, 200)
menuButton.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
menuButton.Image = "rbxassetid://7072718381" 
menuButton.Parent = gui

local menuCorner = Instance.new("UICorner")
menuCorner.CornerRadius = UDim.new(1, 0)
menuCorner.Parent = menuButton

-- PAINEL
local panel = Instance.new("Frame")
panel.Size = UDim2.new(0, 130, 0, 240) 
panel.Position = UDim2.new(0, 100, 0, 200)
panel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
panel.BackgroundTransparency = 0.2
panel.Visible = false 
panel.Parent = gui

Instance.new("UICorner", panel)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 25)
title.Text = "FLY & CLIP V18"
title.TextColor3 = Color3.new(1, 1, 1)
title.BackgroundTransparency = 1
title.Font = Enum.Font.SourceSansBold
title.TextSize = 12
title.Parent = panel

-- Função p/ criar botões
local function createBtn(text, pos, color)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 110, 0, 30)
    btn.Position = pos
    btn.BackgroundColor3 = color
    btn.Text = text
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.Font = Enum.Font.SourceSansBold
    btn.Parent = panel
    Instance.new("UICorner", btn)
    return btn
end

local flyToggle = createBtn("FLY: OFF", UDim2.new(0.5, -55, 0, 30), Color3.fromRGB(150, 0, 0))
local noclipToggle = createBtn("CLIP: OFF", UDim2.new(0.5, -55, 0, 65), Color3.fromRGB(150, 0, 0))
local combatToggle = createBtn("AUTO COMBAT", UDim2.new(0.5, -55, 0, 100), Color3.fromRGB(50, 50, 50))

-- VELOCIDADE
local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(1, 0, 0, 20)
speedLabel.Position = UDim2.new(0, 0, 0, 135)
speedLabel.Text = "V: " .. speed
speedLabel.TextColor3 = Color3.new(1, 1, 1)
speedLabel.BackgroundTransparency = 1
speedLabel.Parent = panel

local btnMinus = createBtn("-", UDim2.new(0.2, -15, 0, 155), Color3.fromRGB(40, 40, 40))
btnMinus.Size = UDim2.new(0, 40, 0, 30)
local btnPlus = createBtn("+", UDim2.new(0.8, -25, 0, 155), Color3.fromRGB(40, 40, 40))
btnPlus.Size = UDim2.new(0, 40, 0, 30)

-- ARRASTAR (DRAG)
local dragging, dStart, sPos, moved
menuButton.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true; dStart = i.Position; sPos = menuButton.Position; moved = false
    end
end)
UserInputService.InputChanged:Connect(function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseMovement) then
        local delta = i.Position - dStart
        if delta.Magnitude > 5 then
            moved = true
            menuButton.Position = UDim2.new(sPos.X.Scale, sPos.X.Offset + delta.X, sPos.Y.Scale, sPos.Y.Offset + delta.Y)
            panel.Position = UDim2.new(sPos.X.Scale, sPos.X.Offset + delta.X + 55, sPos.Y.Scale, sPos.Y.Offset + delta.Y)
        end
    end
end)
UserInputService.InputEnded:Connect(function() dragging = false end)
menuButton.Activated:Connect(function() if not moved then panel.Visible = not panel.Visible end end)

-- CONTROLES
noclipToggle.Activated:Connect(function()
    noclip = not noclip
    noclipToggle.Text = noclip and "CLIP: ON" or "CLIP: OFF"
    noclipToggle.BackgroundColor3 = noclip and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)
end)

local bv = Instance.new("BodyVelocity")
flyToggle.Activated:Connect(function()
    flying = not flying
    flyToggle.Text = flying and "FLY: ON" or "FLY: OFF"
    flyToggle.BackgroundColor3 = flying and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)
    if not flying then
        bv.MaxForce = Vector3.zero
        bv.Parent = nil
        if character:FindFirstChildOfClass("Humanoid") then
            character.Humanoid.AutoRotate = true
            character.Humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
    end
end)

combatToggle.Activated:Connect(function()
    combatActive = not combatActive
    combatToggle.BackgroundColor3 = combatActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(50, 50, 50)
    if not combatActive then AlvoTRAVADO = nil end
end)

btnPlus.Activated:Connect(function() speed = math.min(speed + 25, 1000); speedLabel.Text = "V: "..speed end)
btnMinus.Activated:Connect(function() speed = math.max(speed - 25, 25); speedLabel.Text = "V: "..speed end)

-- LOOP
RunService.RenderStepped:Connect(function(Delta)
    character = player.Character
    if not character then return end
    local root = character:FindFirstChild("HumanoidRootPart")
    local hum = character:FindFirstChildOfClass("Humanoid")
    if not root or not hum then return end

    -- Noclip (Atravessa o chão e paredes)
    if noclip then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end

    -- Voo (Lógica Original Restaurada)
    if flying then
        bv.Parent = root
        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        hum:ChangeState(Enum.HumanoidStateType.Physics)
        local cam = workspace.CurrentCamera
        
        root.CFrame = CFrame.new(root.Position, root.Position + cam.CFrame.LookVector)
        
        if hum.MoveDirection.Magnitude > 0 then
            local camCF = cam.CFrame
            local moveDir = hum.MoveDirection
            local flatLook = Vector3.new(camCF.LookVector.X, 0, camCF.LookVector.Z).Unit
            local flatRight = Vector3.new(camCF.RightVector.X, 0, camCF.RightVector.Z).Unit
            local forwardAmount = moveDir:Dot(flatLook)
            local rightAmount = moveDir:Dot(flatRight)
            local direction = (camCF.LookVector * forwardAmount) + (camCF.RightVector * rightAmount)
            
            bv.Velocity = direction.Unit * speed
        else
            bv.Velocity = Vector3.zero
        end
        root.RotVelocity = Vector3.zero
    end

    -- Combate
    if combatActive then
        if not AlvoTRAVADO or not AlvoTRAVADO.Character or AlvoTRAVADO.Character.Humanoid.Health <= 0 then
            local mDist = DISTANCIA_MAX
            for _, J in pairs(Players:GetPlayers()) do
                if J ~= player and J.Character and J.Character:FindFirstChild("HumanoidRootPart") then
                    local d = (J.Character.HumanoidRootPart.Position - root.Position).Magnitude
                    if d < mDist then mDist = d; AlvoTRAVADO = J end
                end
            end
        end

        if AlvoTRAVADO and AlvoTRAVADO.Character:FindFirstChild("HumanoidRootPart") then
            local tRoot = AlvoTRAVADO.Character.HumanoidRootPart
            Angulo += math.rad(VELOCIDADE_GIRO * Delta)
            Tempo += Delta
            TempoSoco += Delta
            local hPulo = math.sin(Tempo * VELOCIDADE_PULO * math.pi) * ALTURA_PULO
            local nPos = Vector3.new(tRoot.Position.X + math.cos(Angulo) * RAIO, tRoot.Position.Y + hPulo, tRoot.Position.Z + math.sin(Angulo) * RAIO)
            root.CFrame = root.CFrame:Lerp(CFrame.new(nPos, tRoot.Position), SUAVIDADE)
            if math.sin(Tempo * VELOCIDADE_PULO * math.pi) > 0.3 then hum.Jump = true end
            if TempoSoco >= VELOCIDADE_SOCO then
                TempoSoco = 0
                pcall(function() fireclickdetector(tRoot.Position + tRoot.CFrame.LookVector * 2) end)
            end
        end
    end
end)
