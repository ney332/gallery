# Gallery

Explore fotos pessoais em um quarto 3D, com caixas, álbuns, páginas e anotações no verso.

## Visão geral

O Alboom lê imagens autorizadas da fototeca do dispositivo, organiza até oito anos recentes em álbuns mensais e apresenta os álbuns dentro de nove caixas da estante. A nona caixa reúne Favoritos. O ambiente tem câmera virtual própria, objetos interativos, iluminação por horário, áudio e resposta háptica. A experiência de foto ampliada usa um cartão 3D que acompanha gestos e movimento do dispositivo; a anotação do verso é persistida separadamente da foto original.

O projeto foi construído em fases. O comportamento corrente deve ser inferido do código e deste catálogo. `docs/DECISIONS.md`, `docs/BLENDER_CONTRACT.md` e `docs/QA.md` preservam o histórico, inclusive tentativas revertidas e decisões que ficaram obsoletas.

## Stack

| Camada | Tecnologia | Motivo |
| --- | --- | --- |
| Aplicativo e UI | Swift 6, SwiftUI, Observation | Estado observável e composição declarativa da interface. |
| Cena e câmera | RealityKit, `RealityView`, Reality Composer Pro | Renderização e interação com o quarto 3D sem câmera AR. |
| Conteúdo 3D | `Gallery.reality` e `album.usdz` | Cenário autoral e rig do livro separados do comportamento em código. |
| Fotos | PhotoKit | Permissão, biblioteca, Favoritos e imagens sob demanda, inclusive iCloud. |
| Persistência | SwiftData | Desenhos associados ao identificador local da foto; sem duplicar imagens. |
| Desenho | PencilKit | Edição do verso do cartão com caneta e borracha. |
| Movimento | Core Motion | Inclinação da foto ampliada conforme iPhone ou iPad. |
| Sensações | AVFoundation e Core Haptics/feedback UIKit | Áudio ambiente e de ações, textura e impactos sincronizados. |
| Testes | XCTest em Swift Package; Xcode e Instruments | Domínio testável à parte e validação de cena, gestos e desempenho no dispositivo. |

O alvo iOS do projeto usa deployment target 26.0, Swift 6 e iPhone/iPad (`TARGETED_DEVICE_FAMILY = 1,2`). O pacote de domínio declara Swift tools 6.0. O app está em paisagem, exige tela cheia no Info.plist gerado e solicita acesso à fototeca.

## Tópicos

### Construir e manter

- <doc:Arquitetura>
- <doc:CenaReality>
- <doc:DadosENegocio>
- <doc:InteracoesERenderizacao>
- <doc:DecisoesEManutencao>
- <doc:TestesNoXcode>
