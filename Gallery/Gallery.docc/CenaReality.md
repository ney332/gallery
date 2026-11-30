# Contrato da cena Reality Composer

Use os nomes e a estrutura esperados pelo app ao editar ou substituir o cenário.

## Fonte de verdade do asset

O runtime carrega `Gallery.reality` na raiz de `Gallery/Gallery`, conforme `AssetManifest.room`. `Resources/Reality/world.reality` permanece no projeto, mas **não** é o arquivo selecionado pelo manifesto. Um projeto Reality Composer Pro pode gerar uma nova versão de `Gallery.reality`; manter nome e hierarquia visualmente semelhantes não basta se componentes, materiais, pivôs ou colisões mudarem.

`BlenderAssetLoader` carrega o entity graph e o renomeia logicamente como `BaseScenario`. Ele remove câmeras embutidas, porque a única câmera ativa é a perspectiva criada por `SceneCamera`. Remove também entidades cujo nome começa com `Album_`, pois as cópias de leitura são criadas em código. Descarta geometria `Manha` e `Noite` após preservar `sol` quando aninhado; mantém `Manha_001` e `Tarde` como fundos externos. Configura alvos de toque e colisão para estante, gavetas, mesa, abajur e objetos leves. Se o asset falhar, aparece um quarto procedural de diagnóstico, sem todas as interações.

## Hierarquia contratual

O caminho de referência usado no indexador é `world/BaseCenario/root/...`, embora o wrapper carregado possa ganhar o nome lógico `BaseScenario`. A tabela é o **contrato de nomes consultado pelo código**, não uma listagem exaustiva do binário `.reality`:

| Entidade ou grupo | Componentes/filhos esperados | Uso em execução |
| --- | --- | --- |
| `Estante` | Malha, painel de colisão criado pelo loader | Foco fixo e seleção das caixas. A colisão ampla da malha é substituída para não interceptar toques nas caixas. |
| `P3_Caixa_M`, `_001`…`_008` | Filhos diretos com prefixos `Fita`, `Aba_Esquerda`, `AbaDireita` | Nove rigs. Nomes e pivôs das abas são obrigatórios; a fita recebe material preto em código. |
| `Gaveta_Esquerda`, `Gaveta_Meio`, `Gaveta_Direita` | Malha e, quando presentes, puxadores nomeados | Foco da câmera e arrasto de abrir/fechar. A transformação inicial é capturada como pose fechada. |
| `Vidro` | Malha móvel da janela | Translação vertical; um alvo de toque irmão permanece no vão. |
| `Topo_do_Abajur`, `Abajur`, `PuxadorBolinhas` | Point Light do Composer e puxador | Toque liga/desliga os Point Lights encontrados, anima o puxador e toca áudio/háptica. O modelo não deve ficar subordinado à visibilidade da luz. |
| `sol` | `SpotLightComponent` do Composer | Luz solar ligada de 06:00 a 17:59. Pode ser preservada quando `Manha` é removida. |
| `luz` | `ImageBasedLightComponent` | Ambiente IBL conectado aos modelos pelo `SceneLightingController`; expoente -2 de dia e -6 à noite no código atual. |
| `Manha_001`, `Tarde` | Malhas de fundo | Ativadas por horário e recoloridas de azul em material `UnlitMaterial`. |
| `Mesa`, `Paredes`, `Piso`, `Teto`, `Cama` e demais móveis | Malhas do quarto | Cenário e referências de hit testing; mesa não aciona move-in atualmente. |
| `plane_003`, `Travesseiro_Frente`, `Travesseiro_Fundo` | Malhas móveis | Balanço/contração sutil ao toque. |

O `ScenarioAnimationTarget` lista outros nomes mapeados, inclusive cabeceiras, cobertas, puxadores e objetos decorativos. O mapa indexa entidades por nome normalizado e caminho; consulte `mappedPaths` e o log `Scenario animation targets not found` quando trocar o asset. Um nome ausente em um alvo opcional pode apenas desativar aquela interação; um filho ausente de caixa impede criar o rig daquela caixa.

## Modelo do álbum

`album.usdz` é carregado separadamente. O script `Tools/prepare_album.py` prepara uma exportação compatível: preserva geometria e rig da capa, desvincula folhas do esqueleto e remove luz embutida. O controlador espera capa articulada e as malhas `PaginaBaixo`, `PaginaMeio`, `PaginaTopo`; cria pivôs, páginas fotográficas e materiais em execução. O asset não fornece clipes temporais de virada. A estante não contém os álbuns finais: `AlbumBookController` instancia os modelos ao selecionar uma caixa.

## Procedimento para substituir `Gallery.reality`

1. Exporte do Composer mantendo nomes, parentesco, componentes de luz, materiais e pivôs; preserve `Gallery.reality` como asset ativo.
2. Abra o arquivo no Reality Composer Pro e confira, em cada caixa, `Fita`, `Aba_Esquerda` e `AbaDireita`, além das três gavetas, `Vidro`, `sol`, `luz` e Point Light do abajur.
3. No app, confira os logs de câmeras/álbuns removidos, entidades indexadas, alvos ausentes, rigs de caixas e luzes encontradas. A contagem de entidades pode mudar sem ser erro; o contrato de interação é o critério.
4. Faça inspeção visual no iPad/iPhone em paisagem: pose da câmera, oclusão de paredes/teto, colisões, abertura de caixas, voo de álbuns e luzes de dia/noite.

Alterações de escala, unidade, eixo local ou pivô exigem recalibrar a câmera/gestos; nomes iguais não garantem transformações equivalentes. Para a história das exportações anteriores, veja `docs/BLENDER_CONTRACT.md`.
