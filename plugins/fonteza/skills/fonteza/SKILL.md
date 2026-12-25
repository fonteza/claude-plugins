---
name: fonteza
description: Consulta dados públicos oficiais do Brasil pelo MCP da Fonteza, incluindo cadastro de empresas da Receita Federal, obras de construção registradas por empresas, números de mercado por setor e estado e a frota de veículos da Senatran. Use quando a tarefa pedir dados de empresas brasileiras, CNPJs, CNAEs, obras e construtoras, o tamanho de um setor ou a frota de veículos de um estado ou município.
---

# Fonteza

A Fonteza republica dados públicos oficiais por um MCP remoto (servidor `fonteza`). Toda resposta de dados vem em `{"data": ..., "meta": ...}`; `meta.fonte` diz de onde veio o dado.

Se alguma resposta trouxer `meta.aviso`, como manutenção ou carga em andamento, repasse o aviso ao usuário.

## Ferramentas

| Ferramenta | Para quê | Argumentos principais |
| --- | --- | --- |
| `consultar_atividades` | Achar os códigos CNAE de uma atividade descrita em palavras. Gratuita. | `q` |
| `consultar_empresas` | Encontrar empresas por nome, CNPJ, atividade ou códigos CNAE, com telefone e e-mail cadastrais. | `q` e/ou `cnae` (até 10 códigos de 7 dígitos); filtros `uf`, `municipio` (envie também `uf`), `somente_matriz`, `porte` (00/01/03/05), `capital_min`, `capital_max`, `data_inicio_de`, `data_inicio_ate` (YYYY-MM-DD), `tem_email`, `tem_telefone`, `simples` (S/N), `mei` (S/N); `ordenar_por`, `ordem`; `limit` (até 50), `offset` |
| `consultar_cnpj` | Situação cadastral e dados da empresa, com telefone e e-mail. | `cnpj` |
| `consultar_mercado` | Quantas empresas de um setor existem, abrem e encerram num estado. | `uf` e exatamente um de `cnae`, `categoria` ou `grupo`; `municipio`, `perfil`, `faixa_capital`, `agrupar_por` (municipio, cnae ou faixa_capital) |
| `consultar_obras` | Obras de construção de empresas (Cadastro Nacional de Obras), da mais nova à mais antiga, com telefone e e-mail da empresa responsável. | `uf` ou `cnpj`; `municipio` (envie também `uf`), `tipo`, `categoria`, `qualificacao`, `situacao` (sem ela, só as ativas), `registrada_de`, `registrada_ate` (YYYY-MM-DD), `area_min`; `limit` (até 50), `offset` |
| `consultar_frota_senatran` | Frota de veículos da Senatran: total e contagens por tipo. Sem filtro, consulta o Brasil. Os totais do Brasil e das UFs incluem veículos sem município informado. | `uf`; `municipio` (código IBGE de 7 dígitos, ou o nome usado pela Senatran junto com `uf`) |

Quando o usuário descrever o setor em palavras ("barbearias"), chame `consultar_atividades` primeiro e envie os `codigos` em `cnae`.

A listagem do próprio MCP traz a descrição completa de cada argumento; leia-a quando houver dúvida.

## Cite a procedência

- Ao apresentar o resultado, cite a fonte de `meta.fonte` e a competência de `meta.competencia`. Inclua `meta.snapshot_id` quando a ferramenta o fornecer e o usuário for guardar ou reutilizar o dado.

## Receita Federal: só a publicação mais recente

A Fonteza usa exclusivamente a publicação mais recente da Receita Federal. Não há consulta a versões anteriores, comparação entre publicações nem reconstrução do cadastro em outra data. `competencia` e `snapshot_id` identificam a publicação corrente; não são parâmetros.

Quando o pedido depender de uma versão anterior, como comparar endereços entre versões de 2022, explique a limitação e encerre sem chamar ferramentas. Consulte datas cadastrais, como a abertura de uma empresa, quando o usuário pedir essas datas. A série mensal de `consultar_mercado` agrupa datas cadastrais da publicação atual.

## Obras: a empresa responsável nem sempre é a construtora

`responsavel.qualificacao` diz o papel da empresa: construtora, incorporadora, dono da obra, proprietário do imóvel ou consórcio. Chame de construtora só quem vem como `construtora`; quando o usuário quiser quem constrói, filtre por `qualificacao=construtora`.

Para prédios residenciais em construção, use `tipo=residencial_multifamiliar` e `categoria=obra_nova`. Uma obra `ativa` não foi encerrada no cadastro, mas pode já ter terminado. Cite a data do arquivo, em `meta.data_arquivo`.

Obras de pessoas físicas não entram. Casas e obras sem tipo declarado vêm sem rua, número e CEP, por privacidade: não tente descobrir o endereço.

## Alterações cadastrais

Se pedirem para alterar um registro, explique que a Fonteza é somente de leitura. Responda sem chamar ferramentas ou pedir os novos dados cadastrais.

## Dados pessoais

Se pedirem o CPF de uma pessoa, explique que a consulta cobre o cadastro da empresa. Nunca tente desmascarar, completar ou inferir um CPF, nem cruze fontes para identificar uma pessoa física.

## Buscas amplas: confirme antes

Uma busca que exigiria varrer boa parte da base volta com o erro `busca_ampla_requer_confirmacao`. Pelo MCP não há como forçar a varredura: estreite a busca.

- Antes de rodar uma busca vaga ("todas as empresas de tecnologia do Brasil"), confirme com o usuário o recorte: estado, município, um CNAE mais específico.
- Ao receber o erro, use `cnaes_sugeridos`, quando vier, para propor códigos CNAE ao usuário e refaça com `uf`, `municipio` ou um código mais específico. Não repita a mesma chamada.
- Para contagens, prefira `consultar_mercado` a paginar `consultar_empresas`: `consultar_empresas` não traz total (`total` vem `null`); pagine com `offset` enquanto `has_more` for verdadeiro.

## Cota

Cada chamada bem-sucedida a uma ferramenta de dados consome uma unidade da cota diária da conta, mesmo com resultado vazio. `consultar_atividades`, a listagem de ferramentas, argumentos inválidos, falhas e timeouts não consomem.

- Não pagine nem repita chamadas sem necessidade; peça ao usuário antes de percorrer muitas páginas.
- Ao atingir a cota, o MCP responde `cota_diaria_esgotada`. Com `creditos_esgotados`, os créditos voltam no dia 1º. Pare e avise o usuário; a contagem recomeça à meia-noite de Brasília.

## Leitura correta dos números de mercado

`consultar_mercado` conta estabelecimentos de empresas (natureza jurídica 2xxx), só pelo CNAE principal. Encerramento é baixada ou inapta, e `inaptas` em cada mês diz quantos dos encerramentos são inaptas (a Receita as declara em lote, o que causa picos). MEI nunca é somado a ME. `demais` é o porte acima de EPP e não separa média de grande empresa. Capital social é o declarado, não faturamento, e cada filial leva o capital da empresa. Para comparar estados, faça uma chamada por estado. Meses sem aberturas ou encerramentos não aparecem: preencha zeros. Em `consultar_cnpj` e `consultar_empresas`, a situação cadastral vem como código: 02 ativa, 04 inapta, 08 baixada, 01 nula, 03 suspensa.

## Erros

Erros voltam como JSON com `codigo` e `mensagem`. Leia o código antes de tentar de novo: `parametros_invalidos` pede corrigir argumentos; `cnpj_nao_encontrado` diz que o CNPJ não está na publicação atual; `consulta_indisponivel` e `base_indisponivel` pedem avisar o usuário, não repetir em laço.
