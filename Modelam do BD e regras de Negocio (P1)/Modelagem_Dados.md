# Modelagem Relacional dos Dados

## Informações Funcionários

**Funcionario** (<u>ID_Funcionario</u>, Nome, Sexo, Data_Nascimento, CPF, email, Login, Senha, Cargo, Salario, Setor, Data_Entrada, Data_Saida)  

**Numero_Funcionario** (<u>ID_Funcionario</u>, <u>Numero</u>)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)

**Endereco_Funcionario** (<u>ID_Funcionario</u>, CEP, Bairro, Rua, Numero, Complemento, Ponto_Referencia)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)


## Informações dos Clientes

**Cliente** (<u>ID_Cliente</u>, Email, Data_cadastro, Funcionario_Criacao)  
&nbsp;&nbsp;&nbsp;&nbsp;Funcionario_Criacao referencia Funcionario(ID_Funcionario)

**Numero_Cliente** (<u>ID_Cliente</u>, <u>Numero</u>)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)

**Endereco_Cliente** (<u>ID_Cliente</u>, CEP, Bairro, Rua, Numero, Complemento, Ponto_Referencia)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente Referencia Cliente(ID_Cliente)

**Cliente_Empresa** (<u>ID_Cliente</u>, CNPJ, Razao_Social)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)

**Cliente_Fisico** (<u>ID_Cliente</u>, Nome_completo, CPF, Sexo, Data_nascimento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)


## Informações dos Planos

**Plano** (<u>ID_Plano</u>, Nome_plano, Quantidade_internet, Data_Criacao)

**Preco_Plano** (<u>ID_Plano</u>, <u>Data_Inicio</u>, Data_Fim, Valor)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Plano referencia Plano(ID_Plano)

**Beneficio** (<u>ID_Beneficio</u>, Nome_Beneficio, info_Beneficio)  

**Beneficio_Plano** (<u>ID_Beneficio</u>, <u>ID_Plano</u>, <u>Data_Inicio</u>, Data_Termino)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Plano referencia Plano(ID_Plano)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Beneficio referencia Beneficio(ID_Beneficio)


## Informações dos Contratos

**Contrato** (<u>ID_Contrato</u>, ID_Cliente, Data_Criacao, Data_Ativacao_Prevista, Data_Ativacao_Real, Data_Fim_Fidelidade, Data_Proximo_Reajuste, Primeiro_Vencimento, Modalidade_Pagamento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cliente referencia Cliente(ID_Cliente)

**Endereco_Contrato** (<u>ID_Contrato</u>, CEP, Bairro, Rua, Numero, Complemento, Ponto_Referencia)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)

**Alteracoes_Status** (<u>ID_Contrato</u>, Status, <u>Data_Inicio</u>, Data_termino, Motivo)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)

**Alteracoes_Plano_Contrato** (<u>ID_Contrato</u>, ID_Plano, <u>Data_Inicio</u>, Data_termino)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Plano referencia Plano(ID_Plano)

**Consumo_Envio** (<u>ID_Contrato</u>, Download, Upload, <u>Data_Referencia</u>)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)


## Informações dos Chamados e Visitas

**Chamado** (<u>ID_chamado</u>, ID_Contrato, Data_abertura, Data_Encerramento, Canal, Categoria, ID_Funcionario, Resultado, ID_Ordem_Servico)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Ordem_Servico referencia Ordem_Servico(ID_Ordem_Servico)

**Ordem_Servico** (<u>ID_Ordem_Servico</u>, ID_Contrato, ID_Funcionario_Criacao, Tipo_OS, Data_criação, Data_finalizada, Status)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)  
&nbsp;&nbsp;&nbsp;&nbsp;Tipo_OS referencia Categorias_OS(Tipo_OS)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario_Criacao referencia Funcionario(ID_Funcionario)

**Categorias_OS** (<u>Tipo_OS</u>, Dias_Termino_Esperado)  

**Visita** (<u>ID_Visita</u>, ID_Ordem_Servico, Data_Visita_Planejada, Data_Visita_Realizada, Status, ID_Funcionario, Resultado)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Funcionario referencia Funcionario(ID_Funcionario)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Ordem_Servico referencia Ordem_Servico(ID_Ordem_Servico)


## Informações do Financeiro dos Contratos

**Cobranca** (<u>ID_Cobranca</u>, ID_Contrato, Tipo_Cobranca, Valor_Base_Cobranca, Data_Criacao, Inicio_Periodo, Fim_Periodo, Data_Vencimento, Data_Cancelamento, Motivo_Cancelamento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Contrato referencia Contrato(ID_Contrato)

**Ajuste_Cobranca** (<u>ID_Ajuste_Cobranca</u>, ID_Cobranca, Data_Criacao, Tipo, Valor_Fixo, Valor_Percentual, Motivo)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cobranca referencia Cobranca(ID_Cobranca)

**Pagamentos** (<u>ID_Pagamentos</u>, ID_Cobranca, Valor_Pago, Data_Pagamento, Forma_Pagamento)  
&nbsp;&nbsp;&nbsp;&nbsp;ID_Cobranca referencia Cobranca(ID_Cobranca)