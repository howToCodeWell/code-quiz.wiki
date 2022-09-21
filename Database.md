# Accessing the database
To access the database run the following from the `api` directory

```bash
docker exec -it api-db-1  mysql -u root -p
```
The development password can be found in `/api/docker-compose.yml`