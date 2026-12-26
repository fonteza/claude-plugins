# Fonteza para Antigravity

Plugin oficial da [Fonteza](https://fonteza.com.br) para o [Google Antigravity](https://antigravity.google). Ele conecta o Antigravity ao MCP remoto da Fonteza e instala uma skill que ensina o agente a consultar os dados corretamente.

Com ele, o agente consulta dados públicos oficiais do Brasil:

- cadastro de empresas da Receita Federal: CNPJ, município, atividade, porte, situação, telefone e e-mail;
- obras de construção registradas por empresas no Cadastro Nacional de Obras, com a empresa responsável;
- números de mercado de um setor num estado: empresas ativas, aberturas e encerramentos;
- frota de veículos registrada na Senatran, no Brasil, numa UF ou num município.

## Instalação

No terminal:

```bash
agy plugin install https://github.com/fonteza/claude-plugins/tree/main/antigravity
```

Depois, abra `/plugin` no Antigravity CLI ou **Plugins > Installed** no aplicativo, escolha **Fonteza** e entre com a sua conta Fonteza no navegador. Não é preciso copiar chave. Você precisa de uma conta com acesso à API e ao MCP durante o período de teste ou com um plano ativo.

Para atualizar, rode o mesmo comando de instalação.

## Experimente

- “Confira a situação cadastral do CNPJ 00.000.000/0001-91 e cite a fonte.”
- “Encontre até três empresas com Banco do Brasil no nome no Distrito Federal.”
- “Encontre prédios residenciais em construção em Curitiba e mostre a construtora de cada um.”

## Ferramentas

| Ferramenta | O que faz |
| --- | --- |
| `consultar_atividades` | Encontra os códigos CNAE de uma atividade. Gratuita. |
| `consultar_empresas` | Busca empresas por nome, CNPJ, atividade ou códigos CNAE, com filtros. |
| `consultar_cnpj` | Situação cadastral e dados da empresa. |
| `consultar_mercado` | Números de mercado de um setor num estado. |
| `consultar_obras` | Obras de construção de empresas por lugar, tipo e data, com telefone e e-mail da empresa responsável. |
| `consultar_frota_senatran` | Frota de veículos por tipo, no Brasil, numa UF ou num município. |

## Dados e privacidade

As ferramentas enviam ao MCP os parâmetros de cada consulta, como CNPJ, atividade ou município. As consultas são só de leitura. A Fonteza registra o uso para aplicar a cota da conta e guarda registros técnicos para operar o serviço.

- A Fonteza usa só a publicação mais recente da Receita Federal. Não há consulta a versões anteriores do cadastro.
- Toda resposta traz a fonte e, para dados da Receita, a competência e o `snapshot_id` da publicação.
- O quadro de sócios não faz parte das respostas. Na lista de obras, as casas vêm sem endereço.

[Aviso de privacidade](https://fonteza.com.br/privacidade) · [Documentação completa](https://fonteza.com.br/docs/agentes)

## Suporte

contato@fonteza.com.br
