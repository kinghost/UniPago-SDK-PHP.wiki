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
Para realizar operações relativas a clientes, é necessário instanciar um novo recurso de clientes. Um exemplo pode ser visto abaixo.
```
$recursoCliente = new Resource\Cliente($conexao);
```
Utilizando o recurso criado, podemos realizar as seguintes operações:
Listagem de clientes
```
$clientes = $recursoCliente->listar();
```
Buscar um cliente específico por ID
```
$cliente = $recursoCliente->buscar(1000);
```
Deletar um cliente por ID
```
$resultado = $recursoCliente->deletar(1000);
```
Criar um cliente
Exemplo
```
$dados = [
    'nome' => 'Cliente Teste',
    'endereco' => 'Rua Teste 402, 1212 B3',
    'bairro' => 'Teste',
    'cidade' => 'Porto Alegre',
    'pais' => 'Brasil',
    'cep' => '99999999',
    'telefone_principal' => '51999999999',
    'email_contato' => 'teste@unipago.com.br',
    'email_cobranca' => 'teste@unipago.com.br',
    'cpf_cnpj' => '99999999999',
    'estado' => 'RS' 
];
```
```
$cliente = $recursoCliente->criar($dados);
```
Alterar um cliente
```
$cliente = $recursoCliente->alterar(1000, $dados);
```
## Utilizando recursos da API - Cobranças
Para realizar operações relativas a cobranças, é necessário instanciar um novo recurso de cobranças. Um exemplo pode ser visto abaixo.
```
$recursoCobranca = new Resource\Cobranca($conexao);
```
Utilizando o recurso criado, podemos realizar as seguintes operações:
Listagem de cobranças
```
$cobrancas = $recursoCobranca->listar();
```
Buscar uma cobrança específica
```
$cobranca = $recursoCobranca->buscar($id_cobranca);
```
Criar uma cobrança
Exemplo
```
$dados = [
    'items' => [ 
        '0' => [ 
            'nome' => Teste,
            'valor_unitario' => 123.45,
            'quantidade' => 3
        ],    
    ],        
    'data_vencimento' => '21/11/1986',
    'cliente' => {{cliente_id}}
];
```
```
$cobranca = $recursoCobranca->criar($dados);
```
## Verificação de erros
É possível verificar a existência de erros ocorridos após qualquer operação executada utilizando esta biblioteca. Um exemplo pode ser visto abaixo.
```
$cliente = $recursoCliente->criar($dados);
$recursoCliente->getErros();
```
Caso tenha ocorrido algum erro, o retorno deverá ser um array como o do exemplo abaixo.
```
Array
(
    [0] => stdClass Object
        (
            [status] => 412
            [title] => O campo telefone_principal deve ser informado
            [meta] => stdClass Object
                (
                    [type] => telefone_principal
                )
        )
    [1] => stdClass Object
        (
            [status] => 412
            [title] => O CPF/CNPJ informado é inválido
            [meta] => stdClass Object
                (
                    [type] => cpf_cnpj
                )
        )
)
```
