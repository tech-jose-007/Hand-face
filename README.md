-- Script colocado em um LocalScript dentro de StarterGui

local player = game.Players.LocalPlayer
local gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))

local mainFrame = Instance.new("Frame")
local keyInput = Instance.new("TextBox")
local submitButton = Instance.new("TextButton")
local messageLabel = Instance.new("TextLabel")

local functionsFrame = Instance.new("Frame")
local toggleButton = Instance.new("TextButton")
local increaseRangeButton = Instance.new("TextButton")
local decreaseRangeButton = Instance.new("TextButton")
local imageLabel = Instance.new("ImageLabel")

-- Configurações da Tela Principal
mainFrame.Size = UDim2.new(0.5, 0, 0.5, 0)
mainFrame.Position = UDim2.new(0.25, 0, 0.25, 0)
mainFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255) -- Branco
mainFrame.Parent = gui

-- Configurações do Campo de Entrada da Chave
keyInput.Size = UDim2.new(0.7, 0, 0.1, 0)
keyInput.Position = UDim2.new(0.15, 0, 0.3, 0)
keyInput.PlaceholderText = "Digite a chave"
keyInput.Parent = mainFrame

-- Configurações do Botão de Submissão
submitButton.Size = UDim2.new(0.5, 0, 0.2, 0)
submitButton.Position = UDim2.new(0.25, 0, 0.5, 0)
submitButton.Text = "Submeter"
submitButton.Parent = mainFrame

-- Configurações do Texto de Mensagem
messageLabel.Size = UDim2.new(1, 0, 0.1, 0)
messageLabel.Position = UDim2.new(0, 0, 0.1, 0)
messageLabel.TextColor3 = Color3.fromRGB(255, 0, 0) -- Vermelho
messageLabel.Parent = mainFrame

-- Configurações da Tela de Funções
functionsFrame.Size = UDim2.new(0.5, 0, 0.5, 0)
functionsFrame.Position = UDim2.new(0.25, 0, 0.25, 0)
functionsFrame.BackgroundColor3 = Color3.fromRGB(255, 255, 255) -- Branco
functionsFrame.Visible = false -- Inicialmente invisível
functionsFrame.Parent = gui

-- Configurações da Imagem
imageLabel.Parent = gui
imageLabel.Size = UDim2.new(1, 0, 1, 0) -- Ocupa toda a tela
imageLabel.Position = UDim2.new(0, 0, 0, 0)
imageLabel.Image = "https://i.postimg.cc/N0xtgdKt/download.jpg" -- Link da sua imagem
imageLabel.Visible = false -- Oculta inicialmente

-- Configurações do Botão de Ativação
toggleButton.Size = UDim2.new(0.5, 0, 0.2, 0)
toggleButton.Position = UDim2.new(0.25, 0, 0.1, 0)
toggleButton.Text = "Ativar Imagem"
toggleButton.Parent = functionsFrame

-- Configurações do Botão de Aumento de Alcance
increaseRangeButton.Size = UDim2.new(0.5, 0, 0.2, 0)
increaseRangeButton.Position = UDim2.new(0.25, 0, 0.4, 0)
increaseRangeButton.Text = "Aumentar Alcance"
increaseRangeButton.Parent = functionsFrame

-- Configurações do Botão de Diminuição de Alcance
decreaseRangeButton.Size = UDim2.new(0.5, 0, 0.2, 0)
decreaseRangeButton.Position = UDim2.new(0.25, 0, 0.7, 0)
decreaseRangeButton.Text = "Diminuir Alcance"
decreaseRangeButton.Parent = functionsFrame

-- Variável de estado
local isActive = false
local range = 10 -- Alcance padrão

local function showFunctions()
    mainFrame.Visible = false -- Esconde a tela de chave
    functionsFrame.Visible = true -- Mostra a tela de funções
end

local function checkKey()
    if keyInput.Text == "jose" then
# Hand-face
