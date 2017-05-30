# TITULO

### Digitar nota das avaliações

### DESCRIÇÃO
Insere a nota de avaliações previamente corrigidas

### ATORES
1. Professor

### PRÉ-CONDIÇÕES

1. Cadastro de alunos
2. Cadastro de professor
3. Cadastro de Disciplina
4. Cadastro de Turmas

### FLUXO PRINCIPAL

1. Usuário entra na sistema de avaliações
2. O sistema verifica o ID do professor
3. O sistema Verifica a disciplina associada
4. O usuário entra nas turmas e seleciona o aluno
5. O sistema verifica a seleção
6. o usuário seleciona a avaliação
7. O sistema verifica a seleção
8. O usuário digita a nota da avaliação
9. O sistema verifica a integridade da nota
10. O sistema exibe a mensagem "Nota atualizada com sucesso"

### FLUXOS ALTERNATIVOS

- Nota já existe

1. O usuário digita a nota
2. O sistema verifica a integridade da nota
3. O sistema exibe a mensagem "Nota já publicada"
4. O sistema retorna a tela inicial

- Aluno não fez a prova

1. O usuário seleciona a avaliação
2. O sistema verifica a seleção
3. O sistema exibe a mensagem "O aluno não realizou essa prova"
4. O sistema volta a tela inicial

- Aluno não existe

1. O usuário entra nas turmas e seleciona o aluno
2. O sistema verifica a seleção
3. O sistema exibe a mensagem "Aluno inexistente ou inválido"
4. O Sistema volta a tela inicial

### REGRAS DE NEGÓCIO

- Nome do aluno
- Disciplina
- Turma
- Professor
- Código da avaliação

### REGRAS DE NEGÓCIO

**(RN1)** O sistema não deve admitir notas duplicadas
**(RN2)** O sistema não deve permitir a digitação de uma nota que o aluno não possui
**(RN3)** O sistema não deve permitir a inclusão de uma nota associada a um aluno inválido ou inexistente
