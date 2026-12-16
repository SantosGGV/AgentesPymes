# Reglas del proyecto
- Plataforma abierta de agentes de IA para el papeleo de pymes. Aprobación humana siempre: ningún agente envía, exporta ni confirma nada por su cuenta.
- Stack: Python 3.12, FastAPI, PostgreSQL, SQLAlchemy 2 + Alembic, Docker Compose, pytest, ruff. Sin frameworks de agentes pesados.
- Solo datos sintéticos o públicos. Nada sanitario ni de PharmaSignal. Sin secretos (.env fuera del repo).
- Coste cero: Ollama local para la IA.
- Cada cambio con pruebas. Commits pequeños. Documentación en español.
- Antes de escribir código, propón un plan corto y espera mi ok.
