# Interações, câmera e renderização

Entenda como os gestos atravessam a cena e por que os controladores possuem estados explícitos.

## Roteamento de gestos

`ContentView` instala gestos simultâneos no `RealityView`. A prioridade prática depende do estado: foto ampliada e verso/PencilKit; página do álbum; fita/abas da caixa; vidro da janela; gaveta em foco; órbita da câmera. O toque usa `targetedToAnyEntity()` e resolve o ancestral interativo para permitir que malhas filhas recebam a ação do objeto. Um toque fora da foto ampliada fecha o cartão quando a frente está visível; no verso, a região de escrita fica sob PencilKit. A seta de retorno usa o asset `BackButton`, sem texto visual, em vários níveis de navegação.

## Câmera

`RealityView` usa `.virtual`. `SceneCamera` cria uma `PerspectiveCameraComponent`; a pose inicial, FOV e alvo ficam em `GalleryConfig`. `OverviewOrbitController` calcula yaw, pitch e distância, restringe o giro horizontal e mantém a posição dentro dos limites medidos da casca do quarto. O foco move suavemente para estante ou gaveta; nesses focos a câmera fica fixa. A gaveta é vista de frente e acima, com raio mínimo 2,1. A mesa recebe toque, mas não inicia move-in. Câmeras importadas do Composer são removidas para evitar disputar a câmera do app.

Ao mudar o quarto, revisar `roomLeftWallX`, `roomRightWallX`, paredes frontal/traseira, teto e folga em `OverviewOrbitController`: são valores medidos da geometria antiga, não uma colisão calculada dinamicamente. Verificar também a pose Blender convertida em `GalleryConfig` e o enquadramento de caixa em `BoxInteractionController`.

## Caixa e gavetas

O toque na estante ativa o foco. O toque na caixa focada a traz diante da câmera e inclina a vista para o interior. A fita é retirada arrastando para cima; a aba direita recebe um pequeno sinal de abertura depois da fita. Cada aba responde ao seu gesto e só quando ambas estão abertas os álbuns aceitam seleção. Ao voltar, as abas fecham e a caixa retorna ao slot, enquanto a fita permanece removida na sessão. `BoxInteractionController` guarda as poses originais e calcula o voo a partir das dimensões fechadas; a colisão dos elementos internos é temporariamente controlada para gestos não se bloquearem.

As gavetas são mapeadas por `ScenarioAnimationController`. Só podem ser arrastadas quando a câmera está no foco de uma gaveta; o botão de voltar tira o foco. O usuário pode mudar diretamente para outra gaveta. O controlador captura a pose fechada e move no eixo frontal calculado para o modelo importado. Se uma nova exportação inverter o eixo ou alterar o pivô, revisar `outwardDirection`, `parentSpaceFront` e o deslocamento antes de ajustar velocidade.

## Álbum e páginas

`AlbumBookController` cria até doze modelos por caixa a partir do protótipo `album.usdz`, medindo o volume interno para dispor os livros. O primeiro toque seleciona o álbum; o segundo inicia a extração. O trajeto primeiro sobe acima da borda da caixa mantendo escala/orientação local; só então passa para o rig de leitura em frente à câmera. O retorno percorre o inverso. Essa divisão evita que o livro atravesse a parede da caixa e reduz saltos de escala ao trocar de espaço de coordenadas.

`AlbumAnimationController` opera a articulação da capa e os pivôs das folhas. A primeira foto aparece à direita; a folha esquerda inicial é omitida. O arrasto horizontal controla o progresso da virada, e o índice muda apenas quando o acabamento se confirma. Ao fechar, o livro retorna com a primeira página pronta para a próxima abertura. O controlador evita comandos concorrentes durante entrada, saída, abertura e virada. Se o álbum fecha no meio, atenção especial às malhas da página esquerda e aos modelos que permanecem na caixa: esse trecho já apresentou artefatos de oclusão.

`AlbumPageCache` mantém apenas a página atual e vizinhas, prepara materiais a partir de `PhotoPageRenderer` e agrupa callbacks progressivos para evitar uploads de textura a cada resposta individual. `PhotoThumbnailCache` pede imagens em 1200×1600, com `aspectFit`, entrega oportunista e rede iCloud permitida. `GalleryConfig` define textura de página de 2048 px e os tempos/limiares. A página visível deve permanecer até a próxima estar pronta; a animação não deve tirar o álbum da tela para carregar imagens.

## Foto ampliada e anotação

`PhotoInteractionController` destaca a foto da superfície da página e mostra um cartão físico à frente do álbum. A proporção se ajusta à orientação da imagem para evitar corte de uma foto horizontal. Arrastos giram nos dois sentidos em torno do próprio eixo; Core Motion soma uma inclinação pequena ao gesto usando o dispositivo. Frente e verso são superfícies distintas. O verso usa a projeção do cartão para alinhar `PhotoAnnotationCanvas` ao espaço de escrita; os dados PencilKit são salvos por ID da foto. Ao fechar, o controlador cancela pedidos e rastreamento de movimento.

## Outros objetos, áudio e háptica

`WindowInteractionController` sobe/desce `Vidro` em um tempo derivado do áudio; cria alvo de toque no vão para que a janela aberta continue alcançável. Abre automaticamente entre 06:00 e 17:59. A textura háptica dura o mesmo que o som. A planta `plane_003` balança e os travesseiros comprimem/voltam ao toque. O abajur alterna Point Lights importados, anima o puxador `PuxadorBolinhas` e usa som de ligar/desligar e impacto breve. `AudioService` também mantém loop ambiente; quando a cena sai do primeiro plano, pausa áudio e encerra gestos em curso.

## Iluminação atual

`SceneLightingController` procura `sol`, `luz`, `Manha_001`, `Tarde` e Point Lights no abajur. Das 06:00 às 11:59 usa manhã; das 12:00 às 17:59, tarde; no restante, noite. Dia: sol ligado, IBL `luz` com expoente -2, abajur inicialmente apagado. Noite: sol desligado, IBL com expoente -6, abajur inicialmente ligado. O toque pode alternar o abajur depois disso. O controlador conecta `ImageBasedLightReceiverComponent` aos modelos sem um receptor explícito. Portanto, o ambiente **ainda participa** da luz da cena: a implementação corrente não é “somente Point Lights”. A calibração final de iluminação ficou adiada pelo produto; não alterar esta lógica sem verificar materiais emissivos e a aparência no dispositivo.
