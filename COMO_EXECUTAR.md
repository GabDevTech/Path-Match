# Como Executar o Path Match

Este guia explica todas as formas de rodar o **Path Match** localmente, com Docker (recomendado) ou diretamente via Node.js + PostgreSQL.

---

## Pré-requisito (Docker)

- Ter o **Docker Desktop** instalado e em execução no computador.

---

## 1. Como iniciar pelo Docker Desktop

Se os containers já foram criados anteriormente, no dia a dia basta:

1. Abrir o **Docker Desktop**.
2. Acessar a aba **Containers**.
3. Localizar o grupo **`pathmatch`** e clicar no botão **Play (▶)**.
4. Abrir o navegador e acessar: **http://localhost:3000**

Para desligar a aplicação, clique no botão **Stop (■)** no mesmo grupo.

---

## 2. Como iniciar pelo terminal (Docker Compose)

Na raiz do projeto (`Path Match/`), utilize os comandos abaixo:

- **Iniciar em segundo plano:**
  ```powershell
  docker compose up -d
  ```
- **Reconstruir e iniciar (após alterações no código ou `Dockerfile`):**
  ```powershell
  docker compose up -d --build
  ```
- **Parar os containers (mantendo-os criados):**
  ```powershell
  docker compose stop
  ```
- **Parar e remover os containers (preserva os dados do banco no volume `pgdata`):**
  ```powershell
  docker compose down
  ```

Após iniciar, acesse **http://localhost:3000** no navegador.

---

## 3. Variáveis de ambiente opcionais

O `docker-compose.yml` já define valores padrão para desenvolvimento local. Caso queira personalizar portas ou credenciais do banco, copie `.env.example` para `.env` e ajuste conforme necessário:

```powershell
Copy-Item .env.example .env
```

Variáveis disponíveis em `.env.example`:

| Variável | Descrição | Valor padrão no exemplo |
| :--- | :--- | :--- |
| `PORT` | Porta HTTP exposta pela aplicação | `3000` |
| `NODE_ENV` | Ambiente de execução do Node.js | `production` |
| `POSTGRES_USER` | Usuário do banco PostgreSQL | `pathmatch` |
| `POSTGRES_PASSWORD` | Senha do banco PostgreSQL | `troque_esta_senha_antes_do_deploy` |
| `POSTGRES_DB` | Nome do banco de dados | `pathmatch` |
| `DATABASE_URL` | String de conexão completa com o PostgreSQL | `postgresql://pathmatch:troque_esta_senha_antes_do_deploy@db:5432/pathmatch` |

---

## 4. Execução local sem Docker

Caso prefira rodar diretamente na sua máquina sem Docker:

1. **Pré-requisitos:**
   - **Node.js `>= 20.0.0`** (conforme `package.json`)
   - **PostgreSQL** em execução localmente (ex.: na porta `5432`)
2. **Instalar dependências:**
   ```powershell
   npm install
   ```
3. **Configurar ambiente:**
   Crie um arquivo `.env` (ou defina a variável `DATABASE_URL` apontando para o seu PostgreSQL local, substituindo o host `db` por `localhost`, por exemplo: `postgresql://pathmatch:sua_senha@localhost:5432/pathmatch`).
4. **Iniciar o servidor:**
   ```powershell
   npm start
   ```
5. Acesse **http://localhost:3000** (ou a porta configurada em `PORT`).
