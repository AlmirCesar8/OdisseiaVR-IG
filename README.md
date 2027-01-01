# ☕ OdisseiaVR — Indicação Geográfica (IP Vale da Grama)

> **Uma experiência imersiva em Realidade Virtual (RV) para apresentação, valorização e disseminação de territórios associados a Indicações Geográficas.**

## 📌 Sobre o Projeto

As **Indicações Geográficas (IG)** reconhecem produtos ou serviços cujas qualidades, reputação e características estão essencialmente ligadas ao seu território de origem, refletindo o saber-fazer, o patrimônio cultural e a identidade das comunidades produtoras. Contudo, a distância geográfica e a visibilidade limitada frequentemente dificultam a difusão do valor histórico e produtivo dessas regiões.

O **OdisseiaVR (Vertente IG)** utiliza a tecnologia de Realidade Virtual no **Meta Quest 2** para aproximar o público de territórios detentores de IG. Como estudo de caso, a aplicação apresenta a **Indicação de Procedência (IP) Vale da Grama**, localizada no município de **São Sebastião da Grama - SP**.

A experiência combina **panoramas 360°**, **hotspots informativos**, **depoimentos audiovisuais de produtores locais** e **quizzes gamificados** embasados no *Caderno de Especificações Técnicas da IG*.

## 🚀 Funcionalidades Principais

* 🔄 **Navegação Imersiva 360°:** Exploração de pontos turísticos, históricos e de cultivo agrícola em projeções esféricas (equiretangulares) registradas em campo, utilizando malha de alta densidade poligonal para minimizar distorções nos polos.

* ℹ️ **Hotspots Interativos (Estilo Wikipédia):** Pontos de interesse flutuantes distribuídos pelos cenários 360° com efeito *billboard*. Ao interagir com o controle VR, um pop-up *World Space* com barra de rolagem exibe informações históricas, curiosidades e imagens de apoio sobre o local.

* 🎯 **Gamificação Avançada (Quizzes & Resumo):**

  * Desafios de múltipla escolha distribuídos ao longo dos cenários com **embaralhamento automático de alternativas**.

  * **Contador em tempo real** posicionado acima do painel do quiz, exibindo acertos, erros e progresso (`Questão X / Y`).

  * **Tela de Resumo da Expedição** ao final do tour com métricas de desempenho: placar geral, taxa de acertos de primeira, pergunta com maior número de erros, maior sequência de acertos (*streak*), índice de curiosidade (hotspots explorados), tempo de exploração e patente dinâmica de explorador.

  * Perguntas elaboradas por meio da triangulação de três fontes:

    1. Caderno de Especificações Técnicas da IP Vale da Grama.

    2. Historiografia e documentos oficiais do município.

    3. Transcrições de depoimentos coletados na expedição de campo.

* 🌐 **Suporte Multilíngue (Internacionalização):** Interface e conteúdo do tour preparados para alternância dinâmica de idiomas (**Português, Inglês e Espanhol**) através do gerenciador de localização e do repositório JSON.

* 🎥 **Contextualização Audiovisual:** Depoimentos e entrevistas com cafeicultores locais e autoridades municipais, com suporte a legendas adaptadas para RV.

* 🧩 **Arquitetura Modular:** Separação estrita entre lógica e dados via `JSON`. A estrutura permite adaptar o sistema para qualquer outra região detentora de IG apenas trocando os ativos de mídia e o arquivo de configuração.

* 🎵 **Trilha Sonora Cultural:** Áudios de fundo temáticos inspirados na cultura local e gerados com auxílio de Inteligência Artificial.

* 🚧 **Contenção e Conforto no Lobby:** Limites físicos invisíveis configurados ao redor da plataforma do lobby para garantir uma navegação segura em RV, além de transições suaves (*fade*) com mensagens posicionadas em distância confortável da câmera.

## 📍 Pontos de Interesse (Estudo de Caso: Vale da Grama)

O tour imersivo abrange os seguintes locais representativos do município e da cadeia produtiva do café:

1. **Associação dos Cafeicultores do Vale da Grama:** Sede da organização que impulsiona a IG na região.

2. **Secretaria de Turismo e Cultura:** Ponto de referência e gestão cultural.

3. **Museu Municipal Prefeito Arakén Cruz:** Acervo da memória histórica e cultural da cidade.

4. **Cristo Redentor:** Mirante e marco turístico do município.

5. **Paróquia São Sebastião:** Patrimônio histórico e religioso.

6. **Área de Plantação de Café:** Imersão direta nas lavouras do café especial do Vale da Grama.

## 🛠️ Tecnologias e Ferramentas

* **Game Engine:** Unity (Universal Render Pipeline - URP)

* **SDK VR:** XR Interaction Toolkit

* **Hardware Alvo:** Meta Quest 2

* **Linguagem:** C# (.NET Framework / Unity API)

* **UI/UX:** World Space Canvas, TextMeshPro, Google Stitch / Figma (Design System *Glassmorphism* escuro)

* **Captura de Mídia:** Câmera Samsung Gear 360° (fotografias e vídeos em formato fisheye/equiretangular)

* **Modelagem de Dados:** JSON (`tour_data.json`)

## 📐 Arquitetura de Software

A aplicação foi projetada seguindo princípios de **Clean Code** e **SOLID**, com padrões de projeto bem definidos para facilitar testes e manutenção:

* **Strategy Pattern (`IChallengeHandler`):** Cada tipo de etapa (Quiz ou Vídeo) possui seu próprio manipulador isolado (`QuizChallengeHandler`, `VideoChallengeHandler`).

* **Observer Pattern (`ITourView`):** A interface de usuário avisa eventos para o gerenciador sem que o backend dependa diretamente dos elementos do Canvas.

* **Repository Pattern (`ITourRepository` / `JsonTourRepository`):** O carregamento de cenários, áudios, vídeos e metadados de hotspots é feito sob demanda de forma assíncrona (`Resources.LoadAsync`), garantindo baixo consumo de RAM no Meta Quest 2.

* **Mediator / Orquestrador (`TourManager`):** Conecta repositório, progresso, handlers, view, áudio e transições de tela (`IScreenOverlay`), delegando cada responsabilidade a um colaborador específico.

## 📂 Estrutura de Diretórios (Scripts)

```
Assets/_Project/Scripts/
├── 📁 Core
│   ├── AppContext.cs
│   ├── IScreenOverlay.cs
│   ├── LocalizationManager.cs
│   ├── PersistentFade.cs
│   └── SceneLoader.cs
├── 📁 Lobby
│   └── LobbyManager.cs
├── 📁 Tour
│   ├── 📁 Challenges
│   │   ├── Hotspot.cs
│   │   ├── HotspotManager.cs
│   │   ├── IChallengeHandler.cs
│   │   ├── QuizChallengeHandler.cs
│   │   └── VideoChallengeHandler.cs
│   ├── 📁 Data
│   │   ├── ITourRepository.cs
│   │   ├── JsonTourRepository.cs
│   │   ├── TourDtos.cs
│   │   ├── TourModels.cs
│   │   └── TourSessionStats.cs
│   ├── 📁 Ui
│   │   ├── HotspotPopupUI.cs
│   │   ├── QuizScoreCounterUI.cs
│   │   └── TourSummaryUI.cs
│   ├── ITourView.cs
│   ├── PanoramaPresenter.cs
│   ├── TourAudio.cs
│   ├── TourManager.cs
│   ├── TourProgress.cs
│   ├── TourSettings.cs
│   ├── TourUIManager.cs
│   ├── VideoPanoramaPlayer.cs
│   └── XrTourInput.cs
├── 📁 Ui
│   ├── LanguageSelectorUI.cs
│   └── LocalizedUiText.cs
├── arquitetura.md
└── tour_data.json

```

## ⚙️ Como Executar o Projeto

### Pré-requisitos

* **Unity Editor** (Versão recomendada compatível com URP e XR Interaction Toolkit).

* Módulo de suporte **Android Build Support** instalado na Unity (para Meta Quest).

* Dispositivo **Meta Quest 2** em Modo Desenvolvedor ou aplicativo Meta Quest Link/SideQuest.

### Passos

1. Clone este repositório:

   ```
   git clone https://github.com/AlmirCesar8/OdisseiaVR-IG.git
   
   ```

2. Abra o projeto na **Unity Editor**.

3. Certifique-se de que a cena `LobbyScene` é a primeira na lista de *Build Settings*.

4. Para testar no headset:

   * Conecte o Meta Quest 2 via cabo USB.

   * Vá em **File > Build and Run** e selecione a plataforma Android.

   * *(Nota: Caso tenha uma versão antiga instalada com outra assinatura/Keystore, desinstale o app anterior no headset antes de instalar o novo APK.)*

## 🔄 Adaptando para Outras Indicações Geográficas

Para utilizar este projeto com outra região detentora de IG:

1. Adicione as fotografias 360°, vídeos e imagens de apoio dos pop-ups na pasta `Resources/`.

2. Edite o arquivo `tour_data.json` na raiz da pasta de Scripts:

   * Defina os nomes dos locais (`locationName`).

   * Indique os caminhos das mídias (`panoramaMaterialPath`, `videoPath`, `backgroundMusicPath`).

   * Cadastre as perguntas, alternativas e o índice da resposta correta no array `desafios`.

   * Adicione os pontos interativos no array `hotspots` de cada desafio (título, descrição, coordenadas 3D e caminho da imagem opcional).

3. O sistema carregará a nova IG automaticamente sem necessidade de recalcular ou reescrever scripts em C#!

## 👥 Equipe e Autores

* **Ana Maria Fausta Bonfim Santos** — *Graduanda em Bacharelado em Sistemas de Informação (Bolsista PIBIC/CNPq - IFSP)*

* **Almir César da Silva Filho** — *Estudante do Técnico em Desenvolvimento de Sistemas Integrado ao Ensino Médio (IFSP)*

* **Profª. Dra. Daniela dos Santos Santana** — *Docente e Orientadora (IFSP)*

### Agradecimentos

* **Instituto Federal de São Paulo (IFSP - Campus São Paulo)**

* **Pró-Reitoria de Pesquisa e Pós-Graduação (PRP-IFSP) e PIBIC/CNPq**

* **Associação dos Cafeicultores do Vale da Grama** e Prefeitura Municipal de São Sebastião da Grama