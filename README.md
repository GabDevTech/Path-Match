# Path Match

> Jogo da memória em grafo conectado com gerenciamento de energia, caminho mínimo (Dijkstra) e progressão infinita.

![Node.js](https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Sobre o projeto

**Path Match** une o clássico jogo da memória à teoria dos grafos. As cartas ficam distribuídas nos vértices de um grafo conectado e, para tentar formar um par, você precisa escolher uma rota entre duas cartas pelas arestas do grafo buscando o **menor custo possível** — um desafio contínuo de **caminho mínimo (algoritmo de Dijkstra)** aliado à memorização e à gestão de energia.

---

## Como funciona (Modo Infinito)

1. **Preview inicial (3 segundos):** no início de cada grafo, todas as cartas são reveladas por **3 segundos** nas mesmas posições para memorização.
2. **Acerto de par:** encontrar um par correto **não gasta energia**.
3. **Erro de par:** errar um par desconta da sua energia o **custo do caminho** percorrido entre as duas cartas selecionadas.
4. **Progressão contínua:** ao completar todos os pares de um grafo, você **mantém a energia restante + recebe um bônus**, o cronômetro é **reiniciado para 120s** (no modo padrão) e um novo grafo é gerado automaticamente — o desafio segue até a energia ou o tempo acabarem.

---

## Modos de jogo

### Dificuldades

| Dificuldade | Cartas | Pares |
| :--- | :---: | :---: |
| **Fácil** | 8 cartas | 4 pares |
| **Médio** | 12 cartas | 6 pares |
| **Difícil** | 16 cartas | 8 pares |

### Tempo

| Modo | Regra | Ranking |
| :--- | :--- | :---: |
| **2 minutos padrão** | 120s por grafo (reiniciado a cada grafo completo) | Ranqueado |
| **Sem limite de tempo** | Sem cronômetro por grafo | Sem ranking |

### Custo das arestas

| Modo | Regra | Ranking |
| :--- | :--- | :---: |
| **Arestas Ponderadas** | Pesos **2**, **3** e **4** (com peso 4 mais raro) | Ranqueado |
| **Arestas Fixas** | Custo fixo de **2** por aresta | Sem ranking |

---

## Ranking e Estatísticas

- **Critério de elegibilidade:** apenas partidas jogadas com **120s** + **Arestas Ponderadas** entram no ranking oficial.
- **Critérios de ordenação:**
  1. **Grafos completados** (maior quantidade)
  2. **Pares encontrados** (maior quantidade)
  3. **Tempo total** (menor tempo como desempate)
- **Visualizações disponíveis:** abas **Melhor partida** e **Média geral**.

---

## Tecnologias e Estrutura de Pastas

- **Frontend:** HTML5, CSS3 e JavaScript modular (SVG / DOM)
- **Backend:** Node.js (`>=20.0.0`), Express (`^4.21.2`)
- **Banco de Dados:** PostgreSQL 16 (`pg` `^8.13.1`)
- **Infraestrutura:** Docker & Docker Compose

```text
Path Match/
├── index.html                      # Página principal da aplicação
├── server.js                       # Servidor Express e API de ranking/estatísticas
├── docker-compose.yml              # Orquestração dos serviços app (Node) e db (PostgreSQL)
├── Dockerfile                      # Imagem da aplicação Node.js
├── package.json                    # Dependências e script de inicialização
├── .env.example                    # Modelo de variáveis de ambiente
├── COMO_EXECUTAR.md                # Guia completo de execução local
├── docs/                           # Documentação complementar
│   └── FUTURAS_IMPLEMENTACOES.md   # Backlog de melhorias planejadas
├── src/                            # Lógica do jogo no frontend
│   ├── api.js                      # Comunicação com a API
│   ├── constants.js                # Constantes, dificuldades e parâmetros do jogo
│   ├── game.js                     # Regras de partida, energia, timer e fluxo infinito
│   ├── graph.js                    # Geração de grafos conectados e cálculo de custo
│   ├── main.js                     # Inicialização, telas e eventos da interface
│   └── renderer.js                 # Renderização do grafo em SVG e HUD
└── styles/
    └── main.css                    # Estilos da aplicação
```

---

## Início rápido

Com o **Docker Desktop** aberto, execute na raiz do projeto:

```powershell
docker compose up -d
```

Depois acesse **http://localhost:3000** no navegador. Para instruções detalhadas (Docker Desktop, terminal, variáveis de ambiente e execução sem Docker), consulte [`COMO_EXECUTAR.md`](COMO_EXECUTAR.md). Para ver as evoluções planejadas, consulte [`docs/FUTURAS_IMPLEMENTACOES.md`](docs/FUTURAS_IMPLEMENTACOES.md).
