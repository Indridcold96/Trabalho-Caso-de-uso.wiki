Cadastro de responsável

### DESCRIÇÃO

Efetuar o cadastro de responsáveis

### ATORES

1. Funcionário da secretária

### FLUXO PRINCIPAL

1. O usuário inicia o cadastro de responsável
2. O sistema exibe os campos: NOME,CPF,RG,NÚMERO DE CONTA BANCÁRIA,CEP,ENDEREÇO, DATA DE NASCIMENTO
3. O usuário preenche todos os campos e clica no botão "incluir"
4. O sistema verifica as informações conforme as regras de negócio
5. O sistema valida as informações e inclui o novo responsável

### FLUXOS ALTERNATIVOS

### FLUXOS ALTERNATIVOS

- Duplicidade

1. O sistema verifica as informações conforme as regras de negocio
2. O sistema exibe a mensagem " Já existe um professor cadastrado com essas informações, por favor tente novamente"
3. O sistema retorna a página de cadastro

- Falta de informações

1. O sistema verifica as informações conforme as regras de negócio
2. o sistema exibe a mensagem " Alguns dos campos obrigatórios não foram preenchidos, por favor tente novamente"
3. O sistema retorna a página de cadastro

### ESTRUTURA DE DADOS

Responsável

- Nome
- CPF
- RG
- Número da conta bancária
- CEP
- Endereço
- Data de nascimento

### REGRAS DE NEGÓCIO

(RN1) Validar informações

- O sistema não deve permitir cadastro de responsáveis com o mesmo CPF

(RN2) Informações Obrigatórias

- O sistema não pode permitir o cadastro sem os campos CPF, Nome, CEP, Endereço, Número de conta Bancária preenchidos
