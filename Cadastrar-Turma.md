### DESCRIÇÃO

Efetuar o cadastro de turma

### ATORES

1. Funcionário da Secretária

### PRÉ-CONDIÇÕES

- Cadastro de curso
- Cadastro de disciplina

### FLUXO PRINCIPAL

1. Usuário acessa o cadastro de turmas
2. Sistema exibe as turmas já cadastradas (exibir todos os campos do cadastro)
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: NOME, TURNO, CURSO, ANO, DISCIPLINA
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras: RN1, RN2
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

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

Turma

- Nome
- Turno
- Curso
- Disciplina
- Ano letivo

### REGRAS DE NEGÓCIO

(RN1) Validar o nome da turma

- O sistema não deve permitir o cadastro de turma com um nome já existente

(RN2) Validar a duplicidade de curso/ano/disciplina

- O sistema deve permitir cadastro de uma única turma por ano para disciplina e curso
