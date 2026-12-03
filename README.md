# API de Tarefas

**Aluno(a):** Sophia Basaglia Carneiro

API de gestão de tarefas feita com Node.js, Express e MySQL, no padrão MVC.

## Como rodar

1. `npm install`
2. Copie o arquivo `.env.example` para `.env` e coloque a senha do seu MySQL.
3. No MySQL Workbench, abra e rode o arquivo `src/database/todo.sql` (raio ⚡).
4. `npm run dev` → o terminal mostra `Conectado ao MySQL!`.
5. Para conferir a API, em outro terminal: `npm run conferir`.

## Endpoints

| Método | Rota | O que faz | Status de sucesso |
|---|---|---|:---:|
| GET | /tarefas | Lista todas as tarefas (aceita filtros `status` e `prioridade`) | 200 |
| GET | /tarefas/:id | Busca uma tarefa pelo ID | 200 |
| POST | /tarefas | Cadastra uma nova tarefa | 201 |
| PUT | /tarefas/:id | Atualiza todos os dados de uma tarefa | 200 |
| PATCH | /tarefas/:id | Atualiza parcialmente uma tarefa | 200 |
| DELETE | /tarefas/:id | Apaga uma tarefa pelo ID | 204 |
| GET | /categorias | Lista todas as categorias | 200 |
| GET | /categorias/:id | Busca uma categoria pelo ID | 200 |
| POST | /categorias | Cadastra uma nova categoria | 201 |
| PUT | /categorias/:id | Atualiza o nome de uma categoria | 200 |
| PATCH | /categorias/:id | Atualiza o nome de uma categoria | 200 |
| DELETE | /categorias/:id | Apaga uma categoria pelo ID | 204 |

## Diagrama de classes

![Diagrama de classes](docs/diagrama-classes.png)

---

# Acompanhamento do projeto

**Quadro usado:** _(GitHub Projects)_

## Sprint 1 — Tarefas

**Quadro no início:**

![Quadro no início do Sprint 1](docs/sprint1-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 1](docs/sprint1-fim.png)

**Placar do `npm run conferir`:** Sprint 1: _(14)_ de 14 · Bônus: _(2)_ de 5

## Sprint 2 — Categorias e relacionamento

**Quadro no início:**

![Quadro no início do Sprint 2](docs/sprint2-inicio.png)

**Quadro no fim:**

![Quadro no fim do Sprint 2](docs/sprint2-fim.png)

**Placar do `npm run conferir`:** Sprint 1: _(14)_ de 14 · Sprint 2: _(8)_ de 8 · Bônus: _(5)_ de 5

## Reflexão final

- **O que aprendi:** _(Aprendi maneiras para me organizar melhor durante o processo de construção do código)_
- **O que foi mais difícil:** _(Compreender alguns comandos e analisar o que deve ser completado corretamente)_
- **O que eu faria diferente:** _(Organizaria melhor o meu tempo)_
