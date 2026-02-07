-- LocalScript dentro de StarterGui
local Player = game.Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local RunService = game:GetService("RunService")

-- Crear GUI Principal
local screenGui = script.Parent
local mainFrame = Instance.new("Frame")
mainFrame.Name = "FRdevframe"
mainFrame.Size = UDim2.new(0, 200, 0, 250)
mainFrame.Position = UDim2.new(0.5, -100, 0.5, -125)
mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
mainFrame.Active = true
mainFrame.Draggable = true -- Permite que el frame sea deslizable
mainFrame.Parent = screenGui

-- Título
local title = Instance.new("TextLabel")
title.Text = "FRdevframe v1"
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
title.TextColor3 = Color3.new(1, 1, 1)
title.Parent = mainFrame

-- Función para crear botones estilizados
local function createButton(text, pos, color)
	local btn = Instance.new("TextButton")
	btn.Text = text
	btn.Size = UDim2.new(0.8, 0, 0, 40)
	btn.Position = pos
	btn.BackgroundColor3 = color
	btn.TextColor3 = Color3.new(1, 1, 1)
	btn.Parent = mainFrame
	return btn
end

-- Botón Noclip
local noclipBtn = createButton("Noclip: OFF", UDim2.new(0.1, 0, 0.2, 0), Color3.fromRGB(150, 0, 0))
local noclipActive = false

noclipBtn.MouseButton1Click:Connect(function()
	noclipActive = not noclipActive
	noclipBtn.Text = noclipActive and "Noclip: ON" or "Noclip: OFF"
	noclipBtn.BackgroundColor3 = noclipActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)
end)

RunService.Stepped:Connect(function()
	if noclipActive and Character then
		for _, part in pairs(Character:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
			end
		end
	end
end)

-- Botón Platform (La plataforma que sigue y baja)
local platBtn = createButton("Platform: OFF", UDim2.new(0.1, 0, 0.5, 0), Color3.fromRGB(150, 0, 0))
local platActive = false
local platform = nil

platBtn.MouseButton1Click:Connect(function()
	platActive = not platActive
	platBtn.Text = platActive and "Platform: ON" or "Platform: OFF"
	platBtn.BackgroundColor3 = platActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)
	
	if platActive then
		platform = Instance.new("Part")
		platform.Size = Vector3.new(6, 1, 6)
		platform.Anchored = true
		platform.BrickColor = BrickColor.new("Bright blue")
		platform.Transparency = 0.5
		platform.Parent = workspace
	else
		if platform then platform:Destroy() end
	end
end)

-- Lógica de la plataforma (Sigue al jugador y baja suavemente)
RunService.RenderStepped:Connect(function()
	if platActive and platform and Character:FindFirstChild("HumanoidRootPart") then
		local hrp = Character.HumanoidRootPart
		-- Se posiciona debajo del jugador y baja 0.1 unidades por frame para simular caída suave
		platform.CFrame = platform.CFrame:Lerp(CFrame.new(hrp.Position.X, platform.Position.Y - 0.1, hrp.Position.Z), 0.2)
		
		-- Si el jugador se aleja mucho hacia arriba, la plataforma sube para alcanzarlo
		if platform.Position.Y < hrp.Position.Y - 5 then
			platform.Position = Vector3.new(hrp.Position.X, hrp.Position.Y - 3.5, hrp.Position.Z)
		end
	end
end)

