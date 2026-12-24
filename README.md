![tournament-simulator](.github/social-preview.png)

Full-stack sports tournament simulator with a Python/PostgreSQL simulation engine and a React + Vite web interface.

## Architecture

- `backend/` — Python API (`app.py`), match simulation engine (`simulator.py`), PostgreSQL integration (`database.py`), and team/player seeding scripts.
- `frontend/` — React + Vite dashboard for running simulations and viewing standings.

## Getting Started

### Backend

```bash
cd backend
pip install -r requirements.txt
python app.py
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## License

MIT License. See [LICENSE](LICENSE) for details.
