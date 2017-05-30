# Consultar notas

### DESCRIÇÃO

Permite a consulta de notas já publicadas de trabalhos e provas

### ATORES

1. Professor


### PRÉ-CONDIÇÕES

1. Cadastro de aluno
2. Cadastro de professor
3. Cadastro de turma
4. Cadastro de disciplina

### FLUXO PRINCIPAL

1. Usuário entra no sistema de avaliações
2. O sistema verifica o ID do professor
3. O sistema Verifica a disciplina associada
4. O usuário entra nas turmas e seleciona o aluno
5. O sistema verifica a seleção
6. o usuário seleciona a avaliação ou trabalho
7. O sistema verifica a seleção
8. O usuário verifica os dados digitados
9. O usuário sai do sistema
10. O sistema verifica a integridade das notas
11. o sistema exibe a mensagem "Código da consulta armazenado"

### FLUXOS ALTERNATIVOS

- Não existe o trabalho ou prova

1. o usuário seleciona a avaliação ou trabalho
2. O sistema verifica a seleção
3. O sistema exibe a mensagem "Essa atividade não existe ou não foi realizada"
4. O sistema volta a tela inicial

- Aluno inexistente ou inválido

1. O usuário entra nas turmas e seleciona o aluno
2. O sistema verifica a seleção
3. O sistema exibe a mensagem "O aluno não existe ou é inválido"
4. O sistema retorna a tela inicial

### ESTRUTURA DE DADOS

- Nome do aluno
- Nome do professor
- Disciplina
- Turma
- Avaliações
- Código de consulta

### REGRAS DE NEGÓCIO

-(RN1)O sistema não deve permitir a consulta de uma nota de uma atividade que não existe
-(RN2)O sistema não deve permitir a consulta das notas de uma aluno que não existe ou é inválido