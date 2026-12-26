# Plugins da Fonteza

Plugins oficiais da [Fonteza](https://fonteza.com.br). Os do [Google Antigravity](https://github.com/fonteza/plugins/tree/main/antigravity) e do [Grok Bot](https://github.com/fonteza/plugins/tree/main/grok-bot) têm instruções próprias. Esta página trata do plugin para o [Claude Code](https://claude.com/claude-code), que conecta o Claude Code ao MCP remoto da Fonteza e instala uma skill que ensina o Claude a consultar os dados corretamente.

Com ele, o Claude consulta dados públicos oficiais do Brasil:

- cadastro de empresas da Receita Federal: CNPJ, município, atividade, porte, situação, telefone e e-mail;
- obras de construção registradas por empresas no Cadastro Nacional de Obras, com a empresa responsável;
- números de mercado de um setor num estado: empresas ativas, aberturas e encerramentos;
- frota de veículos registrada na Senatran, no Brasil, numa UF ou num município.

## Instalação

No Claude Code:

```
/plugin marketplace add fonteza/plugins
/plugin install fonteza@fonteza
```

Depois, rode `/mcp`, escolha `fonteza` e entre com a sua conta Fonteza no navegador. Não é preciso copiar chave.

Para conferir, peça ao Claude: "Quantas empresas de padaria estão ativas em Curitiba?". Ele chama `consultar_mercado`.

## Alternativa: chave de API

Se preferir não usar o login pelo navegador, ou se o seu ambiente não abre um navegador, crie uma chave no [painel](https://fonteza.com.br/app/login), em **Chaves de API**, e adicione o MCP direto:

```bash
claude mcp add --transport http fonteza https://fonteza.com.br/mcp --header "Authorization: Bearer $FONTEZA_API_KEY"
```

Guarde a chave numa variável de ambiente ou num gerenciador de segredos; nunca em arquivos versionados ou prompts. Neste caso a skill não vem junto: instale o plugin também se quiser as instruções de uso, ou leia o [guia para agentes](https://fonteza.com.br/docs/agentes).

## Ferramentas

| Ferramenta | O que faz |
| --- | --- |
| `consultar_atividades` | Encontra os códigos CNAE de uma atividade. Gratuita. |
| `consultar_empresas` | Busca empresas por nome, CNPJ, atividade ou códigos CNAE, com filtros. |
| `consultar_cnpj` | Situação cadastral e dados da empresa. |
| `consultar_mercado` | Números de mercado de um setor num estado. |
| `consultar_obras` | Obras de construção de empresas por lugar, tipo e data, com telefone e e-mail da empresa responsável. |
| `consultar_frota_senatran` | Frota de veículos por tipo, no Brasil, numa UF ou num município. |

## Cota

Cada chamada bem-sucedida a uma ferramenta de dados consome uma unidade da cota diária da sua conta, mesmo com resultado vazio. Argumentos inválidos, falhas e timeouts não consomem. A contagem recomeça à meia-noite de Brasília.

## Sobre os dados

- A Fonteza usa só a publicação mais recente da Receita Federal. Não há consulta a versões anteriores do cadastro.
- Toda resposta traz a fonte e, para dados da Receita, a competência e o `snapshot_id` da publicação.
- O quadro de sócios não faz parte das respostas. Na lista de obras, as casas vêm sem endereço.

Documentação completa: [fonteza.com.br/docs/agentes](https://fonteza.com.br/docs/agentes).

## Suporte

contato@fonteza.com.br
