The API client is a JavaScript package used to make request to the [API](https://github.com/howToCodeWell/code-quiz/wiki/API). The API client contains a Mock API Server that is used for client sided testing.

# System requirements
- Node
- NPM
- Yarn

# Install guide

1. Install the packages
```
yarn install
```

2. Run the mock server
```
yarn start
```

3. Generate the OpenAPI TypeScript module
Make sure you have already generated the openapi spec file. 

[See this guide for details](https://github.com/howToCodeWell/code-quiz/wiki/API#generating-the-openapi-specification)
```
yarn run generate-api 
```

# Testing

```
yarn run lint
```

```
yarn run test
```

# Routes

- [http://localhost:3000/](http://localhost:3000/)
- [http://localhost:3000/api/v1/quiz/](http://localhost:3000/api/v1/quiz/)
- [http://localhost:3000/api/v1/quiz/:id](http://localhost:3000/api/v1/quiz/1)
- [http://localhost:3000/api/v1/question](http://localhost:3000/api/v1/question)
- [http://localhost:3000/api/v1/question/:id](http://localhost:3000/api/v1/question/1)