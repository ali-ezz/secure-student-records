# Secure Student Records

A Python desktop app (Tkinter and ttkbootstrap) for student records that demonstrates database security models, with SQLite and SQL Server back ends.

Team project. This repository is a fork of [Ahmedbakr78/Data-Security-Secure-Student-Records-Management-System-SRMS-](https://github.com/Ahmedbakr78/Data-Security-Secure-Student-Records-Management-System-SRMS-).

![Admin dashboard of the app on SQLite, showing record counts, the security models and the database connection](docs/images/admin-dashboard.png)

## What it does

The app manages students, instructors, courses, grades and attendance. Users sign in as Admin, Instructor, TA, Student or Guest, and each role has its own dashboard and clearance level.

## Features

- Role-based access control (RBAC) with a permission matrix in `config.py`
- Multilevel security (MLS) with Bell-LaPadula clearance levels
- Inference control that blocks some statistics when too few records match (minimum 3)
- Encryption of some student and grade fields with Fernet (AES-128-CBC with HMAC-SHA256); the SQL Server scripts use an AES-256 symmetric key
- bcrypt password hashing
- Audit log of sign-ins, failed sign-ins and data actions
- SQL Server schema, roles, views and stored procedures
- A small Flask database viewer (`db_viewer.py`)

## How it works

```mermaid
flowchart LR
    GUI[Tkinter dashboards] --> Models[Model layer]
    Models --> Checks[RBAC, MLS, inference control]
    Models --> Enc[Fernet and bcrypt]
    Models --> DB{DATABASE_TYPE}
    GUI -->|some screens query directly| DB
    DB -->|sqlite, default| Lite[(database/srms.db)]
    DB -->|sqlserver| MS[(SQL Server)]
```

The original architecture diagram is in [docs/architecture.pdf](docs/architecture.pdf).

## Setup and run

You need Python with Tk support. Python 3.12 was used here.

```bash
git clone https://github.com/ali-ezz/secure-student-records.git
cd secure-student-records
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python src/gui/main.py
```

With no environment variables set, the app uses the included SQLite database, `database/srms.db`. Running the app writes to that file (last sign-in, audit log).

### Demo accounts

These are DEMO ONLY accounts with fictional data.

| Username | Password | Role |
| --- | --- | --- |
| `admin` | `admin123` | Admin |
| `prof_smith` | `prof123` | Instructor |
| `ta_williams` | `ta123` | TA |
| `student1` | `student123` | Student |
| `guest` | `guest123` | Guest |

### Configuration

[.env.example](.env.example) lists the variables. The app does not load `.env` by itself:

```bash
cp .env.example .env
set -a; . ./.env; set +a
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_TYPE` | `sqlite` (default) or `sqlserver` |
| `SRMS_MASTER_KEY`, `SRMS_ENCRYPTION_SALT` | Fernet key derivation |
| `SQLSERVER_HOST`, `SQLSERVER_PORT`, `SQLSERVER_DATABASE`, `SQLSERVER_USER`, `SQLSERVER_PASSWORD` | SQL Server connection |
| `SRMS_VIEWER_HOST`, `SRMS_VIEWER_PORT` | Flask viewer address (default `127.0.0.1:5000`) |

**Demo secrets.** The default master key, salt and SQL Server password in the code, and the database master key password in `database/sqlserver_schema.sql`, are public DEMO ONLY values. The included database depends on the default key and salt. Do not use any of them for real data. Changing the key or salt makes existing encrypted values unreadable.

### SQL Server (optional)

`python launch.py` or `./run_all.sh` starts a SQL Server 2022 Docker container and the helpers. Run the scripts in `database/` against it before using the app; the launchers open them in DBeaver but do not apply them. `run.py` and `run_with_dbeaver.sh` open the scripts in DBeaver. For `run.py` and `src/gui/main.py`, set `DATABASE_TYPE=sqlserver`.

## What was checked

On macOS with Python 3.12 and the pinned packages, using SQLite:

- The app started, and the sign-in screen and Admin dashboard opened (the picture above; the script signed in through the model layer, not by typing).
- Sign-in worked for `admin` and `student1`, and the encrypted fields of one student record decrypted with the default key.
- `pytest tests` passed (2 basic import and file tests).
- `python verify_project.py` reported all its categories as passed.

Not verified: the SQL Server path, the SQL scripts, the Docker and DBeaver launchers, the Flask viewer, the other dashboards, and whether each security model is enforced on every screen.

## Limitations

- This is a learning project, not a system for real student data.
- Several screens query the database directly, so checks in the model layer do not cover every path.
- The key salt is a single fixed value per deployment, and the defaults are public.
- The Flask viewer has no sign-in and runs raw SQL. Keep it on `127.0.0.1`.
- Some interface text describes SQL Server features even when the app runs on SQLite.
- On macOS the navigation button labels on the dashboard are hard to read.

## Project structure

```text
config.py          security levels and permission matrix
src/gui/           sign-in screen and role dashboards
src/security/      encryption, RBAC, MLS, inference and flow control
src/database/      connections, models and seed data
src/utils/         export and data tools
database/          SQLite demo database and SQL scripts
tests/             basic tests
db_viewer.py       Flask database viewer
docs/              screenshot and architecture diagram
```

## Team

Team project. Contributors in the commit history:

- [Ahmedbakr78](https://github.com/Ahmedbakr78)
- [ali-ezz](https://github.com/ali-ezz)

## License

[GNU AGPL-3.0](LICENSE), the license of the upstream repository.
