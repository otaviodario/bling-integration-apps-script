# Bling Integration - Google Apps Script

Sistema de integração avançada com o Bling ERP em Google Sheets. Automatiza o gerenciamento de estoque, produtos, vendas, relatórios de BI, tokens de API, vinculações de multi-lojas e verificações de cancelamentos. Projetado para operações de e-commerce no mercado brasileiro, com suporte a marketplaces e sincronização de dados em tempo real.

## Funcionalidades Principais

- **Gerenciamento de Estoque**: Lançamento de balanços em lotes no Bling, sincronização automática entre planilhas e ERP via triggers, alertas visuais para mínimo/máximo, e relatórios de itens para produção.

- **Controle de Produtos**: Consulta/atualização por ID/SKU, replicação entre contas (descrições, estoques, variações, fotos, categorias), listagem e preenchimento de categorias, verificação de composições (componentes e quantidades).

- **Integrações com Bling**: Gerenciamento de tokens (geração/refresh), vinculação/exclusão de multi-lojas, importação/exportação de dados (ex.: estoque entre contas), e saídas de estoque para fulfillment (ex.: ML).

- **Relatórios e BI**: Geração de dados brutos para BI, consolidação de pedidos/vendas por mês, relatórios de churn/SLA, projeções, e verificações de cancelados com reparo visual.

- **Vendas e Pedidos**: Atualizações de vendas em marketplaces (ex.: ML), geração de NFs, listagem de pendentes, e integração de dados planilha-Bling.

- **Utilitários Adicionais**: Criação de abas de controle, alternância de formatação (cores zebra), agendamento de funções via triggers diários, e prompts para inputs (ex.: números de pedido).

Interface via menus customizados ("Executar Scripts") e triggers automáticos (onEdit/onOpen) para eficiência operacional.

## Por que Utilizar?

Simplifica integrações com Bling em e-commerce, reduzindo erros manuais e automatizando fluxos de estoque/vendas. Fornece relatórios acionáveis para BI e logística, com escalabilidade para múltiplas contas/lojas.

## Requisitos

- Conta Google Sheets.  
- Acesso a Extensões > Apps Script para configuração.  
- Credenciais Bling (client ID/secret, tokens) na aba "Acessos".

## Instalação

1. Crie uma planilha no Google Sheets.  
2. Acesse Extensões > Apps Script e configure o projeto.  
3. Implemente as funções nos arquivos .gs correspondentes.  
4. Execute `onOpen()` para gerar menus.  
5. Configure abas como "Estoque Geral", "Acessos", "Dados BI" e "Controle Estoque".

## Configurações e Personalizações

- Delays e lotes: Variáveis como `DELAY_MS` e `BATCH_SIZE` para otimizar API calls.  
- IDs e mapeamentos: Depósitos, lojas, categorias no Bling (ex.: em vinculoMultiloja).  
- Tokens e autenticação: Colunas na aba "Acessos" para tipos de contas.  
- Exclusões: Listas de SKUs/produtos a ignorar em funções como attEstoque.  
- Triggers: Funções para criar/remover agendamentos (ex.: diários para vendas em marketplaces).

## Compatibilidade e Limitações

Testado em 2025/2026 no Google Sheets. Dependente de APIs do Bling; limites de execução do Apps Script aplicam-se a volumes altos.

## Licença

MIT – Livre para uso e modificação interna, sem garantia.

Desenvolvido por Otávio Dario  
LinkedIn: https://www.linkedin.com/in/otaviodario/  
Aberto a contribuições via issues. Versão: fevereiro 2026.
