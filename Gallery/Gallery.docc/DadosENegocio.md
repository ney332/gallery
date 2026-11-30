# Dados, permissões e regras de negócio

Saiba quais imagens entram no acervo e o que o app persiste.

## Fluxo de dados

`PhotoKitLibraryRepository` pede acesso de leitura/escrita pelo PhotoKit e retorna os estados autorizado, limitado, negado ou restrito. Ele busca imagens e o smart album Favoritos, converte `PHAsset` em `PhotoReference` (identificador local, data e favorito) e exclui somente assets marcados como `.photoScreenshot`. O app **não** infere se uma foto veio de rede social, não exige metadados de câmera e não tem acesso à categoria privada “Captured by Me” do app Fotos como filtro direto. Isso evita remover fotos pessoais sem metadados de captura.

`GalleryLibraryModel` chama o repositório, organiza os resultados com `GalleryOrganizer`, atualiza `years` e `favorites` e observa mudanças da biblioteca. A organização precisa de data de criação: fotos sem data não entram nos grupos cronológicos, mas a ausência de câmera no EXIF não as exclui por si. O observador agenda a atualização no MainActor, pois o callback PhotoKit pode ocorrer em uma fila própria.

## Regras do acervo

| Regra atual | Motivação |
| --- | --- |
| Exibir até oito anos recentes com fotos elegíveis, anos em ordem decrescente. | Caber nas oito caixas cronológicas e mostrar primeiro as memórias recentes. |
| Dentro de um ano, meses e fotos seguem ordem cronológica. | O folhear do álbum tem sequência previsível. |
| Meses/anos vazios não geram álbuns. | Evita livros sem conteúdo. |
| Caixa 0…7 recebe um ano recente; caixa 8 recebe um álbum único de Favoritos. | Compatibiliza a biblioteca dinâmica com os nove slots fixos da estante. |
| Favoritos podem também aparecer no seu mês original. | O grupo de Favoritos é uma visão, não uma remoção do acervo cronológico. |
| Screenshot marcado pelo PhotoKit é excluído; origem desconhecida permanece. | Filtro defensável sem perda ampla de fotos tiradas pelo usuário. |
| Acesso limitado usa apenas os itens autorizados. | Respeita a seleção do sistema. |
| Anotação pertence ao `PHAsset.localIdentifier`. | Não altera a foto original e permite reabrir o mesmo verso. |

`PhotoPage.paginate` começa com uma foto apenas à direita; as próximas duplas seguem 2–3, 4–5 etc. A página esquerda inicial fica sem foto. Uma última página ímpar não inventa uma foto. A virada para na última foto; não retorna automaticamente ao começo.

## Persistência e privacidade

`PhotoAnnotationRecord` é o modelo SwiftData; `SwiftDataAnnotationRepository` faz busca, gravação e exclusão. `PhotoAnnotationCanvas` transforma o desenho PencilKit em `Data`. O fluxo salva com debounce após alterações e tenta salvar ao fechar o cartão. Fotos e texturas não são copiadas para SwiftData; são requisitadas ao Photos conforme necessário. Quando uma foto é removida, a anotação só é apagada após uma comparação de biblioteca concluída com acesso completo, pois acesso limitado ou falha de carregamento não prova exclusão.

`BoxSessionState` não é persistido. A fita removida continua removida enquanto o processo do app vive; as abas voltam a fechar ao sair da caixa. Reiniciar o app restaura o estado inicial. Essa escolha preserva a sensação de progresso dentro da sessão sem estabelecer uma migração de estado entre versões do modelo 3D.

## Estados de erro

Sem autorização, a experiência mostra o estado de acesso negado/restrito. Sem fotos no período ou em uma caixa, mostra estado vazio, sem placeholders falsos. Falha de leitura da biblioteca oferece repetição. Imagens no iCloud podem depender da rede; um pedido de miniatura usa entrega progressiva e timeout de 12 segundos. A interface não deve bloquear a cena enquanto espera a resolução final.
