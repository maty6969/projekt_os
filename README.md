# 📝 Notes App - Jednoduchá aplikace pro poznámky

Minimalistická Flask aplikace pro správu poznámek s databází SQLite. Ideální pro deployment do Kubernetes.

## ✨ Funkce

- ➕ Přidávání poznámek (max 200 znaků)
- 📋 Zobrazení všech poznámek
- 🗑️ Mazání poznámek
- ⏰ Časové razítko u každé poznámky
- 🎨 Moderní responsive UI

## 🛠️ Technologie

- **Backend**: Flask 3.0.0
- **Database**: SQLite (SQLAlchemy)
- **Frontend**: HTML, CSS (Jinja2 templates)
- **Container**: Docker

## 🚀 Rychlý start

### Lokální spuštění (bez Dockeru)

```bash
# Instalace závislostí
pip install -r requirements.txt

# Spuštění aplikace
python app.py
```

Aplikace běží na `http://localhost:5000`

### Spuštění s Dockerem

```bash
# Build a spuštění
docker-compose up --build

# Na pozadí
docker-compose up -d
```

### Zastavení

```bash
docker-compose down
```

## 📁 Struktura projektu

```
.
├── app.py                 # Hlavní Flask aplikace
├── requirements.txt       # Python závislosti
├── Dockerfile            # Docker konfigurace
├── docker-compose.yml    # Docker Compose orchestrace
├── README.md             # Dokumentace
└── templates/            # HTML šablony
    ├── base.html         # Základní layout
    ├── index.html        # Seznam poznámek
    └── add.html          # Formulář pro přidání
```

## 🔧 API Endpoints

- `GET /` - Zobrazení všech poznámek
- `GET /add` - Formulář pro přidání poznámky
- `POST /add` - Uložení nové poznámky
- `GET /delete/<id>` - Smazání poznámky

## 🐳 Docker

Image používá Python 3.11-slim a běží na portu 5000.

### Proměnné prostředí

- `DATABASE_URL` - Cesta k databázi (default: `sqlite:///notes.db`)

## ☸️ Kubernetes deployment

Pro deployment do Kubernetes vytvoř:

1. **Deployment** - pro Flask aplikaci
2. **Service** - pro expose aplikace
3. **PersistentVolume** - pro uchování databáze

Příklad Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notes-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: notes
  template:
    metadata:
      labels:
        app: notes
    spec:
      containers:
      - name: notes
        image: <tvuj-docker-image>
        ports:
        - containerPort: 5000
```

## 📝 Poznámky pro Kubernetes

- **Stateful**: Aplikace používá SQLite, takže vyžaduje persistent volume
- **Repliky**: Pro více replik zvažte PostgreSQL/MySQL místo SQLite
- **Health checks**: Aplikace odpovídá na GET / pro liveness/readiness probes

## 🎯 Použití

1. Otevři aplikaci v prohlížeči
2. Klikni na "Přidat poznámku"
3. Napiš poznámku (max 200 znaků)
4. Klikni "Uložit"
5. Poznámky se zobrazí seřazené od nejnovější

## 📄 Licence

Tento projekt je volně k použití pro vzdělávací účely.
