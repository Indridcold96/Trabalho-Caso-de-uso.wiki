# Agendar avaliação

### DESCRIÇÃO

Agenda uma avaliação

### ATORES

1. Professor 


### PRÉ-CONDIÇÕES

1. cadastro de alunos
2. cadastro de professor
3. cadastro de disciplina
4. cadastro de turma

### FLUXO PRINCIPAL

1. O usuário entra no sistema de avaliações
2. O sistema verifica o ID do professor
3. O sistema verifica a disciplina associada
4. O usuário entra no sistema turma
5. O sistema verifica os dados da turma
6. O usuário agenda uma avaliação ou trabalho
7. O sistema verifica a integridade do agendamento
8. O sistema exibe a mensagem "Atividade agendada com sucesso, um código foi gerado e armazenado"

### FLUXOS ALTERNATIVOS

- Já existe uma atividade nesse dia por esse professor

1. O usuário agenda uma avaliação ou trabalho
2. O sistema verifica a integridade do agendamento
3. O sistema exibe a mensagem "Já existe uma atividade agendada para esse dia"
4. O sistema retorna a tela inicial

### ESTRUTURA DE DADOS

- Disciplina
- Turma
- Professor
- Código de atividade

### REGRAS DE NEGÓCIO

- (RN1)O sistema não deve permitir o agendamento de mais que uma atividade no mesmo dia para o mesmo professor
- (RN2)O sistema não deve permitir um agendamento com o mesmo código de atividade