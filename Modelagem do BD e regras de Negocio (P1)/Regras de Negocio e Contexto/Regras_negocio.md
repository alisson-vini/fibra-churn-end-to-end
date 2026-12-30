# Regras de negócio

> **Aviso:** este documento é **inspirado** na legislação brasileira e em práticas de mercado, mas **não é igual à legislação vigente** nem serve como referência jurídica. A empresa é fictícia e várias regras foram simplificadas ou inventadas para o projeto.

Este documento orienta os funcionários sobre como cadastrar funcionários, clientes, planos e contratos, e quando mudar o estado de cada um. Ele também serve de base para as restrições do banco de dados e para as validações do software. Dados preenchidos fora dessas regras geram métricas e previsões erradas, o que leva a decisões ruins.

- Os processos desenhados estão em [Fluxogramas.md](Fluxogramas.md).
- As colunas de cada tabela estão no [Dicionário de Dados](../Dicionario%20de%20dados/Dicionario_Dados.md).

## Sumário

- [Cadastros](#cadastros)
- [Planos e preços](#planos-e-preços)
- [Contratação](#contratação)
- [Fidelidade e reajuste](#fidelidade-e-reajuste)
- [Estados do contrato](#estados-do-contrato)
- [Suspensão a pedido](#suspensão-a-pedido)
- [Cancelamento](#cancelamento)
- [Cobrança e pagamento](#cobrança-e-pagamento)
- [Atraso e bloqueio](#atraso-e-bloqueio)
- [Contestação e ressarcimento](#contestação-e-ressarcimento)
- [Chamados](#chamados)
- [Ordens de serviço e visitas](#ordens-de-serviço-e-visitas)
- [Mudança de plano e de endereço](#mudança-de-plano-e-de-endereço)
- [Privacidade dos dados](#privacidade-dos-dados)

## Cadastros

Funcionários, clientes, planos e benefícios não têm fluxo de estados: basta criar o registro com as informações obrigatórias.

- **Funcionários:** o desligamento é registrado em `Data_Saida`. O registro nunca é apagado.
- **Clientes:** escolher corretamente entre pessoa física e empresa. Cada cliente é um dos dois, nunca ambos.
- **Pessoa física:** precisa ter 18 anos ou mais.
- **CPF e CNPJ:** não podem se repetir. Antes de cadastrar, pesquisar se o cliente já existe.
- **Retorno de cliente:** reaproveita o cadastro e cria um **novo contrato**. Débitos anteriores precisam ser quitados antes.

## Planos e preços

- O preço de um plano fica em `Preco_Plano`. Para mudar, encerra-se o preço vigente (`Data_Fim`) e cria-se outro, que começa no dia seguinte.
- Um plano tem exatamente **um preço vigente** por data. Os períodos não podem se sobrepor.
- Os benefícios seguem a mesma lógica em `Beneficio_Plano`. Uma mudança vale para todos os contratos do plano.
- Mudar o preço do plano **não altera os contratos existentes** até a data de reajuste de cada um.

**Qual preço o contrato paga:** o preço de `Preco_Plano` vigente na data mais recente entre a criação do contrato, o último reajuste e a última troca de plano.

## Contratação

Fluxo: [contratação e instalação](Fluxogramas.md#contratação-e-instalação)

1. O funcionário verifica se o endereço tem cobertura.
2. Cria o contrato, com status `aguardando_assinatura`.
3. O sistema envia o contrato ao e-mail ou telefone cadastrado. A assinatura também pode ser presencial, registrada manualmente.
4. Assinado, o status vai para `aguardando_instalacao` e o sistema abre uma OS de `instalacao`.
5. Quando o técnico conclui a instalação, o sistema preenche `Data_Ativacao_Real` e muda o status para `ativo`.

- Contrato não assinado em **30 dias** é cancelado.
- **Arrependimento:** quem contratou à distância pode desistir em até 7 dias após a assinatura, sem multa e com devolução do que pagou.

## Fidelidade e reajuste

### Fidelidade

| | Pessoa física | Empresa |
|---|---|---|
| É opcional? | sim | sim |
| Duração | 12 meses | definida na contratação |
| Desconto | 15% sobre o preço do plano | 15% sobre o preço do plano |

- Sem fidelidade, o cliente paga o preço normal e não há multa.
- `Data_Fim_Fidelidade` é contada a partir da ativação.
- O desconto entra em cada mensalidade como um ajuste percentual em `Ajuste_Cobranca`.
- Terminada a fidelidade, o desconto acaba, a menos que o cliente aceite uma nova.

**Multa por cancelamento antecipado:**

```
multa = preço mensal do plano atual × 0,15 × meses completos que faltam
```

Exemplo: plano de R$ 100, com 5 meses restantes: 100 × 0,15 × 5 = **R$ 75**.

Não há multa quando o cancelamento é causado por falha da empresa, quando há arrependimento em 7 dias ou quando o contrato ainda não foi ativado.

### Reajuste

- Pessoa física: a cada **12 meses**.
- Empresa: o intervalo é definido na contratação, nunca menor que 12 meses.
- No reajuste, o preço pode aumentar, diminuir ou permanecer igual.
- Uma troca de plano reinicia a contagem: `Data_Proximo_Reajuste` passa a ser contada a partir da data da troca.
- No reajuste, o sistema atualiza `Data_Ultimo_Reajuste` e `Data_Proximo_Reajuste`. Antes do primeiro reajuste, `Data_Ultimo_Reajuste` fica vazia.

## Estados do contrato

Fluxo: [estados do contrato](Fluxogramas.md#estados-do-contrato)

| Status | Significado | Tem cobrança nova? | Motivo obrigatório? |
|---|---|---|---|
| `aguardando_assinatura` | criado, sem assinatura | não | não |
| `aguardando_instalacao` | assinado, sem serviço | não | não |
| `ativo` | serviço funcionando | sim | não |
| `suspenso` | parado a pedido do cliente | não | sim |
| `bloqueado` | parado por falta de pagamento | não | sim |
| `cancelado` | encerrado | não | sim |

- Cada contrato tem **um único status atual**: o registro com `Data_Termino` vazia.
- Toda mudança encerra o registro atual e cria outro. O histórico nunca é editado.
- `cancelado` é definitivo. Para voltar, o cliente faz um novo contrato.
- **Para análise e Machine Learning:** um contrato conta como perdido (*churn*) quando chega a `cancelado` depois de ter sido ativado. Desistências antes da ativação ficam de fora.

## Suspensão a pedido

Fluxo: [suspensão a pedido](Fluxogramas.md#suspensão-a-pedido)

- O cliente pede abrindo um chamado da categoria `pedido_suspensao`.
- Exige contrato `ativo` e sem débitos vencidos.
- Duração de **30 a 60 dias**, no máximo **uma vez a cada 12 meses**.
- O funcionário registra o motivo (viagem, dificuldade financeira etc.) e a data prevista de volta, em `Data_Termino_Prevista`.
- Nessa data, o sistema volta o status para `ativo`. O cliente pode pedir a volta antes, e a data prevista permanece registrada.
- Não há cobrança no período, e a fidelidade é prorrogada pelo mesmo número de dias.

## Cancelamento

Fluxo: [cancelamento](Fluxogramas.md#cancelamento)

- O cliente pode pedir a qualquer momento, **mesmo com débitos**.
- O pedido é registrado em um chamado `pedido_cancelamento`.
- O funcionário pode fazer uma proposta para o cliente ficar, mas não pode dificultar o cancelamento.
- Confirmado o pedido, o cancelamento é **imediato**.
- Mensalidades em aberto de períodos ainda não usados são canceladas; se já foram pagas, o valor é devolvido.
- O sistema gera a cobrança proporcional aos dias usados e a multa de fidelidade, se houver. Os débitos anteriores continuam existindo.
- O sistema abre uma OS de `retirada_equipamento`, sem custo para o cliente.

Se o cliente desistir do pedido, o chamado é encerrado como `resolvido` e nada muda no contrato. Esse registro é útil para o modelo de churn.

## Cobrança e pagamento

- A primeira mensalidade é gerada na ativação.
- Cada uma das seguintes é gerada pelo sistema **assim que a anterior é paga**. Se a anterior não for paga, é gerada **10 dias antes do próprio vencimento**.
- Só há geração para contratos `ativo`, e nunca duas cobranças para o mesmo período.
- O vencimento pode ser nos dias 1, 5, 10, 15, 20 ou 25.
- Pessoa física: somente modalidade `mensal`. Empresa: `mensal`, `trimestral` ou `anual`.
- A mensalidade `mensal` cobra o período já usado. As modalidades `trimestral` e `anual` são cobradas antecipadamente.
- A primeira mensalidade é proporcional aos dias entre a ativação e o fim do período.
- Cobranças avulsas (`instalacao`, `equipamento`, `entrada`) são criadas por um funcionário e não têm período.
- Uma cobrança nunca é apagada: para anular, preencher `Data_Cancelamento` e `Motivo_Cancelamento`.

**Valor final:** valor base, mais os acréscimos, menos os descontos. Percentuais são sempre calculados sobre o valor base.

**Quitação:** a cobrança está paga quando a soma dos pagamentos alcança o valor final. Pagamento parcial não interrompe o atraso.

## Atraso e bloqueio

Fluxo: [atraso, bloqueio e cancelamento](Fluxogramas.md#atraso-bloqueio-e-cancelamento)

| Quando | O que acontece |
|---|---|
| 1º dia de atraso | o sistema notifica o cliente (valor, prazo e consequências) e passam a contar multa de 2% e juros de 1% ao mês, proporcionais aos dias |
| 5º dia de atraso | o sistema abre um chamado `cobranca`, e um atendente entra em contato |
| 15 dias após a notificação | sem pagamento, o contrato vai para `bloqueado` |
| 60 dias após o bloqueio | sem pagamento, o contrato vai para `cancelado` |

- O chamado `cobranca` não altera o prazo do bloqueio.
- O sistema atribui esse chamado ao atendente ativo com menos chamados em aberto e registra o `Canal` como `telefone`.
- Antes do cancelamento, o cliente é notificado novamente.
- Pago o débito antes do cancelamento, o serviço volta em até **1 dia**, sem taxa de religação.
- Multa e juros são calculados na consulta. No pagamento, o valor cobrado é gravado em `Ajuste_Cobranca`.
- No cancelamento por dívida, a multa de fidelidade também se aplica.

## Contestação e ressarcimento

- O cliente pode contestar uma cobrança em até 3 anos, abrindo um chamado `cobranca`.
- A empresa responde em até 30 dias. Enquanto isso, a cobrança contestada não gera bloqueio.
- Contestação aceita e **não paga:** a cobrança é cancelada ou recebe um desconto.
- Contestação aceita e **já paga:** o cliente recebe o dobro do valor pago a mais, como desconto na próxima fatura.

## Chamados

Fluxo: [chamado, ordem de serviço e visita](Fluxogramas.md#chamado-ordem-de-serviço-e-visita)

- Todo contato de um cliente gera um chamado. O número do chamado é o protocolo informado a ele.
- Reclamações são resolvidas em até **7 dias**; outros pedidos, em até **10 dias**.
- Chamados não são apagados.

| Categoria | Pode gerar OS? |
|---|---|
| `sem_conexao` | sim |
| `lentidao` | sim |
| `mudanca_endereco` | sim |
| `pedido_cancelamento` | sim (retirada do equipamento) |
| `pedido_suspensao` | não |
| `cobranca` | não |
| `contato_comercial` | não |

| Resultado | Quando usar |
|---|---|
| `resolvido` | resolvido no próprio atendimento |
| `gerou_os` | precisa de visita técnica |
| `nao_resolvido` | encerrado sem solução |

## Ordens de serviço e visitas

- Cada OS atende **no máximo um contrato**. Só a OS de `manutencao_rede` fica sem contrato.
- Se o cliente ligar de novo pelo mesmo problema, o novo chamado aponta para a **mesma OS**.
- O chamado e a OS ligados a ele devem ser do mesmo contrato.
- Cada visita atende **uma OS** e tem um técnico. Uma OS pode ter várias visitas.

| `Tipo_OS` | Prazo (dias) |
|---|---|
| `manutencao_rede` | 1 |
| `sem_conexao` | 1 |
| `troca_equipamento` | 2 |
| `lentidao` | 3 |
| `instalacao` | 5 |
| `mudanca_endereco` | 7 |
| `retirada_equipamento` | 10 |

| Resultado da visita | O que acontece |
|---|---|
| `resolvido` | a OS é fechada |
| `pendente` | a OS continua `aberta` e uma nova visita é agendada |
| `cliente_ausente` | nova visita é agendada; na 3ª ausência, a OS fica `suspensa` até o cliente entrar em contato |

## Mudança de plano e de endereço

**Plano**

Fluxo: [troca de plano](Fluxogramas.md#troca-de-plano)

- Pode ser feita a qualquer momento em contratos `ativo`.
- A troca é registrada em `Alteracoes_Plano_Contrato`, e o novo preço vale a partir da próxima cobrança gerada.
- O cliente escolhe se quer fidelidade:

| Situação | Escolha | Resultado |
|---|---|---|
| com fidelidade vigente | nova fidelidade | recomeçam os 12 meses a partir da troca |
| com fidelidade vigente | sem nova fidelidade | a fidelidade antiga continua até a mesma data; desconto e multa passam a usar o **plano atual** |
| sem fidelidade | com fidelidade | começam 12 meses, com desconto |
| sem fidelidade | sem fidelidade | preço normal, sem multa |

- Para empresas, a nova fidelidade tem a duração definida na troca.
- A data do próximo reajuste é reiniciada em qualquer caso.

**Endereço**
- Exige cobertura no novo endereço e gera uma OS de `mudanca_endereco`.
- `Endereco_Contrato` é atualizado quando a OS é fechada.
- Sem cobertura, o cliente pode cancelar sem multa (regra da empresa).

## Privacidade dos dados

- Coletar apenas o necessário para o serviço, seguindo a ideia da LGPD. `Sexo` é opcional.
- Cada funcionário acessa somente o que precisa para o seu trabalho.
- Todos os dados do projeto são fictícios.