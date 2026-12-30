# Registro de Decisões de Arquitetura (PENDENTE: INFORMAÇÕES SÓ PARA LEMBRAR TÓPICOS)

-- para lembrar e depois documentar:

- porque os dados CPF e CEP são char e não númericos
- porque foi escolhidos criar um banco de dados normalizado e quais os beneficios e malefícios atrelados a essa escolha e também OLTP x OLAP mais para frente quando a parte do dashbord for feita
- colunas com tipo numeric e o erro com números float
- explicar qual o limite de internet dos planos e necessidade de expandir
- informações coletas pensando em sua utilização futura como: chamatos-OS ser uma relação (1:N), ou seja, vários chamados podem estar associados a uma OS, assim é possível saber quanto o cliente insistiu por aquela visita o que é útil no ML
- simplificações para para diminuir o scopo do projeto como tabelas e informações que não existem, OS realizadas por somente um técnico etc.
- informações recalculadas eventualmente ou somente quando necessário...
- Regras para troca de plano para evitar que clientes possam entrar em um plano barato e fazer upgrade para um plano caro (ambos com fidelidade) e ficar com a multa do passado, ao mesmo tempo que não faz o cliente pagar sempre uma multa ao trocar de plano e quando troca de um com fidelidade para um sem fidelidade