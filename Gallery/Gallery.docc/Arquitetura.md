# Arquitetura do aplicativo

Entenda as responsabilidades de cada diretório e o fluxo de dependências antes de alterar a cena ou os dados.

## Inicialização e composição

`GalleryApp` cria o `ModelContainer` de `PhotoAnnotationRecord`, os repositórios PhotoKit e SwiftData, o `GalleryLibraryModel` e o `BoxSessionState`. A injeção explícita mantém a lógica de organização independente da cena. `ContentView` cria os controladores de experiência e o `RealityView`. Primeiro é mostrado um quarto procedural mínimo; depois o loader troca esse fallback pelo `.reality`, conecta câmera, colisões, controladores, luzes e protótipo do álbum. Essa ordem permite exibir algo enquanto o asset pesado carrega.

```text
GalleryApp
  ├─ GalleryLibraryModel ── PhotoLibraryRepository ── PhotoKit
  │                    └── AnnotationRepository ──── SwiftData
  ├─ BoxSessionState (memória da sessão)
  └─ ContentView / RealityView
       ├─ BlenderAssetLoader + AssetManifest ── Gallery.reality / album.usdz
       ├─ câmera e gestos ── OverviewOrbitController / MoveCamera
       ├─ quarto ── ScenarioAnimationController / SceneLightingController
       ├─ caixas ── BoxInteractionController
       ├─ livro ── AlbumBookController / AlbumAnimationController / AlbumPageCache
       └─ foto ── PhotoInteractionController / PhotoAnnotationCanvas
```

## Estrutura do código

| Diretório ou arquivo 
| --- | --- |
| `GalleryApp.swift` | Raiz de composição, vida útil do modelo e sessão das caixas. Evita que controladores criem dependências globais de dados. |
| `GalleryConfig.swift` | Medidas, velocidades, limiares de gesto e pose inicial da câmera. Centraliza ajustes finos que exigem calibração visual. |
| `ContentView.swift` | Roteia gestos por prioridade e apresenta overlays SwiftUI. Integra os subsistemas; não guarda a implementação dos rigs. |
| `App/` | `PermissionManager` contém um adaptador de autorização; o fluxo principal atual também pede autorização via repositório PhotoKit. Antes de reutilizá-lo, evitar duas fontes de permissão. |
| `Domain/Models` | Valores independentes de frameworks de UI e cena: referência, grupo, página e anotação de foto. |
| `Domain/Repositories` | Protocolos que delimitam acesso a fototeca e anotações. |
| `Domain/UseCases` | `GalleryOrganizer`: seleção e ordenação de anos, meses e Favoritos. Regras testáveis sem RealityKit. |
| `Data/Photos` | Implementa PhotoKit e observa mudanças externas na biblioteca. Mantém callbacks fora do MainActor e entrega estado observável nele. |
| `Data/Persistence` | Modelo SwiftData e repositório de desenhos. Guarda bytes de anotação por identificador da foto. |
| `Presentation` | `GalleryLibraryModel` coordena permissão, carregamento e limpeza segura; `AlbumContent` mapeia anos para caixas; `PhotoAnnotationCanvas` apresenta PencilKit. |
| `Experience/Assets` | Manifesto, localização, carregamento, fallback, remoção de câmeras/álbuns embutidos e alvos de colisão. É o adaptador entre asset e código. |
| `Experience/Scene` | Câmera virtual, foco na estante/gavetas, órbita limitada e movimento suave. |
| `Experience/Animation` | Rigs e estados de caixa, gaveta, janela, iluminação e livro. Movimentos são comandados pelo código sobre entidades nomeadas do Composer. |
| `Experience/Entities` | Instancia álbuns, prepara páginas e cartão 3D; administra cache e texturas RealityKit. |
| `Services` | Miniaturas PhotoKit, áudio e háptica, reutilizados por várias interações. |
| `Resources` e `Assets.xcassets` | Modelo, áudio, strings e ícones distribuídos com o app. |

## Fronteiras de estado

`GalleryLibraryModel` é a fonte de verdade dos metadados da fototeca. `BoxSessionState` é memória temporária das nove caixas e sobrevive à recriação da cena na mesma execução. `AlbumBookController` mantém a seleção e página enquanto o controlador existir. `PhotoInteractionController` guarda somente a foto ampliada e o movimento em curso. O desenho do verso é o único conteúdo do usuário persistido pelo app em SwiftData. Essa divisão evita gravar transformações de cena como se fossem dados de negócio.

## Concorrência e atualização

Os controladores RealityKit e o modelo de apresentação operam no MainActor. O repositório PhotoKit é um `actor`; a observação de mudanças recebe callbacks fora do MainActor e encaminha a atualização ao modelo. Requisições de imagem são canceláveis, têm timeout e podem chegar em qualidade progressiva. Ao sair da leitura, liberar cache e tarefas antes de desmontar entidades para evitar callbacks sobre uma cena já removida.
