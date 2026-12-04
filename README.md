# Metal Tech

Sistema de monitoramento de uma esteira de classificação de peças. Sensores industriais detectam se a peça é metálica ou não metálica, a esteira envia as leituras para uma API de tratamento de dados, os resultados são guardados em um backend com banco MySQL e mostrados em um dashboard web e em uma tela de realidade aumentada.

## Como funciona

```
Esteira + sensores ──► automacao ──► tratamento-dados ──► backend ──► MySQL
(gateway IO-Link)      (Python)      (FastAPI, :8000)     (Spring Boot, :8080)
                                            │                  │
                                            └──────────────────┴──► front (:5173)
                                                                └─► realidade-aumentada (:5174)
```

1. **Automação** lê os sensores da esteira, classifica cada peça e envia lotes de leituras a cada 5 segundos.
2. **Tratamento de dados** valida os lotes, guarda o histórico em CSV, calcula estatísticas e detecta anomalias.
3. **Backend** guarda no MySQL a produção por intervalo, os reservatórios e as anomalias, e expõe tudo por API REST.
4. **Front** e **realidade aumentada** consultam a API para mostrar os indicadores.

## Estrutura do repositório

| Pasta | O que tem |
|---|---|
| `automacao/` | Scripts Python que leem os sensores, classificam as peças e controlam os reservatórios. |
| `tratamento-dados/` | API em FastAPI com pandas: validação, CSVs, estatísticas descritivas e detecção de anomalias. Tem testes com pytest. |
| `backend/` | API em Java + Spring Boot (`/api/v1/analytics`) com JPA e migrações Flyway. |
| `front/` | Dashboard em React com gráficos de produção, ocupação e estatísticas dos reservatórios. |
| `realidade-aumentada/` | Aplicação React com MindAR e Three.js que mostra os dados sobre a esteira pela câmera. |
| `cloud/` | Docker Compose (MySQL + backend) e Dockerfiles. Veja o [README da pasta](cloud/README.md). |

## Classificação das peças

| Indutivo | Capacitivo | Resultado |
|---|---|---|
| sim | sim | `METALICA` |
| não | sim | `NAO_METALICA` |
| não | não | `SEM_PECA` (não conta como produção) |
| sim | não | `INCONSISTENTE` (registrada à parte, sem somar como peça) |

Cada tipo de peça cai em um reservatório, identificado pelo sensor de distância (`METALICA` em torno de 7 cm e `NAO_METALICA` em torno de 15 cm). Cada reservatório tem capacidade de 5 peças.

## Como executar

### Requisitos

- Java 25 (o backend usa o Maven Wrapper, então não precisa instalar o Maven)
- Docker e Docker Compose v2, para o banco
- Python 3 e pip
- Node.js e npm

### 1. Variáveis de ambiente

Na raiz do repositório:

```bash
cp .env.example .env
```

Edite o `.env` e troque as senhas de exemplo. O arquivo não deve ser commitado.

### 2. Banco e backend

Opção A, tudo em containers (MySQL + backend):

```bash
docker compose --env-file .env -f cloud/docker/docker-compose.yml up --build -d
```

Opção B, só o MySQL em container e o backend na máquina:

```bash
docker compose --env-file .env -f cloud/docker/docker-compose.yml up -d mysql
cd backend
./mvnw spring-boot:run
```

O backend usa `DB_URL`, `DB_USERNAME` e `DB_PASSWORD` (o padrão de `DB_URL` é `jdbc:mysql://localhost:3307/metaltech`). As tabelas são criadas pelo Flyway ao subir. O MySQL fica na porta 3307 da máquina.

Para conferir: `curl -i http://localhost:8080/api/v1/analytics/reservoirs`.

### 3. API de tratamento de dados

```bash
cd tratamento-dados
python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
cp .env.example .env             # ajuste SPRING_BOOT_BASE_URL se precisar
python -m uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload
```

- Documentação interativa: `http://localhost:8000/docs`
- Health check: `GET http://localhost:8000/health`
- Recepção das leituras: `POST http://localhost:8000/api/v1/automacao/leituras`

Para enviar os dados já calculados ao backend, com a API e o backend rodando:

```bash
python scripts/sincronizar_com_springboot.py
```

A sincronização é manual nesta etapa. Para gerar leituras de reservatório simuladas, veja `tratamento-dados/scripts/LEIA-ME.txt` (use `--dry-run` antes).

### 4. Dashboard

```bash
cd front
npm ci
npm run dev
```

Abre em `http://localhost:5173`. O servidor de desenvolvimento repassa `/api` para o backend (porta 8080) e `/api/stats/reservoirs` para a API de tratamento (porta 8000), então as duas precisam estar rodando.

### 5. Realidade aumentada

```bash
cd realidade-aumentada
npm ci
npm run dev
```

Abre em `https://localhost:5174` (HTTPS com certificado local, necessário para usar a câmera). Aponte a câmera para o alvo da esteira (`public/alvo/esteira.mind`). O endereço do backend vem da variável `API_PROXY` (padrão `http://10.110.12.57:8080`); ajuste para o seu ambiente.

### 6. Automação da esteira

Roda na máquina conectada à esteira:

```bash
cd automacao
python -m pip install -r requirements.txt
python main.py
```

Antes, ajuste em `automacao/config.py` o endereço do gateway dos sensores (`API`) e o da API de tratamento (`URL_API`), que hoje apontam para IPs da rede do laboratório.

## Endpoints

**Backend** (porta 8080, sem autenticação nas rotas `/api/**`):

| Método | Rota | O que faz |
|---|---|---|
| GET | `/api/v1/analytics/production` | histórico de produção por intervalo |
| POST | `/api/v1/analytics/production` | cadastra a contagem de um intervalo |
| GET | `/api/v1/analytics/reservoirs` | situação dos reservatórios |
| GET | `/api/v1/analytics/anomalies` | lista anomalias |
| POST | `/api/v1/analytics/anomalies` | cadastra uma anomalia (retorna 409 se já existir) |

**Tratamento de dados** (porta 8000):

| Método | Rota | O que faz |
|---|---|---|
| GET | `/health` | verifica se a API está no ar |
| POST | `/api/v1/automacao/leituras` | recebe um lote de leituras da esteira |
| GET | `/api/v1/analytics/reservoirs` | análise estatística dos reservatórios |

## Testes

```bash
cd tratamento-dados && python -m pytest -q    # API de tratamento de dados
cd backend && ./mvnw test                     # backend
cd front && npm run lint                      # dashboard
```

## Tecnologias

- **Backend:** Java 25, Spring Boot 4, Spring Data JPA, Spring Security, Flyway, MySQL 8.4, Maven.
- **Tratamento de dados:** Python, FastAPI, pandas, NumPy, SciPy, pytest.
- **Automação:** Python, requests, Flask.
- **Front e AR:** React 19, Vite, Bootstrap, Recharts, MindAR e Three.js.
- **Infraestrutura:** Docker e Docker Compose.

## Fluxo de trabalho

A `main` recebe alterações por Pull Request, uma branch por funcionalidade (`feature/...`) e commits no padrão `tipo: descrição`.