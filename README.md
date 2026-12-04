# Sistema de Atendimento ao Cliente com IA - PB TP3

Entrega do TP3 do Projeto de Bloco (Análise e Segurança de Agentes de IA), Instituto Infnet.

## O que tem aqui

- EDA em um notebook só (`eda/eda_tp3.ipynb`): a análise do TP1, mais uma regressão linear e a definição do problema de classificação de intenções.
- API FastAPI com SQLite no lugar do usuário fixo no código, com dois usuários e tickets de donos diferentes, para poder testar BOLA.
- Testes de segurança com pytest (autenticação, BOLA, validação de entrada, rate limit e rota sem token).
- CI no GitHub Actions rodando o pytest a cada push.
- Scan passivo com OWASP ZAP (`zap/`).
- Planejamento do modelo de classificação (`others/planejamento_tp3.md`).

## Estrutura

```text
TP3/
├── README.md
├── requirements.txt
├── PB_TP3.md / .pdf                   # entrega (nome + link do repositório)
├── data/customer_support_tickets.csv
├── eda/eda_tp3.ipynb
├── fastapi/
│   ├── main.py                        # app, CORS, rate limiter, header de segurança
│   ├── rate_limit.py                  # limiter do slowapi
│   ├── sqlite_database.py             # cria as tabelas (users, tickets)
│   ├── sqlite_populate.py             # insere 2 usuários e tickets
│   ├── database.db
│   ├── models/schemas.py              # schemas Pydantic (entrada com extra="forbid")
│   ├── routes/                        # health, auth, predict, tickets
│   └── security/auth.py               # JWT, bcrypt, usuários via SQLite
├── tests/
│   ├── test_api.py
│   └── test_security_tp3.py
├── zap/                               # relatórios, logs e análise do ZAP
├── .github/workflows/ci.yml
└── others/                            # planejamento, DFD e matriz CIA (do TP1)
```

## Instalação

```bash
git clone https://github.com/arlan-dantas-infnet/MiguelWiest1_LorenzoLima2_LucasFerro3_ArlanDantas4_PB_TP3.git
cd IA_PB_TP3
python -m venv venv
venv\Scripts\activate        # Linux/Mac: source venv/bin/activate
pip install -r requirements.txt
```

## Banco de dados

O banco fica em `fastapi/database.db` e já vem populado. Tem duas tabelas: `users` (usuário e hash bcrypt da senha) e `tickets` (cada um com um `owner_username`, usado na checagem de BOLA em `GET /tickets/{id}`).

Para recriar:

```bash
cd fastapi
python sqlite_database.py
python sqlite_populate.py
```

A API também chama `populate()` ao subir, então o banco é recriado se o arquivo for apagado.

| usuário | senha | ticket |
|---|---|---|
| `admin` | `AdminInfnet2026!` | 1 |
| `cliente_fernanda` | `Fernanda2026!` | 2 |

## Rodando a API

```bash
cd fastapi
uvicorn main:app --reload --port 8089
```

Swagger em `http://127.0.0.1:8089/docs`.

| Rota | Método | Auth | Descrição |
|---|---|---|---|
| `/health` | GET | não | status da API |
| `/auth/token` | POST | não (form-data) | login; limite de 5 requisições por minuto por IP (429 acima disso) |
| `/auth/me` | GET | JWT | dados do usuário logado |
| `/predict` | POST | JWT | classificação simulada de intenção; o body usa `extra="forbid"` |
| `/tickets/{id}` | GET | JWT | ticket por ID; 403 se for de outro usuário |

## Testes

```bash
pytest tests/ -v
```

São 12 testes. Os de `tests/test_security_tp3.py` cobrem:
1. login válido e inválido de um segundo usuário;
2. BOLA: um usuário não lê o ticket do outro;
3. campo extra e texto curto demais no `/predict`;
4. rate limit: a 6ª requisição de login na janela retorna 429;
5. `/tickets/{id}` e `/auth/me` sem token retornam 401.

## CI

`.github/workflows/ci.yml` roda `pytest tests/ -v` com Python 3.12 a cada push e pull request. Já rodou no GitHub com sucesso.

## OWASP ZAP

Scan passivo com `zap-baseline.py` (imagem `zaproxy/zap-stable`, via Docker) contra a API local na porta 8010. O único alerta foi `X-Content-Type-Options Header Missing` (Low), corrigido em `main.py`. Não houve achados Medium ou High. Detalhes em `zap/scan_passivo_zap_TP3.md`, com os relatórios `zap_report_run1.html` (antes) e `zap_report_run2.html` (depois).

## EDA

O notebook `eda/eda_tp3.ipynb` tem:
- seções 1 a 9 (do TP1): documentação do dataset, inspeção, qualidade, limpeza, análise univariada e três hipóteses;
- seção 10: nota sobre o TP2;
- seção 11: regressão linear de `word_count` (R², RMSE, residual plot, Q-Q plot);
- seção 12: definição do problema de classificação (X = texto do ticket, y = `Ticket Type`, 5 classes).

## Segurança (DFD e CIA, do TP1)

Diagrama em `others/DFD.png` (`others/DFD.drawio`) e matriz CIA em `others/CIA.csv`.

Limites de confiança:
1. zona pública, não confiável (clientes e requisições externas);
2. zona protegida por JWT (núcleo da API);
3. acesso ao SQLite: todo acesso a um ticket passa pela checagem de dono, mesmo com JWT válido.

CIA:
- Confidencialidade: senhas com bcrypt, segredo do JWT por variável de ambiente (há um valor padrão só para desenvolvimento) e checagem de dono nos tickets.
- Integridade: JWT assinado com HS256 e `extra="forbid"` nos schemas de entrada.
- Disponibilidade: `/health` e rate limit no login.

## Pendências

- O CORS ainda libera qualquer origem (`allow_origins=["*"]`).
- O alvo do teste adversarial ainda não foi definido (sem colega pareado); ver `others/planejamento_tp3.md`.

## Entrega

- Professor: Tiago Xavier (`tiago.xavier@prof.infnet.edu.br`)
- Equipe: Miguel Wiest / Lorenzo Lima / Lucas Ferro / Arlan Dantas
- Repositório: https://github.com/arlan-dantas-infnet/MiguelWiest1_LorenzoLima2_LucasFerro3_ArlanDantas4_PB_TP3
