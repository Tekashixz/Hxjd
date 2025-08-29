local RemoteName = "RedeemCode" -- substitua pelo Remote correto
local CodesRemote = game:GetService("ReplicatedStorage"):WaitForChild(RemoteName)

-- Lista inicial de códigos
local Codes = {
    "TYFORTHESUPPORT!?",
    "FallEvent?!",
    "SorryForLate!",
    "NewRangerUnit!",
    "PityOnRanger?!",
    "NewCode!?",
    "BerserkUpdate?!",
    "NewDivineTrials!",
    "UpgradeInFieldFix!",
    "Shutdown2!",
    "DBZUpdate!",
    "NewDragonSoul?!",
    "GTBossEvent!!",
    "SorryForDelayz!",
    "LBreset!",
    "MinorChanges!",
    "Dungeons!",
    "SAOUpd!",
    "RiftMode!",
    "EzSoulFrags",
    "CraftingFix!",
    "SmartRejoin",
    "S3Battlepass!",
    "StatBoosters!",
    "GraveyardRaid!",
    "ChainsawUpd!",
    "SneakCode!",
    "3xALLMODES!!",
    "YOUTUBEBACK!!",
    "BRANDONTHEBEST!",
    "TYBW2!",
    "QOL2!",
    "ARXBLEACH!",
    "Srry4Shutdown",
    "SmallFixs",
    "!FixBossRushShop",
    "!TYBW",
    "!MattLovesARX2",
    "!RaitoLovesARX",
    "!BrandonTheBest",
    "Sorry4AutoTraitRoll",
    "Sorry4EvoUnits",
    "SorryDelay!!!",
    "SummerEvent!",
    "2xWeekEnd!",
    "Sorry4Quest",
    "SorryRaids",
    "BOSSTAKEOVER",
    "RAIDS",
    "BizzareUpdate2!",
    "Sorry4Delays",
    "JoJo Part 1",
    "NewLobby",
    "Instant Trait",
    "HBDTanny",
    "PortalsFix",
    "UPDATE 1.5",
    "THANKYOU4PATIENCE",
    "ragebait",
    "CODEISREAL",
    "QuickFix!!",
    "MoreFixs",
    "SuperSuperSorry!"
}

-- URL RAW opcional para atualizar códigos
local CodesURL = "https://raw.githubusercontent.com/Tekashixz/anime-rangers-codes/main/Codes.txt"

-- FUNÇÕES
local function RedeemAllCodes()
    Status.Text = "Resgatando códigos..."
    for _, code in ipairs(Codes) do
        pcall(function()
            CodesRemote:FireServer(code)
        end)
        Status.Text = "Resgatando: "..code
        wait(0.7)
    end
    Status.Text = "Todos os códigos foram resgatados!"
end

local function CopyCodesToClipboard()
    setclipboard(table.concat(Codes,"\n"))
    Status.Text = "Códigos copiados!"
end

local function AddCode(code)
    table.insert(Codes, code)
    Status.Text = "Adicionado: "..code
end

local function FetchCodesFromWeb()
    Status.Text = "Buscando códigos..."
    local success, response = pcall(function()
        return game:HttpGet(CodesURL)
    end)
    if success and response then
        Codes = {}
        for code in string.gmatch(response,"[^\r\n]+") do
            table.insert(Codes, code)
        end
        Status.Text = "Códigos atualizados da web!"
    else
        Status.Text = "Falha ao buscar códigos."
    end
end

-- CRIAR GUI
local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0,300,0,220)
Frame.Position = UDim2.new(0.35,0,0.3,0)
Frame.BackgroundColor3 = Color3.fromRGB(30,30,30)

local ButtonCopy = Instance.new("TextButton", Frame)
ButtonCopy.Size = UDim2.new(0,250,0,40)
ButtonCopy.Position = UDim2.new(0.08,0,0.1,0)
ButtonCopy.Text = "Copiar Todos"
ButtonCopy.BackgroundColor3 = Color3.fromRGB(60,200,120)
ButtonCopy.TextColor3 = Color3.new(1,1,1)

local ButtonFetch = Instance.new("TextButton", Frame)
ButtonFetch.Size = UDim2.new(0,250,0,40)
ButtonFetch.Position = UDim2.new(0.08,0,0.3,0)
ButtonFetch.Text = "Atualizar da Web"
ButtonFetch.BackgroundColor3 = Color3.fromRGB(200,180,60)
ButtonFetch.TextColor3 = Color3.new(1,1,1)

local TextBox = Instance.new("TextBox", Frame)
TextBox.Size = UDim2.new(0,250,0,30)
TextBox.Position = UDim2.new(0.08,0,0.5,0)
TextBox.PlaceholderText = "Digite um código e pressione Enter"
TextBox.BackgroundColor3 = Color3.fromRGB(50,50,50)
TextBox.TextColor3 = Color3.new(1,1,1)

Status = Instance.new("TextLabel", Frame)
Status.Size = UDim2.new(0,250,0,30)
Status.Position = UDim2.new(0.08,0,0.7,0)
Status.Text = "Pronto"
Status.BackgroundTransparency = 1
Status.TextColor3 = Color3.new(1,1,1)

-- EVENTOS GUI
ButtonCopy.MouseButton1Click:Connect(CopyCodesToClipboard)
ButtonFetch.MouseButton1Click:Connect(FetchCodesFromWeb)
TextBox.FocusLost:Connect(function(enterPressed)
    if enterPressed and TextBox.Text~="" then
        AddCode(TextBox.Text)
        TextBox.Text = ""
    end
end)

-- EXECUÇÃO AUTOMÁTICA
task.wait(2)
FetchCodesFromWeb()
task.wait(1)
RedeemAllCodes()
