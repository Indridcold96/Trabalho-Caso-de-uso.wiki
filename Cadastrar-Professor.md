### DESCRIÇÃO

Efetuar o cadastro de professores

### ATORES

1. Funcionário da secretária


### PRÉ-CONDIÇÕES

1. Cadastro de disciplina

### FLUXO PRINCIPAL

1. O usuário inicia o cadastro de professor
2. O sistema exibe os campos: NOME,CPF,CEP,ENDEREÇO,NÚMERO DE CONTA BANCÁRIA, DISCIPLINA, DATA DE NASCIMENTO
3. O usuário preenche os campos e clica em "incluir"
4. o sistema verifica as informações conforme as regras de negócio
5. o sistema valida o registro e inclui o novo professor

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

Professor

- Nome
- CPF
- CEP
- Endereço
- Número da conta bancária
- Disciplina
- Data de nascimento

### REGRAS DE NEGÓCIO

(RN1) Validar informações

-  O sistema não deve permitir o cadastro de um professor com o memo CPF

(RN2) Informações Obrigatórias

- O sistema não deve permitir o cadastro de professor sem os campos Nome,CPF,CEP,Endereço, Data de nascimento e Número da Conta Bancária não preenchidos