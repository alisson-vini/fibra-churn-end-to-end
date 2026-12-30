# Modelagem Relacional dos Dados

## Informações Funcionários

**Funcionario** (<ins>ID_Funcionario</ins>, Nome, Sexo, Data_Nascimento, CPF, Email, Login, Senha, Cargo, Salario, Setor, Data_Entrada, Data_Saida)  

**Numero_Funcionario** (<ins>ID_Funcionario</ins>, <ins>Numero</ins>)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)

**Endereco_Funcionario** (<ins>ID_Funcionario</ins>, CEP, Bairro, Rua, Numero, Complemento, Ponto_Referencia, Cidade, UF)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)


## Informações dos Clientes

**Cliente** (<ins>ID_Cliente</ins>, Email, Data_Cadastro, Funcionario_Criacao)  
&nbsp;&nbsp;&nbsp;&nbsp;Funcionario_Criacao referencia Funcionario(ID_Funcionario)

**Numero_Cliente** (<ins>ID_Cliente</ins>, <ins>Numero</ins>)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)

**Endereco_Cliente** (<ins>ID_Cliente</ins>, CEP, Bairro, Rua, Numero, Complemento, Ponto_Referencia, Cidade, UF)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente Referencia Cliente(ID_Cliente)

**Cliente_Empresa** (<ins>ID_Cliente</ins>, CNPJ, Razao_Social)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)

**Cliente_Fisico** (<ins>ID_Cliente</ins>, Nome_completo, CPF, Sexo, Data_nascimento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)


## Informações dos Planos

**Plano** (<ins>ID_Plano</ins>, Nome_Plano, Quantidade_internet, Data_Criacao)

**Preco_Plano** (<ins>ID_Plano</ins>, <ins>Data_Inicio</ins>, Data_Fim, Valor)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Plano referencia Plano(ID_Plano)

**Beneficio** (<ins>ID_Beneficio</ins>, Nome_Beneficio, Info_Beneficio)  

**Beneficio_Plano** (<ins>ID_Beneficio</ins>, <ins>ID_Plano</ins>, <ins>Data_Inicio</ins>, Data_Termino)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Plano referencia Plano(ID_Plano)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Beneficio referencia Beneficio(ID_Beneficio)


## Informações dos Contratos

**Contrato** (<ins>ID_Contrato</ins>, ID_Cliente, Data_Criacao, Data_Ativacao_Prevista, Data_Ativacao_Real, Data_Fim_Fidelidade, Data_Proximo_Reajuste, Data_Ultimo_Reajuste, Primeiro_Vencimento, Modalidade_Pagamento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)

**Endereco_Contrato** (<ins>ID_Contrato</ins>, CEP, Bairro, Rua, Numero, Complemento, Ponto_Referencia, Cidade, UF)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)

**Alteracoes_Status** (<ins>ID_Contrato</ins>, Status, <ins>Data_Inicio</ins>, Data_Termino, Data_Termino_Prevista, Motivo)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)

**Alteracoes_Plano_Contrato** (<ins>ID_Contrato</ins>, ID_Plano, <ins>Data_Inicio</ins>, Data_Termino)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Plano referencia Plano(ID_Plano)

**Consumo_Envio** (<ins>ID_Contrato</ins>, Download, Upload, <ins>Data_Referencia</ins>)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)


## Informações dos Chamados e Visitas

**Chamado** (<ins>ID_Chamado</ins>, ID_Contrato, Data_abertura, Data_Encerramento, Canal, Categoria, ID_Funcionario, Resultado, ID_Ordem_Servico)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Ordem_Servico referencia Ordem_Servico(ID_Ordem_Servico)

**Ordem_Servico** (<ins>ID_Ordem_Servico</ins>, ID_Contrato, ID_Funcionario_Criacao, Tipo_OS, Data_Criacao, Data_finalizada, Status)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)  
&nbsp;&nbsp;&nbsp;&nbsp;Tipo_OS referencia Categorias_OS(Tipo_OS)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario_Criacao referencia Funcionario(ID_Funcionario)

**Categorias_OS** (<ins>Tipo_OS</ins>, Dias_Termino_Esperado)  

**Visita** (<ins>ID_Visita</ins>, ID_Ordem_Servico, Data_Visita_Planejada, Data_Visita_Realizada, Status, ID_Funcionario, Resultado)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Ordem_Servico referencia Ordem_Servico(ID_Ordem_Servico)


## Informações do Financeiro dos Contratos  

**Cobranca** (<ins>ID_Cobranca</ins>, ID_Contrato, Tipo_Cobranca, Valor_Base_Cobranca, Data_Criacao, Inicio_Periodo, Fim_Periodo, Data_Vencimento, Data_Cancelamento, Motivo_Cancelamento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)

**Ajuste_Cobranca** (<ins>ID_Ajuste_Cobranca</ins>, ID_Cobranca, Data_Criacao, Tipo, Valor_Fixo, Valor_Percentual, Motivo)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cobranca referencia Cobranca(ID_Cobranca)

**Pagamentos** (<ins>ID_Pagamentos</ins>, ID_Cobranca, Valor_Pago, Data_Pagamento, Forma_Pagamento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cobranca referencia Cobranca(ID_Cobranca)


# Normalização dos Dados

## 1° Forma Normal
A 1FN exige que todos os atributos sejam atômicos: **sem atributos multivalorados
ou compostos**.

O modelo está na 1FN, pois esses casos foram tratados na construção:
- Telefones (multivalorado): tabelas Numero_Cliente e Numero_Funcionario
- Endereço (composto): dividido em CEP, Bairro, Rua, Numero etc.
- Benefícios, preços, status e consumo (várias ocorrências): tabelas próprias

## 2° Forma normal
A 2FN exige estar na 1FN e não ter **dependência parcial** (atributo não chave
que depende de só parte de uma chave composta). Por isso, basta analisar as
tabelas com chave composta.

As tabelas estão na 2FN porque:

A tabela já está na Segunda FN porque:
| Tabela | Chave primária | Colunas fora da chave | Por que está na 2FN |
|---|---|---|---|
| Numero_Funcionario | (ID_Funcionario, Numero) | nenhuma | Não há colunas fora da chave, então não pode haver dependência parcial |
| Numero_Cliente | (ID_Cliente, Numero) | nenhuma | Não há colunas fora da chave, então não pode haver dependência parcial |
| Preco_Plano | (ID_Plano, Data_Inicio) | Data_Fim, Valor | O valor e a data final variam a cada período de preço do plano |
| Beneficio_Plano | (ID_Beneficio, ID_Plano, Data_Inicio) | Data_Termino | A data de término se refere a um período específico daquele benefício naquele plano |
| Alteracoes_Status | (ID_Contrato, Data_Inicio) | Status, Data_Termino, Motivo | O status, a data de término e o motivo variam a cada período do contrato |
| Alteracoes_Plano_Contrato | (ID_Contrato, Data_Inicio) | ID_Plano, Data_Termino | O plano e a data de término variam a cada período do contrato |
| Consumo_Envio | (ID_Contrato, Data_Referencia) | Download, Upload | Os volumes dependem do contrato e do mês de referência |

As demais tabelas têm chaves candidatas de uma única coluna e, por cumprirem a 1FN, já estão na 2FN. Nenhuma alteração foi necessária.

## 3° Forma Normal

A 3FN exige estar na 2FN e não ter **dependência transitiva** (atributo não chave
que depende de outro atributo não chave).

Foram analisados três casos suspeitos:
| Tabela | Possível dependência transitiva | Viola a 3FN? |
| --- | --- | --- |
| Tabelas de endereço | CEP definir Bairro e Rua | Nem sempre um CEP define unicamente uma rua e bairro, as vezes um mesmo CEP pode abranger uma cidade, então não viola a 3FN |
| Contrato | se a Data_Criacao definir sempre a Data_Proximo_Reajuste | essa dependência não existe pela regra de negócio que barra isso |
| Funcionario | Se o Cargo definir qual setor e ou salário esse funcionário vai ganhar | não ocorre pois funcionários de um mesmo cargo podem ganhar salários diferentes e trabalhar em setores diferentes, como por exemplo um analista que trabalha no financeiro e outro no comercial e ganham salários diferentes|

Portanto também já está na 3FN