# System Requirements

- Docker
- Docker Compose

# Install Guide

1. Clone the repository
```bash
git clone git@github.com:howToCodeWell/code-quiz.git
```

2. Change directory to the `api`

```bash
cd api
```

3. Run the containers
```bash
docker-compose up
```

4. Install database migrations
```bash
docker-compose exec api bin/console doctrine:migration:migrate
```

5. Load data fixtures
```bash
docker-compose exec api bin/console doctrine:fixtures:load
```

5. Add the following entry to the `/etc/hosts`

```bash
127.0.0.1 codequiz.local
```
Make a HTTP request to the API

[http://codequiz.local/api/v1](http://codequiz.local/api/v1)