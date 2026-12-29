# Regras de negócio e fluxogramas da empresa

Nesse arquivo é destinado para que os funcionários saibam qual deve ser o processo de cadastro funcionários, clientes, contratos, planos etc. além de saber quando alterar estados de algumas desses entendidades em determinadas circo instancias quando aplicável.
esse tipo de informação é extramamente importate para que não aconteçam erros durante o preenchimentos dos dados, restrições do BD e possíveis validações no software dedicado a essa daptação de informações gerando informações que não estão condizentes com a realidade e premisas planejadas gerando dados poluidos que conseguentemente podem gerar métricas e previsões falsas o que gera por sua vez podem gerar decisões estratégicas ruins.

## Preenchimentos Simplificados
alguamas tabelas não tem estados que se alteram com condições específicas e basicamente o flexo é só criar a entidade com suas informações orbiagatorias ou não além disso todas aqui tem informações preenchidas manualmente (nenhuma instancia é gerada pelo sistema), elas são:

- Funcionários

- Clientes: Cuidado apenas de escolher o tipo corretamente entre empresa e pessoa física

- Plano: as informações de preço podem ser alteradas com o tempo por alterações nos custos, inflação etc. por isso existe uma tabela `Preco_Plano` com o valor e sua dada de inicio e termino (null caso não tenha esse seja o preço vigente) assim como os benefícios também podem ter alterações por termino de contratos, custos alterados etc. na qual o histórico fica na tabela `Beneficio_Plano`.

## Preenchimentos com Regras

### Contratos (Colunas)
- Data_Fim_Fidelidade: Define quanto tempo vai durar o contrato do cliente, caso ele queira cancelar antes vai pagar uma multa de cancelamento, para pessoas físicas a fidelidade vai ser sempre de 12 meses e o valor do plano mensal vai ser diminuio em 15%, a multa de cancelamento vai ser igual a (valor mensal do plano * 0,15) * quantidade de meses faltantes para terminar a fidelidade; clientes sem fidelidade ficam com o valor original do plano e sem possibilidade de multa.

- Data_Proximo_Reajuste: Data prevista para ter um reajuste de valor no contrato, o preço pode aumentar, diminuir ou permanecer o mesmo, o valor padrão vai ser de 12 meses para pessoas físicas e para contratos com empresas precisa ser definido em sua criação.
```mermaid
flowchart TD
```