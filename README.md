# 🏗️ LeadScraper — Guia de Instalação

## Estrutura do Projecto

```
leadscraper/
├── backend/
│   ├── main.py           ← API FastAPI + WebSocket + Scraper
│   └── requirements.txt  ← Dependências Python
├── frontend/
│   └── index.html        ← Interface web completa
├── data/
│   ├── leadscraper.db    ← Base de dados SQLite (criada automaticamente)
│   └── exports/          ← Ficheiros Excel exportados
└── README.md
```

---

## 1. Instalação Local (Windows)

### Pré-requisitos
- Python 3.10+ instalado
- CMD ou PowerShell

### Passos

```bash
# 1. Entra na pasta do backend
cd leadscraper\backend

# 2. Instala as dependências
pip install -r requirements.txt

# 3. Instala o browser Chromium
playwright install chromium

# 4. Inicia o servidor
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Abrir o website
Abre o browser e vai a: **http://localhost:8000**

---

## 2. Deploy Gratuito no Railway.app

### Passos

1. Cria conta em https://railway.app (gratuito, sem cartão)

2. Instala o Railway CLI:
```bash
npm install -g @railway/cli
railway login
```

3. Na pasta do projecto:
```bash
railway init
railway up
```

4. O Railway dá-te um URL público tipo:
   `https://leadscraper-production.up.railway.app`

### Ficheiro `railway.toml` (cria na raiz)
```toml
[build]
builder = "nixpacks"

[deploy]
startCommand = "cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT"
```

### Ficheiro `Procfile` (alternativa Render.com)
```
web: cd backend && uvicorn main:app --host 0.0.0.0 --port $PORT
```

---

## 3. Como Usar

1. **Abre** http://localhost:8000
2. **Escolhe** o sector (Construção, Remodelação, etc.)
3. **Selecciona** as zonas geográficas (chips clicáveis)
4. **Activa** os filtros (só com telefone, só sem website)
5. **Clica** ▶ INICIAR SCRAPING
6. **Vê** os leads a aparecer em tempo real
7. **Filtra** por Quente / Médio / Frio
8. **Exporta** para Excel quando quiseres

---

## 4. Funcionalidades

- ✅ Scraping em tempo real via WebSocket
- ✅ Filtros por qualidade (Quente/Médio/Frio)
- ✅ Exportação Excel formatada e colorida
- ✅ Histórico de todas as sessões
- ✅ Copiar lista de telefones com 1 clique
- ✅ Pausa / Continuar / Parar em tempo real
- ✅ Base de dados SQLite local
- ✅ Interface responsiva e moderna

---

## 5. Problemas Comuns

**"Erro ao ligar ao servidor"**
→ Verifica se o `uvicorn` está a correr no CMD

**"playwright: chromium not found"**
→ Corre: `playwright install chromium`

**Sem resultados no scraper**
→ O Google pode estar a detectar o bot. Muda `headless=True` para `headless=False` no `main.py` (linha ~130)

**Porta 8000 ocupada**
→ Usa outra porta: `uvicorn main:app --port 8080`
→ E muda o `API` no `index.html` para `http://localhost:8080`
