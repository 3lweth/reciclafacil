# ReciclaFácil

Aplicativo de gestão para loja de reciclagem, criado a partir de um problema real de controle de estoque, vendas e caixa, e publicado para uso diário em celular e tablet.

**Aplicativo no ar:** https://reciclafacil.pages.dev/  
**Desenvolvido por:** [3lweth](https://github.com/3lweth)
**Portfólio:** https://3lweth.pages.dev/

## O problema

A loja controlava entradas de material, estoque, preços de compra e venda, vendas, despesas e fechamento de caixa de forma manual. Isso gerava retrabalho, dúvida sobre o estoque real e documento para o comprador feito à mão.

## A solução

Um aplicativo web instalável, com acesso restrito à equipe, organizado em cinco frentes de uso diário:

- **Rotina diária**: registro das entradas de material por data, com estoque, valor de venda e lucro potencial sempre visíveis.
- **Dia de vender**: baixa de estoque com bloqueio de venda acima do disponível, comprador opcional, receita e lucro calculados.
- **Desconto de bags**: o material é pesado junto com os bags, cada bag é lançado com seu peso individual e o sistema desconta a tara para chegar ao peso líquido vendido, com bruto, desconto e líquido visíveis para o comprador.
- **Materiais**: preço de compra e preço de venda cadastrados uma única vez por material e reaproveitados automaticamente nos registros seguintes, com histórico preservado quando o preço muda.
- **Despesas e fechamento**: despesas diversas por categoria, fechamento do dia e fechamento por período, com vendas, compras, despesas, resultado de caixa e resultado líquido.
- **Documentos para compradores**: planilha Excel e PDF apresentáveis, com a identidade da loja, seleção de itens, estoque visível na escolha, quantidades ajustáveis e data automática.
- **Planilha de controle**: exportação completa em Excel, com resumo, materiais, entradas, vendas e despesas.

## Tecnologia

- React e TypeScript, com interface mobile first em retrato e navegação por toque
- PWA instalável, com funcionamento offline para consulta e fila de sincronização de novos registros
- Banco de dados PostgreSQL com autenticação por e-mail e senha e regras de acesso por perfil, administrador e usuário comum
- Hospedagem em nuvem com endereço próprio e conexão criptografada
- Geração de planilhas Excel e documentos PDF dentro do próprio aplicativo

## Resultado

O sistema saiu do papel para a operação real da loja: login da equipe funcionando, registros lançados e conferidos no tablet, limpeza de registros restrita ao administrador e melhorias contínuas a partir do uso, como a exibição do estoque na seleção de venda e o desconto da tara dos bags.

## Sobre este repositório

Este repositório é a vitrine pública do projeto. O código-fonte é privado, pois o ReciclaFácil está em evolução para atender outros pequenos comércios além da reciclagem, com configuração de nome, logo e cores por loja.

Quer um sistema assim para o seu comércio? Fale comigo pelo GitHub: [3lweth](https://github.com/3lweth).
