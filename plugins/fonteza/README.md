# Fonteza

Dados oficiais que seu agente sabe citar.

Conecte o Claude à base de CNPJs da Receita Federal pelo MCP remoto da
Fonteza. Consulte a situação cadastral de um fornecedor, encontre empresas
por atividade e município, liste obras de construção, veja números de mercado
por CNAE ou a frota de veículos da Senatran. Nas respostas
com dados da Receita Federal, cite a fonte e o mês de referência da publicação.

## Conecte sua conta

Depois de instalar o plugin, conecte o servidor Fonteza e entre com sua conta
Fonteza no navegador. No Claude Code, abra `/mcp` e selecione `fonteza`.
Você precisa de uma conta com acesso à API e ao MCP durante o período de
teste ou com um plano ativo. [Guia de conexão](https://fonteza.com.br/docs/agentes)

## Experimente no Claude

- **Consulta por CNPJ.** “Confira a situação cadastral do CNPJ 00.000.000/0001-91. Informe a fonte e o mês de referência.”
- **Busca de empresas.** “Encontre até cinco empresas com ‘Banco do Brasil’ no nome no Distrito Federal. Mostre apenas razão social, CNPJ e município. Cite a fonte.”
- **Números de mercado.** “Quantos estabelecimentos do CNAE 5611-2/01 estão ativos no Paraná? Informe a fonte e o mês de referência.”
- **Frota de veículos.** “Quantos veículos estão registrados na frota da Senatran em São Paulo? Informe a fonte e o mês de referência.”
- **Obras de construção.** “Encontre prédios residenciais em construção em Curitiba e mostre a construtora de cada um.”

## Dados e privacidade

O plugin inclui uma skill e uma conexão HTTPS com
[`https://fonteza.com.br/mcp`](https://fonteza.com.br/mcp). As ferramentas
enviam ao MCP os parâmetros necessários para cada consulta, como CNPJ,
atividade ou município. As consultas são de leitura. A Fonteza registra uso
para aplicar a cota da conta e utiliza registros técnicos para operar o serviço.
O quadro de sócios não faz parte das respostas, e as casas vêm sem endereço na
lista de obras. As bases de CNPJs e de obras usam a publicação mais
recente da Receita Federal. [Aviso de privacidade](https://fonteza.com.br/privacidade)

## Suporte

Se a sessão expirar, reconecte o servidor e entre de novo. Se atingir a cota
diária, aguarde a renovação à meia-noite de Brasília. Para dúvidas sobre uso,
privacidade ou segurança, escreva para [contato@fonteza.com.br](mailto:contato@fonteza.com.br).
