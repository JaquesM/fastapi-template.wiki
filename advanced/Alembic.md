# Alembic: Database Migrations

<br />

Alembic is a lightweight tool for database migrations in SQLAlchemy. It helps manage schema changes by providing a structured way to create, update, or revert tables and other schema elements. This page explains how to effectively use Alembic in your FastAPI project.

---

<br /><br />

## Contents

**1.** [**Introduction**](#1-introduction)

**2.** [**Configuration**](#2-configuration)

**3.** [**Commands**](#3-commands)
* 3.1 [View Migration History](#31-view-migration-history)
* 3.2 [Run Migration (revision)](#32-run-migration-revision)
* 3.3 [Rollback Migration](#33-rollback-migration)
* 3.4 [Delete Old Migrations](#34-delete-old-migrations)

**4.** [**Best Practices**](#4-best-practices)

**5.** [**Command Table**](#5-command-table)

**6.** [**Troubleshooting**](#6-troubleshooting)
* 6.1 [Missing Revision](#61-missing-revision)
* 6.2 [Issues with Autogenerate](#62-issues-with-autogenerate)

<br /><br />

## 1. **Introduction**

Alembic is designed to work with SQLAlchemy and supports versioned migrations. It generates migration scripts that allow you to synchronize the database schema with your application models.

Key features:
- Database versioning.
- Automated generation of migration scripts.
- Schema upgrades and downgrades.

<br /><br />

## 2. **Configuration**

Edit the `alembic.ini` file to configure the database connection string. Locate the line:

```ini
sqlalchemy.url = driver://user:password@host/dbname
```

<br />

Replace it with your database URL:

```ini
sqlalchemy.url = postgresql+asyncpg://user:password@localhost/yourdatabase
```

<br /><br />

## 3. **Commands**

### 3.1 View Migration History

```bash
alembic history
```

Migrations can be found in `./alembic/versions/`.

<br />

### 3.2 Run Migration (revision)

Use the `revision` command to create a new migration script:

```bash
alembic revision --autogenerate -m "migration name"
```

This command:
- Analyzes your models for changes.
- Generates a migration script in the `versions` directory.

<br />

Then execute the `upgrade` command to apply the migrations:

```bash
alembic upgrade head
```

The term `head` refers to the latest migration. You can also apply a specific revision using its ID.

<br />

You can generate SQL migration code by adding `--sql` at the end of the command, then run the generated SQL code directly on the database.

<br />

### 3.3 Rollback Migration

To revert a previous migration, use the `downgrade` command:

```bash
alembic downgrade {revision}
```

This command rolls back the database by one migration step. Replace `{revision}` with the ID of a specific revision if needed.

<br />

### 3.4 Delete Old Migrations

**VERY CAREFUL!**
This action is irreversible. Before proceeding, be sure you won’t need to roll back a migration. Keep in mind that a mistaken action can compromise your database schema.
<br />

Push your commits to GitHub before continuing.
<br />

Ensure the database is up to date:

```bash
$ alembic revision --autogenerate -m "migration name"
$ alembic upgrade head
```
<br />

Mark the latest migration as head:

```bash
$ alembic stamp head
```

<br />

Check the ID of the latest migration and delete the other migrations in `./alembic/versions/`. Open the migration file and change `down_revision = None`:

<br />

```py
# revision identifiers, used by Alembic.
revision = "your_revision_id"
down_revision = "your_previous_revision_id" # <- Set this to None
branch_labels = None
depends_on = None
```

<br />

Create a new migration:
```bash
$ alembic revision --autogenerate -m "new migration name"
$ alembic upgrade head
```

<br /><br />

## 4. **Best Practices**

- **Use Explicit Models:** Make sure your SQLAlchemy models are updated before generating migration scripts.
- **Review Scripts:** Always review automatically generated migration scripts in the `versions` directory for accuracy.
- **Test Changes:** Apply migrations in a testing environment before deploying to production.

<br /><br />

## 5. **Command Table**

| Command                                          | Description                                 |
|--------------------------------------------------|---------------------------------------------|
| `alembic init alembic`                           | Initializes Alembic in the project.         |
| `alembic revision --autogenerate -m "message"`   | Creates a new migration script.             |
| `alembic upgrade head`                           | Applies all pending migrations.             |
| `alembic downgrade <revision>`                   | Reverts to a specific migration.            |
| `alembic history`                                | Displays migration history.                 |
| `alembic current`                                | Shows the current migration version.        |

<br /><br />

## 6. **Troubleshooting**

### 6.1 Missing Revision

If Alembic references a missing revision, ensure that the `versions` directory is complete and matches the expected migration history. Generate a new migration script if necessary.

<br />

### 6.2 Issues with Autogenerate

If the `--autogenerate` flag does not detect changes, verify:
1. Your models are correctly updated.
2. The metadata is properly associated with Alembic.

<br />

---

### **References**

- [Alembic Documentation](https://alembic.sqlalchemy.org/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)

<br /><br />
