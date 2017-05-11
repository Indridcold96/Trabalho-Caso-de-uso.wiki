Cadastro de Disciplina

DESCRIÇÃO

Efetuar o Cadastro de Disciplinas

ATORES

Funcionário da secretária

PRÉ-CONDIÇÕES

- Cadastro de professores
- Cadastro de Curso

FLUXO PRINCIPAL

1. Usuário acessa a página de cadastros
2. sistema abre a área de cadastros
Usuário cria uma nova categoria para a disciplina
sistema analisa a requisição
usuário usa a opção "INCLUIR" para associar um professor a disciplina
sistema analisa a requisição
Usuário usa a opção "INCLUIR" para associar um curso a disciplina
usuário salva as informações preenchidas
sistema analisa as informações e as válida conforme a regras

FLUXOS ALTERNATIVOS

Sistema valida a disciplina conforme a regra RN1
Sistema exibe a mensagem" Já existe uma disciplina com esse nome"

ESTRUTURA DE DADOS

Disciplina

Nome
Professor
Cursos

REGRAS DE NEGÓCIO

(RN1) Validar o nome da disciplina

o sistema não deve permitir o cadastro de uma disciplina com um nome já existente