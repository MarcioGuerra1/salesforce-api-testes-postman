# Testes de API REST do Salesforce com Postman

Projeto de testes de API do **Salesforce** feito no **Postman**, cobrindo o ciclo completo de um registro (criar, atualizar, excluir e confirmar a exclusão), além de cenários negativos de erro (campo obrigatório ausente e token inválido).

## Objetivo

Praticar testes de API REST em uma plataforma real, aplicando:

- requisições `GET`, `POST`, `PATCH` e `DELETE` na API REST do Salesforce;
- validação de **status code** e do **corpo da resposta** com scripts em JavaScript (`pm.test`);
- encadeamento de requisições com **variáveis** (o `id` da conta criada é reaproveitado nas requisições seguintes);
- **cenários negativos** (400 e 401), e não só o caminho feliz;
- execução de toda a coleção de uma vez com o **Collection Runner**.

## Ferramentas

- Postman (versão web)
- Salesforce Developer Edition (org de treinamento do Trailhead)
- API REST do Salesforce, versão `v68.0`
- JavaScript (scripts de teste do Postman)

## Estrutura do repositório

```
salesforce-api-testes-postman/
├── README.md
├── Salesforce API Testes.postman_collection.json
├── Salesforce QA.postman_environment.json
└── Evidencias/
```

## Variáveis

| Variável | Onde fica | Descrição |
|---|---|---|
| `base_url` | Ambiente | Endereço da sua org, por exemplo `https://SEU-DOMINIO.my.salesforce.com` |
| `access_token` | Ambiente | Token de acesso da sua org. **Vem vazio** neste repositório |
| `invalid_token` | Ambiente | Token falso (`token_invalido_123`) usado no teste do 401 |
| `account_id` | Coleção | Preenchida automaticamente pelo teste do `POST - Create Account` |

## Como executar

1. No Postman, clique em **Import** e selecione os dois arquivos `.json` do repositório (a coleção e o ambiente).
2. Selecione o ambiente **Salesforce QA** no canto superior direito.
3. Edite o ambiente e preencha:
   - `base_url` com o endereço da sua org Salesforce;
   - `access_token` com um token de acesso válido da sua org (ele expira em poucas horas; se aparecer `401 INVALID_SESSION_ID` em tudo, gere um novo).
4. Abra a coleção **Salesforce API Testes** e clique em **Run**.
5. Mantenha a ordem das requisições, porque o `PATCH`, o `DELETE` e o `GET - Confirm Delete` usam o `account_id` criado pelo `POST - Create Account`.

O token **não é salvo no repositório**. A autenticação da coleção é `Bearer {{access_token}}`, e todas as requisições herdam essa configuração (exceto a do 401, que usa `{{invalid_token}}` de propósito).

## Casos de teste

| # | Requisição | Resultado esperado | O que o teste valida | Evidência |
|---|---|---|---|---|
| 1 | `GET - Query Opportunities (200)` | `200 OK` | status 200 e `records` é uma lista | 00 |
| 2 | `POST - Create Account` | `201 Created` | status 201, `id` é um texto e é guardado em `account_id` | 01 |
| 3 | `POST - Create Account token invalido (401)` | `401 Unauthorized` | status 401 e `errorCode` é `INVALID_SESSION_ID` ou `INVALID_AUTH_HEADER` | 06 |
| 4 | `POST - Create Account sem Name (400)` | `400 Bad Request` | status 400, `errorCode` é `REQUIRED_FIELD_MISSING` e o campo `Name` aparece em `fields` | 05 |
| 5 | `PATCH - Update Account` | `204 No Content` | status 204 (a API não devolve corpo) | 02 |
| 6 | `DELETE - Delete Account` | `204 No Content` | status 204 (a API não devolve corpo) | 03 |
| 7 | `GET - Confirm Delete (404)` | `404 Not Found` | método é GET, status 404 e `errorCode` é `NOT_FOUND` | 04 |

**Resultado da execução no Collection Runner:** 13 testes, 13 aprovados, 0 falhas, 0 erros.

## Evidências

Todos os prints estão na pasta [`Evidencias/`](Evidencias/). Cada requisição tem um print do corpo da resposta e outro dos testes aprovados.

| # | Requisição | Corpo | Testes |
|---|---|---|---|
| 00 | GET - Query Opportunities | [corpo](Evidencias/00-get-query-opportunities-200-corpo.png) | [testes](Evidencias/00-get-query-opportunities-200-testes.png) |
| 01 | POST - Create Account | [corpo](Evidencias/01-post-create-account-201-corpo.png) | [testes](Evidencias/01-post-create-account-201-testes.png) |
| 02 | PATCH - Update Account | [corpo](Evidencias/02-patch-update-account-204-corpo.png) | [testes](Evidencias/02-patch-update-account-204-testes.png) |
| 03 | DELETE - Delete Account | [corpo](Evidencias/03-delete-account-204-corpo.png) | [testes](Evidencias/03-delete-account-204-testes.png) |
| 04 | GET - Confirm Delete | [corpo](Evidencias/04-get-confirm-delete-404-corpo.png) | [testes](Evidencias/04-get-confirm-delete-404-testes.png) |
| 05 | POST sem Name (400) | [corpo](Evidencias/05-post-sem-name-400-corpo.png) | [testes](Evidencias/05-post-sem-name-400-testes.png) |
| 06 | POST token inválido (401) | [corpo](Evidencias/06-post-token-invalido-401-corpo.png) | [testes](Evidencias/06-post-token-invalido-401-testes.png) |
| 07 | Collection Runner (13/13) | [parte 1](Evidencias/07-runner-resumo-1.png) | [parte 2](Evidencias/07-runner-resumo-2.png) |

![Resultado do Collection Runner, parte 1](Evidencias/07-runner-resumo-1.png)
![Resultado do Collection Runner, parte 2](Evidencias/07-runner-resumo-2.png)

## Aprendizados e observações

- **Status 204 não tem corpo.** `PATCH` e `DELETE` retornam `204 No Content`, então a validação é feita só pelo status.
- **Erro de autenticação do Salesforce.** Com um token inválido, a API pode responder `INVALID_SESSION_ID` (token com formato de sessão que expirou ou não existe) ou `INVALID_AUTH_HEADER` (cabeçalho de autorização fora do formato esperado). Por isso o teste do 401 aceita os dois códigos, em vez de depender de um só.
- **Token falso em variável.** O Postman detecta textos parecidos com tokens e tenta convertê-los em variáveis de segredo, que depois ficam sem valor no Runner e não são exportadas. Para manter o teste do 401 estável, o token falso fica na variável de ambiente `invalid_token`.
- **Token expira.** O `access_token` dura poucas horas. Quando todas as requisições começarem a retornar 401, é o token que expirou.
- **Variável não resolvida é enviada como texto.** Se `{{access_token}}` não existir no ambiente selecionado, o Postman manda `Bearer {{access_token}}` literalmente, e a API responde 401.
- **Teste negativo precisa continuar negativo.** O corpo do `POST sem Name (400)` não tem `Name` de propósito, e o `GET - Confirm Delete` roda depois do `DELETE` para provar que o registro não existe mais.

## Segurança

Nenhum token ou credencial é versionado neste repositório. O arquivo de ambiente tem `access_token` vazio e `base_url` com um endereço de exemplo.

## Autor

**Marcio Guerra**: estudante de QA e testes de software
LinkedIn: [linkedin.com/in/marcio-guerra](https://www.linkedin.com/in/marcio-guerra)
