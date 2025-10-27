local BlekLib = loadstring(game:HttpGet("https://raw.githubusercontent.com/laderite/bleklib/main/library.lua"))()

local win = BlekLib:Create({
    Name = "Counter Blox Premium",
    StartupSound = {
        Toggle = false,
        SoundID = "rbxassetid://6958727243",
        TimePosition = 1
    }
})

-- Services
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")

local player = Players.LocalPlayer
local mouse = player:GetMouse()
local camera = Workspace.CurrentCamera

-- Variáveis globais
local connections = {}
local espObjects = {}
local chamsObjects = {}
local fovCircle

-- Configurações
local settings = {
    aimbot = {
        enabled = false,
        fov = 80,
        smoothness = 0.2,
        teamCheck = true,
        targetPart = "Head",
        triggerKey = "Q",
        fovCircle = true,
        silentAim = false
    },
    
    esp = {
        enabled = false,
        teamCheck = true,
        boxes = true,
        tracers = true,
        names = true,
        distance = true,
        health = true,
        boxColor = {255, 0, 0},
        tracerColor = {255, 255, 255}
    },
    
    chams = {
        enabled = false,
        arms = true,
        weapons = true,
        color = {0, 255, 255},
        transparency = 0.5
    },
    
    movement = {
        bhop = false,
        speed = false,
        speedValue = 25
    },
    
    visual = {
        thirdPerson = false,
        fov = 70,
        spinbot = false,
        spinSpeed = 30,
        noclip = false
    }
}

-- Tabs
local maintab = win:Tab('Combat')
local visualtab = win:Tab('Visual')
local movementtab = win:Tab('Movement')
local misctab = win:Tab('Misc')
local uitab = win:Tab('UI')

-- ========== SISTEMA AIMBOT ==========
local function getClosestTarget()
    if not player.Character then return nil end
    
    local closestTarget = nil
    local closestDistance = settings.aimbot.fov
    
    for _, otherPlayer in pairs(Players:GetPlayers()) do
        if otherPlayer == player then continue end
        if not otherPlayer.Character then continue end
        
        -- Team Check
        if settings.aimbot.teamCheck then
            local myTeam = player.Team
            local theirTeam = otherPlayer.Team
            if myTeam and theirTeam and myTeam == theirTeam then continue end
        end
        
        local humanoid = otherPlayer.Character:FindFirstChild("Humanoid")
        local targetPart = otherPlayer.Character:FindFirstChild(settings.aimbot.targetPart)
        
        if not humanoid or not targetPart or humanoid.Health <= 0 then continue end
        
        local screenPoint, onScreen = camera:WorldToViewportPoint(targetPart.Position)
        
        if onScreen then
            local mousePos = Vector2.new(mouse.X, mouse.Y)
            local targetPos = Vector2.new(screenPoint.X, screenPoint.Y)
            local distance = (targetPos - mousePos).Magnitude
            
            if distance < closestDistance then
                closestDistance = distance
                closestTarget = otherPlayer
            end
        end
    end
    
    return closestTarget
end

local function aimAtTarget()
    if not settings.aimbot.enabled then return end
    if not UserInputService:IsKeyDown(Enum.KeyCode[settings.aimbot.triggerKey]) then return end
    
    local target = getClosestTarget()
    if not target or not target.Character then return end
    
    local targetPart = target.Character:FindFirstChild(settings.aimbot.targetPart)
    local root = player.Character:FindFirstChild("HumanoidRootPart")
    
    if targetPart and root then
        local targetPos = camera:WorldToViewportPoint(targetPart.Position)
        local mousePos = Vector2.new(mouse.X, mouse.Y)
        
        local delta = Vector2.new(targetPos.X - mousePos.X, targetPos.Y - mousePos.Y)
        local smoothedDelta = delta * settings.aimbot.smoothness
        
        if not settings.aimbot.silentAim then
            mousemoverel(smoothedDelta.X, smoothedDelta.Y)
        else
            -- Silent Aim (mais discreto)
            local camCFrame = camera.CFrame
            local direction = (targetPart.Position - camCFrame.Position).Unit
            camera.CFrame = CFrame.lookAt(camCFrame.Position, camCFrame.Position + direction)
        end
    end
end

-- ========== SISTEMA ESP ==========
local function updateESP()
    if not settings.esp.enabled then 
        for _, drawing in pairs(espObjects) do
            for _, obj in pairs(drawing) do
                if obj then 
                    obj.Visible = false
                    obj:Remove()
                end
            end
        end
        espObjects = {}
        return 
    end
    
    for _, otherPlayer in pairs(Players:GetPlayers()) do
        if otherPlayer == player then continue end
        if not otherPlayer.Character then continue end
        
        local humanoid = otherPlayer.Character:FindFirstChild("Humanoid")
        local rootPart = otherPlayer.Character:FindFirstChild("HumanoidRootPart")
        local head = otherPlayer.Character:FindFirstChild("Head")
        
        if not humanoid or not rootPart or not head or humanoid.Health <= 0 then
            if espObjects[otherPlayer] then
                for _, obj in pairs(espObjects[otherPlayer]) do
                    if obj then 
                        obj.Visible = false
                        obj:Remove()
                    end
                end
                espObjects[otherPlayer] = nil
            end
            continue
        end
        
        -- Team Check
        if settings.esp.teamCheck then
            local myTeam = player.Team
            local theirTeam = otherPlayer.Team
            if myTeam and theirTeam and myTeam == theirTeam then
                if espObjects[otherPlayer] then
                    for _, obj in pairs(espObjects[otherPlayer]) do
                        if obj then obj.Visible = false end
                    end
                end
                continue
            end
        end
        
        if not espObjects[otherPlayer] then
            espObjects[otherPlayer] = {
                Box = Drawing.new("Square"),
                Tracer = Drawing.new("Line"),
                Name = Drawing.new("Text"),
                Distance = Drawing.new("Text")
            }
        end
        
        local esp = espObjects[otherPlayer]
        local position, onScreen = camera:WorldToViewportPoint(rootPart.Position)
        
        if not onScreen then
            for _, obj in pairs(esp) do
                if obj then obj.Visible = false end
            end
            continue
        end
        
        local boxColor = Color3.fromRGB(unpack(settings.esp.boxColor))
        local tracerColor = Color3.fromRGB(unpack(settings.esp.tracerColor))
        local boxSize = Vector2.new(2000 / position.Z, 3000 / position.Z)
        local boxPosition = Vector2.new(position.X - boxSize.X / 2, position.Y - boxSize.Y / 2)
        
        -- Box ESP
        if settings.esp.boxes and esp.Box then
            esp.Box.Visible = true
            esp.Box.Size = boxSize
            esp.Box.Position = boxPosition
            esp.Box.Color = boxColor
            esp.Box.Thickness = 2
            esp.Box.Filled = false
        elseif esp.Box then
            esp.Box.Visible = false
        end
        
        -- Tracers
        if settings.esp.tracers and esp.Tracer then
            esp.Tracer.Visible = true
            esp.Tracer.From = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y)
            esp.Tracer.To = Vector2.new(position.X, position.Y)
            esp.Tracer.Color = tracerColor
            esp.Tracer.Thickness = 1
        elseif esp.Tracer then
            esp.Tracer.Visible = false
        end
        
        -- Names
        if settings.esp.names and esp.Name then
            esp.Name.Visible = true
            esp.Name.Text = otherPlayer.Name
            esp.Name.Position = Vector2.new(position.X, boxPosition.Y - 15)
            esp.Name.Color = boxColor
            esp.Name.Size = 14
            esp.Name.Center = true
        elseif esp.Name then
            esp.Name.Visible = false
        end
        
        -- Distance
        if settings.esp.distance and esp.Distance and player.Character then
            local distance = (rootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude
            esp.Distance.Visible = true
            esp.Distance.Text = tostring(math.floor(distance)) .. "m"
            esp.Distance.Position = Vector2.new(position.X, boxPosition.Y + boxSize.Y + 2)
            esp.Distance.Color = boxColor
            esp.Distance.Size = 12
            esp.Distance.Center = true
        elseif esp.Distance then
            esp.Distance.Visible = false
        end
    end
end

-- ========== SISTEMA CHAMS ==========
local function updateChams()
    if not settings.chams.enabled then 
        for _, highlight in pairs(chamsObjects) do
            if highlight then highlight:Destroy() end
        end
        chamsObjects = {}
        return 
    end
    
    -- Chams nos próprios braços/armas
    if settings.chams.arms and player.Character then
        for _, part in pairs(player.Character:GetDescendants()) do
            if part:IsA("BasePart") and (part.Name:find("Arm") or part.Name:find("Hand")) then
                if not chamsObjects[part] then
                    local highlight = Instance.new("Highlight")
                    highlight.FillColor = Color3.fromRGB(unpack(settings.chams.color))
                    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                    highlight.FillTransparency = settings.chams.transparency
                    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                    highlight.Parent = part
                    chamsObjects[part] = highlight
                end
            end
        end
    end
    
    -- Chams nas armas
    if settings.chams.weapons then
        for _, tool in pairs(player:GetChildren()) do
            if tool:IsA("Tool") then
                for _, part in pairs(tool:GetDescendants()) do
                    if part:IsA("BasePart") then
                        if not chamsObjects[part] then
                            local highlight = Instance.new("Highlight")
                            highlight.FillColor = Color3.fromRGB(unpack(settings.chams.color))
                            highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                            highlight.FillTransparency = settings.chams.transparency
                            highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
                            highlight.Parent = part
                            chamsObjects[part] = highlight
                        end
                    end
                end
            end
        end
    end
end

-- ========== SISTEMA BUNNY HOP ==========
local function bhop()
    if not settings.movement.bhop then return end
    if not player.Character then return end
    
    local humanoid = player.Character:FindFirstChild("Humanoid")
    if humanoid and humanoid.FloorMaterial ~= Enum.Material.Air then
        humanoid.Jump = true
    end
end

-- ========== SISTEMA THIRD PERSON ==========
local function updateThirdPerson()
    if settings.visual.thirdPerson then
        camera.CameraType = Enum.CameraType.Scriptable
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            local root = player.Character.HumanoidRootPart
            local offset = root.CFrame:ToObjectSpace(camera.CFrame).Position
            camera.CFrame = root.CFrame * CFrame.new(0, 2, 8) * CFrame.Angles(0, math.pi, 0)
        end
    else
        camera.CameraType = Enum.CameraType.Custom
    end
end

-- ========== SISTEMA SPINBOT ==========
local function spinbot()
    if not settings.visual.spinbot then return end
    if not player.Character then return end
    
    local root = player.Character:FindFirstChild("HumanoidRootPart")
    if root then
        root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(settings.visual.spinSpeed), 0)
    end
end

-- ========== SISTEMA NOCLIP ==========
local function noclip()
    if not settings.visual.noclip then return end
    if not player.Character then return end
    
    for _, part in pairs(player.Character:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = false
        end
    end
end

-- ========== CONEXÕES ==========
local function updateConnections()
    -- Aimbot
    if settings.aimbot.enabled then
        if not connections.aimbot then
            connections.aimbot = RunService.Heartbeat:Connect(aimAtTarget)
        end
    else
        if connections.aimbot then
            connections.aimbot:Disconnect()
            connections.aimbot = nil
        end
    end
    
    -- ESP
    if settings.esp.enabled then
        if not connections.esp then
            connections.esp = RunService.Heartbeat:Connect(updateESP)
        end
    else
        if connections.esp then
            connections.esp:Disconnect()
            connections.esp = nil
        end
    end
    
    -- Chams
    if settings.chams.enabled then
        if not connections.chams then
            connections.chams = RunService.Heartbeat:Connect(updateChams)
        end
    else
        if connections.chams then
            connections.chams:Disconnect()
            connections.chams = nil
        end
    end
    
    -- Bhop
    if settings.movement.bhop then
        if not connections.bhop then
            connections.bhop = RunService.Heartbeat:Connect(bhop)
        end
    else
        if connections.bhop then
            connections.bhop:Disconnect()
            connections.bhop = nil
        end
    end
    
    -- Third Person
    if settings.visual.thirdPerson then
        if not connections.thirdPerson then
            connections.thirdPerson = RunService.Heartbeat:Connect(updateThirdPerson)
        end
    else
        if connections.thirdPerson then
            connections.thirdPerson:Disconnect()
            connections.thirdPerson = nil
        end
    end
    
    -- Spinbot
    if settings.visual.spinbot then
        if not connections.spinbot then
            connections.spinbot = RunService.Heartbeat:Connect(spinbot)
        end
    else
        if connections.spinbot then
            connections.spinbot:Disconnect()
            connections.spinbot = nil
        end
    end
    
    -- Noclip
    if settings.visual.noclip then
        if not connections.noclip then
            connections.noclip = RunService.Stepped:Connect(noclip)
        end
    else
        if connections.noclip then
            connections.noclip:Disconnect()
            connections.noclip = nil
        end
    end
end

-- ========== UI COM BLEKLIB ==========

-- ABA COMBAT
maintab:Toggle('Aimbot', function(v)
    settings.aimbot.enabled = v
    updateConnections()
end)

maintab:Toggle('Silent Aim', function(v)
    settings.aimbot.silentAim = v
end)

maintab:Toggle('Team Check', function(v)
    settings.aimbot.teamCheck = v
end)

maintab:Slider('Aimbot FOV', 30, 300, 80, function(v)
    settings.aimbot.fov = v
end)

maintab:Slider('Smoothness', 1, 100, 20, function(v)
    settings.aimbot.smoothness = v / 100
end)

maintab:Dropdown('Target Part', {'Head', 'Torso', 'HumanoidRootPart'}, function(v)
    settings.aimbot.targetPart = v
end)

maintab:Dropdown('Trigger Key', {'Q', 'E', 'F', 'MouseButton2'}, function(v)
    settings.aimbot.triggerKey = v
end)

-- ABA VISUAL
visualtab:Toggle('ESP', function(v)
    settings.esp.enabled = v
    updateConnections()
end)

visualtab:Toggle('Box ESP', function(v)
    settings.esp.boxes = v
end)

visualtab:Toggle('Tracers', function(v)
    settings.esp.tracers = v
end)

visualtab:Toggle('Names', function(v)
    settings.esp.names = v
end)

visualtab:Toggle('Distance', function(v)
    settings.esp.distance = v
end)

visualtab:Toggle('Team Check', function(v)
    settings.esp.teamCheck = v
end)

visualtab:Colorpicker('Box Color', Color3.fromRGB(255, 0, 0), function(v)
    settings.esp.boxColor = {math.floor(v.R * 255), math.floor(v.G * 255), math.floor(v.B * 255)}
end)

visualtab:Colorpicker('Tracer Color', Color3.fromRGB(255, 255, 255), function(v)
    settings.esp.tracerColor = {math.floor(v.R * 255), math.floor(v.G * 255), math.floor(v.B * 255)}
end)

-- Chams
visualtab:Toggle('Chams', function(v)
    settings.chams.enabled = v
    updateConnections()
end)

visualtab:Toggle('Arms Chams', function(v)
    settings.chams.arms = v
end)

visualtab:Toggle('Weapon Chams', function(v)
    settings.chams.weapons = v
end)

visualtab:Colorpicker('Chams Color', Color3.fromRGB(0, 255, 255), function(v)
    settings.chams.color = {math.floor(v.R * 255), math.floor(v.G * 255), math.floor(v.B * 255)}
end)

visualtab:Slider('Transparency', 0, 100, 50, function(v)
    settings.chams.transparency = v / 100
end)

-- ABA MOVEMENT
movementtab:Toggle('Bunny Hop', function(v)
    settings.movement.bhop = v
    updateConnections()
end)

movementtab:Toggle('Speed Hack', function(v)
    settings.movement.speed = v
    if player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = v and settings.movement.speedValue or 16
    end
end)

movementtab:Slider('Speed Value', 16, 100, 25, function(v)
    settings.movement.speedValue = v
    if settings.movement.speed and player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = v
    end
end)

-- ABA MISC
misctab:Toggle('Third Person', function(v)
    settings.visual.thirdPerson = v
    updateConnections()
end)

misctab:Toggle('Spinbot', function(v)
    settings.visual.spinbot = v
    updateConnections()
end)

misctab:Slider('Spin Speed', 1, 100, 30, function(v)
    settings.visual.spinSpeed = v
end)

misctab:Toggle('Noclip', function(v)
    settings.visual.noclip = v
    updateConnections()
end)

misctab:Slider('Camera FOV', 70, 120, 70, function(v)
    camera.FieldOfView = v
    settings.visual.fov = v
end)

-- ABA UI
uitab:Button('Destroy GUI', function()
    win:Exit()
end)

uitab:Label('Counter Blox Premium v2.0')
uitab:Label('Made with BlekLib')

-- Inicializar conexões
updateConnections()

print("🎯 COUNTER BLOX PREMIUM CARREGADO!")
print("🔫 Aimbot com FOV ajustável")
print("👁️ ESP completo com cores customizáveis")
print("🎨 Chams para braços e armas")
print("🐇 Bunny Hop automático")
print("👻 Third Person bem implementado")
print("🌀 Spinbot funcional")
print("🚀 Noclip e speed hack")
