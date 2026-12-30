# Provedor de Internet: dos dados ao Machine Learning

Projeto de engenharia e ciência de dados de ponta a ponta sobre um **provedor de internet fictício**: das regras de negócio à previsão de cancelamento de clientes (*churn*).

A ideia central é simples: **um modelo de Machine Learning só é tão bom quanto os dados que o alimentam**. Regras de negócio mal definidas e um banco modelado sem pensar em análise geram históricos perdidos e métricas enganosas. Por isso o projeto começa bem antes do modelo.

> **Status:** modelagem concluída em sua primeira versão. Próxima etapa: criar e povoar o banco de dados.

## Etapas do projeto

| Etapa | O que envolve | Situação |
|---|---|---|
| Regras de negócio | processos, estados e exceções | ✅ Concluído |
| Modelagem relacional | 24 tabelas | ✅ Concluído |
| Normalização | análise da 1ª à 3ª forma normal | ✅ Concluído |
| Dicionário de dados | tipos, restrições e origem de cada coluna | ✅ Concluído |
| Diagrama do banco | visão das tabelas e relacionamentos | 🔄 A atualizar |
| Decisões de arquitetura | o que foi escolhido e por quê | 🔄 Em andamento |
| Banco de dados | PostgreSQL com Docker | ⏭️ Próximo |
| Dados sintéticos | gerador em Python que respeita as regras | ⬜ Planejado |
| ETL e esquema estrela | camada analítica | ⬜ Planejado |
| Preparação dos dados | variáveis para o modelo, sem *leakage* | ⬜ Planejado |
| Modelo de churn | treino e avaliação | ⬜ Planejado |
| Dashboard | resultados e indicadores | ⬜ Planejado |

## Documentação

| Documento | O que você encontra |
|---|---|
| [Regras de negócio](Modelagem%20do%20BD%20e%20regras%20de%20Negocio%20%28P1%29/Regras%20de%20Negocio%20e%20Contexto/Regras_negocio.md) | contratação, fidelidade, cobrança, atraso, chamados e visitas |
| [Fluxogramas](Modelagem%20do%20BD%20e%20regras%20de%20Negocio%20%28P1%29/Regras%20de%20Negocio%20e%20Contexto/Fluxogramas.md) | os processos e os estados do contrato desenhados |
| [Modelo relacional e normalização](Modelagem%20do%20BD%20e%20regras%20de%20Negocio%20%28P1%29/Modelagem%20dos%20dados/Modelagem_Dados.md) | tabelas, chaves e análise das formas normais |
| [Dicionário de dados](Modelagem%20do%20BD%20e%20regras%20de%20Negocio%20%28P1%29/Dicionario%20de%20dados/Dicionario_Dados.md) | cada coluna de cada tabela |
| [Diagrama completo (PDF)](Modelagem%20do%20BD%20e%20regras%20de%20Negocio%20%28P1%29/Modelagem%20dos%20dados/Diagrama.pdf) | versão visual do modelo (anterior aos últimos ajustes) |

## O modelo em resumo

Visão simplificada das entidades principais:

```mermaid
erDiagram
    Cliente ||--o{ Contrato : assina
    Contrato ||--|{ Alteracoes_Status : "historico de status"
    Contrato ||--|{ Alteracoes_Plano_Contrato : "historico de plano"
    Plano ||--o{ Alteracoes_Plano_Contrato : contratado
    Plano ||--o{ Preco_Plano : "historico de preco"
    Contrato ||--o{ Consumo_Envio : consome
    Contrato ||--o{ Chamado : abre
    Ordem_Servico o|--o{ Chamado : "originada por"
    Contrato o|--o{ Ordem_Servico : recebe
    Ordem_Servico ||--o{ Visita : agenda
    Contrato ||--o{ Cobranca : gera
    Cobranca ||--o{ Ajuste_Cobranca : ajustada
    Cobranca ||--o{ Pagamentos : paga
```

## Decisões que preparam o Machine Learning

- **Histórico em vez de sobrescrita:** status, plano e preço guardam início e fim, o que permite reconstruir como o cliente estava em qualquer data, sem usar informação do futuro no treino.
- **Churn bem definido:** só conta o cancelamento de um contrato que chegou a ser ativado.
- **Insistência do cliente:** vários chamados podem apontar para a mesma ordem de serviço, mostrando quantas vezes ele precisou cobrar.
- **Comportamento financeiro:** cobranças, ajustes e pagamentos ficam separados, preservando atrasos, descontos e multas.

## Tecnologias

- **Em uso:** Git, Markdown, Mermaid, dbdiagram.io
- **Próximas:** PostgreSQL, Docker, DBeaver, Python
- **Previstas:** dbt, Airflow, scikit-learn

## Como executar

Ainda não há código para executar. As instruções serão adicionadas junto com o banco de dados.

## Sobre os dados e as regras

A empresa, os clientes e todos os dados são **fictícios**. As regras de negócio são inspiradas na legislação brasileira, mas não são iguais a ela e não servem como referência jurídica.

## Autor

**Alisson Arruda**, estudante de Ciência da Computação na UFPE. [GitHub](https://github.com/alisson-vini)