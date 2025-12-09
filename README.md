# Projeto de Portfolio API - Postman e Newman com Serverest

Projeto Serverest - https://front.serverest.dev/login
[![Badge ServeRest](https://img.shields.io/badge/API-ServeRest-green)](https://github.com/ServeRest/ServeRest/)

## Instalação
- Instalar o nodejs - https://nodejs.org/en/download/
- Instalar Newman - https://learning.postman.com/docs/collections/using-newman-cli/installing-running-newman/
- Newman report html - https://www.npmjs.com/package/newman-reporter-htmlextra


## Importar no Postman
Pré-requisito: conta criada e conectada no Postman

- Criar novo workspace
- Arrastar e soltar collection e "env" para dentro do Postman
- Pronto para executar

## Como executar Newman

Execução sem relatório HTML
```
newman run .\collection\SERVER_REST_CASOS_TESTE.postman_collection.json -e .\collection\ENV_SERVER_REST_CT.postman_environment.json
```

Execução com relatório HTML e log básico
```
newman run .\collection\SERVER_REST_CASOS_TESTE.postman_collection.json -e ".\collection\ENV_SERVER_REST_CT.postman_environment.json" -r "cli,htmlextra"--reporter-htmlextra-export ./results/report.html
```