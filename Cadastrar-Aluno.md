Cadastro de Aluno

### DESCRIÇÃO

Efetuar o cadastro de aluno

### ATORES

1. Funcionário da secretária

### PRÉ-CONDIÇÕES

1. Cadastro de responsáveis

### FLUXO PRINCIPAL

1. Usuário inicia o cadastro do aluno
2. O sistema exibe os campos de cadastro: NOME,DATA DE NASCIMENTO,RESPONSÁVEL,CEP,ENDEREÇO, CPF
3. Usuário preenche os campos e clica em "incluir"
4. o sistema faz a verificação de informações de acordo com as regras de negócio
5. Sistema valida as informações e inclui o novo aluno

### FLUXOS ALTERNATIVOS

1. Sistema verifica as informações de acordo com as regras de negócio
2. O sistema exibe a mensagem "Aluno já cadastrado, por favor reveja as informações preenchidas e tente novamente"
3. O sistema retorna ao

### ESTRUTURA DE DADOS

Aluno

- Nome
- Data de nascimento
- Responsável
- CEP
- Endereço

### REGRAS DE NEGÓCIO

(RN1)Validar as informações

- o sistema não deve permitir o cadastro de alunos com CPF repetidos

(RN2) Informações Obrigatórias

- O sistema não deve permitir o cadasto de aluno sem os campos CPF,Nome,D ata de nascimento e Responsável não preenchidos