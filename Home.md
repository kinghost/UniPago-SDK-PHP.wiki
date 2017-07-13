Biblioteca para consumo da API do UniPago
=====
Esta biblioteca foi desenvolvida para facilitar a utilização da API do Unipago, oferencendo todos os recursos disponíveis de forma prática e simplificada.
Para a correta utilização deste SDK, é necessária a utilização da Linguagem PHP com versão igual ou superior a 5.5.0.
Documentação das entradas e saidas

## Instalação

Você pode utilizar o <b>Composer</b> ou simplesmente <b>Efetuar o Download</b>

## Composer

Orientamos a instalação pelo [composer](https://getcomposer.org/). Siga as  instruções de instalação se você ainda não tiver o composer instalado.
Uma vez instalado o composer, execute o seguinte comando na raíz do seu projeto para instalar o pacote:

```sh
    composer require unipago/api-sdk-php
```

Finalmente, tenha certeza de incluir o autoloader:

```php
    require_once '/path/to/your-project/vendor/autoload.php';
```

## Ambiente de Produção
### Rotas disponíveis para Clientes
```
GET     http://api.unipago.com.br/clientes
POST    http://api.unipago.com.br/clientes
GET     http://api.unipago.com.br/clientes/$id
PUT     http://api.unipago.com.br/clientes/$id
DELETE  http://api.unipago.com.br/clientes/$id
```
### Rotas disponíveis para Cobranças
```
GET     http://api.unipago.com.br/cobrancas
GET     http://api.unipago.com.br/cobrancas/$id
POST    http://api.unipago.com.br/cobrancas
```
OBS: Para todas requisições é necessário o header Authorization com o access_token <br />
Exemplo: <br />  
Authorization: Bearer SEU_ACCESS_TOKEN

## Ambiente de Sandbox
### Rotas disponíveis para Clientes
```
GET     http://api.unipago.com.br/sandbox/clientes
POST    http://api.unipago.com.br/sandbox/clientes
GET     http://api.unipago.com.br/sandbox/clientes/$id
PUT     http://api.unipago.com.br/sandbox/clientes/$id
DELETE  http://api.unipago.com.br/sandbox/clientes/$id
```
### Rotas disponíveis para Cobranças
```
GET     http://api.unipago.com.br/sandbox/cobrancas
GET     http://api.unipago.com.br/sandbox/cobrancas/$id
POST    http://api.unipago.com.br/sandbox/cobrancas
```
OBS: Para todas requisições é necessário o header Authorization com o access_token <br />
Exemplo: <br />  
Authorization: Bearer SEU_ACCESS_TOKEN

## Autenticação com OAuth2

Utilizamos a tecnologia [OAuth2](https://oauth.net/2/) para autenticação do sistema. 
Para gerar as chaves de autenticação no sistema você deve acessar o [UniPago](https://unipago.com.br/configuracoes-api/listar).
A sua aplicação deve enviar a requisição que deseja com um Access Token no Header Authorization, este token deve ser adquirido antes de qualquer requisição à API do UniPago. Para que sua aplicação possa gerar o token, você deve enviar uma requisição POST para a url http://oauth.unipago.com.br/oauth/access_token com os seguintes parâmetros no Body:
```
client_id: SEU_CLIENT_ID
client_secret: SEU_CLIENT_SECRET
scope: (Pode ser 'sandbox' ou 'production')
grant_type: client_credentials
```
Obs: O access_token tem duração de 1 hora para expiração, após este período a sua aplicação deve renová-lo.

## Utilizando recursos da API - Clientes
### GET
<i>/clientes?page=1 </i> <br />
- Busca todos os clientes ativos, com páginação.  <br />

<i> /clientes/{ID} </i> <br /> 
- Busca um cliente com o ID desejado
### POST
<i>/clientes</i><br/>
<br /><b>Campos necessários</b><br/>
```
nome: string
endereco: string
bairro: string
cidade: string
pais: string
cep: int
telefone_principal: int
email_contato: string
email_cobranca: string
cpf_cnpj: string
estado: string 
```
<br /><b>Exemplo: </b><br />
```
nome: 'Cliente Teste'
endereco:'Rua Teste 402, 1212 B3'
bairro: 'Teste'
cidade: 'Porto Alegre'
pais: 'Brasil'
cep: '99999999'
telefone_principal: '51999999999'
email_contato: 'teste@unipago.com.br'
email_cobranca: 'teste@unipago.com.br'
cpf_cnpj: '99999999999'
estado: 'RS' 
```
### PUT
<i>/clientes/{ID}</i><br/>
<br /><b>Campos possíveis</b><br/>
```
nome: string
endereco: string
bairro: string
cidade: string
pais: string
cep: int
telefone_principal: int
email_contato: string
email_cobranca: string
cpf_cnpj: string
estado: string 
```
### DELETE 
<i>/clientes/{ID}</i><br/>
- Deleta um cliente pelo ID

## Utilizando recursos da API - Cobranças
### GET
<i>/cobrancas?page=1 </i> <br />
- Busca todos os clientes ativos, com páginação.  <br />

<i> /cobrancas/{ID} </i> <br /> 
- Busca um cliente com o ID desejado
### POST
<i>/cobrancas</i><br/>
<br /><b>Campos necessários</b><br/>
```
items: array
data_vencimento: string
cliente:int
```
<br/><b>Exemplo:</b><br />
```
items[0][nome]:Teste
items[0][valor_unitario]:123.45
items[0][quantidade]:3
data_vencimento:21/11/1986
cliente:1
```