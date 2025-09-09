-- Carregar Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "Swiftch Hub",
   LoadingTitle = "Carregando...",
   LoadingSubtitle = "by Swift",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "SWIFTCH Hub",
      FileName = "MainConfig"
   },
   KeySystem = false
})

-- Variáveis gerais
local savedPos = nil
local espEnabled = false
local espObjects = {}
local godModeConn

---------------------------
-- Funções God Mode
---------------------------
local function enableGodMode()
   local lp = game.Players.LocalPlayer
   local char = lp.Character or lp.CharacterAdded:Wait()
   local hum = char:WaitForChild("Humanoid")

   -- Conexão que impede a morte
   godModeConn = hum.HealthChanged:Connect(function(health)
      if health < hum.MaxHealth then
         hum.Health = hum.MaxHealth
      end
   end)
   hum.Health = hum.MaxHealth
end

local function disableGodMode()
   if godModeConn then
      godModeConn:Disconnect()
      godModeConn = nil
   end
end

---------------------------
-- Aba Auto Steal
---------------------------
local MainTab = Window:CreateTab("Auto Steal", 4483362458)

MainTab:CreateButton({
   Name = "Salvar Posição",
   Callback = function()
      local char = game.Players.LocalPlayer.Character
      if char and char:FindFirstChild("HumanoidRootPart") then
         savedPos = char.HumanoidRootPart.Position
         Rayfield:Notify({
            Title = "Posição Salva",
            Content = "Sua posição foi salva!",
            Duration = 3
         })
      end
   end,
})

MainTab:CreateButton({
   Name = "Auto Steal",
   Callback = function()
      if savedPos then
         local char = game.Players.LocalPlayer.Character
         if char and char:FindFirstChild("HumanoidRootPart") then
            enableGodMode() -- ativa godmode
            local hrp = char.HumanoidRootPart
            local speed = 45
            local distance = (savedPos - hrp.Position).Magnitude
            local travelTime = distance / speed
            local tween = game:GetService("TweenService"):Create(
               hrp,
               TweenInfo.new(travelTime, Enum.EasingStyle.Linear),
               {CFrame = CFrame.new(savedPos)}
            )
            tween:Play()
            tween.Completed:Connect(function()
               disableGodMode() -- desativa godmode ao chegar
            end)
         end
      else
         Rayfield:Notify({
            Title = "Erro",
            Content = "Você precisa salvar uma posição antes!",
            Duration = 3
         })
      end
   end,
})

---------------------------
-- Funções ESP Base
---------------------------
local function createESP(base)
   if not base:IsA("Model") then return end
   local part = base:FindFirstChildWhichIsA("Part")
   if not part then return end

   local highlight = Instance.new("Highlight")
   highlight.FillColor = Color3.fromRGB(255, 0, 0)
   highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
   highlight.FillTransparency = 0.5
   highlight.Parent = base

   local billboard = Instance.new("BillboardGui")
   billboard.Size = UDim2.new(0, 200, 0, 100)
   billboard.StudsOffset = Vector3.new(0, 6, 0)
   billboard.AlwaysOnTop = true
   billboard.Parent = part

   local label = Instance.new("TextLabel")
   label.Size = UDim2.new(1, 0, 1, 0)
   label.BackgroundTransparency = 1
   label.TextColor3 = Color3.fromRGB(255, 255, 0)
   label.TextStrokeTransparency = 0
   label.Font = Enum.Font.GothamBold
   label.TextScaled = true
   label.Text = "..."
   label.Parent = billboard

   task.spawn(function()
      while espEnabled and billboard.Parent do
         -- procurar somente labels com "Bloqueado" ou que terminam com "s"
         for _, descendant in pairs(base:GetDescendants()) do
            if descendant:IsA("TextLabel") and descendant.Text ~= "" then
               if string.find(descendant.Text, "Bloqueado") or string.match(descendant.Text, "%ds") then
                  label.Text = descendant.Text
                  if string.find(descendant.Text, "Bloqueado") then
                     label.TextColor3 = Color3.fromRGB(255, 50, 50)
                  else
                     label.TextColor3 = Color3.fromRGB(50, 255, 50)
                  end
               end
            end
         end
         task.wait(0.5)
      end
   end)

   table.insert(espObjects, {highlight, billboard})
end

local function removeESP()
   for _, obj in pairs(espObjects) do
      for _, inst in pairs(obj) do
         if inst and inst.Parent then
            inst:Destroy()
         end
      end
   end
   espObjects = {}
end

---------------------------
-- Aba ESP
---------------------------
local EspTab = Window:CreateTab("ESP", 4483362458)

EspTab:CreateToggle({
   Name = "ESP Bases (com tempo)",
   CurrentValue = false,
   Flag = "ESPBASES",
   Callback = function(Value)
      espEnabled = Value
      if espEnabled then
         for _, base in pairs(game.Workspace.Plots:GetChildren()) do
            createESP(base)
         end
      else
         removeESP()
      end
   end,
})
