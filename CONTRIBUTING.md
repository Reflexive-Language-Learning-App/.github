# Contributing

Thanks for helping out! Projects here are in early planning, so the most useful
contributions right now are to the docs and proposals.

## Before you start

- Read the [Documentation index](https://github.com/Reflexive-Language-Learning-App/main-application/blob/main/Documentation/README.md), especially the
  [project axioms](https://github.com/Reflexive-Language-Learning-App/main-application/blob/main/Documentation/Foundational/project_axioms.md).
- Read [AGENTS.md](https://github.com/Reflexive-Language-Learning-App/main-application/blob/main/AGENTS.md). Its rule applies to people too: state the one
  question your change is meant to answer, and check afterwards that it did.
- For anything bigger than a small fix, open an issue first so we can agree on the approach.

## Running the tests (main-application)

```bash
# Backend
cd Source-code/Backend
pip install fastapi "uvicorn[standard]" pydantic pydantic-settings httpx pytest
pytest ../Tests/Backend

# Frontend
cd Source-code/Frontend
npm ci
npm run test:unit
```

## Pull requests

- Use the PR template and link the issue it addresses.
- If AI tools helped, say so in the PR.
- **Never commit secrets.** `.env` files, API keys and database URLs stay out of git.
  Use environment variables, and report any leak via
  [SECURITY.md](https://github.com/Reflexive-Language-Learning-App/.github/blob/main/SECURITY.md).
