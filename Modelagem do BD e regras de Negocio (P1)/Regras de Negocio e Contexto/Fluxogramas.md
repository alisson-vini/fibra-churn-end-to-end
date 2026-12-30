# Fluxogramas dos processos

Os detalhes de cada processo estão em [Regras_negocio.md](Regras_negocio.md). Como lá, o conteúdo é **inspirado** na legislação, e não igual a ela.

## Contratação e instalação

Regras: [contratação](Regras_negocio.md#contratação)

```mermaid
flowchart TD
    A([Cliente pede o serviço]) --> B{Há cobertura?}
    B -- Não --> Z([Encerra o atendimento])
    B -- Sim --> C{Já é cadastrado?}
    C -- Não --> D[Cadastra o cliente]
    C -- Sim --> E{Tem débitos?}
    E -- Sim --> Y([Precisa quitar antes])
    E -- Não --> F[Cria o contrato<br>aguardando_assinatura]
    D --> F
    F --> G{Assinou em 30 dias?}
    G -- Não --> H([cancelado])
    G -- Sim --> I[aguardando_instalacao<br>abre OS de instalacao]
    I --> J[Visita técnica]
    J --> K{Instalação concluída?}
    K -- Não --> J
    K -- Sim --> L([ativo])
```

## Estados do contrato

Regras: [estados do contrato](Regras_negocio.md#estados-do-contrato)

```mermaid
stateDiagram-v2
    [*] --> aguardando_assinatura
    aguardando_assinatura --> aguardando_instalacao : assinou
    aguardando_assinatura --> cancelado : não assinou ou desistiu
    aguardando_instalacao --> ativo : instalado
    aguardando_instalacao --> cancelado : desistiu
    ativo --> suspenso : a pedido
    suspenso --> ativo : fim do prazo ou pedido
    ativo --> bloqueado : falta de pagamento
    bloqueado --> ativo : pagou
    ativo --> cancelado : a pedido
    suspenso --> cancelado : a pedido
    bloqueado --> cancelado : 60 dias ou a pedido
    cancelado --> [*]
```

## Suspensão a pedido

Regras: [suspensão a pedido](Regras_negocio.md#suspensão-a-pedido)

```mermaid
flowchart TD
    A([Chamado pedido_suspensao]) --> B{Contrato ativo e sem débitos?}
    B -- Não --> X([Pedido negado])
    B -- Sim --> C{Já suspendeu nos últimos 12 meses?}
    C -- Sim --> X
    C -- Não --> D[Registra motivo e data de volta<br>30 a 60 dias]
    D --> E[suspenso<br>sem cobrança]
    E --> F{Chegou a data ou pediu a volta?}
    F -- Não --> E
    F -- Sim --> G([ativo<br>prorroga a fidelidade])
```

## Cancelamento

Regras: [cancelamento](Regras_negocio.md#cancelamento) e [fidelidade](Regras_negocio.md#fidelidade)

```mermaid
flowchart TD
    A([Chamado pedido_cancelamento]) --> B{Aceitou proposta para ficar?}
    B -- Sim --> C([Encerra o chamado<br>contrato não muda])
    B -- Não --> D[cancelado]
    D --> E{Serviço já foi ativado?}
    E -- Não --> F([Sem multa e sem retirada])
    E -- Sim --> G{Há multa?<br>fidelidade vigente, sem falha<br>da empresa e fora dos 7 dias}
    G -- Sim --> H[Gera cobrança de multa]
    G -- Não --> I[Gera cobrança proporcional aos dias usados]
    H --> I
    I --> J([Abre OS de retirada_equipamento])
```

## Troca de plano

Regras: [mudança de plano](Regras_negocio.md#mudança-de-plano-e-de-endereço)

```mermaid
flowchart TD
    A([Cliente pede outro plano]) --> B{Contrato ativo?}
    B -- Não --> X([Troca negada])
    B -- Sim --> C{Quer nova fidelidade?}
    C -- Sim --> D[Começa nova fidelidade<br>12 meses para pessoa física]
    C -- Não --> E{Há fidelidade vigente?}
    E -- Sim --> F[Mantém a data final antiga<br>desconto e multa no plano atual]
    E -- Não --> G[Preço normal, sem multa]
    D --> H[Registra em Alteracoes_Plano_Contrato]
    F --> H
    G --> H
    H --> I([Reinicia a data do reajuste<br>novo preço na próxima cobrança])
```

## Atraso, bloqueio e cancelamento

Regras: [atraso e bloqueio](Regras_negocio.md#atraso-e-bloqueio) e [contestação](Regras_negocio.md#contestação-e-ressarcimento)

```mermaid
flowchart TD
    A([1º dia de atraso]) --> B[Notifica o cliente<br>contam multa e juros]
    B --> C{Pagou até o 5º dia?}
    C -- Sim --> OK([Quitada])
    C -- Não --> D[Abre chamado de cobranca<br>atendente entra em contato]
    D --> F{Situação 15 dias<br>após a notificação}
    F -- Pagou --> OK
    F -- Contestou --> G{Contestação aceita?}
    G -- Sim --> H([Cancela ou ajusta a cobrança])
    G -- Não --> N[Notifica novamente<br>novo prazo de 15 dias]
    N --> P{Pagou no prazo?}
    P -- Sim --> OK
    P -- Não --> I
    F -- Sem pagamento --> I[bloqueado]
    I --> J{Pagou em 60 dias?}
    J -- Sim --> K([ativo em até 1 dia])
    J -- Não --> L([cancelado<br>falta de pagamento])
```

## Chamado, ordem de serviço e visita

Regras: [chamados](Regras_negocio.md#chamados) e [ordens de serviço e visitas](Regras_negocio.md#ordens-de-serviço-e-visitas)

```mermaid
flowchart TD
    A([Cliente entra em contato]) --> B[Abre chamado]
    B --> C{Já existe OS aberta<br>para o mesmo problema?}
    C -- Sim --> D([Liga o chamado à mesma OS])
    C -- Não --> E{Resolve no atendimento?}
    E -- Sim --> F([resolvido])
    E -- Não --> G{Precisa de visita?}
    G -- Não --> H([nao_resolvido])
    G -- Sim --> I[gerou_os<br>abre a OS]
    I --> J[Agenda visita]
    J --> K{Resultado da visita}
    K -- resolvido --> L([Fecha a OS])
    K -- pendente --> J
    K -- cliente_ausente --> M{3ª ausência?}
    M -- Não --> J
    M -- Sim --> N([OS suspensa])
```