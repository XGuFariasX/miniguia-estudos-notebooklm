
````md
# Caderno Temático - Git e GitHub para Desenvolvedores

Projeto desenvolvido como parte do desafio da DIO utilizando o NotebookLM como ferramenta de aprendizagem baseada em Inteligência Artificial.

---

# Contexto

O tema escolhido para este caderno foi **Git e GitHub**, ferramentas essenciais para o controle de versão e colaboração em projetos de software.

O objetivo foi utilizar o NotebookLM para organizar conteúdos, gerar resumos, esclarecer dúvidas e consolidar o aprendizado por meio de prompts bem estruturados.

---

# Objetivos

- Compreender os conceitos fundamentais do Git.
- Aprender o fluxo de trabalho utilizando GitHub.
- Organizar um material de consulta para estudos futuros.
- Explorar o uso da Inteligência Artificial como ferramenta de aprendizagem ativa.

---

# Curadoria de Fontes

As seguintes fontes foram utilizadas no NotebookLM:

1. Livro Oficial do Git  
   https://git-scm.com/book/pt-br/v2

2. Documentação Oficial do GitHub  
   https://docs.github.com/pt

3. Git Cheat Sheet (GitHub Education)  
   https://education.github.com/git-cheat-sheet-education.pdf

4. Learn Git Branching  
   https://learngitbranching.js.org/

---

# Engenharia de Prompts

## Prompt 1

**Pergunta**

> Explique o funcionamento do Git para um desenvolvedor iniciante utilizando exemplos práticos.

**Resultado**

Foi apresentada uma visão geral sobre controle de versão, commits, branches e integração com o GitHub, utilizando exemplos simples para facilitar o entendimento.

---

## Prompt 2

**Pergunta**

> Qual a diferença entre Merge e Rebase? Em quais situações cada um deve ser utilizado?

**Resultado**

A resposta explicou as diferenças entre as duas estratégias de integração de código, destacando vantagens, desvantagens e cenários de uso.

---

## Prompt 3

**Pergunta**

> Explique o fluxo completo de criação de um repositório até o envio para o GitHub.

**Resultado**

Foi apresentado o seguinte fluxo:

```bash
git init
git add .
git commit -m "Primeiro commit"
git branch -M main
git remote add origin URL_DO_REPOSITORIO
git push -u origin main
```

---

# Dificuldades Encontradas

Durante os testes, algumas respostas ficaram muito técnicas quando os prompts eram muito genéricos.

Para melhorar os resultados, foram utilizados prompts mais específicos, solicitando:

- exemplos práticos;
- linguagem simples;
- comparações entre conceitos;
- explicações passo a passo.

Essa abordagem resultou em respostas mais claras e objetivas.

---

# Miniguia de Estudos

## O que é Git?

Git é um sistema distribuído de controle de versão utilizado para registrar alterações em arquivos e facilitar o desenvolvimento colaborativo.

## O que é GitHub?

GitHub é uma plataforma de hospedagem de repositórios Git que permite colaboração entre desenvolvedores, gerenciamento de projetos e integração com diversas ferramentas.

## Fluxo Básico

```text
Criar Projeto
      │
      ▼
git init
      │
      ▼
git add .
      │
      ▼
git commit
      │
      ▼
git remote add origin
      │
      ▼
git push
```

## Principais Comandos

| Comando | Descrição |
|----------|-----------|
| `git init` | Inicializa um repositório Git |
| `git clone` | Clona um repositório existente |
| `git status` | Exibe o estado atual do projeto |
| `git add` | Adiciona arquivos para o próximo commit |
| `git commit` | Registra as alterações |
| `git push` | Envia alterações para o GitHub |
| `git pull` | Atualiza o repositório local |
| `git fetch` | Busca alterações remotas sem aplicá-las |
| `git branch` | Lista ou cria branches |
| `git checkout` | Alterna entre branches |
| `git merge` | Une alterações de diferentes branches |

---

# Glossário

**Repositório**  
Local onde o projeto e seu histórico de versões são armazenados.

**Commit**  
Registro permanente das alterações realizadas.

**Branch**  
Linha independente de desenvolvimento.

**Merge**  
Processo de unir alterações de diferentes branches.

**Clone**  
Cópia local de um repositório remoto.

**Push**  
Envio das alterações locais para o repositório remoto.

**Pull**  
Atualização do repositório local com alterações remotas.

**Fetch**  
Obtém informações do repositório remoto sem alterar os arquivos locais.

---

# Prompts Reutilizáveis

- Explique este conceito utilizando exemplos práticos.
- Compare duas abordagens destacando vantagens e desvantagens.
- Crie um resumo em tópicos.
- Monte um mapa mental sobre este conteúdo.
- Gere exercícios para fixação.
- Explique este tema como se eu fosse um iniciante.
- Quais são os erros mais comuns ao utilizar este recurso?

---

# Conclusão

O NotebookLM mostrou-se uma ferramenta eficiente para organizar conteúdos, sintetizar informações e apoiar o aprendizado baseado em documentos.

A elaboração de prompts específicos permitiu obter respostas mais precisas e contextualizadas, tornando o processo de estudo mais produtivo.

---

# Autor

Gustavo Farias

Projeto desenvolvido como parte do desafio prático da Digital Innovation One (DIO).
````
