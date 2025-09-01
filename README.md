-- LocalScript em StarterPlayerScripts

local UserInputService = game:GetService("UserInputService")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

-- Tamanho normal
local normalSize = Vector3.new(2, 2, 1)

-- Tamanho expandido (hitbox maior)
local bigSize = Vector3.new(5, 5, 3)

-- Estado da hitbox
local isExpanded = false

-- Função para alterar tamanho das partes
local function setHitboxSize(size)
    for _, part in ipairs(character:GetDescendants()) do
        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
            part.Size = size
            part.CanCollide = false -- Evita problemas de colisão
        end
    end
end

-- Alternar expansão da hitbox
local function toggleHitbox()
    isExpanded = not isExpanded
    if isExpanded then
        setHitboxSize(bigSize)
        print("Hitbox expandida")
    else
        setHitboxSize(normalSize)
        print("Hitbox normal")
    end
end

-- Detectar tecla F
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.F then
        toggleHitbox()
    end
end)

-- Atualizar personagem se o jogador resetar
player.CharacterAdded:Connect(function(char)
    character = char
    isExpanded = false
end)
