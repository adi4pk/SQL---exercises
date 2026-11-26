# SQL---exercises

MySQL 8.4 în Docker, cu 6 baze de date (5 pentru exerciții, plus `examples_db` pentru exemple), descrise în `pdf/`.

| Modul | Bază | Fișierul tău |
|---|---|---|
| 1. SQL Basics | `library_db` | `rezolvari/01-sql-basics.sql` |
| 2. Reporting cu SQL | `sales_db` | `rezolvari/02-reporting.sql` |
| 3. Interogări pe mai multe tabele | `university_db` | `rezolvari/03-querying.sql` |
| 4. Modificarea datelor | `cinema_db` | `rezolvari/04-modifying.sql` |
| 5. Obiecte de schemă | `hr_db` | `rezolvari/05-schema-objects.sql` |

`db/` și `conf/` conțin schemele, datele și setările clientului; nu le editezi.

În `pdf/` fiecare modul are trei fișe: `NN-…-TEORIE.pdf`, `NN-…-EXERCITII.pdf` și `NN-…-EXEMPLE.pdf`. Exemplele rulează în baza `examples_db` (încărcată la pornire): `USE examples_db;`.

## Pornire

```
docker compose up -d --wait
```

## Conectare

```
docker compose exec mysql mysql -uroot -proot -t
```

Din alt client (IntelliJ, DBeaver): `127.0.0.1`, port `3310`, user `root`, parola `root`.

## Rulezi un fișier

În Git Bash (în PowerShell `<` nu merge):

```
docker compose exec -T mysql mysql -uroot -proot -t --force < rezolvari/01-sql-basics.sql
```

La modulele 4 și 5 exercițiile modifică datele: fișierul îl rulezi o singură dată, după reset.

## Reset

```
docker compose down -v && docker compose up -d --wait
```

Șterge volumul și recreează toate cele 6 baze din `db/`.
