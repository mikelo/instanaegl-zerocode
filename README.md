# PostgreSQL Docker Setup

This setup provides a PostgreSQL database with pre-initialized data.

## Files

- `docker-compose.yaml` - Docker Compose configuration
- `init.sql` - Database initialization script

## Usage

### Start the database

```bash
docker-compose up -d
```

### Verify the setup

Connect to the database and run the test query:

```bash
docker-compose exec postgres psql -U postgres -d testdb -c "SELECT mycol_a FROM mytabella"
```

Expected output:
```
    mycol_a     
----------------
 valore_di_test
(1 row)
```

### Stop the database

```bash
docker-compose down
```

### Stop and remove all data

```bash
docker-compose down -v
```

## Database Details

- **Host**: localhost
- **Port**: 5432
- **Database**: testdb
- **User**: postgres
- **Password**: postgres
- **Table**: mytabella
- **Column**: mycol_a
- **Test Value**: valore_di_test

## Connection String

```
postgresql://postgres:postgres@localhost:5432/testdb