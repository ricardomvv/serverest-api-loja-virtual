# serverest-api-loja-virtual

Projeto de automação de testes de API da [ServeRest](https://serverest.dev), uma API REST de loja virtual. A coleção foi criada no Postman com scripts em JavaScript para validar respostas, contratos e fluxos de usuários.

## Objetivos

- Automatizar verificações funcionais da API de usuários e autenticação.
- Validar status HTTP, estrutura de resposta e regras básicas de consistência.
- Reutilizar dados entre requisições por meio de variáveis de ambiente.
- Gerar dados de usuário para apoiar os cenários.

## Tecnologias

ecnologias

| Tecnologia | Versão | Uso |
|---|---:|---|
| [Node.js](https://nodejs.org/) | `24.18.0` | Runtime JavaScript local e suporte à execução do Newman. |
| [Postman](https://www.postman.com/) | `12.41.1` | Criação e execução manual da coleção e do ambiente. |
| JavaScript (Postman Sandbox) | Sem versão ECMAScript explicitamente informada | Scripts pré e pós-requisição. O Postman documenta o Sandbox como um runtime baseado em Node.js; a documentação consultada não especifica uma versão ECMAScript própria para o Postman `12.41.1`. |
| [Newman](https://www.npmjs.com/package/newman) | `6.2.3` | Execução da coleção pela linha de comando. |
| [Ajv](https://ajv.js.org/) | Versão não fixada na coleção | Validação de contratos JSON. A coleção importa `ajv` pelo Sandbox, mas não declara versão do pacote. |
| Chai (`pm.expect`) | Integrado ao Postman; versão não declarada | Asserções de testes, como igualdade, tipo e presença de propriedades. |
| ServeRest | API pública (`https://serverest.dev`) | API alvo dos cenários de usuário e login. |
| RandomUser | API pública (`https://randomuser.me/api/`) | Geração de nome e senha para massa de teste.

## Estrutura

```text
.
├── Loja Virtual.postman_collection.json
├── Testes.postman_environment.json
└── newman/
    └── relatórios HTML de execuções
```

## Cenários cobertos

### Usuários e autenticação

| Operação | Método e rota | Principais verificações |
|---|---|---|
| Listar usuários | `GET /usuarios` | Status `200`, contrato da resposta, quantidade compatível com a lista, IDs únicos e campos de identificação preenchidos. |
| Cadastrar usuário | `POST /usuarios` | Status `201`, contrato com mensagem e ID, mensagem de sucesso e armazenamento do ID para requisições seguintes. |
| Buscar usuário | `GET /usuarios/{id}` | Status `200` e presença de nome, validação de contrato,e-mail e ID. |
| Login | `POST /login` | Status `200` para as credenciais do usuário criado, validação do token JWT. |
| Editar usuário | `PUT /usuarios/{id}` | Status `200` e mensagem de alteração bem-sucedida. |
| Excluir usuário | `DELETE /usuarios/{id}` | Status `200` e mensagem de exclusão bem-sucedida. |

### Geração de massa

A requisição `GET https://randomuser.me/api/` captura nome e senha para uso no cadastro. O e-mail de cadastro é montado com um valor baseado no horário atual, reduzindo colisões entre execuções. O ambiente também define o perfil inicial como não administrador.

## Pré-requisitos

- Postman instalado para execução pela interface; ou Node.js e npm para uso do Newman.
- Acesso à internet para alcançar a ServeRest e o serviço RandomUser.
- Um ambiente Postman selecionado com a variável `baseURL` configurada. O ambiente fornecido aponta para `https://serverest.dev`.

## Executar no Postman

1. Importe `Loja Virtual.postman_collection.json` e `Testes.postman_environment.json`.
2. Selecione o ambiente **Testes** e confirme a URL base da API.
3. Execute a pasta **Usuários** na ordem apresentada para criar, consultar, autenticar, editar e excluir o usuário.
4. A pasta **Geração de Massas** permite consultar o serviço de dados externo separadamente.

O cadastro atualiza as variáveis `usuario_id`, `nomeUsuario`, `senhaUsuario`, `emailUsuario` e `administrador` conforme os scripts da coleção.

## Executar com Newman

Instale o Newman globalmente:

```bash
npm install --global newman
```

Na pasta que contém os arquivos exportados, execute:

```bash
newman run "Loja Virtual.postman_collection.json" \
  --environment "Testes.postman_environment.json"
```

No PowerShell, use crase para continuar o comando em várias linhas, ou execute em uma linha:

```powershell
newman run "Loja Virtual.postman_collection.json" --environment "Testes.postman_environment.json"
```

## Observações de qualidade

- O serviço RandomUser é uma dependência externa: indisponibilidade ou mudança no serviço pode impedir a preparação da massa. Para execuções reproduzíveis, considere permitir massa fixa/local como alternativa.
- As variáveis do ambiente exportado contêm valores de exemplo. O fluxo de cadastro atualiza os dados dinâmicos; evite tratar valores exportados como credenciais permanentes.
- A coleção valida cenários positivos. Para ampliar a cobertura, podem ser adicionados casos negativos, como e-mail duplicado, campos obrigatórios ausentes, credenciais inválidas, ID inexistente e tentativas de acesso sem autorização.
- Novas versões serão disponibilizados para aplicação de melhorias. 

## Artefatos

Relatórios HTML de execuções do Newman estão na pasta `newman/`.
