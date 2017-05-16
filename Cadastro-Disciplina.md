### DESCRIÇÃO

Efetuar o Cadastro de Disciplinas

### ATORES

1. Funcionário da secretária

### PRÉ-CONDIÇÕES

- Cadastro de professores
- Cadastro de Curso

### FLUXO PRINCIPAL

1. Usuário acessa a página de cadastros
2. sistema abre a área de cadastros
3. Usuário cria uma nova categoria para a disciplina
4. sistema analisa a requisição
5. usuário usa a opção "INCLUIR" para associar um professor a disciplina
6. sistema analisa a requisição
7. Usuário usa a opção "INCLUIR" para associar um curso a disciplina
8. usuário salva as informações preenchidas
9. sistema analisa as informações e as válida conforme a regras

### FLUXOS ALTERNATIVOS

1. Sistema valida a disciplina conforme a regra RN1
2. Sistema exibe a mensagem" Já existe uma disciplina com esse nome"

### ESTRUTURA DE DADOS

Disciplina

- Nome
- Professor
- Cursos

### REGRAS DE NEGÓCIO

(RN1) Validar o nome da disciplina

- o sistema não deve permitir o cadastro de uma disciplina com um nome já existente