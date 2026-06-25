# Exercício 5.1 — SQL por prompt

**Aluno:** Shenia
**Disciplina:** IDP-TD 2026

---

## O que este exercício pede

Neste exercício eu **não escrevo SQL**. Para cada uma das 5 tarefas eu escrevo um
**prompt em português** que faz um modelo de linguagem (LLM) gerar a consulta SQL
correta. A base é o **sample database público do W3Schools** (o mesmo do editor
"Try MySQL"), e dá para treinar antes em
https://www.w3schools.com/mysql/trymysql.asp.

## Estrutura mínima do repositório

- [README.md](README.md) — este arquivo
- [`.autograde-exercise`](.autograde-exercise) — marcador do autograder (conteúdo: `5.1`)

> O repositório só precisa **existir e ser público** — é a parte de cross-check
> (10 pts). Os outros 90 pts vêm dos prompts que digito ao validar.

## Como validar

De dentro do repositório:

```bash
autograde validar 5.1
```

O comando apresenta **uma tarefa de cada vez** e pede o prompt. Ao final vem o
boletim com a nota de cada tarefa e o SQL que o LLM gerou a partir do prompt.

## Meus prompts (registro pessoal)

1. **ProductName e Price dos produtos da categoria 1**
   `Na tabela Products, retorne as colunas ProductName e Price apenas das linhas em que a coluna CategoryID é igual a 1.`

2. **Quantos clientes da França**
   `Na tabela Customers, conte quantas linhas têm a coluna Country igual ao texto 'France'. Retorne apenas essa contagem.`

3. **Soma dos preços dos produtos da categoria 1**
   `Na tabela Products, some a coluna Price considerando apenas as linhas em que a coluna CategoryID é igual a 1. Retorne apenas essa soma.`

4. **Contagem de clientes por país**
   `Na tabela Customers, agrupe as linhas pela coluna Country e, para cada país, retorne o Country e a quantidade de clientes (contagem de linhas), uma linha por país.`

5. **Soma dos preços por categoria**
   `Na tabela Products, agrupe as linhas pela coluna CategoryID e, para cada categoria, retorne o CategoryID e a soma da coluna Price, uma linha por CategoryID.`
