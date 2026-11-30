# Testes e diagnóstico no Xcode

Use este roteiro para validar regras, interações 3D, memória e fluidez sem confundir uma compilação bem-sucedida com experiência aprovada.

## Estado atual da automação

O repositório contém `Package.swift` com o alvo `GalleryDomain` e `Tests/GalleryDomainTests/GalleryOrganizerTests.swift` em XCTest. Os testes existentes cobrem limite de oito anos, ordem cronológica, ausência de grupos vazios e independência de Favoritos. O projeto Xcode do app não contém alvo próprio de Unit Tests ou UI Tests. Não há teste automatizado cobrindo RealityKit, PhotoKit real, SwiftData, gestos, iluminação, Core Motion ou desempenho. Este artigo descreve como testar; a documentação não executou testes.

## Preparação no Xcode

1. Abra `Gallery/Gallery.xcodeproj`, selecione o esquema `Gallery` e um iPad ou iPhone em paisagem. Para gestos, háptica, Core Motion e GPU, prefira dispositivo físico.
2. Conceda acesso total e depois limitado ao Photos em sessões separadas. Prepare bibliotecas com fotos verticais/horizontais, meses vazios, Favoritos, screenshot, foto no iCloud e uma caixa sem dados.
3. Confira os logs de carregamento: câmeras e álbuns embutidos removidos, entidades indexadas, alvos ausentes, quantidade de rigs e luzes encontradas. Registre o asset `.reality` usado em cada rodada.
4. Execute os testes do pacote de domínio pelo esquema do pacote ou por `swift test` na raiz do repositório. Esse comando testa regras puras; não valida o app 3D.

## Matriz manual essencial

| Fluxo | Resultado esperado |
| --- | --- |
| Entrada com Photos autorizado/limitado/negado | Acervo correto do escopo permitido; estado claro quando negado; sem foto inventada. |
| Órbita e foco | Câmera move na visão geral sem atravessar parede/teto; estante e gavetas ficam fixas ao focar; volta restaura visão. |
| Estante e nove caixas | Cada caixa recebe toque; voo é contínuo; fitas e abas aceitam gestos; sem oclusão de hit targets. |
| Fita e retorno | Arrasto completo remove a fita; retorno fecha abas; reabrir na mesma sessão mantém a fita removida. |
| Gavetas | Arrasto apenas em foco; fechar/abrir e mudar diretamente para outra gaveta; botão de voltar funciona. |
| Janela | Começa aberta de dia, fechada à noite; toque alterna; som e textura háptica acompanham o movimento. |
| Abajur e horários | Point Light responde ao toque sem esconder a malha; sol, fundos e IBL correspondem à hora; revisar no dispositivo. |
| Álbum | Livros já aparecem ao selecionar a caixa; primeiro toque destaca; segundo extrai acima da borda; retorno não faz outros livros desaparecerem. |
| Páginas | Primeira foto à direita; arrasto incompleto cancela; virada conclui uma folha por gesto; fecha no meio sem falha de malha; reabre na primeira página. |
| Fotos | Vertical/horizontal preservam proporção; cartão destaca da página e aparece à frente; gesto vira nos dois sentidos; movimento físico acompanha com suavidade. |
| Anotação | Escrever só no verso; traço permanece fixo no cartão e persiste após reabrir; falha de gravação é perceptível. |
| Ciclo de vida | Suspender/retomar durante gesto ou loading não deixa controles travados nem inicia áudio duplicado. |

## Instruments e métricas

No Xcode, use **Product > Profile** com o app em um dispositivo. Comece com **Time Profiler** para quedas ao abrir caixa/álbum e ao virar página; **Allocations** e **Leaks** para verificar que voltar ao quarto libera texturas, entidades e tarefas; **Metal System Trace** ou instrumentos de GPU disponíveis na instalação para uploads de textura, tempo de render e frames perdidos. Compare três momentos: quarto parado, álbum em leitura e sequência de viradas rápidas. Repita depois de entrar/sair de várias caixas; memória que cresce continuamente indica cache ou entidades não liberadas.

Na linha do tempo, marque toque, início/fim do voo, pedido PhotoKit, resposta degradada/final, preparação de material e conclusão da animação. Isso separa latência de iCloud de bloqueio da MainActor ou custo de GPU. Guarde traces com dispositivo, versão iOS, asset, permissão Photos e número aproximado de fotos, porque o mesmo gesto pode ter custo muito diferente conforme a biblioteca.

## Casos de regressão prioritários

O histórico do projeto aponta regressões em câmera que não movia, parede/teto cobrindo a imagem, toque interceptado por colisão, direção de gaveta, carregamento infinito de fotos, foto ampliada invisível, mesh da capa ao fechar no meio e álbuns sumindo antes da caixa fechar. Reexecutar esses cenários após mudar `.reality`, `album.usdz`, renderizador de página, ordem de gestos ou caching.

## Próxima cobertura automatizada recomendada

Ampliar o pacote de domínio para paginação da primeira/última foto, favoritos e datas ausentes. Adicionar testes de repositório com dublês para estados de permissão e exclusão segura de anotações. Um alvo de UI Tests deve exercitar pelo menos retorno, estados sem fotos e autorização; gestos 3D e oclusão ainda exigem revisão visual em dispositivo. Não usar tempos rígidos de animação como único critério de sucesso: preferir estado final e logs de transição.
