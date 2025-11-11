local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local UserInputService = game:GetService("UserInputService")
-- ========== REMOVE TODOS ACESSÓRIOS/ROUPAS AO EXECUTAR O SCRIPT ==========
local function removeAllAccessoriesFromCharacter()
local character = player.Character
if not character then return end
for _, item in ipairs(character:GetChildren()) do
if item:IsA("Accessory")
or item:IsA("LayeredClothing")
or item:IsA("Shirt")
or item:IsA("ShirtGraphic")
or item:IsA("Pants")
or item:IsA("BodyColors")
or item:IsA("CharacterMesh") then
pcall(function() item:Destroy() end)
end
end
end
player.CharacterAdded:Connect(function()
task.wait(0.2)
removeAllAccessoriesFromCharacter()
end)
if player.Character then
task.defer(removeAllAccessoriesFromCharacter)
end
-- ====== DIMENSIONAMENTO (70%) =======
local SCALE = 0.7
local PANEL_WIDTH, PANEL_HEIGHT = math.floor(212*SCALE), math.floor(90*SCALE)
local PANEL_RADIUS = math.floor(13*SCALE)
local TITLE_HEIGHT = math.floor(32*SCALE)
local BTN_WIDTH = math.floor(0.89*PANEL_WIDTH)
local BTN_HEIGHT = math.floor(34*SCALE)
local BTN_RADIUS = math.floor(8*SCALE)
local BTN_FONT_SIZE = math.floor(17*SCALE)
local TITLE_FONT_SIZE = math.floor(19*SCALE)
local ICON_SIZE = math.floor(16*SCALE)
local BTN_ICON_PAD = math.floor(8*SCALE)
local BTN_Y0 = math.floor(38*SCALE)
-- ========== FPS DEVOURER ==========
local FPSDevourer = {}
do
FPSDevourer.running = false
local TOOL_NAME = "Tung Bat"
local function equipTungBat()
local character = player.Character
local backpack = player:FindFirstChild("Backpack")
if not character or not backpack then return false end
local tool = backpack:FindFirstChild(TOOL_NAME)
if tool then tool.Parent = character return true end
return false
end
local function unequipTung
