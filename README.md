# Flask Product User API

**Educational Flask REST API for user authentication and product CRUD operations.**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-API-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge&logo=python&logoColor=white)](https://www.sqlalchemy.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Local_DB-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Coursework-blue?style=for-the-badge)]()

---

## Overview

Flask Product User API is a small educational backend project that demonstrates a basic Flask API structure with SQLAlchemy models, Marshmallow schemas, JWT-based authentication, and user/product endpoints.

## Features

- Flask application factory-style module structure
- SQLAlchemy database models for users and products
- Marshmallow schemas for serialization
- JWT login endpoint
- User CRUD endpoints
- Product CRUD endpoints
- Local SQLite database configuration

## Project Status

Completed coursework / backend practice project. The repository is kept public as a portfolio reference for basic Flask API, ORM, schema, and JWT usage.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Flask |
| ORM | Flask-SQLAlchemy |
| Serialization | Flask-Marshmallow, marshmallow-sqlalchemy |
| Auth | Flask-JWT-Extended |
| Database | SQLite |

## Local Development

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r umit-backend/requirements.txt
python umit-backend/run.py
```

The API starts with the local SQLite configuration defined in `umit-backend/config.py`.

## Notes

This is an educational prototype. Password storage and JWT settings are intentionally simple and should be hardened before any production use.

## License

MIT License. See [LICENSE](LICENSE).
