# Padronização de ButtonEdit

## Motivação

Ao implementar o Link Dinâmico nas telas que tem ButtonEdit de Classificação Fiscal, está ocorrendo inconsistência. Uma tela, como a _Tributação dos Produtos_, por exemplo, preenche **corretamente** o id da tabela de classificação fiscal em seu ButtonEdit.Text, porém outras telas, como por exemplo a de _Atualização em Lote de Informações Fiscais_ **está preenchendo o ButtonEdit.Text com a própria Classificação**. Por esta despadronização torna-se impossível utilizar o mesmo tipo (RelDinTpLkp_ClassificacaoFiscal) na implementação do Link Dinâmico da forma que está estruturado atualmente.

## Sugestão

Padronizar para que (como todos os ButtonEdits do sistema) preencha o id de tabela. E, se for necessário, concatenar a referencia junto com a descrição no rótulo que acompanha o ButtonEdit.

## Imagens
| # | Descrição | Imagem |
|:-:|:--|:-:|
| 1 | Tela fora de padrão | ![Tela fora de padrão](https://raw.githubusercontent.com/h4mn/futura-lab/main/images/tela-fora-de-padr%C3%A3o.png) |
| 2 | Tela padronizada | ![Tela fora de padrão](https://raw.githubusercontent.com/h4mn/futura-lab/main/images/tela-padronizada.png) |