# To-Do API – Projeto Final de Integração DevOps
 
API REST de gerenciamento de tarefas, desenvolvida em Python com FastAPI. O objetivo do projeto não é a complexidade da aplicação, e sim demonstrar a aplicação de **DevOps e DevSecOps** no ciclo de desenvolvimento, integração, testes, entrega e implantação de software.
 
## Integrantes
 
- <Nome Pedro Lourenço> – [https://github.com/petercodez]
- <Nome Gustavo Bonatto> – [https://github.com/GustavoBonatto]
 
## Funcionalidades
 
| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | Verificação de saúde (status, versão e ambiente) |
| POST | `/tasks` | Cria uma tarefa |
| GET | `/tasks` | Lista tarefas (filtro opcional `?completed=true/false`) |
| GET | `/tasks/{id}` | Consulta uma tarefa |
| PUT | `/tasks/{id}` | Edita uma tarefa |
| PATCH | `/tasks/{id}/complete` | Conclui uma tarefa |
| DELETE | `/tasks/{id}` | Remove uma tarefa |
| GET | `/stats` | Totais de tarefas: total, concluídas e pendentes (a partir da versão 0.1.1) |
 
Regras de negócio:
 
- O título é obrigatório (de 1 a 100 caracteres, não pode conter apenas espaços).
- O prazo (`due_date`) não pode estar no passado.
- Uma tarefa concluída não pode ser editada nem concluída novamente (erro 409).
 
Os dados ficam armazenados em memória e são perdidos quando a aplicação reinicia. Isso é suficiente para o escopo do trabalho, cujo foco é o ciclo DevOps.
 
## Tecnologias e ferramentas
 
Python 3.12, FastAPI, Uvicorn, Pydantic, Pytest, HTTPX, pip-audit, Git e GitHub, GitHub Actions, Docker, Docker Compose e GitHub Container Registry (GHCR).
 
## Estrutura do repositório
 
```
projeto-final-devsecops/
├── .github/workflows/ci.yml   # pipeline de CI/CD
├── app/
│   ├── __init__.py
│   ├── config.py              # leitura das variáveis de ambiente
│   ├── main.py                # rotas HTTP, logs e tratamento de erros
│   ├── models.py              # modelos e validações (Pydantic)
│   └── service.py             # regras de negócio e armazenamento em memória
├── tests/
│   ├── conftest.py            # fixture do cliente de testes
│   └── test_tasks.py          # testes automatizados
├── .dockerignore
├── .env.example               # modelo das variáveis de ambiente
├── .gitignore
├── Dockerfile                 # receita da imagem
├── docker-compose.yml         # execução e implantação
├── pytest.ini
├── requirements.txt           # dependências de execução
└── requirements-dev.txt       # dependências de desenvolvimento e CI
```
 
## Como executar a aplicação
 
### Opção 1: Docker Compose (recomendada)
 
Pré-requisitos: Docker e Docker Compose v2.
 
```bash
git clone https://github.com/petercodez/projeto-final-devsecops.git
cd projeto-final-devsecops
```
 
Crie o arquivo `.env` a partir do modelo, sem sobrescrever um já existente:
 
```powershell
# PowerShell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```
```bash
# Bash
cp -n .env.example .env
```
 
Baixe a imagem e suba a aplicação:
 
```bash
docker compose pull
docker compose up -d
docker compose ps        # o estado deve passar a "healthy" em alguns segundos
```
 
A documentação interativa fica em http://localhost:8000/docs. Para parar: `docker compose down`.
 
Para executar com o código local em vez da imagem publicada, use `docker compose up --build -d`.
 
### Opção 2: ambiente local com Python
 
Pré-requisito: Python 3.12.
 
```bash
python -m venv .venv
.venv\Scripts\Activate.ps1          # Linux/macOS: source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload
```
 
A API fica em http://127.0.0.1:8000 (documentação em `/docs`).
 
## Como testar a API
 
- **Pelo Swagger:** acesse `/docs` e use o botão *Try it out*.
- **Pelo terminal (Bash):**
 
```bash
curl http://localhost:8000/health
curl -X POST http://localhost:8000/tasks -H "Content-Type: application/json" \
  -d '{"title": "Estudar DevOps", "due_date": "2026-12-15"}'
curl http://localhost:8000/tasks
curl http://localhost:8000/stats
```
 
- **Pelo PowerShell:**
 
```powershell
Invoke-RestMethod -Method Post -Uri http://localhost:8000/tasks -ContentType "application/json" -Body '{"title": "Estudar DevOps"}'
Invoke-RestMethod http://localhost:8000/tasks
```
 
- **Testes automatizados:** `python -m pytest -v`
 
## Versionamento e estratégia de branches
 
Estratégia adotada: **GitHub Flow**. Ela foi escolhida por ser simples e adequada a uma dupla com entrega contínua: a `main` está sempre estável e implantável, e toda mudança nasce em uma branch curta e entra por Pull Request.
 
- A `main` é protegida por um *ruleset*: Pull Request obrigatório, sem push direto, sem deleção e sem force push. Os Pull Requests exigem a aprovação do outro integrante, e o check `Build, test and security check` precisa passar para o merge.
- Cada mudança é feita em uma branch própria, nomeada por tipo: `feat/`, `fix/`, `ci/`, `test/`, `docs/` e `chore/`.
- Os commits seguem o padrão *Conventional Commits* (`feat:`, `fix:`, `test:`, `ci:`, `docs:`, `chore:`), com mensagens descritivas.
- A integração é feita por Pull Request, com merge commit para preservar o histórico. Os dois integrantes abrem Pull Requests e revisam os do outro.
- As versões publicadas seguem o versionamento semântico, por meio de tags Git no formato `vX.Y.Z`.
 
Exemplos de branches utilizadas: `chore/project-setup`, `feat/todo-api`, `ci/github-actions`, `feat/docker`, `feat/task-stats` e `docs/readme-final`.
 
## Pipeline de CI/CD
 
Arquivo: `.github/workflows/ci.yml`. O pipeline é disparado por `push` na `main`, por tags `v*.*.*` e por `pull_request` para a `main`.
 
**Job `test` (Build, test and security check)**
 
1. Checkout do código
2. Preparação do Python 3.12 e instalação das dependências
3. Validação por compilação (`python -m compileall app`)
4. Execução dos testes automatizados (`pytest`)
5. Verificação de vulnerabilidades nas dependências (`pip-audit`)
 
**Job `docker` (Build and publish Docker image)**, que só executa se o job `test` passar:
 
1. Geração das tags e dos metadados da imagem
2. Construção da imagem a partir do `Dockerfile`
3. Publicação no GHCR, apenas em push na `main` e em tags (nunca em Pull Requests)
 
| Etapa | O que acontece |
|---|---|
| Construção | `compileall` e `docker build` |
| Teste | `pytest` e `pip-audit` |
| Entrega | Imagem versionada publicada no GHCR |
| Implantação | `docker compose pull` e `docker compose up -d` no ambiente de destino |
 
## Testes automatizados
 
São 11 testes em `tests/test_tasks.py`, escritos com pytest e o `TestClient` do FastAPI. Eles rodam a cada push e a cada Pull Request. A falha de qualquer teste derruba o job `test`, impede a execução do job `docker` e bloqueia o merge.
 
Os testes cobrem:
 
- `/health`
- criação de tarefa
- título em branco (422)
- prazo no passado (422)
- tarefa inexistente (404)
- filtro por situação
- conclusão de tarefa
- edição de tarefa
- edição de tarefa concluída (409)
- remoção de tarefa
- `/stats`
 
## Artefato (imagem Docker)
 
O artefato gerado pelo pipeline é uma imagem Docker, publicada em `ghcr.io/petercodez/projeto-final-devsecops` (aba *Packages* do repositório).
 
O `Dockerfile` usa a base `python:3.12-slim`, instala as dependências de `requirements.txt`, copia apenas a pasta `app/`, executa a aplicação com um usuário sem privilégios e define um `HEALTHCHECK` que consulta `/health`.
 
| Tag | Origem |
|---|---|
| `sha-<commit>` | Cada push na `main` |
| `latest` | Último push na `main` |
| `X.Y.Z` (ex.: `0.1.0`) | Tag Git `vX.Y.Z` |
 
Executando a aplicação a partir da imagem:
 
```bash
docker pull ghcr.io/petercodez/projeto-final-devsecops:0.1.0
docker run --rm -p 8000:8000 ghcr.io/petercodez/projeto-final-devsecops:0.1.0
```
 
A versão da imagem é exibida em `GET /health`.
 
## Estratégia de implantação e atualização
 
**Estratégia:** implantação de contêineres com Docker Compose em ambiente local, a partir da imagem versionada do GHCR, sem uso de serviços em nuvem. A entrega é contínua, pois o artefato fica sempre pronto e versionado, e a implantação é acionada manualmente.
 
Fluxo: Pull Request → CI verde → merge na `main` → imagem publicada → tag de versão → implantação.
 
**Atualizar** (exemplo para a versão 0.1.1): defina `IMAGE_TAG=0.1.1` no `.env` e execute:
 
```bash
docker compose pull
docker compose up -d
curl http://localhost:8000/health     # deve mostrar "version": "0.1.1"
curl http://localhost:8000/stats      # disponível a partir da 0.1.1
```
 
**Rollback** (voltar para a versão 0.1.0): defina `IMAGE_TAG=0.1.0` no `.env` e execute:
 
```bash
docker compose up -d
curl http://localhost:8000/health     # volta a mostrar "version": "0.1.0"
curl http://localhost:8000/stats      # retorna 404, pois a rota não existe na 0.1.0
```
 
O Compose não possui um comando próprio de rollback: voltar é implantar novamente uma tag anterior. Como as imagens são imutáveis e continuam no GHCR (e no cache local, se já foram usadas), o retorno não exige novo build. Se a tag ainda não estiver na máquina, execute `docker compose pull` antes.
 
Alternativa sem editar o `.env`, definindo a variável no próprio terminal:
 
```powershell
# PowerShell
$env:IMAGE_TAG = "0.1.0"
docker compose up -d
```
```bash
# Bash
IMAGE_TAG=0.1.0 docker compose up -d
```
 
Observações:
 
- Use sempre tags fixas (`0.1.0`, `sha-...`) para o rollback. A tag `latest` muda a cada push na `main`.
- Como os dados ficam em memória, a lista de tarefas é zerada a cada troca de contêiner.
 
## Infraestrutura e configuração de ambientes
 
Requisitos para executar a aplicação:
 
- Docker e Docker Compose v2 (comando `docker compose`)
- Porta 8000 livre
- Acesso à internet para baixar a imagem do GHCR
- Python 3.12, apenas para a execução local sem Docker
 
As configurações ficam fora do código, em variáveis de ambiente:
 
| Variável | Padrão | Função |
|---|---|---|
| `APP_ENV` | `development` | Nome do ambiente |
| `LOG_LEVEL` | `INFO` | Nível dos logs |
| `IMAGE_TAG` | `latest` | Versão da imagem a implantar |
 
O arquivo `.env` não é versionado. O modelo `.env.example` documenta as variáveis esperadas e não contém valores sensíveis. O Docker Compose lê o `.env` e repassa os valores ao contêiner, e o `docker-compose.yml` garante a execução reproduzível do ambiente com um único comando.
 
## Segurança (DevSecOps)
 
- O `.env` fica fora do repositório (`.gitignore`), e só o `.env.example` é versionado.
- O pipeline autentica no GHCR com o `GITHUB_TOKEN` gerado pelo próprio GitHub, sem credenciais no código, e usa permissões mínimas (`contents: read`, e `packages: write` apenas no job de publicação).
- O `pip-audit` roda a cada execução do CI e bloqueia a entrega caso alguma dependência tenha vulnerabilidade conhecida.
- A imagem usa base `python:3.12-slim`, executa com usuário não-root e conta com `.dockerignore` para não copiar `.env` nem `.venv`.
- As dependências têm versões fixas, e a `main` é protegida por ruleset com Pull Request, aprovação e status check obrigatórios.
 
**Como isso contribui para a segurança do processo:** evita o vazamento de segredos, detecta dependências vulneráveis antes da entrega, reduz a superfície de ataque da imagem e garante que nada chegue à `main` sem revisão e sem passar pelo pipeline.
 
## Monitoramento e observabilidade
 
- `GET /health`: retorna status, versão e ambiente da aplicação.
- Logs de execução, com os eventos da API (criação, edição, conclusão e remoção de tarefas) e avisos para erros de negócio. Para consultá-los: `docker compose logs api`.
- `HEALTHCHECK` no `Dockerfile`: o Docker marca o contêiner como *healthy* ou *unhealthy*, o que aparece em `docker compose ps`.
- Reinício automático do contêiner (`restart: unless-stopped`).
 
**Como identificar uma falha após a implantação:** com uma configuração inválida, por exemplo `LOG_LEVEL=INVALIDO`, a aplicação não inicia e o contêiner fica reiniciando. O comando `docker compose ps` mostra o estado *Restarting* e `docker compose logs api` mostra a mensagem de erro.

| Evidência | Link |
|---|---|
| Execução bem-sucedida | <https://github.com/petercodez/projeto-final-devsecops/actions/runs/47568459667> |
| Execução com falha | <https://github.com/petercodez/projeto-final-devsecops/actions/runs/47590316132> |
| Execução após a correção | <https://github.com/petercodez/projeto-final-devsecops/actions/runs/47591708830> |
| Pacote no GHCR | <https://github.com/petercodez?tab=packages> |