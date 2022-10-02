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

# Generating the OpenAPI specification
From the `api` folder run the following to create `openapi.yaml` in the `/docs/generated` folder.  This is ignored from the code base
```bash
docker-compose exec api bash -c "bin/console api:openapi:export --yaml" > ../docs/generated/openapi.yaml
```