# Consultar agendamento das avaliações

### DESCRIÇÃO
Permite a consulta para verificar o agendamento de atividades

### ATORES

1. Professor

### PRÉ-CONDIÇÕES

1. Agendamento de avaliações

### FLUXO PRINCIPAL

1. O usuário entra no sistema de avaliações
2. O sistema verifica o ID do professor
3. O sistema verifica a disciplina associada
4. O usuário entra no sistema turma
5. o sistema verifica os dados de turma
6. O usuário verifica as atividade agendadas
7. o usuário finaliza a operação
8. O sistema exibe a mensagem "Um código de consulta foi gerado e armazenado" 

### FLUXOS ALTERNATIVOS

- Não existe atividade agendadas

1. o sistema verifica os dados de turma
2. O sistema exibe a mensagem "Não existem atividades agendadas"
3. O sistema retorna a tela inicial

### ESTRUTURA DE DADOS

- Disciplina
- Turma
- Professor
- Agendamentos

### REGRAS DE NEGÓCIO
- (RN1)Caso não haja agendamentos, o sistema deve informar o usuário e retornar a tela inicial