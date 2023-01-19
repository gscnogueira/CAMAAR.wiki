# Scrapper para SIGAA

## Alunos:
- Gabriel da Silva Corvino Nogueira (18/0113330)
- Tiago de Souza Fernandes - (18/0131818)
- Eduardo Afonso da Silva Inácio - (22/1033920)
- Lucas Resende Silveira Reis - (18/0144421)


## História 1

```
Como um usuário da API para o SIGAA,
Eu quero ter acesso ao site por meio de um login e uma senha e ter acesso a um json contendo as informações sobre cada turma disponível para 
um usuário do SIGAA, sendo elas: nome da turma, código da disciplina, código da turma, semestre e horário
Para que eu consiga ter acesso aos dados de cada uma dessas turmas.
``` 

## História 2

```
Como um usuário da API para o SIGAA,
Dado os códigos das disciplina e suas respectivas turmas,
Eu quero ter acesso a um json contendo as informações dos docentes e discentes de cada turma.
Para os docentes: nome, matrícula, departamento, formação, usuário, email e ocupação.
Para os discentes: nome, curso, matrícula, usuário, formação, ocupação e email
Para que eu consiga ter acesso aos docentes de cada uma dessas turmas.
```


## Quem fez o papel de Scrum Master? E de Product Owner?

- Scrum Master: Gabriel da Silva Corvino Nogueira
- Product Owner: Eduardo Afonso da Silva Inacio

## Quais funcionalidades serão desenvolvidas? Quais serão as regras de negócio para cada funcionalidade?

Funcionalidades:

Implementar um scrapper em rails que extrai informações contidas no site SIGAA a respeito das turmas do departamento e seus respectivos membros.

Regras de negócio:

O usuário da API precisa de um login e senha no SIGAA para a extração dos dados.
O usuário da API só pode realizar extração das disciplinas/participantes disponíveis no login especificado.
O usuário da API não consegue extrair informações pessoais do usuário.
O usuário da API não consegue acessar nenhuma aba diferente das turmas.

## Quem ficou responsável por cada funcionalidade?

Os alunos foram divididos por história, e foram responsáveis por criar a história e seus respectivos testes de aceitação:

- História 1 : Lucas Resende, Eduardo Afonso
- História 2 : Gabriel Nogueira e Tiago Fernandes

## Qual a política de branching utilizada pelo grupo?

Uma branch será criada para a implementação do scrapper, será feito um pull request ao fim de cada sprint, e posteriormente será realizado um pull request para merge na branch principal ao fim do trabalho.
