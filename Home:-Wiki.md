# Bem-vindo ao DesafioBackend Wiki!

_Para começarmos é importante citar que este projeto tem como objetivo botar em prática todo o conhecimento obtido até agora e também verificar até onde cada DEV consegue ir com suas próprias pernas._

O projeto em si tem 3 APIS:

***

Cadastro Cliente: POST - api/v1/cliente

**Request**
`{
  "nome": "string",
  "email": "string",
  "multiplicadorBase": 0
}`

**Response**
`{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}`

***

Obter Cotação Dólar: GET - api/v1/cliente/{id}/cotacao

**Response**
`{
  "valorOriginal": 0,
  "valorComTaxa": 0
}`

***

Obter Cotação Dólar Com Valor: PATCH - api/v1/cliente/{id}/cotacao

**Request**
`{
  "valorCotadoEmReais": 0
}`

**Response**
`{
  "cliente": {
    "nome": "string",
    "email": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  },
  "valorCotadoEmReais": 0,
  "valorOriginal": 0,
  "valorComTaxa": 0
}`