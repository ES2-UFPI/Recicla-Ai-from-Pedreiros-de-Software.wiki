# Iterações

- [1ª Iteração](#1ª-iteração)
- [2ª Iteração](#2ª-iteração)

# Histórico de revisões deste documento

| Data       | Versão | Descrição              | Ator                                                |
| ---------- | ------ | ---------------------- | --------------------------------------------------- |
| 05/10/2025 | 0.1    | Sprint 1: Planejamento | [José Bernardo](https://github.com/JBernardoFortes) |

---

# 1ª Iteração

## Informações do Sprint

| Descrição       | Valor                                               |
| --------------- | --------------------------------------------------- |
| Data de Início  | 09/10/2025                                          |
| Data de Término | 21/10/2025                                          |
| Total de Pontos | 99                                                  |
| Duração         | 12 dias                                             |
| Líder           | [José Bernardo](https://github.com/JBernardoFortes) |

## Funções

| Função               | Nome                                                |
| -------------------- | --------------------------------------------------- |
| Líder, Desenvolvedor | [José Bernardo](https://github.com/JBernardoFortes) |
| Desenvolvedor        | [Luis Felipe](https://github.com/lipedevcode)       |
| Desenvolvedor        | [João Carlos](https://github.com/joaocarlos1709)    |

## Planejamento do Sprint

|            | Atividade                                           | Issues | Pontos | Responsável   | Finalizada |
| ---------- | --------------------------------------------------- | ------ | ------ | ------------- | ---------- |
| [Backend]  | Criação do roteamento das telas                     | [#26]  | 5      | João Carlos   | - [ x ]    |
| [Backedn]  | Implementar integração com o Banco de Dados         | [#37]  | 8      | José Bernardo | - [ ]      |
| [Frontend] | Estruturar tela Home                                | [#37]  | 4      | João Carlos   | - [ x ]    |
| [Frontend] | Criação Tela do Mapa                                | [#34]  | 4      | Luis Felipe   | - [ x ]    |
| [Frontend] | Criação da tela de Cadastro                         | [#9]   | 6      | Luis Felipe   | - [ x ]    |
| [Frontend] | Criação da tela de Login                            | [#24]  | 6      | Luis Felipe   | - [ x ]    |
| [Frontend] | Estruturar tela Opções                              | [#38]  | 4      | João Carlos   | - [ x ]    |
| [Frontend] | Estruturar tela Histórico                           | [#39]  | 4      | João Carlos   | - [ x ]    |
| [Frontend] | Estruturar tela Perfil                              | [#41]  | 4      | João Carlos   | - [ x ]    |
| [Backend]  | Criar DTO do Banco de Dados                         | [#36]  | 7      | José Bernardo | - [ x ]    |
| [Backend]  | Criar instância do Supabase                         | [#35]  | 6      | José Bernardo | - [ ]      |
| [Backend]  | Planejamento do Banco de Dados                      | [#40]  | 8      | José Bernardo | - [ x ]    |
| [Backend]  | Implementação do Banco de Dados                     | [#42]  | 4      | José Bernardo | - [ x ]    |
| [Backend]  | Definir entidades e tabelas                         | [#43]  | 6      | José Bernardo | - [ x ]    |
| [Backend]  | Criar e definir os relacionamentos entre as tabelas | [#44]  | 5      | José Bernardo | - [ x ]    |
| [Frontend] | Planejamento e implementação da tela de histórico   | [#51]  | 6      | João Carlos   | - [ x ]    |
| [Frontend] | Planejamento e implementação da tela de Perfil      | [#44]  | 5      | José Bernardo | - [ x ]    |
| [Frontend] | Criação da tela do mapa                             | [#44]  | 7      | Luis Felipe   | - [ x ]    |

## Avaliação do Desempenho

| Membro        | Desempenho                                                                                                                                                                                             | Avaliação |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- |
| José Bernardo | Indivíduo estruturou o projeto inicial, planejou e criou o banco de dados. Assim como também o layout da tela de Perfil e um layout temporário para a tela Home                                        | [1]       |
| Luis Felipe   | Indivíduo estruturou a tela de Cadastro e Login, assim como também criou a tela de mapa e suas respectivas telas auxiliares ( Tela de listagem de localização e Tela de pesquisar por uma localizaçao) | [1]       |
| João Carlos   | indivíduo estruturou a barra de navegação da aplicação e criou a tela de histórico de entregas                                                                                                         | [1]       |

## Sprint Review

### Planejado

- A princípio a principal funcionalidade que foi planejada seria a parte de cadastro e login de usuário, porém durante a sprint o foco dela foi mudado para implemnetar as principais telas afim de estruturar a base do projeto.
  Além disso, foi implementado e planejado o funcionamento inicial do banco de dados e os relacionamentos de acordo com os fluxos discutidos durante as reuniões iniciais e as posteriores.

#### Itens planejados

- Implementar tela de cadastro
- Implementar tela de Login
- Implementar tela inicial
- Implementar tela de Mapa e suas respectivas telas alternativas
- Implementar tela de Histórico
- Implementar tela de Perfil
- Implementar as rotas de navegação entre as telas
- Estruturar o banco de dados
- Criar a instância do Supabase
- Criar método de consumo da API na aplicação

### Implementado

- Foi implementando durante a primeira sprint o que foi planejado no segundo momento: As principais telas e seus respectivos layouts.Todavia, a parte de integração com o banco de dados não foi implementada com sucesso.

#### Itens implemenentados

- [x] Implementar tela de cadastro
- [x] Implementar tela de Login
- [x] Implementar tela inicial
- [x] Implementar tela de Mapa e suas respectivas telas alternativas
- [x] Implementar tela de Histórico
- [x] Implementar tela de Perfil
- [x] Implementar as rotas de navegação entre as telas
- [x] Estruturar o banco de dados

## Sprint Retrospective

### Problemas

- Durante a Sprint não foram identificados grandes problemas relacionados a competência técnica. Entretanto, é válido pontuar que talvez o entendimento dos fluxos da aplicação tenham ficado nebulosos em algumas partes, o que, por conseguinte, dificultou a atribuição de tarefas e planejamento durante o desenvolvimento da sprint.

#### Problemas pontuais

- Ambiguidade no entendimento do fluxo da aplicação

### Ações

- Uma idéia para atenuar esse problema talvez seja melhorar a comunicação durante a sprint em relação à duvidas e concordância entre os membros sobre os fluxos e como a aplicação deve funcionar.

#### Ações pontuais

- Tentar tirar dúvidas o mais frequentemente possível afim de manter os fluxos da aplicação claros entre os membros do grupo com o intuito de preservar o sincronismo das idéias de como a aplicação deve ser desenvolvida. 

---

# 2ª Iteração

## Informações do Sprint

| Descrição       | Valor           |
| --------------- | --------------- |
| Data de Início  | DD/MM/AAAA      |
| Data de Término | DD/MM/AAAA      |
| Total de Pontos | [Pontos]        |
| Duração         | XX dias         |
| Líder           | [Nome do líder] |

## Funções

| Função               | Nome                                                |
| -------------------- | --------------------------------------------------- |
| Líder, Desenvolvedor | [José Bernardo](https://github.com/JBernardoFortes) |
| Desenvolvedor        | [Luis Felipe](https://github.com/lipedevcode)       |
| Desenvolvedor        | [João Carlos](https://github.com/joaocarlos1709)    |

## Planejamento do Sprint

| Backlog Item | Atividade   | Issues | Pontos   | Responsável   | Finalizada |
| ------------ | ----------- | ------ | -------- | ------------- | ---------- |
| [Item]       | [Atividade] | #XX    | [Pontos] | [Responsável] | [ ]        |

## Avaliação do Desempenho

| Membro        | Desempenho  | Avaliação   |
| ------------- | ----------- | ----------- |
| José Bernardo | [Descrição] | [Avaliação] |
| Luis Felipe   | [Descrição] | [Avaliação] |
| João Carlos   | [Descrição] | [Avaliação] |

## Sprint Review

### Planejado

- [Item planejado]

### Implementado

- [Item implementado]

## Sprint Retrospective

### Problemas

- [Problema identificado]

### Ações

- [Ação de melhoria]

---
