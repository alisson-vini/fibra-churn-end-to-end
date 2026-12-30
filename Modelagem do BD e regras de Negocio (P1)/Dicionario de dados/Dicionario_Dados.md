# Dicionário de Dados
 
Esse arquivo serve para descrever cada informação presente em cada tabela do Banco de Dados, como por exemplo: seu nome, tipo do dado, quais informações e quais valores possíveis ele pode armazenar e o que representa cada valor (algumas informações, principalmente quando esses campos aceitarem valores específicos, estarão melhor descritas na parte de [regras de negócio](../Regras%20de%20Negocio%20e%20Contexto/Regras_negocio.md)).
 
**Legenda:** PK = chave primária; FK = chave estrangeira. Toda PK é única e obrigatória. `IDENTITY` indica um número gerado pelo banco. `NULL` indica que o campo pode ficar vazio.

**Preenchimento:** indica quem fornece o valor. `Pessoa`: digitado ou escolhido por um funcionário. `Sistema`: gerado, calculado ou coletado automaticamente. `Ambos`: pode vir de uma rotina automática ou de uma pessoa, conforme o caso.
 
## Funcionários
 
### Funcionario
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Funcionario | INTEGER | Identificador do funcionário | Sistema | PK, IDENTITY |
| Nome | TEXT | Nome completo do funcionário | Pessoa | NOT NULL |
| Sexo | TEXT | Sexo: `F`, `M` ou `NI` (não informado) | Pessoa | NULL, CHECK |
| Data_Nascimento | DATE | Data de nascimento | Pessoa | NOT NULL |
| CPF | CHAR(11) | CPF, somente números | Pessoa | NOT NULL, UNIQUE |
| Email | TEXT | E-mail de contato | Pessoa | NOT NULL |
| Login | TEXT | Nome de acesso ao sistema (simplificação do projeto: sempre vai ser igual ao ID do funcionário) | Sistema | NOT NULL, UNIQUE |
| Senha | TEXT | Senha de acesso ao sistema (simplificação do projeto: sempre vai ser 1234) | Sistema | NOT NULL |
| Cargo | TEXT | Cargo ocupado (ex: Engenheiro de Dados) | Pessoa | NOT NULL |
| Salario | NUMERIC(10,2) | Salário mensal em reais | Pessoa | NOT NULL, CHECK (>= 0) |
| Setor | TEXT | Setor em que trabalha | Pessoa | NOT NULL |
| Data_Entrada | DATE | Data de admissão | Pessoa | NOT NULL |
| Data_Saida | DATE | Data de desligamento; vazia enquanto trabalha na empresa | Pessoa | NULL, CHECK (>= Data_Entrada) |
 
### Numero_Funcionario
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Funcionario | INTEGER | Funcionário dono do número | Sistema | PK composta, FK Funcionario |
| Numero | TEXT | Telefone com DDD, somente números | Pessoa | PK composta |
 
### Endereco_Funcionario
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Funcionario | INTEGER | Funcionário que mora no endereço | Sistema | PK, FK Funcionario |
| CEP | CHAR(8) | CEP, somente números | Pessoa | NOT NULL |
| Bairro | TEXT | Bairro | Pessoa | NOT NULL |
| Rua | TEXT | Rua ou avenida | Pessoa | NOT NULL |
| Numero | TEXT | Número do imóvel (aceita "S/N") | Pessoa | NOT NULL |
| Complemento | TEXT | Apartamento, bloco etc. | Pessoa | NULL |
| Ponto_Referencia | TEXT | Referência para localizar o endereço | Pessoa | NULL |
| Cidade | TEXT | Cidade | Pessoa | NOT NULL |
| UF | CHAR(2) | Sigla do estado, Somente as existentes | Pessoa | NOT NULL, CHECK |
 
## Clientes
 
### Cliente
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Cliente | INTEGER | Identificador do cliente (PF ou empresa) | Sistema | PK, IDENTITY |
| Email | TEXT | E-mail de contato | Pessoa | NOT NULL |
| Data_Cadastro | DATE | Data em que o cliente foi cadastrado | Sistema | NOT NULL, DEFAULT CURRENT_DATE |
| Funcionario_Criacao | INTEGER | Funcionário que fez o cadastro | Sistema | NOT NULL, FK Funcionario |
 
### Numero_Cliente
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Cliente | INTEGER | Cliente dono do número | Sistema | PK composta, FK Cliente |
| Numero | TEXT | Telefone com DDD, somente números | Pessoa | PK composta |
 
### Endereco_Cliente
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Cliente | INTEGER | Cliente dono do endereço | Sistema | PK, FK Cliente |
| CEP | CHAR(8) | CEP, somente números | Pessoa | NOT NULL |
| Bairro | TEXT | Bairro | Pessoa | NOT NULL |
| Rua | TEXT | Rua ou avenida | Pessoa | NOT NULL |
| Numero | TEXT | Número do imóvel (aceita "S/N") | Pessoa | NOT NULL |
| Complemento | TEXT | Apartamento, bloco etc. | Pessoa | NULL |
| Ponto_Referencia | TEXT | Referência para localizar o endereço | Pessoa | NULL |
| Cidade | TEXT | Cidade | Pessoa | NOT NULL |
| UF | CHAR(2) | Sigla do estado, Somente as existentes | Pessoa | NOT NULL, CHECK |
 
### Cliente_Empresa
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Cliente | INTEGER | Cliente que é uma empresa | Sistema | PK, FK Cliente |
| CNPJ | CHAR(14) | CNPJ sem pontuação (pode conter letras) | Pessoa | NOT NULL, UNIQUE |
| Razao_Social | TEXT | Nome oficial da empresa | Pessoa | NOT NULL |
 
### Cliente_Fisico
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Cliente | INTEGER | Cliente que é pessoa física | Sistema | PK, FK Cliente |
| Nome_Completo | TEXT | Nome completo | Pessoa | NOT NULL |
| CPF | CHAR(11) | CPF, somente números | Pessoa | NOT NULL, UNIQUE |
| Sexo | TEXT | Sexo: `F`, `M` ou `NI` (não informado) | Pessoa | NULL, CHECK |
| Data_Nascimento | DATE | Data de nascimento | Pessoa | NOT NULL |
 
## Planos
 
### Plano
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Plano | INTEGER | Identificador do plano | Sistema | PK, IDENTITY |
| Nome_Plano | TEXT | Nome comercial do plano | Pessoa | NOT NULL, UNIQUE |
| Quantidade_Internet | INTEGER | Velocidade contratada em Mbps | Pessoa | NOT NULL, CHECK (> 0) |
| Data_Criacao | DATE | Data de criação do plano no sistema | Sistema | NOT NULL, DEFAULT CURRENT_DATE |
 
### Preco_Plano
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Plano | INTEGER | Plano | Sistema | PK composta, FK Plano |
| Data_Inicio | DATE | Início da validade do preço | Pessoa | PK composta |
| Data_Fim | DATE | Fim da validade; vazia no preço atual | Sistema | NULL, CHECK (>= Data_Inicio) |
| Valor | NUMERIC(10,2) | Valor mensal em reais | Pessoa | NOT NULL, CHECK (>= 0) |
 
### Beneficio
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Beneficio | INTEGER | Identificador do benefício | Sistema | PK, IDENTITY |
| Nome_Beneficio | TEXT | Nome do benefício | Pessoa | NOT NULL, UNIQUE |
| Info_Beneficio | TEXT | Detalhes do que é oferecido | Pessoa | NULL |
 
### Beneficio_Plano
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Beneficio | INTEGER | Benefício oferecido | Pessoa | PK composta, FK Beneficio |
| ID_Plano | INTEGER | Plano que oferece | Pessoa | PK composta, FK Plano |
| Data_Inicio | DATE | Quando o plano passou a oferecer o benefício | Sistema | PK composta |
| Data_Termino | DATE | Quando deixou de oferecer; vazia se ainda oferece | Sistema | NULL, CHECK (>= Data_Inicio) |
 
## Contratos
 
### Contrato
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Contrato | INTEGER | Identificador do contrato | Sistema | PK, IDENTITY |
| ID_Cliente | INTEGER | Cliente contratante | Pessoa | NOT NULL, FK Cliente |
| Data_Criacao | DATE | Data de criação | Sistema | NOT NULL, DEFAULT CURRENT_DATE |
| Data_Ativacao_Prevista | DATE | Data prevista para o início do serviço | Pessoa | NOT NULL |
| Data_Ativacao_Real | DATE | Data em que a instalação foi concluída | Sistema | NULL, CHECK (>= Data_Criacao) |
| Data_Fim_Fidelidade | DATE | Cancelar antes desta data gera multa; vazia se não há fidelidade | Sistema | NULL |
| Data_Proximo_Reajuste | DATE | Data do próximo reajuste (padrão de 12 meses) | Ambos | NOT NULL |
| Data_Ultimo_Reajuste | DATE | Data do último reajuste | Sistema | NULL |
| Primeiro_Vencimento | DATE | Vencimento da primeira mensalidade | Pessoa | NOT NULL |
| Modalidade_Pagamento | TEXT | `mensal`, `trimestral` ou `anual` | Pessoa | NOT NULL, CHECK |
 
### Endereco_Contrato
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Contrato | INTEGER | Contrato instalado no endereço | Sistema | PK, FK Contrato |
| CEP | CHAR(8) | CEP, somente números | Pessoa | NOT NULL |
| Bairro | TEXT | Bairro | Pessoa | NOT NULL |
| Rua | TEXT | Rua ou avenida | Pessoa | NOT NULL |
| Numero | TEXT | Número do imóvel (aceita "S/N") | Pessoa | NOT NULL |
| Complemento | TEXT | Apartamento, bloco etc. | Pessoa | NULL |
| Ponto_Referencia | TEXT | Referência para localizar o endereço | Pessoa | NULL |
| Cidade | TEXT | Cidade | Pessoa | NOT NULL |
| UF | CHAR(2) | Sigla do estado, Somente as existentes | Pessoa | NOT NULL, CHECK |
 
### Alteracoes_Status
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Contrato | INTEGER | Contrato | Sistema | PK composta, FK Contrato |
| Status | TEXT | `aguardando_assinatura`, `aguardando_instalacao`, `ativo`, `suspenso` (a pedido), `bloqueado` (falta de pagamento) ou `cancelado` | Ambos | NOT NULL, CHECK |
| Data_Inicio | TIMESTAMPTZ | Início do status | Sistema | PK composta |
| Data_Termino | TIMESTAMPTZ | Fim do status; vazia no status atual | Sistema | NULL, CHECK (>= Data_Inicio) |
| Data_Termino_Prevista | TIMESTAMPTZ | Fim do período de suspensão | Pessoa | NULL, CHECK ((Status = 'suspenso') = (Data_Termino_Prevista IS NOT NULL)), CHECK (>= Data_Inicio) |
| Motivo | TEXT | Motivo da mudança, diferente de NULL somente para: `suspenso`, `bloqueado`, `cancelado` | Ambos | NULL |
 
### Alteracoes_Plano_Contrato
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Contrato | INTEGER | Contrato | Sistema | PK composta, FK Contrato |
| ID_Plano | INTEGER | Plano vigente no período | Pessoa | NOT NULL, FK Plano |
| Data_Inicio | TIMESTAMPTZ | Início do plano no contrato | Sistema | PK composta |
| Data_Termino | TIMESTAMPTZ | Fim do período; vazia no plano atual | Sistema | NULL, CHECK (>= Data_Inicio) |
 
### Consumo_Envio
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Contrato | INTEGER | Contrato | Sistema | PK composta, FK Contrato |
| Download | NUMERIC(9,2) | Volume baixado no mês, em GB | Sistema | NOT NULL, CHECK (>= 0) |
| Upload | NUMERIC(9,2) | Volume enviado no mês, em GB | Sistema | NOT NULL, CHECK (>= 0) |
| Data_Referencia | DATE | Mês do consumo (sempre o dia 1) | Sistema | PK composta |
 
## Chamados e Visitas
 
### Chamado
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Chamado | INTEGER | Identificador do chamado | Sistema | PK, IDENTITY |
| ID_Contrato | INTEGER | Contrato que abriu o chamado | Pessoa | NOT NULL, FK Contrato |
| Data_Abertura | TIMESTAMPTZ | Momento da abertura | Sistema | NOT NULL, DEFAULT now() |
| Data_Encerramento | TIMESTAMPTZ | Momento do encerramento | Sistema | NULL, CHECK (>= Data_Abertura) |
| Canal | TEXT | `telefone`, `whatsapp` ou `loja` | Ambos | NOT NULL, CHECK |
| Categoria | TEXT | `lentidao`, `sem_conexao`, `cobranca`, `pedido_cancelamento`, `pedido_suspensao`, `mudanca_endereco` ou `contato_comercial` | Pessoa | NOT NULL, CHECK |
| ID_Funcionario | INTEGER | Atendente | Sistema | NOT NULL, FK Funcionario |
| Resultado | TEXT | `resolvido`, `gerou_os` ou `nao_resolvido`; vazio enquanto aberto | Pessoa | NULL, CHECK |
| ID_Ordem_Servico | INTEGER | Ordem de serviço relacionada, se houver | Sistema | NULL, FK Ordem_Servico |
 
### Ordem_Servico
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Ordem_Servico | INTEGER | Identificador da OS | Sistema | PK, IDENTITY |
| ID_Contrato | INTEGER | Contrato atendido; vazio em serviços de rede | Ambos | NULL, FK Contrato |
| ID_Funcionario_Criacao | INTEGER | Quem criou a OS; vazio se criada pelo sistema | Sistema | NULL, FK Funcionario |
| Tipo_OS | TEXT | Tipo do serviço | Ambos | NOT NULL, FK Categorias_OS |
| Data_Criacao | TIMESTAMPTZ | Momento da criação | Sistema | NOT NULL, DEFAULT now() |
| Data_Finalizada | TIMESTAMPTZ | Momento da conclusão | Sistema | NULL, CHECK (>= Data_Criacao) |
| Status | TEXT | `aberta`, `suspensa` ou `fechada`, `cancelada` | Ambos | NOT NULL, CHECK |
 
### Categorias_OS
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| Tipo_OS | TEXT | `instalacao`, `sem_conexao`, `lentidao`, `troca_equipamento`, `mudanca_endereco`, `retirada_equipamento`, `manutencao_rede` | Pessoa | PK |
| Dias_Termino_Esperado | INTEGER | Prazo esperado em dias | Pessoa | NOT NULL, CHECK (>= 0) |
 
### Visita
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Visita | INTEGER | Identificador da visita | Sistema | PK, IDENTITY |
| ID_Ordem_Servico | INTEGER | OS atendida | Sistema | NOT NULL, FK Ordem_Servico |
| Data_Visita_Planejada | TIMESTAMPTZ | Data e hora agendadas | Pessoa | NOT NULL |
| Data_Visita_Realizada | TIMESTAMPTZ | Data e hora em que ocorreu | Sistema | NULL |
| Status | TEXT | `agendada`, `realizada` ou `cancelada` | Ambos | NOT NULL, CHECK |
| ID_Funcionario | INTEGER | Técnico responsável | Pessoa | NOT NULL, FK Funcionario |
| Resultado | TEXT | `resolvido`, `pendente` ou `cliente_ausente`; vazio antes da visita | Pessoa | NULL, CHECK |
 
## Financeiro dos Contratos
 
### Cobranca
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Cobranca | INTEGER | Identificador da cobrança | Sistema | PK, IDENTITY |
| ID_Contrato | INTEGER | Contrato cobrado | Ambos | NOT NULL, FK Contrato |
| Tipo_Cobranca | TEXT | `mensalidade`, `instalacao`, `multa`, `equipamento` ou `entrada` | Ambos | NOT NULL, CHECK |
| Valor_Base_Cobranca | NUMERIC(10,2) | Valor antes de descontos e acréscimos | Ambos | NOT NULL, CHECK (>= 0) |
| Data_Criacao | DATE | Data de emissão | Sistema | NOT NULL, DEFAULT CURRENT_DATE |
| Inicio_Periodo | DATE | Início do período de serviço cobrado; vazio em cobranças avulsas | Sistema | NULL |
| Fim_Periodo | DATE | Fim do período cobrado | Sistema | NULL, CHECK (>= Inicio_Periodo) |
| Data_Vencimento | DATE | Data limite para pagamento | Ambos | NOT NULL |
| Data_Cancelamento | DATE | Data em que a cobrança foi anulada | Sistema | NULL |
| Motivo_Cancelamento | TEXT | Motivo da anulação | Pessoa | NULL |
 
### Ajuste_Cobranca
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Ajuste_Cobranca | INTEGER | Identificador do ajuste | Sistema | PK, IDENTITY |
| ID_Cobranca | INTEGER | Cobrança ajustada | Ambos | NOT NULL, FK Cobranca |
| Data_Criacao | DATE | Data do ajuste | Sistema | NOT NULL, DEFAULT CURRENT_DATE |
| Tipo | TEXT | `desconto` ou `acrescimo` | Ambos | NOT NULL, CHECK |
| Valor_Fixo | NUMERIC(10,2) | Valor do ajuste em reais | Ambos | NULL, CHECK (> 0) |
| Valor_Percentual | NUMERIC(5,2) | Percentual sobre o valor base | Ambos | NULL, CHECK (> 0) |
| Motivo | TEXT | Motivo do ajuste | Ambos | NOT NULL |
 
Apenas um dos campos, `Valor_Fixo` ou `Valor_Percentual`, deve ser preenchido.
 
### Pagamentos
| Coluna | Tipo | Descrição | Preenchimento | Constraints |
| --- | --- | --- | --- | --- |
| ID_Pagamentos | INTEGER | Identificador do pagamento | Sistema | PK, IDENTITY |
| ID_Cobranca | INTEGER | Cobrança paga (total ou parcialmente) | Ambos | NOT NULL, FK Cobranca |
| Valor_Pago | NUMERIC(10,2) | Valor recebido em reais | Ambos | NOT NULL, CHECK (> 0) |
| Data_Pagamento | DATE | Data do pagamento | Ambos | NOT NULL |
| Forma_Pagamento | TEXT | `pix`, `boleto`, `credito` ou `debito` | Ambos | NOT NULL, CHECK |