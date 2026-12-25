local function iniciar()
    local Players = game:GetService("Players")
    local Chat = game:GetService("TextChatService")
    local Input = game:GetService("UserInputService")
    local Tween = game:GetService("TweenService")

    local limite = os.clock() + 15
    while (not game:IsLoaded() or not Players.LocalPlayer) and os.clock() < limite do
        task.wait(0.1)
    end
    local jogador = Players.LocalPlayer
    assert(jogador, "LocalPlayer indisponível. Execute no cliente.")
    local playerGui = jogador:WaitForChild("PlayerGui", 15)
    assert(playerGui, "PlayerGui indisponível.")

    local CODIGOS = {
        "LAB2024", "BRAINROT", "FREESKIN", "RELEASE",
        "SORRY4DELAY", "UPDATE2", "SECRET", "1MVISITS",
    }

    -- IDs numéricos dos administradores autorizados a anunciar códigos.
    local ADMIN_IDS = { } -- Exemplo de formato: {12345678}
    -- Aceita tags [ADMIN] ou [ADMINISTRATOR] no prefixo do chat global.
    local ACEITAR_TAG_ADMIN_GLOBAL = true
    -- Mensagens de sistema com a marca [GLOBAL] não têm UserId verificável.
    local ACEITAR_SISTEMA_GLOBAL = true
    -- Caminho opcional a partir de PlayerGui. Deixe vazio para busca por nome.
    local CAMINHO_CAIXA = { } -- Exemplo: {"Interface", "Codes", "CodeInput"}


    -- Caminhos fornecidos pelo criador da interface, relativos a PlayerGui.
    -- Exemplo: {"CodesGui"}, {"CodesGui", "CodesFrame"},
    -- {"CodesGui", "CodesFrame", "CodeInput"}.
    local CAMINHO_TELA_CODIGOS = { }
    local CAMINHO_ABA_CODIGOS = { }

    local anterior = playerGui:FindFirstChild("BrainrotAutoCoderUI")
    if anterior and anterior:IsA("ScreenGui") then anterior:Destroy() end

    local gui = Instance.new("ScreenGui")
    gui.Name = "BrainrotAutoCoderUI"
    gui.ResetOnSpawn = false
    gui.DisplayOrder = 100
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

    local function criar(classe, pai, propriedades)
        local obj = Instance.new(classe)
        for chave, valor in pairs(propriedades or {}) do obj[chave] = valor end
        obj.Parent = pai
        return obj
    end
    local function arredondar(obj, raio)
        criar("UICorner", obj, {CornerRadius = UDim.new(0, raio)})
    end
    local function quadro(pai, tamanho, posicao, cor)
        return criar("Frame", pai, {
            Size = tamanho, Position = posicao, BackgroundColor3 = cor,
            BorderSizePixel = 0,
        })
    end
    local function texto(classe, pai, titulo, tamanho, posicao)
        return criar(classe, pai, {
            Text = titulo, Size = tamanho, Position = posicao,
            Font = Enum.Font.Gotham, TextSize = 13,
            TextColor3 = Color3.fromRGB(235, 235, 235),
            BackgroundTransparency = 1, BorderSizePixel = 0,
        })
    end
    local function botao(pai, titulo, tamanho, posicao)
        local b = texto("TextButton", pai, titulo, tamanho, posicao)
        b.BackgroundTransparency = 0
        b.BackgroundColor3 = Color3.fromRGB(45, 45, 52)
        b.AutoButtonColor = true
        arredondar(b, 6)
        return b
    end

    local C = {
        fundo = Color3.fromRGB(12, 12, 13), painel = Color3.fromRGB(19, 19, 20),
        superficie = Color3.fromRGB(27, 27, 29), borda = Color3.fromRGB(62, 62, 65),
        texto = Color3.fromRGB(240, 240, 242), suave = Color3.fromRGB(155, 155, 160),
    }
    local function borda(obj, cor)
        return criar("UIStroke", obj, {
            Color = cor or C.borda, Thickness = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
        })
    end
    local function botaoPreto(pai, nome, tamanho, posicao)
        local b = botao(pai, nome, tamanho, posicao)
        b.BackgroundColor3 = C.superficie
        b.TextColor3 = C.texto
        borda(b)
        return b
    end
    local painel = quadro(gui, UDim2.fromOffset(492, 220),
        UDim2.fromScale(0.5, 0.5), C.fundo)
    painel.AnchorPoint = Vector2.new(0.5, 0.5)
    painel.ClipsDescendants = true
    arredondar(painel, 14)
    borda(painel)
    criar("UIGradient", painel, {
        Color = ColorSequence.new(C.painel, C.fundo), Rotation = 90,
    })
    local cab = quadro(painel, UDim2.new(1, 0, 0, 54),
        UDim2.fromOffset(0, 0), C.fundo)
    cab.BackgroundTransparency = 1
    cab.Active = true
    local avatarCab = criar("ImageLabel", cab, {
        Size = UDim2.fromOffset(38, 38), Position = UDim2.fromOffset(12, 8),
        BackgroundColor3 = C.superficie, BorderSizePixel = 0, Image = "",
    })
    arredondar(avatarCab, 19)
    borda(avatarCab)
    local inicialAvatar = texto("TextLabel", avatarCab, "BT",
        UDim2.fromScale(1, 1), UDim2.fromOffset(0, 0))
    inicialAvatar.TextColor3 = C.suave
    task.spawn(function()
        local ok, id = pcall(function() return Players:GetUserIdFromNameAsync("bezk_tkk") end)
        if not ok then return end
        local sucesso, imagem, pronta = pcall(function()
            return Players:GetUserThumbnailAsync(id, Enum.ThumbnailType.AvatarThumbnail,
                Enum.ThumbnailSize.Size100x100)
        end)
        if sucesso and imagem and imagem ~= "" and avatarCab.Parent then
            avatarCab.Image = imagem
            inicialAvatar.Visible = false
        end
    end)
    local titulo = texto("TextLabel", cab, "AUTO CODE", UDim2.fromOffset(155, 22),
        UDim2.fromOffset(58, 8))
    titulo.Font = Enum.Font.GothamBold
    titulo.TextSize = 15
    titulo.TextXAlignment = Enum.TextXAlignment.Left
    local usuarioCab = texto("TextLabel", cab, "@bezk_tkk", UDim2.fromOffset(155, 16),
        UDim2.fromOffset(58, 29))
    usuarioCab.TextSize = 11
    usuarioCab.TextColor3 = C.suave
    usuarioCab.TextXAlignment = Enum.TextXAlignment.Left
    local badge = texto("TextLabel", cab, "LIVE", UDim2.fromOffset(80, 30),
        UDim2.new(1, -222, 0, 12))
    badge.BackgroundTransparency = 0
    badge.BackgroundColor3 = C.superficie
    badge.TextSize = 11
    arredondar(badge, 8)
    borda(badge)
    local expandirBtn = botaoPreto(cab, "▴", UDim2.fromOffset(32, 30),
        UDim2.new(1, -134, 0, 12))
    local mainToggle = botaoPreto(cab, "ON", UDim2.fromOffset(74, 36),
        UDim2.new(1, -86, 0, 9))
    local linhaCab = quadro(painel, UDim2.new(1, -24, 0, 1),
        UDim2.fromOffset(12, 55), C.borda)
    local campo = quadro(painel, UDim2.new(1, -24, 0, 56),
        UDim2.fromOffset(12, 66), C.painel)
    arredondar(campo, 10)
    borda(campo)
    local ponto = quadro(campo, UDim2.fromOffset(8, 8), UDim2.fromOffset(13, 24), C.suave)
    arredondar(ponto, 4)
    local entrada = texto("TextBox", campo, "", UDim2.new(1, -104, 1, 0),
        UDim2.fromOffset(30, 0))
    entrada.PlaceholderText = "_"
    entrada.PlaceholderColor3 = C.suave
    entrada.ClearTextOnFocus = false
    entrada.TextXAlignment = Enum.TextXAlignment.Left
    entrada.TextSize = 15
    local contadorPartes = texto("TextLabel", campo, "0/0", UDim2.fromOffset(52, 30),
        UDim2.new(1, -62, 0.5, -15))
    contadorPartes.TextColor3 = C.suave
    contadorPartes.Font = Enum.Font.GothamBold
    local linhaBaixo = quadro(painel, UDim2.new(1, -24, 0, 1),
        UDim2.fromOffset(12, 132), C.borda)
    local grupoAuto = quadro(painel, UDim2.fromOffset(180, 42),
        UDim2.fromOffset(12, 142), C.painel)
    arredondar(grupoAuto, 9)
    borda(grupoAuto)
    local rotAuto = texto("TextLabel", grupoAuto, "Auto", UDim2.fromOffset(42, 42),
        UDim2.fromOffset(8, 0))
    local switch = botaoPreto(grupoAuto, "ON", UDim2.fromOffset(48, 28),
        UDim2.fromOffset(120, 7))
    local grupoTempo = quadro(painel, UDim2.fromOffset(151, 42),
        UDim2.fromOffset(142, 142), C.painel)
    grupoTempo.Visible = false
    arredondar(grupoTempo, 9)
    borda(grupoTempo)
    local rotTempo = texto("TextLabel", grupoTempo, "Aviso", UDim2.fromOffset(44, 42),
        UDim2.fromOffset(5, 0))
    rotTempo.TextColor3 = C.suave
    local menos = botaoPreto(grupoTempo, "−", UDim2.fromOffset(25, 26),
        UDim2.fromOffset(50, 8))
    local tempoAviso = 3
    local valorTempo = texto("TextLabel", grupoTempo, "3", UDim2.fromOffset(22, 28),
        UDim2.fromOffset(78, 7))
    local mais = botaoPreto(grupoTempo, "+", UDim2.fromOffset(25, 26),
        UDim2.fromOffset(116, 8))
    menos.Activated:Connect(function()
        tempoAviso = math.max(1, tempoAviso - 1)
        valorTempo.Text = tostring(tempoAviso)
    end)
    mais.Activated:Connect(function()
        tempoAviso = math.min(15, tempoAviso + 1)
        valorTempo.Text = tostring(tempoAviso)
    end)
    local delBtn = botaoPreto(painel, "DEL", UDim2.fromOffset(110, 42),
        UDim2.fromOffset(202, 142))
    delBtn.TextColor3 = Color3.fromRGB(235, 110, 110)
    local testeBtn = botaoPreto(painel, "TEST", UDim2.fromOffset(158, 42),
        UDim2.fromOffset(322, 142))
    local status = texto("TextLabel", painel, "Aguardando AUTO CODE.",
        UDim2.new(1, -24, 0, 24), UDim2.fromOffset(12, 190))
    status.TextSize = 11
    status.TextColor3 = C.suave
    status.TextTruncate = Enum.TextTruncate.AtEnd
    status.TextXAlignment = Enum.TextXAlignment.Left
    local function informar(msg)
        status.Text = msg
        print("[Auto-Coder] " .. msg)
    end
    delBtn.Activated:Connect(function()
        entrada.Text = ""
        contadorPartes.Text = "0/0"
        informar("Campo do painel limpo.")
    end)
    local function executarModulo(nome, fn)
        local ok, err = xpcall(fn, function(e)
            return debug.traceback(tostring(e), 2)
        end)
        if not ok then
            warn("[Auto-Coder] " .. nome .. ": " .. tostring(err))
            informar("Falha em " .. nome .. ". Veja o log do cliente.")
        end
    end
    local testeAberto = false
    local detalhes = quadro(painel, UDim2.fromOffset(340, 336),
        UDim2.new(0.5, 0, 0, 224), C.painel)
    detalhes.AnchorPoint = Vector2.new(0.5, 0)
    detalhes.Visible = false
    arredondar(detalhes, 10)
    borda(detalhes)
    local tituloDetalhes = texto("TextLabel", detalhes, "Ferramentas",
        UDim2.new(1, -24, 0, 32), UDim2.fromOffset(12, 5))
    tituloDetalhes.Font = Enum.Font.GothamBold
    tituloDetalhes.TextXAlignment = Enum.TextXAlignment.Left
    local movimentoBtn, eventoBtn
    local linha3 = quadro(detalhes, UDim2.new(1, -24, 0, 34),
        UDim2.fromOffset(12, 136), C.superficie)
    arredondar(linha3, 8)
    local rotCodes = texto("TextLabel", linha3, "Codes", UDim2.fromOffset(72, 34),
        UDim2.fromOffset(10, 0))
    local escolher = botaoPreto(linha3, "▼ " .. CODIGOS[1], UDim2.fromOffset(150, 26),
        UDim2.new(1, -160, 0.5, -13))
    local enviar = botaoPreto(detalhes, "Preencher código no jogo",
        UDim2.new(1, -24, 0, 36), UDim2.fromOffset(12, 180))
    local fecharDetalhes = botaoPreto(detalhes, "Fechar detalhes",
        UDim2.fromOffset(150, 28), UDim2.fromOffset(12, 262))
    local menu = criar("ScrollingFrame", detalhes, {
        Size = UDim2.fromOffset(150, math.min(#CODIGOS * 26, 208)),
        Position = UDim2.new(1, -172, 0, 170), BackgroundColor3 = C.painel,
        BorderSizePixel = 0, ScrollBarThickness = 4,
        CanvasSize = UDim2.fromOffset(0, #CODIGOS * 26), Visible = false, ZIndex = 5,
    })
    arredondar(menu, 6)
    local expandido = false
    local function ajustarPainel()
        detalhes.Size = UDim2.fromOffset(340, menu.Visible and 390 or 336)
        painel.Size = UDim2.fromOffset(492, expandido and (232 + detalhes.Size.Y.Offset) or 220)
    end
    local function abrirMenu(aberto)
        menu.Visible = aberto
        enviar.Visible = not aberto
        if eventoBtn then eventoBtn.Visible = not aberto end
        if movimentoBtn then movimentoBtn.Visible = not aberto end
        ajustarPainel()
    end
    local function abrirDetalhes(abrir)
        expandido = abrir
        detalhes.Visible = abrir
        expandirBtn.Text = abrir and "▾" or "▴"
        if not abrir then
            abrirMenu(false)
            testeAberto = false
            for _, obj in ipairs(detalhes:GetChildren()) do
                if obj:IsA("GuiObject") and obj:GetAttribute("AbaInterna") then obj.Visible = false end
            end
        end
        ajustarPainel()
    end
    local function selecionarAba(nome)
        abrirDetalhes(true)
        abrirMenu(false)
        for _, obj in ipairs(detalhes:GetChildren()) do
            local aba = obj:GetAttribute("AbaInterna")
            if aba and obj:IsA("GuiObject") then obj.Visible = aba == nome end
        end
        testeAberto = nome == "Teste"
    end
    expandirBtn.Activated:Connect(function() abrirDetalhes(not expandido) end)
    fecharDetalhes.Activated:Connect(function() abrirDetalhes(false) end)
    for i, codigo in ipairs(CODIGOS) do
        local b = botaoPreto(menu, codigo, UDim2.new(1, -5, 0, 26),
            UDim2.fromOffset(0, (i - 1) * 26))
        b.ZIndex = 6
        b.Activated:Connect(function()
            entrada.Text = codigo
            escolher.Text = "▼ " .. codigo
            abrirMenu(false)
            informar("Selecionado: " .. codigo)
        end)
    end
    escolher.Activated:Connect(function() abrirMenu(not menu.Visible) end)

    local pixelsHD = {
        {0,0,29,1,16},
        {29,0,25,1,8},
        {54,0,25,1,0},
        {79,0,1,1,104},
        {0,1,6,1,16},
        {6,1,9,1,24},
        {15,1,17,1,16},
        {32,1,23,1,8},
        {55,1,24,4,0},
        {79,1,1,1,112},
        {0,2,31,3,16},
        {31,2,24,3,8},
        {79,2,1,76,104},
        {0,5,30,2,16},
        {30,5,26,1,8},
        {56,5,23,1,0},
        {30,6,27,1,8},
        {57,6,22,4,0},
        {0,7,29,1,16},
        {29,7,28,2,8},
        {0,8,1,4,8},
        {1,8,28,1,16},
        {1,9,27,2,16},
        {28,9,29,1,8},
        {28,10,31,1,8},
        {59,10,20,1,0},
        {1,11,1,1,16},
        {2,11,1,1,8},
        {3,11,24,1,16},
        {27,11,33,1,8},
        {60,11,19,1,0},
        {0,12,5,1,8},
        {5,12,20,1,16},
        {25,12,36,1,8},
        {61,12,18,1,0},
        {0,13,8,1,8},
        {8,13,17,1,16},
        {25,13,37,1,8},
        {62,13,17,3,0},
        {0,14,15,1,8},
        {15,14,3,1,16},
        {18,14,44,1,8},
        {0,15,62,1,8},
        {0,16,61,1,8},
        {61,16,18,1,0},
        {0,17,62,1,8},
        {62,17,17,1,0},
        {0,18,63,1,8},
        {63,18,16,1,0},
        {0,19,64,2,8},
        {64,19,15,2,0},
        {0,21,65,1,8},
        {65,21,14,1,0},
        {0,22,41,1,8},
        {41,22,13,1,0},
        {54,22,12,1,8},
        {66,22,13,1,0},
        {0,23,17,11,8},
        {17,23,1,23,0},
        {18,23,1,1,152},
        {19,23,5,1,200},
        {24,23,1,1,112},
        {25,23,1,13,0},
        {26,23,9,8,8},
        {35,23,1,13,0},
        {36,23,1,1,80},
        {37,23,13,1,200},
        {50,23,1,1,176},
        {51,23,1,1,144},
        {52,23,1,1,88},
        {53,23,1,1,32},
        {54,23,2,1,0},
        {56,23,11,1,8},
        {67,23,12,3,0},
        {18,24,1,1,200},
        {19,24,5,14,255},
        {24,24,1,1,152},
        {36,24,1,1,104},
        {37,24,16,1,255},
        {53,24,1,1,240},
        {54,24,1,1,168},
        {55,24,1,1,64},
        {56,24,2,1,0},
        {58,24,9,1,8},
        {18,25,1,30,192},
        {24,25,1,12,144},
        {36,25,1,11,96},
        {37,25,19,1,255},
        {56,25,1,1,152},
        {57,25,1,1,16},
        {58,25,1,1,0},
        {59,25,8,1,8},
        {37,26,20,1,255},
        {57,26,1,1,192},
        {58,26,1,1,16},
        {59,26,1,1,0},
        {60,26,8,1,8},
        {68,26,11,3,0},
        {37,27,21,1,255},
        {58,27,1,1,192},
        {59,27,1,1,8},
        {60,27,1,2,0},
        {61,27,7,2,8},
        {37,28,22,1,255},
        {59,28,1,1,120},
        {37,29,5,9,255},
        {42,29,1,1,248},
        {43,29,1,1,96},
        {44,29,1,1,64},
        {45,29,4,1,72},
        {49,29,1,1,96},
        {50,29,1,1,144},
        {51,29,1,1,224},
        {52,29,7,1,255},
        {59,29,1,1,232},
        {60,29,1,1,24},
        {61,29,1,3,0},
        {62,29,7,3,8},
        {69,29,10,5,0},
        {42,30,1,20,240},
        {43,30,1,1,32},
        {44,30,7,1,0},
        {51,30,1,1,16},
        {52,30,1,1,136},
        {53,30,7,1,255},
        {60,30,1,1,104},
        {26,31,8,2,8},
        {34,31,1,2,16},
        {43,31,1,18,40},
        {44,31,1,18,0},
        {45,31,6,1,8},
        {51,31,2,1,0},
        {53,31,1,1,144},
        {54,31,6,1,255},
        {60,31,1,1,176},
        {45,32,1,2,16},
        {46,32,6,1,8},
        {52,32,1,1,0},
        {53,32,1,1,16},
        {54,32,1,1,224},
        {55,32,5,16,255},
        {60,32,1,1,216},
        {61,32,1,1,8},
        {62,32,1,16,0},
        {63,32,6,2,8},
        {26,33,7,1,8},
        {33,33,2,1,16},
        {46,33,7,1,8},
        {53,33,1,14,0},
        {54,33,1,1,168},
        {60,33,1,1,240},
        {61,33,1,1,32},
        {0,34,1,2,0},
        {1,34,16,2,8},
        {26,34,6,1,8},
        {32,34,3,1,16},
        {45,34,8,13,8},
        {54,34,1,11,128},
        {60,34,1,12,248},
        {61,34,1,12,40},
        {63,34,7,9,8},
        {70,34,9,9,0},
        {26,35,9,1,8},
        {0,36,2,3,0},
        {2,36,15,3,8},
        {25,36,1,1,8},
        {26,36,9,1,16},
        {35,36,1,1,8},
        {36,36,1,1,104},
        {24,37,1,1,240},
        {25,37,1,1,216},
        {26,37,9,1,224},
        {35,37,1,1,216},
        {36,37,1,1,232},
        {19,38,23,4,255},
        {0,39,5,2,0},
        {5,39,12,2,8},
        {0,41,6,4,0},
        {6,41,11,4,8},
        {19,42,5,14,255},
        {24,42,1,1,248},
        {25,42,11,1,240},
        {36,42,1,1,248},
        {37,42,5,9,255},
        {24,43,1,1,152},
        {25,43,1,1,24},
        {26,43,9,1,40},
        {35,43,1,1,32},
        {36,43,1,1,112},
        {63,43,6,1,8},
        {69,43,10,1,0},
        {24,44,1,1,136},
        {25,44,11,1,0},
        {36,44,1,1,88},
        {63,44,7,1,8},
        {70,44,9,1,0},
        {0,45,7,2,0},
        {7,45,10,1,8},
        {24,45,1,10,144},
        {25,45,1,12,0},
        {26,45,9,12,8},
        {35,45,1,12,0},
        {36,45,1,10,96},
        {54,45,1,1,136},
        {63,45,6,3,8},
        {69,45,10,3,0},
        {7,46,9,1,8},
        {16,46,2,10,0},
        {54,46,1,1,176},
        {60,46,1,1,240},
        {61,46,1,1,24},
        {0,47,10,1,0},
        {10,47,6,1,8},
        {45,47,7,1,8},
        {52,47,1,1,0},
        {53,47,1,1,24},
        {54,47,1,1,232},
        {60,47,1,1,208},
        {61,47,1,1,8},
        {0,48,11,1,0},
        {11,48,5,1,8},
        {45,48,6,1,8},
        {51,48,2,1,0},
        {53,48,1,1,168},
        {54,48,6,1,255},
        {60,48,1,1,160},
        {61,48,1,3,0},
        {62,48,6,2,8},
        {68,48,11,2,0},
        {0,49,10,1,0},
        {10,49,6,1,8},
        {43,49,1,1,24},
        {44,49,7,1,0},
        {51,49,1,1,40},
        {52,49,1,1,168},
        {53,49,7,1,255},
        {60,49,1,1,88},
        {0,50,11,1,0},
        {11,50,5,1,8},
        {42,50,1,1,248},
        {43,50,1,1,128},
        {44,50,5,1,112},
        {49,50,1,1,128},
        {50,50,1,1,176},
        {51,50,1,1,248},
        {52,50,7,1,255},
        {59,50,1,1,216},
        {60,50,1,1,8},
        {62,50,5,1,8},
        {67,50,12,2,0},
        {0,51,12,2,0},
        {12,51,4,2,8},
        {37,51,22,1,255},
        {59,51,1,1,88},
        {60,51,1,1,0},
        {61,51,6,1,8},
        {37,52,21,1,255},
        {58,52,1,1,152},
        {59,52,2,1,0},
        {61,52,5,1,8},
        {66,52,13,2,0},
        {0,53,13,2,0},
        {13,53,3,2,8},
        {37,53,20,1,255},
        {57,53,1,1,152},
        {58,53,2,1,0},
        {60,53,6,1,8},
        {37,54,18,1,255},
        {55,54,1,1,232},
        {56,54,1,1,104},
        {57,54,2,1,0},
        {59,54,6,1,8},
        {65,54,14,1,0},
        {0,55,14,1,0},
        {14,55,2,1,8},
        {18,55,1,1,200},
        {24,55,1,1,152},
        {36,55,1,1,104},
        {37,55,16,1,255},
        {53,55,1,1,208},
        {54,55,1,1,128},
        {55,55,1,1,24},
        {56,55,2,1,0},
        {58,55,6,1,8},
        {64,55,15,1,0},
        {0,56,15,1,0},
        {15,56,2,1,8},
        {17,56,1,1,0},
        {18,56,1,1,128},
        {19,56,5,1,176},
        {24,56,1,1,96},
        {36,56,1,1,64},
        {37,56,12,1,176},
        {49,56,1,1,168},
        {50,56,1,1,136},
        {51,56,1,1,96},
        {52,56,1,1,56},
        {53,56,1,1,8},
        {54,56,2,1,0},
        {56,56,7,1,8},
        {63,56,16,1,0},
        {0,57,16,2,0},
        {16,57,2,1,8},
        {18,57,7,1,0},
        {25,57,11,1,8},
        {36,57,18,1,0},
        {54,57,7,1,8},
        {61,57,18,1,0},
        {16,58,43,1,8},
        {59,58,20,2,0},
        {0,59,18,2,0},
        {18,59,41,1,8},
        {18,60,39,1,8},
        {57,60,22,2,0},
        {0,61,19,1,0},
        {19,61,38,1,8},
        {0,62,21,2,0},
        {21,62,34,2,8},
        {55,62,24,2,0},
        {0,64,24,1,0},
        {24,64,26,1,8},
        {50,64,29,2,0},
        {0,65,27,1,0},
        {27,65,20,1,8},
        {47,65,2,1,0},
        {49,65,1,1,8},
        {0,66,28,1,0},
        {28,66,19,1,8},
        {47,66,32,1,0},
        {0,67,31,1,0},
        {31,67,14,1,8},
        {45,67,34,1,0},
        {0,68,35,1,0},
        {35,68,2,1,8},
        {37,68,42,1,0},
        {0,69,79,10,0},
        {79,78,1,1,96},
        {0,79,1,1,96},
        {1,79,78,1,104},
        {79,79,1,1,176},
    }
    local flutuante = criar("TextButton", gui, {
        Name = "BotaoHD", Text = "", AutoButtonColor = false,
        Size = UDim2.fromOffset(56, 56), Position = UDim2.new(1, -14, 1, -14),
        AnchorPoint = Vector2.new(1, 1),
        BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0, ZIndex = 10,
    })
    arredondar(flutuante, 10)
    flutuante.ClipsDescendants = true
    for _, r in ipairs(pixelsHD) do
        criar("Frame", flutuante, {
            Position = UDim2.fromScale(r[1] / 80, r[2] / 80),
            Size = UDim2.fromScale(r[3] / 80, r[4] / 80),
            BackgroundColor3 = Color3.fromRGB(r[5], r[5], r[5]),
            BorderSizePixel = 0, ZIndex = 11,
        })
    end
    flutuante.Activated:Connect(function()
        painel.Visible = not painel.Visible
        if not painel.Visible then abrirMenu(false) end
    end)
    gui.Parent = playerGui

    local ligado = true
    local pendente = nil
    local codigoAtual = ""
    local digitacao = 0
    local sessoes = {}
    local ids = {}
    local vistos = {}
    for _, id in ipairs(ADMIN_IDS) do ids[id] = true end
    local TEMPO_INATIVIDADE = 10
    local TEMPO_MAXIMO = 60
    local SEPARADOR_CODIGO = "" -- MEOWL + FREE = MEOWLFREE

    local function atualizarSwitch(ativo)
        switch.Text = ativo and "ON" or "OFF"
        mainToggle.Text = ativo and "ON" or "OFF"
        switch.BackgroundColor3 = ativo and C.texto or C.superficie
        switch.TextColor3 = ativo and C.fundo or C.suave
        mainToggle.BackgroundColor3 = ativo and C.texto or C.superficie
        mainToggle.TextColor3 = ativo and C.fundo or C.suave
        ponto.BackgroundColor3 = ativo and C.texto or C.borda
        badge.Text = ativo and "LIVE" or "OFF"
    end
    local nomes = {
        code = true, codes = true, codeinput = true, codebox = true,
        codetextbox = true, inputcode = true, codigoinput = true,
        codigobox = true, inputcodigo = true, codigotextbox = true,
        codestextbox = true, codeinputbox = true,
    }
    local function acharCaixa()
        if #CAMINHO_CAIXA > 0 then
            local atual = playerGui
            for _, nome in ipairs(CAMINHO_CAIXA) do
                atual = atual and atual:FindFirstChild(nome)
            end
            if atual and atual:IsA("TextBox") and not atual:IsDescendantOf(gui) then
                return atual
            end
            return nil
        end
        local encontrada = nil
        for _, obj in ipairs(playerGui:GetDescendants()) do
            if obj:IsA("TextBox") and not obj:IsDescendantOf(gui) then
                local nome = obj.Name:lower():gsub("[^%w]", "")
                local dica = obj.PlaceholderText:lower():gsub("Ó", "ó")
                local dicaCodigo = dica:find("code", 1, true)
                    or dica:find("código", 1, true) or dica:find("codigo", 1, true)
                if nomes[nome] or dicaCodigo then
                    if encontrada then return nil end
                    encontrada = obj
                end
            end
        end
        return encontrada
    end
    local function preencher(codigo)
        if not codigo or codigo == "" or not gui.Parent then return false end
        local caixa = acharCaixa()
        if not caixa then return false end
        local ok = pcall(function() caixa.Text = codigo end)
        if ok then pendente = nil end
        return ok
    end
    local function animar(codigo, modoTeste)
        if not modoTeste and not ligado then return false end
        local caixa = acharCaixa()
        if not caixa or not gui.Parent then return false end
        digitacao = digitacao + 1
        local ok, preenchido = pcall(function()
            caixa.Text = codigo
            return caixa.Text == codigo
        end)
        if ok and preenchido and not modoTeste then pendente = nil end
        return ok and preenchido
    end
    local function limparMensagem(textoMsg)
        local limpo = textoMsg:gsub("<[^>]+>", "")
        limpo = limpo:gsub("%[[Gg][Ll][Oo][Bb][Aa][Ll]%]", "")
        return limpo:match("^%s*(.-)%s*$") or ""
    end
    local function depoisDoMarcador(textoMsg, aceitarCodeSolto)
        local minusculo = textoMsg:lower():gsub("Ó", "ó"):gsub("É", "é")
        local marcadores = {
            "%f[%a]the%s+code%s+is", "%f[%a]the%s+codes%s+are",
            "%f[%a]code%s+is", "%f[%a]o%s+código%s+é",
            "%f[%a]o%s+codigo%s+e", "%f[%a]código%s*[:=]",
            "%f[%a]codigo%s*[:=]", "%f[%a]code%s*[:=]",
        }
        for _, padrao in ipairs(marcadores) do
            local _, fim = minusculo:find(padrao)
            if fim then
                local resto = textoMsg:sub(fim + 1):gsub("^[%s%p]+", "")
                return true, resto
            end
        end
        -- Em anúncios globais, "CODE" sozinho também inicia a coleta.
        if aceitarCodeSolto then
            local _, fim = minusculo:find("%f[%w_]code%f[^%w_]")
            if fim then
                local resto = textoMsg:sub(fim + 1):gsub("^[%s%p]+", "")
                if resto:lower():match("^is%f[%W]") then
                    resto = resto:sub(3):gsub("^[%s%p]+", "")
                end
                return true, resto
            end
        end
        return false, textoMsg
    end
    local reiniciarAutoCode = function() end
    local function alternarAuto()
        ligado = not ligado
        if not ligado then
            sessoes = {}
            reiniciarAutoCode()
            pendente = nil
            digitacao = digitacao + 1
            badge.Text = "LIVE"
        end
        atualizarSwitch(ligado)
        informar(ligado and "AUTO CODE ligado." or "AUTO CODE desligado.")
    end
    switch.Activated:Connect(alternarAuto)
    mainToggle.Activated:Connect(alternarAuto)
    enviar.Text = "Preencher código no jogo"
    enviar.Activated:Connect(function()
        abrirMenu(false)
        local codigo = entrada.Text:match("^%s*([%w]+)%s*$")
        if not codigo then informar("Digite um código com letras e números.") return end
        if preencher(codigo) then
            informar("Código preenchido. Confirme o resgate no jogo.")
        else
            informar("Caixa não encontrada. Configure CAMINHO_CAIXA.")
        end
    end)
    local function criarMontadorAutoCode()
-- ModuleScript em ReplicatedStorage/AutoCode/Assembler
local Assembler = {}
Assembler.__index = Assembler

local function integer(v, min, max)
    return type(v) == "number" and v == math.floor(v) and v >= min and v <= max
end

local function validText(s, limit)
    return type(s) == "string" and #s > 0 and #s <= limit
        and not s:find("[%c]") and utf8.len(s) ~= nil
end

-- Verificação de integridade para erros acidentais, sem finalidade criptográfica.
function Assembler.Checksum(s)
    local a, b = 1, 0
    for i = 1, #s do
        a = (a + s:byte(i)) % 65521
        b = (b + a) % 65521
    end
    return b * 65536 + a
end

local function marker(s)
    if type(s) ~= "string" then return false end
    s = s:gsub("…", "..."):upper():gsub("%s+", " ")
    return s:match("^%s*THE CODE IS%s*%.?%.?%.?%s*$") ~= nil
end

function Assembler.new()
    return setmetatable({active = nil, closed = {}, order = {}}, Assembler)
end

function Assembler:_close(id)
    self.active = nil
    if self.closed[id] then return end
    self.closed[id] = true
    table.insert(self.order, id)
    if #self.order > 128 then self.closed[table.remove(self.order, 1)] = nil end
end

function Assembler:Expire(now)
    local s = self.active
    if s and (now - s.last > 20 or now - s.started > 90) then
        self:_close(s.id)
        return true
    end
    return false
end

-- Retorna código somente após End, todas as partes, tamanho e checksum válidos.
function Assembler:Push(packet, now)
    self:Expire(now)
    if type(packet) ~= "table" or not validText(packet.id, 80) then return nil end
    local id, kind = packet.id, packet.kind
    if self.closed[id] then return nil end
    if kind == "Begin" then
        if not marker(packet.message) or not integer(packet.count, 1, 64)
            or not integer(packet.bytes, 1, 256)
            or not integer(packet.checksum, 0, 4294967295) then return nil end
        local old = self.active
        if old and old.id == id then
            if old.count ~= packet.count or old.bytes ~= packet.bytes
                or old.checksum ~= packet.checksum then self:_close(id) end
            return nil
        end
        if old then self:_close(old.id) end
        self.active = {
            id = id, count = packet.count, bytes = packet.bytes, checksum = packet.checksum,
            parts = {}, received = 0, size = 0, ended = false, started = now, last = now,
        }
        return nil
    end
    local s = self.active
    if not s or s.id ~= id then return nil end
    if kind == "Part" then
        if not integer(packet.index, 1, s.count) or not validText(packet.text, 256) then
            self:_close(id)
            return nil
        end
        local previous = s.parts[packet.index]
        if previous then
            if previous ~= packet.text then self:_close(id) end
            return nil
        end
        s.parts[packet.index] = packet.text
        s.received = s.received + 1
        s.size = s.size + #packet.text
        s.last = now
        if s.size > s.bytes then self:_close(id); return nil end
    elseif kind == "End" then
        s.ended = true
    else
        return nil
    end
    if not s.ended or s.received ~= s.count then return nil end
    local code = table.concat(s.parts, "", 1, s.count)
    local valid = #code == s.bytes and Assembler.Checksum(code) == s.checksum
    self:_close(id)
    if valid then return code end
    return nil
end

return Assembler

    end
    local Assembler = criarMontadorAutoCode()
    local ReplicatedStorage = game:GetService("ReplicatedStorage")
    local assembler = Assembler.new()
    local fila, naFila, concluidos, ordemConcluidos = {}, {}, {}, {}
    local autoAtivo = true
    local fonte, conexaoFonte
    local ultimoDiagnostico = 0
    local function reiniciarFila()
        assembler = Assembler.new()
        contadorPartes.Text = "0/0"
        table.clear(fila)
        table.clear(naFila)
    end
    reiniciarAutoCode = reiniciarFila

    local function resolver(caminho)
        if #caminho == 0 then return nil end
        local obj = playerGui
        for _, nome in ipairs(caminho) do
            obj = obj and obj:FindFirstChild(nome)
        end
        return obj
    end
    local function abrirEPreencher(codigo)
        if not gui.Parent or not ligado or testeAberto then return false end
        -- Caminhos devem ser fornecidos pelo criador da interface.
        local tela = resolver(CAMINHO_TELA_CODIGOS)
        local aba = resolver(CAMINHO_ABA_CODIGOS)
        local caixa = resolver(CAMINHO_CAIXA)
        if not tela or not tela:IsA("ScreenGui") or not aba or not aba:IsA("GuiObject")
            or not caixa or not caixa:IsA("TextBox") or caixa:IsDescendantOf(gui)
            or not aba:IsDescendantOf(tela) or not caixa:IsDescendantOf(aba) then
            return false
        end
        tela.Enabled = true
        aba.Visible = true
        local atual = caixa.Parent
        while atual and atual ~= tela do
            if atual:IsA("GuiObject") and not atual.Visible then return false end
            atual = atual.Parent
        end
        if atual ~= tela then return false end
        caixa.Text = codigo
        if caixa.Text ~= codigo then return false end
        codigoAtual = codigo
        entrada.Text = codigo
        informar("AUTO CODE preenchido. Confirme o resgate no jogo.")
        return true
    end
    local function marcarConcluido(codigo)
        concluidos[codigo] = true
        table.insert(ordemConcluidos, codigo)
        if #ordemConcluidos > 128 then
            concluidos[table.remove(ordemConcluidos, 1)] = nil
        end
    end
    local function receber(packet)
        if not autoAtivo or not ligado or testeAberto then return end
        local anterior = assembler.active
        local codigo = assembler:Push(packet, os.clock())
        local progresso = assembler.active or anterior
        if progresso then
            contadorPartes.Text = tostring(progresso.received) .. "/" .. tostring(progresso.count)
        end
        if assembler.active and assembler.active ~= anterior then
            badge.Text = "ALERTA"
            informar("AUTO CODE: anúncio iniciado; aguardando partes.")
        elseif anterior and not assembler.active and not codigo then
            badge.Text = "LIVE"
            informar("AUTO CODE: anúncio rejeitado.")
        end
        if not codigo then return end
        if concluidos[codigo] or naFila[codigo] then return end
        local ok, preenchido = pcall(abrirEPreencher, codigo)
        if ok and preenchido then
            marcarConcluido(codigo)
            badge.Text = "LIVE"
            return
        end
        if #fila >= 8 then informar("AUTO CODE: fila cheia."); return end
        naFila[codigo] = true
        table.insert(fila, {codigo = codigo, prazo = os.clock() + 30})
        badge.Text = "ALERTA"
        informar("AUTO CODE: sequência completa e validada.")
    end
    local function conectarFonte()
        local pasta = ReplicatedStorage:FindFirstChild("AutoCode")
        local remote = pasta and pasta:FindFirstChild("Announcements")
        if not remote or not remote:IsA("RemoteEvent") or fonte == remote then return end
        if conexaoFonte then conexaoFonte:Disconnect() end
        fonte = remote
        conexaoFonte = remote.OnClientEvent:Connect(receber)
        informar("AUTO CODE conectado à integração oficial.")
    end
    local conexaoEntrada = ReplicatedStorage.DescendantAdded:Connect(function(obj)
        if obj.Name == "Announcements" then task.defer(conectarFonte) end
    end)
    local conexaoSaida = ReplicatedStorage.DescendantRemoving:Connect(function(obj)
        if obj == fonte then
            if conexaoFonte then conexaoFonte:Disconnect(); conexaoFonte = nil end
            fonte = nil
            reiniciarFila()
        end
    end)
    conectarFonte()
    if not fonte then
        informar("AUTO CODE sem conexão com o servidor. Confira AutoCode/Announcements.")
    end
    task.defer(function()
        while autoAtivo and gui.Parent do
            if assembler:Expire(os.clock()) and ligado then
                badge.Text = "LIVE"
                informar("AUTO CODE: anúncio incompleto expirou.")
            end
            if ligado and not testeAberto and fila[1] then
                local item = fila[1]
                if os.clock() > item.prazo then
                    naFila[item.codigo] = nil
                    table.remove(fila, 1)
                    badge.Text = "LIVE"
                    informar("AUTO CODE: configure os caminhos da interface.")
                else
                    local ok, preenchido = pcall(abrirEPreencher, item.codigo)
                    if ok and preenchido then
                        naFila[item.codigo] = nil
                        marcarConcluido(item.codigo)
                        table.remove(fila, 1)
                        badge.Text = "LIVE"
                    end
                end
            end
            task.wait(0.5)
        end
    end)
    local function pararAutoCode()
        autoAtivo = false
        if conexaoFonte then conexaoFonte:Disconnect(); conexaoFonte = nil end
        conexaoEntrada:Disconnect()
        conexaoSaida:Disconnect()
        reiniciarFila()
    end
    atualizarSwitch(true)

    -- Texto livre serve apenas como diagnóstico. O preenchimento exige
    -- Begin/Part/End autenticados pela integração do servidor.
    local function processarAviso(chave, textoMsg, global)
        if not ligado or testeAberto then return end
        if textoMsg:upper():find("THE%s+CODE%s+IS") and os.clock() - ultimoDiagnostico > 5 then
            ultimoDiagnostico = os.clock()
            informar("Aviso textual detectado. O AUTO CODE exige a integração do servidor.")
        end
    end
    local chatConexao = Chat.MessageReceived:Connect(function(msg)
        if fonte or not ligado or testeAberto then return end
        processarAviso(nil, limparMensagem(msg.Text or ""), true)
    end)
    local observados = {}
    local function observarAviso(obj)
        if not (obj:IsA("TextLabel") or obj:IsA("TextButton"))
            or obj:IsDescendantOf(gui) or observados[obj] then return end
        local function verificar()
            if fonte or not ligado or testeAberto or not obj.Parent then return end
            local t = limparMensagem(obj.Text or "")
            if t:upper():find("THE%s+CODE%s+IS") then
                processarAviso(obj, t, true)
            end
        end
        observados[obj] = obj:GetPropertyChangedSignal("Text"):Connect(verificar)
        task.defer(verificar)
    end
    local caixaConexao = playerGui.DescendantAdded:Connect(observarAviso)
    local remocaoVisual = playerGui.DescendantRemoving:Connect(function(obj)
        if observados[obj] then
            observados[obj]:Disconnect()
            observados[obj] = nil
        end
    end)
    local diagnosticoAtivo = true
    task.defer(function()
        for i, obj in ipairs(playerGui:GetDescendants()) do
            if not diagnosticoAtivo then return end
            observarAviso(obj)
            if i % 500 == 0 then task.wait() end
        end
    end)
    gui.Destroying:Connect(function()
        diagnosticoAtivo = false
        remocaoVisual:Disconnect()
        for obj, conexao in pairs(observados) do
            conexao:Disconnect()
            observados[obj] = nil
        end
    end)
    atualizarSwitch(true)




    executarModulo("Teste", function()
    -- Simulador local. Não envia mensagens nem altera a caixa do jogo.
    local teste = quadro(detalhes, UDim2.new(1, 0, 0, 294),
        UDim2.fromOffset(0, 42), Color3.fromRGB(24, 24, 29))
    teste:SetAttribute("AbaInterna", "Teste")
    teste.ZIndex = 8
    teste.Visible = false
    arredondar(teste, 10)
    local function rotuloTeste(t, x, y, w, h)
        local l = texto("TextLabel", teste, t, UDim2.fromOffset(w, h),
            UDim2.fromOffset(x, y))
        l.TextXAlignment = Enum.TextXAlignment.Left
        l.TextSize = 12
        return l
    end
    local function campoTeste(t, x, y)
        local c = texto("TextBox", teste, t, UDim2.fromOffset(316, 30),
            UDim2.fromOffset(x, y))
        c.BackgroundTransparency = 0
        c.BackgroundColor3 = Color3.fromRGB(40, 40, 46)
        c.ClearTextOnFocus = false
        c.TextXAlignment = Enum.TextXAlignment.Left
        arredondar(c, 5)
        return c
    end
    rotuloTeste("Mensagem do administrador", 12, 4, 260, 20)
    local avisoInput = campoTeste("THE CODE IS...", 12, 26)
    local mostrar = botao(teste, "Mostrar aviso", UDim2.fromOffset(150, 28),
        UDim2.fromOffset(12, 62))
    local voltar = botao(teste, "Voltar", UDim2.fromOffset(92, 28),
        UDim2.fromOffset(236, 62))
    rotuloTeste("Trecho do código", 12, 94, 260, 20)
    local trechoInput = campoTeste("", 12, 116)
    trechoInput.PlaceholderText = "Ex.: MEOWL ou FREE"
    local adicionarTeste = botao(teste, "Adicionar trecho", UDim2.fromOffset(150, 28),
        UDim2.fromOffset(12, 152))
    local limparTeste = botao(teste, "Limpar", UDim2.fromOffset(92, 28),
        UDim2.fromOffset(236, 152))
    local resultadoTeste = rotuloTeste("Código de teste: —", 12, 186, 316, 60)
    resultadoTeste.TextWrapped = true
    resultadoTeste.TextYAlignment = Enum.TextYAlignment.Top

    local banner = quadro(gui, UDim2.fromOffset(180, 44),
        UDim2.new(0.5, 0, 0.10, 0), Color3.fromRGB(15, 15, 18))
    banner.AnchorPoint = Vector2.new(0.5, 0)
    banner.BackgroundTransparency = 1
    banner.ZIndex = 20
    banner.Visible = false
    local avatar = criar("ImageLabel", banner, {
        Size = UDim2.fromOffset(36, 36), Position = UDim2.fromOffset(0, 4),
        BackgroundTransparency = 1, Image = "", ZIndex = 21,
    })
    local avatarFallback = texto("TextLabel", avatar, "BT",
        UDim2.fromScale(1, 1), UDim2.fromOffset(0, 0))
    avatarFallback.TextStrokeTransparency = 0
    avatarFallback.Font = Enum.Font.GothamBold
    avatarFallback.ZIndex = 22
    task.spawn(function()
        local ok, id = pcall(function()
            return Players:GetUserIdFromNameAsync("bezk_tkk")
        end)
        if not ok then
            warn("[Auto-Coder] Não foi possível localizar bezk_tkk.")
            return
        end
        for _ = 1, 3 do
            local carregou, imagem, pronta = pcall(function()
                return Players:GetUserThumbnailAsync(id, Enum.ThumbnailType.AvatarThumbnail,
                    Enum.ThumbnailSize.Size100x100)
            end)
            if carregou and imagem and imagem ~= "" and avatar.Parent then
                avatar.Image = imagem
                avatarFallback.Visible = false
                if pronta then break end
            end
            task.wait(1)
        end
    end)
    local bandeira = texto("TextLabel", banner, "🇧🇷", UDim2.fromOffset(38, 36),
        UDim2.fromOffset(40, 4))
    bandeira.TextSize = 27
    bandeira.ZIndex = 21
    local bannerTexto = texto("TextLabel", banner, "", UDim2.new(1, -82, 1, 0),
        UDim2.fromOffset(82, 0))
    bannerTexto.Font = Enum.Font.GothamBlack
    bannerTexto.TextScaled = true
    bannerTexto.TextColor3 = Color3.new(1, 1, 1)
    bannerTexto.TextStrokeColor3 = Color3.new(0, 0, 0)
    bannerTexto.TextStrokeTransparency = 0
    bannerTexto.TextXAlignment = Enum.TextXAlignment.Left
    local contornoFrase = criar("UIStroke", bannerTexto, {
        ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual,
        Color = Color3.new(0, 0, 0), Thickness = 2.5, Enabled = false,
    })
    local selo = texto("TextLabel", banner, "TESTE LOCAL", UDim2.fromOffset(90, 14),
        UDim2.fromOffset(0, -12))
    selo.TextSize = 9
    selo.TextStrokeTransparency = 0
    local textService = game:GetService("TextService")
    local versaoBanner = 0
    local function exibirBanner(msg)
        versaoBanner = versaoBanner + 1
        local versao = versaoBanner
        local destaque = msg:upper():find("THE CODE IS", 1, true) ~= nil
        local fonte = destaque and Enum.Font.LuckiestGuy or Enum.Font.GothamBlack
        bannerTexto.Font = fonte
        contornoFrase.Enabled = destaque
        local largura = math.clamp(#msg * 20, 34, 520)
        local ok, medida = pcall(function()
            return textService:GetTextSize(msg, 32, fonte, Vector2.new(520, 44))
        end)
        if ok then largura = math.clamp(math.ceil(medida.X) + 6, 34, 520) end
        banner.Size = UDim2.fromOffset(82 + largura, 44)
        bannerTexto.Text = msg
        banner.Visible = true
        task.delay(tempoAviso, function()
            if versaoBanner == versao and banner.Parent then banner.Visible = false end
        end)
    end
    local partesTeste = {}
    local emTeste = false
    local pendenteTeste = nil
    local function preencherTeste(codigo)
        pendenteTeste = codigo
        if animar(codigo, true) then
            pendenteTeste = nil
            return true
        end
        return false
    end
    local conexaoTeste = playerGui.DescendantAdded:Connect(function(obj)
        if pendenteTeste and obj:IsA("TextBox") then
            task.defer(function()
                if pendenteTeste and gui.Parent then preencherTeste(pendenteTeste) end
            end)
        end
    end)
    gui.Destroying:Connect(function()
        pendenteTeste = nil
        conexaoTeste:Disconnect()
    end)
    local function atualizarTeste()
        local codigo = table.concat(partesTeste, SEPARADOR_CODIGO)
        resultadoTeste.Text = "Código de teste: " .. (codigo ~= "" and codigo or "—")
    end
    mostrar.Activated:Connect(function()
        local msg = avisoInput.Text:match("^%s*(.-)%s*$")
        if msg == "" then return end
        local iniciou = depoisDoMarcador(msg, true)
        partesTeste = {}
        pendenteTeste = nil
        digitacao = digitacao + 1
        emTeste = iniciou
        atualizarTeste()
        exibirBanner(msg)
        if not iniciou then
            resultadoTeste.Text = "Aviso exibido. Use THE CODE IS... para iniciar a coleta."
        end
    end)
    adicionarTeste.Activated:Connect(function()
        if not emTeste then
            resultadoTeste.Text = "Mostre primeiro um aviso com THE CODE IS..."
            return
        end
        local novas = {}
        for palavra in trechoInput.Text:gmatch("[%w]+") do
            if #palavra > 32 then return end
            table.insert(novas, palavra)
        end
        if #novas == 0 then return end
        local unido = table.concat(partesTeste, SEPARADOR_CODIGO)
        local extra = table.concat(novas, SEPARADOR_CODIGO)
        if #unido + #extra > 128 then
            resultadoTeste.Text = "Limite de 128 caracteres atingido."
            return
        end
        for _, p in ipairs(novas) do table.insert(partesTeste, p) end
        trechoInput.Text = ""
        atualizarTeste()
        local codigo = table.concat(partesTeste, SEPARADOR_CODIGO)
        exibirBanner(codigo)
        if preencherTeste(codigo) then
            resultadoTeste.Text = "Digitando no jogo: " .. codigo
        else
            resultadoTeste.Text = "Código salvo. Abra a aba Codes do jogo: " .. codigo
        end
    end)
    limparTeste.Activated:Connect(function()
        partesTeste, emTeste = {}, false
        pendenteTeste = nil
        digitacao = digitacao + 1
        trechoInput.Text = ""
        banner.Visible = false
        versaoBanner = versaoBanner + 1
        atualizarTeste()
    end)
    voltar.Activated:Connect(function()
        teste.Visible = false
        testeAberto = false
    end)
    testeBtn.Activated:Connect(function()
        if teste.Visible then
            teste.Visible = false
            testeAberto = false
            return
        end
        selecionarAba("Teste")
        reiniciarAutoCode()
        pendente = nil
        digitacao = digitacao + 1
        badge.Text = "LIVE"
    end)


    end)
    executarModulo("Evento", function()
    -- Nomes configuráveis conforme os objetos do evento no jogo.
    local EVENTOS = { croincrona = true, coincrona = true, crowncorona = true }
    local PRESENTES = {
        gift = true, giftbox = true, fallinggift = true, present = true,
        presentbox = true, fallingpresent = true, presente = true,
    }
    local PRESENCA_ATIVA_EVENTO = true
    local INTERVALO_TELEPORTE = 0.35
    local ALTURA_CHEGADA = 3
    local ativoColeta, eventoAtivo = false, false
    local totalTeleportes = 0
    local eventos = setmetatable({}, {__mode = "k"})
    local presentes = setmetatable({}, {__mode = "k"})
    local visitados = setmetatable({}, {__mode = "k"})
    local function nomeNormal(nome)
        return (nome:lower():gsub("[^%w]", ""))
    end
    local function registrar(obj)
        local nome = nomeNormal(obj.Name)
        if EVENTOS[nome] then eventos[obj] = true end
        if not PRESENTES[nome] or not (obj:IsA("Model") or obj:IsA("BasePart")) then return end
        local pai = obj.Parent
        while pai and pai ~= workspace do
            if PRESENTES[nomeNormal(pai.Name)] and (pai:IsA("Model") or pai:IsA("BasePart")) then
                return
            end
            pai = pai.Parent
        end
        presentes[obj] = {y = nil}
    end
    local function sinalAtivo(obj)
        if obj:IsA("BoolValue") then return obj.Value end
        for _, atributo in ipairs({"Active", "Enabled", "IsActive"}) do
            local valor = obj:GetAttribute(atributo)
            if typeof(valor) == "boolean" then return valor end
        end
        return PRESENCA_ATIVA_EVENTO and obj:IsDescendantOf(workspace)
    end
    local function detectarEvento()
        for _, atributo in ipairs({"CurrentEvent", "ActiveEvent", "EventName"}) do
            local valor = workspace:GetAttribute(atributo)
            if typeof(valor) == "string" and EVENTOS[nomeNormal(valor)] then return true end
        end
        for obj in pairs(eventos) do
            if obj.Parent and sinalAtivo(obj) then return true end
        end
        return false
    end
    local function parteDoPresente(obj, dados)
        if obj:IsA("BasePart") then return obj end
        if obj.PrimaryPart then return obj.PrimaryPart end
        if dados.parte and dados.parte:IsDescendantOf(obj) then return dados.parte end
        dados.parte = obj:FindFirstChildWhichIsA("BasePart", true)
        return dados.parte
    end
    eventoBtn = botaoPreto(detalhes, "Evento", UDim2.fromOffset(150, 28),
        UDim2.fromOffset(178, 262))
    local abaEvento = quadro(detalhes, UDim2.new(1, 0, 0, 294),
        UDim2.fromOffset(0, 42), Color3.fromRGB(24, 24, 29))
    abaEvento:SetAttribute("AbaInterna", "Evento")
    abaEvento.ZIndex = 9
    abaEvento.Visible = false
    arredondar(abaEvento, 10)
    local tituloEvento = texto("TextLabel", abaEvento, "Evento Croin Crona",
        UDim2.new(1, -24, 0, 28), UDim2.fromOffset(12, 8))
    tituloEvento.TextXAlignment = Enum.TextXAlignment.Left
    tituloEvento.Font = Enum.Font.GothamBold
    local alternarEvento = botao(abaEvento, "Ativar teleporte automático",
        UDim2.new(1, -24, 0, 34), UDim2.fromOffset(12, 42))
    local estadoEvento = texto("TextLabel", abaEvento, "Verificando evento...",
        UDim2.new(1, -24, 0, 82), UDim2.fromOffset(12, 82))
    estadoEvento.TextWrapped = true
    estadoEvento.TextXAlignment = Enum.TextXAlignment.Left
    local voltarEvento = botao(abaEvento, "Voltar", UDim2.new(1, -24, 0, 30),
        UDim2.fromOffset(12, 218))
    eventoBtn.Activated:Connect(function()
        selecionarAba("Evento")
    end)
    voltarEvento.Activated:Connect(function() abaEvento.Visible = false end)
    alternarEvento.Activated:Connect(function()
        ativoColeta = not ativoColeta
        visitados = setmetatable({}, {__mode = "k"})
        alternarEvento.Text = ativoColeta and "Desativar teleporte automático"
            or "Ativar teleporte automático"
    end)
    local conexaoMundo = workspace.DescendantAdded:Connect(registrar)
    local encerrado = false
    gui.Destroying:Connect(function()
        encerrado = true
        ativoColeta = false
        conexaoMundo:Disconnect()
    end)
    task.defer(function()
        local itens = workspace:GetDescendants()
        for i, obj in ipairs(itens) do
            if encerrado then return end
            registrar(obj)
            if i % 1000 == 0 then task.wait() end
        end
    end)
    local ultimoTeleporte = 0
    task.defer(function()
        while not encerrado and gui.Parent do
            local anteriorEvento = eventoAtivo
            eventoAtivo = detectarEvento()
            if anteriorEvento ~= eventoAtivo then
                visitados = setmetatable({}, {__mode = "k"})
                totalTeleportes = 0
            end
            local candidato, parteCandidata, menorY = nil, nil, math.huge
            if eventoAtivo and ativoColeta then
                for obj, dados in pairs(presentes) do
                    if obj:IsDescendantOf(workspace) then
                        local parte = parteDoPresente(obj, dados)
                        if parte then
                            local y = parte.Position.Y
                            local caindo = dados.y and (dados.y - y) > 0.15
                            if parte.AssemblyLinearVelocity.Y < -1 then
                                caindo = true
                            end
                            dados.y = y
                            if caindo and not visitados[obj] and y < menorY then
                                candidato, parteCandidata, menorY = obj, parte, y
                            end
                        end
                    else
                        presentes[obj] = nil
                    end
                end
                if candidato and os.clock() - ultimoTeleporte >= INTERVALO_TELEPORTE then
                    local personagem = jogador.Character
                    local humanoide = personagem and personagem:FindFirstChildOfClass("Humanoid")
                    if personagem and humanoide and humanoide.Health > 0 then
                        local ok = pcall(function()
                            local pos = parteCandidata.Position + Vector3.new(0, ALTURA_CHEGADA, 0)
                            personagem:PivotTo(CFrame.new(pos))
                        end)
                        if ok then
                            visitados[candidato] = true
                            totalTeleportes = totalTeleportes + 1
                            ultimoTeleporte = os.clock()
                        end
                    end
                end
            end
            estadoEvento.Text = "Evento: " .. (eventoAtivo and "ativo" or "aguardando")
                .. "\nTeleporte: " .. (ativoColeta and "ligado" or "desligado")
                .. "\nTeleportes nesta rodada: " .. totalTeleportes
            task.wait(0.15)
        end
    end)

    end)
    executarModulo("Movimento", function()
    -- Controles locais de movimento. A experiência pode limitar esses efeitos.
    local Run = game:GetService("RunService")
    local anti, voando, saltoInfinito = false, false, false
    local soTronco = false
    local visTronco = {}
    local humTronco, distanciaTronco
    local velocidade, alturaSalto = 50, 50
    local conexoesMov, contatos = {}, {}
    local personagemAtual, humanoideAtual, raizAtual
    local anexo, impulso, plataformaAnterior, rotacaoAnterior
    local restaurarAnti, versaoAnti = nil, 0
    local saltoPressionado, proximoSalto = false, 0
    local movimentos = quadro(detalhes, UDim2.new(1, 0, 0, 294),
        UDim2.fromOffset(0, 42), Color3.fromRGB(24, 24, 29))
    movimentos:SetAttribute("AbaInterna", "Movimento")
    movimentos.ZIndex = 10
    movimentos.Visible = false
    arredondar(movimentos, 10)
    movimentoBtn = botaoPreto(detalhes, "Movimento", UDim2.new(1, -24, 0, 28),
        UDim2.fromOffset(12, 298))
    movimentoBtn.Activated:Connect(function()
        selecionarAba("Movimento")
    end)
    local tituloMov = texto("TextLabel", movimentos, "Movimento",
        UDim2.new(1, -24, 0, 24), UDim2.fromOffset(12, 6))
    tituloMov.Font = Enum.Font.GothamBold
    tituloMov.TextXAlignment = Enum.TextXAlignment.Left
    local botAnti = botao(movimentos, "", UDim2.new(1, -24, 0, 28), UDim2.fromOffset(12, 34))
    local botFly = botao(movimentos, "", UDim2.new(1, -24, 0, 28), UDim2.fromOffset(12, 66))
    local botPulo = botao(movimentos, "", UDim2.new(1, -24, 0, 28), UDim2.fromOffset(12, 130))
    local function campoNumero(rotulo, y, valor)
        local l = texto("TextLabel", movimentos, rotulo, UDim2.fromOffset(205, 28),
            UDim2.fromOffset(12, y))
        l.TextXAlignment = Enum.TextXAlignment.Left
        local c = texto("TextBox", movimentos, tostring(valor), UDim2.fromOffset(94, 26),
            UDim2.fromOffset(234, y + 1))
        c.BackgroundTransparency = 0
        c.BackgroundColor3 = Color3.fromRGB(45, 45, 52)
        c.ClearTextOnFocus = false
        arredondar(c, 5)
        return c
    end
    local campoVel = campoNumero("Velocidade do voo", 98, velocidade)
    local campoAlt = campoNumero("Altura do salto (studs)", 162, alturaSalto)
    campoVel.FocusLost:Connect(function()
        velocidade = math.clamp(tonumber(campoVel.Text) or velocidade, 1, 250)
        campoVel.Text = tostring(velocidade)
    end)
    campoAlt.FocusLost:Connect(function()
        alturaSalto = math.floor(math.clamp(tonumber(campoAlt.Text) or alturaSalto, 1, 5000))
        campoAlt.Text = tostring(alturaSalto)
    end)
    local dicasMov = texto("TextLabel", movimentos,
        "Voo: WASD, espaço sobe, E desce. Salto: segure espaço.",
        UDim2.new(1, -24, 0, 26), UDim2.fromOffset(12, 224))
    local botTronco = botao(movimentos, "", UDim2.new(1, -24, 0, 28),
        UDim2.fromOffset(12, 194))
    dicasMov.TextWrapped = true
    dicasMov.TextSize = 12
    dicasMov.TextXAlignment = Enum.TextXAlignment.Left
    local voltarMov = botao(movimentos, "Voltar", UDim2.new(1, -24, 0, 30),
        UDim2.fromOffset(12, 260))
    voltarMov.Activated:Connect(function() movimentos.Visible = false end)
    local function atualizarMov()
        local function estado(b, nome, ligadoAgora)
            b.Text = nome .. (ligadoAgora and " — ON" or " — OFF")
            b.BackgroundColor3 = ligadoAgora and Color3.fromRGB(65, 65, 68)
                or Color3.fromRGB(45, 45, 52)
        end
        estado(botAnti, "Anti-ragdoll local", anti)
        estado(botFly, "Fly", voando)
        estado(botPulo, "Infinite jump", saltoInfinito)
        estado(botTronco, "Só tronco", soTronco)
    end
    local function pararVoo()
        voando = false
        if impulso then impulso:Destroy(); impulso = nil end
        if anexo then anexo:Destroy(); anexo = nil end
        if humanoideAtual and humanoideAtual.Parent then
            if plataformaAnterior ~= nil then humanoideAtual.PlatformStand = plataformaAnterior end
            if rotacaoAnterior ~= nil then humanoideAtual.AutoRotate = rotacaoAnterior end
        end
        plataformaAnterior, rotacaoAnterior = nil, nil
    end
    local function ehTronco(p)
        return p and p:IsA("BasePart") and p.Parent == personagemAtual
            and (p.Name == "Torso" or p.Name == "UpperTorso" or p.Name == "LowerTorso")
    end
    local function aplicarItemTronco(obj)
        if not soTronco or restaurarAnti or visTronco[obj] then return end
        local propriedade, valor
        if obj:IsA("BasePart") and not ehTronco(obj) then
            propriedade, valor = "LocalTransparencyModifier", 1
        elseif obj:IsA("Decal") and not ehTronco(obj.Parent) then
            propriedade, valor = "LocalTransparencyModifier", 1
        elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam")
            or obj:IsA("Highlight") or obj:IsA("BillboardGui") or obj:IsA("SurfaceGui") then
            propriedade, valor = "Enabled", false
        end
        if propriedade then
            visTronco[obj] = {propriedade, obj[propriedade]}
            obj[propriedade] = valor
        end
    end
    local function restaurarTronco()
        for obj, dados in pairs(visTronco) do
            if obj.Parent then obj[dados[1]] = dados[2] end
        end
        visTronco = {}
        if humTronco and humTronco.Parent then humTronco.DisplayDistanceType = distanciaTronco end
        humTronco, distanciaTronco = nil, nil
    end
    local function aplicarTronco()
        if not soTronco or restaurarAnti or not personagemAtual then return end
        if humanoideAtual and not humTronco then
            humTronco, distanciaTronco = humanoideAtual, humanoideAtual.DisplayDistanceType
            humanoideAtual.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
        end
        for _, obj in ipairs(personagemAtual:GetDescendants()) do aplicarItemTronco(obj) end
    end
    botTronco.Activated:Connect(function()
        soTronco = not soTronco
        if not restaurarAnti then
            if soTronco then aplicarTronco() else restaurarTronco() end
        end
        atualizarMov()
    end)
    local function restaurarProtecao()
        versaoAnti = versaoAnti + 1
        if restaurarAnti then
            restaurarAnti()
            restaurarAnti = nil
            if soTronco then aplicarTronco() else restaurarTronco() end
        end
    end
    local function proteger()
        if not anti or not personagemAtual or not humanoideAtual then return end
        if not restaurarAnti then
            local hum = humanoideAtual
            local partes = {}
            for _, p in ipairs(personagemAtual:GetDescendants()) do
                if p:IsA("BasePart") then
                    partes[p] = p.LocalTransparencyModifier
                    p.LocalTransparencyModifier = 1
                end
            end
            local estados = {}
            for _, estado in ipairs({Enum.HumanoidStateType.FallingDown, Enum.HumanoidStateType.Ragdoll}) do
                estados[estado] = hum:GetStateEnabled(estado)
                hum:SetStateEnabled(estado, false)
            end
            local distancia = hum.DisplayDistanceType
            hum.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
            restaurarAnti = function()
                for p, valor in pairs(partes) do
                    if p.Parent then p.LocalTransparencyModifier = valor end
                end
                if hum.Parent then
                    for estado, valor in pairs(estados) do hum:SetStateEnabled(estado, valor) end
                    hum.DisplayDistanceType = distancia
                end
            end
        end
        if humanoideAtual:GetState() == Enum.HumanoidStateType.FallingDown
            or humanoideAtual:GetState() == Enum.HumanoidStateType.Ragdoll then
            humanoideAtual:ChangeState(Enum.HumanoidStateType.GettingUp)
        end
        versaoAnti = versaoAnti + 1
        local v = versaoAnti
        task.delay(1, function()
            if versaoAnti == v then restaurarProtecao() end
        end)
    end
    local nomesTaco = { taco = true, bat = true, baseballbat = true, slapbat = true }
    -- HealthChanged não informa a origem do dano. A correlação é local e aproximada.
    local janelaContato, janelaOrdemInversa = 0.6, 0.2
    local ultimoContato, ultimoDano = -math.huge, -math.huge
    local function ativarPorDano()
        ultimoContato, ultimoDano = -math.huge, -math.huge
        proteger()
    end
    local function toquePersonagem(hit)
        if not anti or not hit then return end
        local ferramenta = hit:FindFirstAncestorOfClass("Tool")
        if not ferramenta then return end
        local nome = ferramenta.Name:lower():gsub("[^%w]", "")
        local dono = ferramenta.Parent and ferramenta.Parent:IsA("Model")
            and Players:GetPlayerFromCharacter(ferramenta.Parent)
        if not nomesTaco[nome] or not dono or dono == jogador then return end
        local agora = os.clock()
        ultimoContato = agora
        if agora - ultimoDano <= janelaOrdemInversa then ativarPorDano() end
    end
    local function conectarDano(hum)
        local vidaAnterior = hum.Health
        table.insert(contatos, hum.HealthChanged:Connect(function(vida)
            local perdeuVida = vida < vidaAnterior
            vidaAnterior = vida
            if not anti or not perdeuVida or vida <= 0 then return end
            local agora = os.clock()
            ultimoDano = agora
            if agora - ultimoContato <= janelaContato then ativarPorDano() end
        end))
    end
    local function limparContatos()
        for _, c in ipairs(contatos) do c:Disconnect() end
        contatos = {}
    end
    local function ligarPersonagem(char)
        pararVoo()
        restaurarProtecao()
        restaurarTronco()
        limparContatos()
        personagemAtual, humanoideAtual, raizAtual = char, nil, nil
        if not char then return end
        local hum = char:WaitForChild("Humanoid", 10)
        local raiz = char:WaitForChild("HumanoidRootPart", 10)
        if jogador.Character ~= char or not hum or not raiz then return end
        humanoideAtual, raizAtual = hum, raiz
        ultimoContato, ultimoDano = -math.huge, -math.huge
        conectarDano(hum)
        aplicarTronco()
        local function conectar(p)
            aplicarItemTronco(p)
            if p:IsA("BasePart") then table.insert(contatos, p.Touched:Connect(toquePersonagem)) end
        end
        for _, p in ipairs(char:GetDescendants()) do conectar(p) end
        table.insert(contatos, char.DescendantAdded:Connect(conectar))
    end
    botAnti.Activated:Connect(function()
        anti = not anti
        ultimoContato, ultimoDano = -math.huge, -math.huge
        if not anti then restaurarProtecao() end
        atualizarMov()
    end)
    botFly.Activated:Connect(function()
        if voando then
            pararVoo()
        elseif humanoideAtual and raizAtual and humanoideAtual.Health > 0 then
            plataformaAnterior, rotacaoAnterior = humanoideAtual.PlatformStand, humanoideAtual.AutoRotate
            humanoideAtual.PlatformStand = true
            humanoideAtual.AutoRotate = false
            anexo = Instance.new("Attachment")
            anexo.Name = "MovimentoAttachment"
            anexo.Parent = raizAtual
            impulso = Instance.new("LinearVelocity")
            impulso.Attachment0 = anexo
            impulso.RelativeTo = Enum.ActuatorRelativeTo.World
            impulso.MaxForce = math.huge
            impulso.VectorVelocity = Vector3.zero
            impulso.Parent = raizAtual
            voando = true
        end
        atualizarMov()
    end)
    botPulo.Activated:Connect(function()
        saltoInfinito = not saltoInfinito
        saltoPressionado, proximoSalto = false, 0
        atualizarMov()
    end)
    table.insert(conexoesMov, Input.InputBegan:Connect(function(i, processado)
        if i.KeyCode == Enum.KeyCode.Space and not processado then saltoPressionado = true end
    end))
    table.insert(conexoesMov, Input.InputEnded:Connect(function(i)
        if i.KeyCode == Enum.KeyCode.Space then saltoPressionado = false end
    end))
    table.insert(conexoesMov, jogador.CharacterAdded:Connect(ligarPersonagem))
    table.insert(conexoesMov, jogador.CharacterRemoving:Connect(function()
        pararVoo()
        restaurarProtecao()
        restaurarTronco()
        limparContatos()
        personagemAtual, humanoideAtual, raizAtual = nil, nil, nil
        atualizarMov()
    end))
    table.insert(conexoesMov, Run.Heartbeat:Connect(function()
        if not raizAtual or not raizAtual.Parent or not humanoideAtual or humanoideAtual.Health <= 0 then return end
        if Input:GetFocusedTextBox() then
            if impulso then impulso.VectorVelocity = Vector3.zero end
            saltoPressionado = false
            return
        end
        if voando and impulso then
            local camera = workspace.CurrentCamera
            if not camera then return end
            local frente = Vector3.new(camera.CFrame.LookVector.X, 0, camera.CFrame.LookVector.Z)
            if frente.Magnitude < 0.01 then frente = Vector3.new(0, 0, -1) else frente = frente.Unit end
            local direita = Vector3.new(-frente.Z, 0, frente.X)
            local function tecla(k) return Input:IsKeyDown(k) and 1 or 0 end
            local dir = frente * (tecla(Enum.KeyCode.W) - tecla(Enum.KeyCode.S))
                + direita * (tecla(Enum.KeyCode.D) - tecla(Enum.KeyCode.A))
                + Vector3.new(0, tecla(Enum.KeyCode.Space) - tecla(Enum.KeyCode.E), 0)
            if dir.Magnitude > 1 then dir = dir.Unit end
            impulso.VectorVelocity = dir * velocidade
        elseif saltoInfinito then
            local segurando = Input:IsKeyDown(Enum.KeyCode.Space)
            local v = raizAtual.AssemblyLinearVelocity
            if segurando and os.clock() >= proximoSalto and (saltoPressionado or v.Y <= 0) then
                local g = math.max(workspace.Gravity, 1)
                humanoideAtual:ChangeState(Enum.HumanoidStateType.Jumping)
                raizAtual.AssemblyLinearVelocity = Vector3.new(v.X, math.sqrt(2 * g * alturaSalto), v.Z)
                saltoPressionado = false
                proximoSalto = os.clock() + 0.15
            end
        end
    end))
    gui.Destroying:Connect(function()
        anti, saltoInfinito, soTronco = false, false, false
        pararVoo()
        restaurarProtecao()
        restaurarTronco()
        limparContatos()
        for _, c in ipairs(conexoesMov) do c:Disconnect() end
    end)
    atualizarMov()
    if jogador.Character then task.defer(ligarPersonagem, jogador.Character) end


    end)
    local arrastando, inicio, posicao, toque = false, nil, nil, nil
    cab.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1
            or i.UserInputType == Enum.UserInputType.Touch then
            arrastando, inicio, posicao, toque = true, i.Position, painel.Position, i
        end
    end)
    local mover = Input.InputChanged:Connect(function(i)
        if arrastando and (i == toque or i.UserInputType == Enum.UserInputType.MouseMovement) then
            local d = i.Position - inicio
            painel.Position = UDim2.new(posicao.X.Scale, posicao.X.Offset + d.X,
                posicao.Y.Scale, posicao.Y.Offset + d.Y)
        end
    end)
    local soltar = Input.InputEnded:Connect(function(i)
        if i == toque then arrastando = false end
    end)
    gui.Destroying:Connect(function()
        ligado = false
        mover:Disconnect()
        soltar:Disconnect()
        pararAutoCode()
        chatConexao:Disconnect()
        caixaConexao:Disconnect()
    end)
    -- Botão flutuante com a imagem HD incorporada.

end

local ok, erro = xpcall(iniciar, function(e)
    return debug.traceback(tostring(e), 2)
end)
if not ok then
    warn("[Auto-Coder] Falha ao iniciar: " .. tostring(erro))
    -- Aviso de diagnóstico quando a inicialização principal falha.
    pcall(function()
        local jogador = game:GetService("Players").LocalPlayer
        local pg = jogador and jogador:FindFirstChildOfClass("PlayerGui")
        if not pg then return end
        local aviso = Instance.new("ScreenGui")
        aviso.Name = "BrainrotAutoCoderErro"
        aviso.ResetOnSpawn = false
        aviso.DisplayOrder = 200
        local texto = Instance.new("TextButton")
        texto.Size = UDim2.new(0, 300, 0, 58)
        texto.Position = UDim2.new(0.5, -150, 0, 16)
        texto.BackgroundColor3 = Color3.fromRGB(25, 25, 28)
        texto.TextColor3 = Color3.new(1, 1, 1)
        texto.TextWrapped = true
        texto.Text = "Auto-Coder: falha ao iniciar. Consulte o log. Toque para fechar."
        texto.Parent = aviso
        texto.Activated:Connect(function() aviso:Destroy() end)
        aviso.Parent = pg
    end)
end
