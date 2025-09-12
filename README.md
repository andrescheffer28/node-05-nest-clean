[NestJs documentation](https://docs.nestjs.com/)

## Docker Compose

### Iniciar e parar serviços

* **`docker compose up`**: Inicia os contêineres definidos no arquivo `docker-compose.yml`.
* **`docker compose up -d`**: Executa os contêineres em segundo plano (modo "detached"). 
* **`docker compose down`**: Para e remove todos os contêineres, redes e volumes criados pelo `up`.
* **`docker compose stop`**: Para os contêineres, mas não os remove. Eles podem ser reiniciados rapidamente com um `docker compose start`.
* **`docker compose start`**: Inicia os contêineres que foram parados com `docker compose stop`.

---

### Gerenciamento de imagens e logs

* **`docker compose pull`**: Baixa as imagens de todos os serviços definidos no arquivo `docker-compose.yml`, sem iniciar os contêineres. É útil para atualizar as imagens antes de iniciar os serviços.
* **`docker compose build`**: Constrói ou reconstrói as imagens dos serviços que possuem a chave `build` no arquivo `docker-compose.yml`.
* **`docker compose logs`**: Exibe a saída dos logs de todos os serviços.
* **`docker compose logs -f`**: Segue a saída dos logs em tempo real (modo "follow"). É muito útil para depurar aplicações.

---

### Estado e execução de comandos

* **`docker compose ps`**: Lista todos os contêineres geridos pelo Docker Compose, mostrando seus status (se estão rodando, parados etc.).
* **`docker compose exec [nome do serviço] [comando]`**: Executa um comando dentro de um contêiner em execução. Por exemplo, `docker compose exec postgres psql -U postgres` para acessar o terminal do PostgreSQL.

Execute esses comandos no mesmo diretório onde o seu arquivo `docker-compose.yml` está localizado.

## Prisma
* **`npm i prisma -D`**
* **`npm i @prisma/client`**
* **`npx prisma init`**
* **`npx prisma migrate dev`**
* **`npx prisma generate`**
* **`npx prisma studio`**

## Bcryptjs
* **`npm i bcryptjs`**
* **`npm i @types/bcryptjs -D`**

## ZOD
* **`npm i zod`**
* **npm i zod-validation-error** : deixa os erros mais legíveis 
- documentação do nestJS para a validação do ZOD usando PIPE

## VITEST
* **`npm i --save-dev vitest unplugin-swc @swc/core @vitest/coverage-v8 -D`**
* **`npm i vite-tsconfig-paths -D`**
* **`npm i dotenv -D`** : carrega as variáveis ambientes para o vitest

## REQUISIÇÕES HTTP
- documentação nestjs: fundamentals/testing
* **`npm i supertest -D`**
* **`npm i @types/supertest -D`**

## PIPES
- documentação do nestJS para a construção de pipes
- São interceptadores, middlewares
- Interceptam dados de controllers e os validam...

# CONFIG VARIAVEIS DE AMBIENTE
* **`npm i @nestjs/config`**
- documentação nestJS configuration
- documentação Node Target Mapping gitugub microsoft: 
- - Recommended Node TSConfig settings

## AUTHENTICAÇÃO JWT
* **`npm i @nestjs/passport @nestjs/jwt`**
- passport: biblioteca nodejs, automatiza fluxos de autenticação comuns (jwt, api token, basic authentication...)
- documentação nestjs security/ authentication
- documentação nestjs recipes/ passport (auth)

- chave privada: armazenada e utilizada apenas no serviço que cria novas autenticações
- chave pública: pode estar em todos os serviços que validam se o usuário está logado
- - prompt:  Gerar Chaves no Formato PEM
- - Gerar a chave privada RSA no formato PEM
- - `openssl genpkey -algorithm RSA -out private.pem -pkeyopt rsa_keygen_bits:2048`
- - Extrai a chave pública a partir da chave privada
- - `openssl rsa -pubout -in private.pem -out public.pem`
- - Converter para Base64
- - `base64 -w 0 private.pem`
- - `base64 -w 0 public.pem`

### GUARDS
* **`npm i passport-jwt`**
* **`npm i @types/passport-jwt -D`**
- - documentação nestjs recipes/implement-protected-route...