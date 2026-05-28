# CRONOGRAMA DE PROGRESSO

> **Instruções para a IA que ler este arquivo:**
> Este arquivo é o rastreador de progresso de um plano de estudos estruturado em `contex.md` (mesmo diretório).
> Sempre leia os dois arquivos juntos antes de começar uma sessão.
> - `[x]` = tópico concluído e revisado
> - `[ ]` = tópico ainda não trabalhado
> - `[~]` = tópico iniciado mas não concluído (adicione uma nota abaixo se necessário)
>
> **Regra:** nunca avance para um tópico sem que os anteriores estejam `[x]`. Se o aluno chegar sem saber por onde continuar, olhe o primeiro `[ ]` ou `[~]` e retome dali.

---

## STATUS ATUAL

- **Último tópico estudado:** —
- **Módulo atual:** Aguardando nivelamento (Módulo 0)
- **Próximo passo:** Tutor aplica 2 perguntas de nivelamento do Módulo 0

---

## MÓDULO 0 — Fundamentos Sólidos de Python

- [ ] Escopos (LEGB) — local, enclosing, global, built-in
- [ ] Closures e funções de primeira classe
- [ ] Mutabilidade vs imutabilidade (list vs tuple, dict vs frozenset)
- [ ] Passagem de objetos por referência vs por valor
- [ ] Tratamento de exceções (`try/except/else/finally`, exceções customizadas)
- [ ] Tipagem dinâmica e duck typing
- [ ] Unpacking (básico e avançado: `*args`, `**kwargs`, destructuring)
- [ ] Estruturas nativas e seus trade-offs de performance:
  - [ ] `list` — acesso O(1), inserção no meio O(n)
  - [ ] `dict` — hash map nativo, acesso O(1) amortizado
  - [ ] `set` — busca O(1), sem duplicatas
  - [ ] `tuple` — imutável, mais leve que list

---

## MÓDULO 1 — Python Profissional

### POO
- [ ] Classes, instâncias, `__init__`, `self`
- [ ] Encapsulamento (`_` e `__`, `@property`)
- [ ] Herança simples e múltipla (`super()`, MRO)
- [ ] Polimorfismo e sobrescrita de métodos
- [ ] Dunder methods (`__str__`, `__repr__`, `__eq__`, `__len__`, `__iter__`, etc.)
- [ ] Classes abstratas (`ABC`, `@abstractmethod`)

### Generators & Iterators
- [ ] Protocolo de iteração (`__iter__`, `__next__`)
- [ ] Funções geradoras (`yield`)
- [ ] Generator expressions vs list comprehensions
- [ ] `itertools` básico

### Decorators
- [ ] Funções de ordem superior
- [ ] Decorators simples (sem argumento)
- [ ] Decorators com argumentos
- [ ] `functools.wraps`
- [ ] Decorators de classe

### Gerenciamento de Contexto
- [ ] `with` statement
- [ ] `__enter__` e `__exit__`
- [ ] `contextlib.contextmanager`

### Type Hints
- [ ] Anotações básicas (`int`, `str`, `list`, `dict`)
- [ ] `Optional`, `Union`, `Any`
- [ ] `List[T]`, `Dict[K, V]`, `Tuple`
- [ ] `TypeVar` e `Generic`
- [ ] `Protocol` (duck typing com tipo)
- [ ] `mypy` básico para verificação estática

### Programação Assíncrona
- [ ] O que é concorrência vs paralelismo vs assincronismo
- [ ] Event loop — como funciona
- [ ] `async def` e `await`
- [ ] Coroutines na prática
- [ ] `asyncio.gather` e `asyncio.create_task`
- [ ] Quando usar async (I/O-bound) vs threads/multiprocessing (CPU-bound)

---

## MÓDULO 2 — Estruturas de Dados Lineares (do zero)

- [ ] Array dinâmico (reimplementar `list`)
- [ ] Pilha (Stack) — LIFO
- [ ] Fila (Queue) — FIFO
- [ ] Deque (Double-ended queue)
- [ ] Lista Ligada Simples (Singly Linked List)
- [ ] Lista Ligada Dupla (Doubly Linked List)
- [ ] Lista Ligada Circular

---

## MÓDULO 3 — Análise de Algoritmos

### Notação Big O
- [ ] O que é complexidade de tempo e espaço
- [ ] O(1), O(log n), O(n), O(n log n), O(n²)
- [ ] Análise de pior caso, caso médio e melhor caso
- [ ] Comparar implementações pelo Big O

### Algoritmos de Busca
- [ ] Busca linear — O(n)
- [ ] Busca binária — O(log n)
- [ ] Busca em estruturas hash — O(1) amortizado

### Algoritmos de Ordenação
- [ ] Bubble Sort — O(n²)
- [ ] Selection Sort — O(n²)
- [ ] Insertion Sort — O(n²), bom para quase-ordenados
- [ ] Merge Sort — O(n log n), estável
- [ ] Quick Sort — O(n log n) médio, O(n²) pior caso
- [ ] Tim Sort (entender por que o Python usa)

---

## MÓDULO 4 — Estruturas Não-Lineares

### Hash Map
- [ ] Como funciona internamente (hash function, colisões)
- [ ] Estratégias de resolução de colisão (chaining, open addressing)
- [ ] Reimplementar um hash map do zero
- [ ] Por que o `dict` do Python é tão rápido

### Árvores
- [ ] Conceitos: nó, raiz, folha, altura, profundidade
- [ ] Árvore Binária de Busca (BST) — inserção, busca, remoção
- [ ] Travessias: in-order, pre-order, post-order
- [ ] Árvore balanceada vs desbalanceada (conceito de AVL)
- [ ] Heap (min-heap e max-heap) — base para filas de prioridade

### Grafos
- [ ] Conceitos: vértice, aresta, direcionado vs não-direcionado, peso
- [ ] Representação: matriz de adjacência vs lista de adjacência
- [ ] BFS (Busca em Largura) — O(V+E)
- [ ] DFS (Busca em Profundidade) — O(V+E)
- [ ] Detecção de ciclos

---

## MÓDULO 5 — Banco de Dados

### SQL
- [ ] `SELECT` com filtros, ordenação e limitação
- [ ] `JOIN` (INNER, LEFT, RIGHT, FULL)
- [ ] Subqueries e CTEs (`WITH`)
- [ ] Agregações (`GROUP BY`, `HAVING`, `COUNT`, `SUM`, `AVG`)
- [ ] `INSERT`, `UPDATE`, `DELETE` com segurança
- [ ] Transactions (`BEGIN`, `COMMIT`, `ROLLBACK`)
- [ ] Índices — o que são, quando criar, impacto em leitura vs escrita
- [ ] `EXPLAIN` / `EXPLAIN ANALYZE` — ler plano de execução

### Modelagem
- [ ] Normalização (1FN, 2FN, 3FN)
- [ ] Chaves primárias, estrangeiras e constraints
- [ ] Relacionamentos: 1:1, 1:N, N:N (tabela de junção)

### PostgreSQL
- [ ] Instalar e conectar localmente
- [ ] Tipos de dados específicos do Postgres (`UUID`, `JSONB`, `ARRAY`)
- [ ] `psql` básico (CLI)

### SQLAlchemy
- [ ] Core vs ORM — diferenças e quando usar cada
- [ ] Definir modelos com ORM
- [ ] Session, queries, relacionamentos
- [ ] Alembic — criar e aplicar migrations

### Redis
- [ ] O que é e por que existe (cache em memória)
- [ ] Tipos de dados: string, list, set, hash, sorted set
- [ ] TTL (expiração de chaves)
- [ ] Cache de resultados de queries
- [ ] Session store com Redis
- [ ] Pub/Sub básico
- [ ] Quando usar Redis vs banco relacional

### NoSQL
- [ ] Diferença entre relacional e não-relacional
- [ ] Quando MongoDB faz sentido vs PostgreSQL
- [ ] Conceito de documento, coleção, índice no MongoDB

---

## MÓDULO 6 — Backend com Python

### Fundamentos HTTP & REST
- [ ] Verbos HTTP (GET, POST, PUT, PATCH, DELETE)
- [ ] Status codes (2xx, 3xx, 4xx, 5xx)
- [ ] Headers, body, query params, path params
- [ ] O que é stateless e por que importa
- [ ] Autenticação vs Autorização
- [ ] Tokens JWT — estrutura e fluxo

### Flask
- [ ] Rotas e métodos HTTP
- [ ] Request e Response objects
- [ ] Blueprints para organização
- [ ] Tratamento de erros (`@app.errorhandler`)
- [ ] Conexão com banco via `sqlite3` puro
- [ ] **Projeto: To-Do API** — CRUD completo com SQL puro
  - [ ] Estrutura do projeto
  - [ ] Rotas GET / POST / PUT / DELETE
  - [ ] Conexão e queries SQL manuais
  - [ ] Testes com `pytest` + `pytest-flask`

### FastAPI
- [ ] Rotas, path params, query params
- [ ] Pydantic — schemas de request e response
- [ ] Dependency injection (`Depends`)
- [ ] Autenticação JWT (login, geração de token, validação)
- [ ] Integração com SQLAlchemy (async session)
- [ ] Variáveis de ambiente com `python-dotenv`
- [ ] Documentação automática (Swagger / Redoc)
- [ ] Middlewares e CORS
- [ ] **Projeto: API de Usuários**
  - [ ] Estrutura em camadas (routes / services / repositories)
  - [ ] CRUD de usuários com PostgreSQL
  - [ ] Autenticação JWT completa
  - [ ] Testes com `pytest` + `httpx`

### Django
- [ ] MTV pattern (Model, Template, View)
- [ ] Models e ORM nativo
- [ ] Migrations com `manage.py`
- [ ] Admin automático
- [ ] Class-based views vs function-based views
- [ ] Autenticação nativa (login, logout, permissões)
- [ ] Django REST Framework (DRF) básico
- [ ] **Projeto: App web simples**
  - [ ] Modelo + views + admin
  - [ ] Autenticação nativa
  - [ ] Testes com `pytest-django`

### Arquitetura de API
- [ ] Separação de camadas (routes / services / repositories)
- [ ] Tratamento centralizado de erros
- [ ] Versionamento de API (`/v1/`)
- [ ] Paginação e filtros

---

## MÓDULO 7 — DevOps & Infraestrutura

### Docker
- [ ] Container vs VM — conceito e por que usar
- [ ] Escrever um `Dockerfile` para aplicação Python
- [ ] Imagens base slim (`python:3.12-slim`)
- [ ] `.dockerignore`
- [ ] `docker-compose` — subir app + PostgreSQL + Redis juntos
- [ ] Multi-stage build
- [ ] Variáveis de ambiente em containers

### CI/CD com GitHub Actions
- [ ] O que é CI/CD e por que existe
- [ ] Estrutura de um workflow (`.github/workflows/`)
- [ ] Pipeline: instalar deps → lint → testes → build
- [ ] Cache de dependências no workflow
- [ ] Deploy automático (conceito + exemplo simples)

### Kubernetes
- [ ] O que é orquestração de containers
- [ ] Pod, Deployment, Service
- [ ] ConfigMap e Secret
- [ ] `kubectl` básico (get, apply, describe, logs)
- [ ] Diferença entre `docker-compose` e Kubernetes
- [ ] Quando Kubernetes faz sentido (escala, resiliência)

### Boas Práticas de Configuração
- [ ] 12-factor app (os 12 fatores, pelo menos os 5 mais cobrados)
- [ ] Secrets fora do código (`.env`, variáveis de ambiente, vaults)
- [ ] Ambientes: dev / staging / prod
- [ ] Logging estruturado (`structlog` ou `logging` bem configurado)
- [ ] Health check endpoint

### Projeto Integrador
- [ ] Containerizar o projeto FastAPI (Dockerfile)
- [ ] `docker-compose` com app + PostgreSQL + Redis
- [ ] Pipeline CI/CD no GitHub Actions (testes + build)
- [ ] Escrever `deployment.yaml` básico para Kubernetes
- [ ] Health check e logging estruturado no projeto
