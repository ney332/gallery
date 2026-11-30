# Decisões e guia de manutenção

Use este artigo para entender o motivo das escolhas atuais e localizar mudanças com segurança.

## Decisões de arquitetura

| Decisão | Motivo | Consequência de manutenção |
| --- | --- | --- |
| Câmera virtual própria, sem câmera do Blender/Composer. | Gestos, enquadramento e retorno precisam ser previsíveis no app. | Remover câmeras importadas e recalibrar limites quando a geometria mudar. |
| Cenário em `.reality`, livro em `.usdz`. | O quarto é autorado no Composer, mas as páginas dependem da fototeca em execução. | Atualizar contrato de nomes da cena e preparar o livro por script após exportação. |
| Animações procedurais sobre entidades nomeadas. | Variação por gesto, quantidade de fotos e estado da sessão não cabe em clipes fixos. | Preservar nomes, pivôs e transformações; não basta preservar aparência. |
| Camadas Domain/Data/Presentation/Experience. | Regras da biblioteca e persistência são independentes de RealityKit. | Testar a organização isoladamente e manter lógica PhotoKit fora dos controladores 3D. |
| Nove caixas, oito anos e Favoritos. | A geometria fixa precisa representar uma coleção variável. | Ajustar mapeamento `AlbumContent` e rig juntos se o número de caixas mudar. |
| Capturas de tela excluídas; metadados de câmera não exigidos. | O filtro por câmera removia muitas fotos pessoais. | Evitar prometer bloqueio completo de imagens de redes sociais. |
| Estado da fita na sessão, desenhos em SwiftData. | Progresso 3D é efêmero; anotações do usuário devem sobreviver. | Não acoplar identificadores de caixa a migrações persistentes sem necessidade. |
| Cache de página atual e vizinhas. | Evita loading perceptível sem subir o álbum inteiro em textura. | Medir memória, uploads e latência ao mudar resolução. |
| IBL `luz` e luzes do Composer controladas em código. | Permite dia/noite e resposta ao toque mantendo o asset como fonte das luzes físicas. | Há contribuição de ambiente; fase final de iluminação permanece para calibração. |
| Tela cheia em paisagem. | A composição 3D é desenhada para essa proporção. | Verificar orientações e exigências de distribuição no Xcode antes de publicar. |

## Onde alterar

| Mudança desejada | Fonte principal | Revisar junto |
| --- | --- | --- |
| Posição inicial, FOV, velocidade/limite de órbita | `GalleryConfig`, `OverviewOrbitController` | `SceneCamera`, bounds do novo quarto. |
| Foco estante/gaveta | `OverviewOrbitController` | `ContentView`, pivôs e bounds do Composer. |
| Trajeto da caixa, fita e abas | `BoxInteractionController` | `BoxSessionState`, filhos do rig no Composer. |
| Abertura, voo e fechamento do livro | `AlbumBookController`, `AlbumAnimationController` | `GalleryConfig`, `album.usdz`, `prepare_album.py`. |
| Virada e qualidade de foto | `AlbumPageCache`, `PhotoPageRenderer`, `PhotoThumbnailCache` | Limites em `GalleryConfig` e memória no Instruments. |
| Foto 3D e verso | `PhotoInteractionController`, `PhotoAnnotationCanvas` | Repositório SwiftData e gestos em `ContentView`. |
| Dia/noite, abajur, janela | `SceneLightingController`, `WindowInteractionController` | Componentes de luz e malhas no Composer, `AudioService`. |
| Novas strings/ícones | `Resources/Localizable.xcstrings`, `Assets.xcassets` | Overlays e botões em `ContentView`. |

## Diagnóstico rápido

- Cena fallback: conferir se `AssetManifest.room` resolve `Gallery.reality` no bundle, e ler o erro do `BlenderAssetLoader`.
- Toque não reconhece objeto: confirmar nome, `InputTargetComponent`, `CollisionComponent`, ancestral resolvido em `ContentView` e sobreposição de colisões.
- Caixa não cria rig: verificar os três filhos diretos exigidos; um prefixo diferente falha silenciosamente naquele slot.
- Gaveta abre na direção errada: verificar transformação inicial, eixo local e `outwardDirection`, não apenas trocar o sinal de uma velocidade.
- Página atravessa capa ou some: verificar pivôs de `album.usdz`, profundidade das superfícies e ordem de cancelamento/máscara no fechamento.
- Foto demora ou fica invisível: olhar callback PhotoKit, URL iCloud, estado de cache, material aplicado e plano do cartão em relação à câmera.
- Luz inesperada: inspecionar `luz` (IBL), `sol`, Point Lights, materiais `UnlitMaterial`/emissivos e a iluminação de visualização do Composer separadamente.
- Texto aparece como chave: conferir entrada/idioma em `Localizable.xcstrings` e uso de `LocalizedStringKey` versus `String`.

## Limites e trabalho adiado

A seleção personalizada de fotos nos álbuns das gavetas ficou em espera e não deve ser apresentada como fluxo concluído. A iluminação final (manhã, tarde e noite, exclusivamente segundo a direção de arte desejada) também foi adiada; o código atual usa IBL e luzes do Composer. A camada `PermissionManager` e alguns identificadores de placeholder permanecem por compatibilidade/histórico e precisam de revisão antes de serem tratados como parte ativa do fluxo. Os documentos antigos em `docs/` são registros datados, não especificação atual.

## Estado das fases do produto

As fases 1 a 5 foram tratadas e validadas ao longo da implementação, com ajustes posteriores na câmera, caixas, álbuns, fotos e anotações. A fase 6, de integração com a fototeca e regras de acervo, está representada no fluxo atual de PhotoKit, organização e Favoritos; mudanças futuras devem ser medidas contra as regras em <doc:DadosENegocio>. A fase 7 foi criada para iluminação e segue como trabalho de calibração: há código funcional para horários, sol, IBL e abajur, mas a direção final de luz ficou adiada. Este estado descreve entregas do projeto, não substitui a matriz de regressão em <doc:TestesNoXcode>.
