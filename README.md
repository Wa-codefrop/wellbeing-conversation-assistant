# Wellbeing Conversation Assistant

A local conversational AI prototype by Wajeeh Hasan. It combines a React dashboard with a FastAPI backend, SQLite conversation history, optional document retrieval, and optional OpenAI responses.

## Implementation

| Component | Current behavior |
| --- | --- |
| Dashboard | React and TypeScript interface for conversations and system status |
| Conversation history | Recent turns stored locally in SQLite |
| Retrieval | Optional Chroma index built from local source files |
| Generation | Optional OpenAI integration with a local fallback |
| Sentiment classifier | Six-class model whose label meanings have not been validated |
| High-risk phrase handling | Deterministic phrase intercept with limited coverage |
| Contact redaction | Email and phone pattern replacement for diagnostics |

Federated learning, differential privacy, authentication, and clinical validation remain future work. The repository name reflects the original research direction. This implementation is a local wellbeing prototype with limited privacy controls.

## Data and model setup

Source datasets and trained model binaries are excluded from Git. A fresh checkout does not include them. Use only source files you have permission to process. The expected files and remaining provenance questions are described in [the dataset notes](docs/dataset.md) and [grounding boundaries](docs/dataset_grounding.md).

Place authorized source files under `datasets/raw/`. The scripts also discover the documented filenames elsewhere under `datasets/`.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python ml/scripts/train_safety_engine.py
python ml/scripts/build_knowledge_base.py
python ml/scripts/evaluate_retrieval.py
```

The first knowledge-index build downloads the MiniLM model. Training and retrieval require the corresponding source files. A matching excerpt may still contain an incorrect or unsuitable answer, and the retrieval threshold has not been calibrated with human relevance judgments.

## Run locally

Copy `.env.example` to a local `.env` if configuration is needed. Setting `OPENAI_API_KEY` enables external processing of messages, recent history, and retrieved excerpts. Leave it unset for the local fallback.

```bash
docker compose up --build
```

| Service | Local address |
| --- | --- |
| Dashboard | http://localhost:5173 |
| API documentation | http://localhost:8000/docs |
| Streamlit chat client | http://localhost:8501 |

Compose starts PostgreSQL as part of the development environment. Conversation sessions currently use SQLite. The example database credentials are for local development.

To run the API separately, use `uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000`. Start the frontend with `cd frontend && npm install && npm run dev`.

## Checks

```bash
make install
make install-frontend
make lint
make test
make frontend-build
make ci
```

GitHub Actions runs backend tests, frontend linting, and a production build. The tests cover consent handling, contact redaction, conversation sessions, generation fallback, and API behavior. See [engineering notes](docs/engineering.md) for the check definitions.

## Limits

This prototype has no clinical validation and must not be used for diagnosis or treatment. The sentiment model is not a validated crisis classifier. Keyword handling can miss high-risk messages.

SQLite history has no application-level authentication or encryption. Keep the service local and use synthetic conversations when demonstrating it. Review dataset permissions and provider processing terms before using personal material. The supplied dataset collection has no verified license or provenance record in this repository.
