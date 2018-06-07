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
GET     https://api.unipago.com.br/clientes
POST    https://api.unipago.com.br/clientes
GET     https://api.unipago.com.br/clientes/$id
PUT     https://api.unipago.com.br/clientes/$id
DELETE  https://api.unipago.com.br/clientes/$id
```
### Rotas disponíveis para Cobranças
```
GET     https://api.unipago.com.br/cobrancas
GET     https://api.unipago.com.br/cobrancas/$id
POST    https://api.unipago.com.br/cobrancas
```
OBS: Para todas requisições é necessário o header Authorization com o access_token <br />
Exemplo: <br />  
Authorization: Bearer SEU_ACCESS_TOKEN

## Ambiente de Sandbox
### Rotas disponíveis para Clientes
```
GET     https://api.unipago.com.br/sandbox/clientes
POST    https://api.unipago.com.br/sandbox/clientes
GET     https://api.unipago.com.br/sandbox/clientes/$id
PUT     https://api.unipago.com.br/sandbox/clientes/$id
DELETE  https://api.unipago.com.br/sandbox/clientes/$id
```
### Rotas disponíveis para Cobranças
```
GET     https://api.unipago.com.br/sandbox/cobrancas
GET     https://api.unipago.com.br/sandbox/cobrancas/$id
POST    https://api.unipago.com.br/sandbox/cobrancas
```
OBS: Para todas requisições é necessário o header Authorization com o access_token <br />
Exemplo: <br />  
Authorization: Bearer SEU_ACCESS_TOKEN

## Autenticação com OAuth2

Utilizamos a tecnologia [OAuth2](https://oauth.net/2/) para autenticação do sistema. 
Para gerar as chaves de autenticação no sistema você deve acessar o [UniPago](https://unipago.com.br/configuracoes-api/listar).
A sua aplicação deve enviar a requisição que deseja com um Access Token no Header Authorization, este token deve ser adquirido antes de qualquer requisição à API do UniPago. Para que sua aplicação possa gerar o token, você deve enviar uma requisição POST para a url https://oauth.unipago.com.br/oauth/access_token com os seguintes parâmetros no Body:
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

<i> /clientes?filter[Campo_desejado] </i> <br /> 
- Busca um cliente com os filtros desejados

<br /><b>Operadores Possíveis</b><br/>
```
- Igualdade(=)
- Diferença([campo_desejado !]= valor)
- Maior([campo_desejado >]= valor)
- Menor([campo_desejado <]= valor)
- Ou([campo_desejado]= valor,valor1)

```     
<br /><b>Filtros possíveis</b><br/>
```     
id: id,
data_criacao: string,
data_modificacao: string,
origem: string,
codigo_externo: int,
usuario: int,
nome: string,
endereco: string,
bairro: string,
cidade: string,
estado: string,
pais: string,
cep: int,
telefone_principal: string,
telefone_secundario: string,
email_contato: string,
email_cobranca: string,
cpf_cnpj: string
            
```
<br /><b>Exemplos</b><br/>
```
-- Filtro simples
/clientes?filter[id]=10

-- Filtro composto
/clientes?filter[id]=10&filter[nome]=Exemplo

-- Filtro com OU (,)
/clientes?filter[id]=10,11

-- Filtro Diferença (!)
/clientes?filter[id !]=10

-- Filtro Maior (>)
/clientes/filter[id >]=10

-- Filtro Menor (>)
/clientes/filter[id <]=10

```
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

<i> /cobrancas?filter[Campo_desejado] </i> <br /> 
- Busca uma cobranca com os filtros desejados

<br /><b>Operadores Possíveis</b><br/>
```
- Igualdade(=)
- Diferença([campo_desejado !]= valor)
- Maior([campo_desejado >]= valor)
- Menor([campo_desejado <]= valor)
- Ou([campo_desejado]= valor,valor1)

```     
<br /><b>Filtros possíveis</b><br/>
```     
id: int,      
configuracao_boleto: int,
codigo_externo: int,
origem: string,
cliente: int,
data_emissao: string,
data_vencimento: string,
data_pagamento: string,
emissao_automatica: int,
situacao: string,
instrucoes: string,
data_lembrete: string,
data_criacao: string,
data_modificacao: string
            
```
<br /><b>Exemplos</b><br/>
```
-- Filtro simples
/cobrancas?filter[id]=10

-- Filtro composto
/cobrancas?filter[id]=10&filter[cliente]=123

-- Filtro com OU (,)
/cobrancas?filter[id]=10,11

-- Filtro Diferença (!)
/cobrancas?filter[id !]=10

-- Filtro Maior (>)
/cobrancas/filter[id >]=10

-- Filtro Menor (>)
/cobrancas/filter[id <]=10

```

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