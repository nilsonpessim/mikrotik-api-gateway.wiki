##### Autenticação:
A autenticação na API REST é realizada via [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication). Forneça seu nome de usuário e senha, disponível no painel do Usuário API REST.

##### Formato JSON:
O servidor segue amplamente o padrão ECMA-404, com as seguintes notas:
* Nas respostas JSON, todos os valores dos objetos são codificados como strings, mesmo que os dados subjacentes sejam um número ou um booleano.

* O servidor também aceita números em formato octal (começa com 0) e formato hexadecimal (começa com 0x). Se os números forem enviados em formato de string, eles serão considerados em formato decimal.

* Números com expoentes não são suportados.

##### Métodos HTTP

Abaixo está uma tabela resumindo os métodos HTTP suportados

| HTTP | CRUD | ROS | Description |
| --- | --- | --- | --- |
| GET | Read | print | Para obter os registros. | 
| PATCH	 | Update/Modify | set | Para atualizar um único registro. | 
| PUT	 | Create | add | Para criar um novo registro. | 
| DELETE	 | Delete | remove | Para excluir um único registro. | 
| POST	 |  |  | Método universal para obter acesso a todos os comandos do console. | 

**GET**

Este método permite obter a lista de todos os registros ou um único registro do menu especificado codificado na URL.
Por exemplo, obtenha todos os endereços IP (equivalente ao comando **ip/address/print** da CLI):

 
```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*1",
			"actual-interface": "ether1",
			"address": "172.23.16.2/24",
			"disabled": "false",
			"dynamic": "false",
			"interface": "ether1",
			"invalid": "false",
			"network": "172.23.16.0"
		},
		{
			".id": "*2",
			"actual-interface": "ether1",
			"address": "192.168.0.1/24",
			"disabled": "false",
			"dynamic": "false",
			"interface": "ether1",
			"invalid": "false",
			"network": "192.168.0.0"
		}
	]
}
```

* Para retornar um único registro, anexe o ID no final do URL:

```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address/*1
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*1",
			"actual-interface": "ether1",
			"address": "172.23.16.2/24",
			"disabled": "false",
			"dynamic": "false",
			"interface": "ether1",
			"invalid": "false",
			"network": "172.23.16.0"
		}
	]
}
```

* Se a tabela contiver parâmetros nomeados, então o nome instread do ID poderá ser usado, por exemplo, obtenha ether1:

```
https://api.techlabs.net.br/rest/mikrotik/1/interface/ether1
```

```
{
	"success": "true",
	"result": {
		".id": "*1",
		"actual-mtu": "1500",
		"default-name": "ether1",
		"disabled": "false",
		"fp-rx-byte": "0",
		"fp-rx-packet": "0",
		"fp-tx-byte": "0",
		"fp-tx-packet": "0",
		"last-link-up-time": "2023-09-13 12:10:37",
		"link-downs": "0",
		"mac-address": "1A:F4:8C:7E:96:F0",
		"mtu": "1500",
		"name": "ether1",
		"running": "true",
		"rx-byte": "16985836",
		"rx-drop": "0",
		"rx-error": "0",
		"rx-packet": "165602",
		"tx-byte": "17383430",
		"tx-drop": "0",
		"tx-error": "0",
		"tx-packet": "54089",
		"tx-queue-drop": "8",
		"type": "ether"
	}
}
```

* Também é possível filtrar a saída, por exemplo, retornar apenas endereços que pertençam à rede 192.168.0.0:

```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address?network=192.168.0.0&dynamic=false
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*2",
			"actual-interface": "ether1",
			"address": "192.168.0.1/24",
			"disabled": "false",
			"dynamic": "false",
			"interface": "ether1",
			"invalid": "false",
			"network": "192.168.0.0"
		}
	]
}
```

* Se quiser retornar apenas propriedades específicas, você pode usar '.proplist ' , seguido por '=' e uma lista de propriedades separadas por vírgula. Por exemplo, para mostrar apenas o endereço e se estiver desativado:

```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address?.proplist=address,disabled
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*1",
			"address": "172.23.16.2/24",
			"disabled": "false"
		},
		{
			".id": "*2",
			"address": "192.168.0.1/24",
			"disabled": "false"
		}
	]
}
```

**PATCH**

Este método é usado para atualizar um único registro. Defina  o corpo da chamada PATCH como um objeto JSON que contém campos e valores das propriedades a serem atualizadas. Por exemplo, adicione um comentário:

```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address/*2
data: {"comment": "api_mikrotik"}
```

```
{
	"success": "true",
	"result": {
		".id": "*2",
		"actual-interface": "ether1",
		"address": "192.168.0.1/24",
		"comment": "api_mikrotik",
		"disabled": "false",
		"dynamic": "false",
		"interface": "ether1",
		"invalid": "false",
		"network": "192.168.0.0"
	}
}
```

Caso a atualização seja bem-sucedida, o servidor retorna o objeto atualizado com todos os seus parâmetros.


**PUT**

Um método é usado para criar novos registros no menu codificado na URL. O corpo deve ser definido como um objeto JSON contendo parâmetros aplicados ao registro recém-criado.

* Por exemplo, adicione um endereço IP a uma interface:



```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address
data: {"address": "192.168.111.111/24", "interface": "ether1"}
```

```
{
	"success": "true",
	"result": {
		".id": "*3",
		"actual-interface": "ether1",
		"address": "192.168.111.111/24",
		"disabled": "false",
		"dynamic": "false",
		"interface": "ether1",
		"invalid": "false",
		"network": "192.168.111.0"
	}
}
```

Em caso de sucesso, o servidor retorna o objeto criado com todos os seus parâmetros.

Apenas um recurso pode ser criado em uma única solicitação.

**DELETE**

Este método é usado para excluir o registro com um ID especificado do menu codificado na URL.
```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address/*3
```

```
{
	"success": "true",
	"result": "deleted"
}
```

Se a exclusão for bem-sucedida, o servidor responderá com deleted.

**POST**

Todos os recursos da API estão disponíveis através do método POST. 
A palavra de comando é codificada no cabeçalho e os parâmetros opcionais são passados ​​no objeto JSON com os campos e valores correspondentes. 
Por exemplo, para alterar o identity do router, envie:

```
https://api.techlabs.net.br/rest/mikrotik/1/system/identity/set
data: {"name":"RouterOS"}
```

```
{
	"success": "true",
	"result": []
}
```

A resposta REST é estruturada de forma semelhante à resposta da API:

* Se a resposta contiver '!re' a resposta JSON conterá uma lista de objetos.
* Se a frase '!done' contiver dados, a resposta JSON conterá um objeto com os dados.
* Se não houver registros ou dados na frase '!done' , a resposta conterá uma lista vazia.

Existem duas teclas especiais: .proplist e .query, que são usadas com a palavra de comando. Leia mais sobre respostas de APIs, listas de props e consultas na [Documentação Oficial da MikroTik](https://help.mikrotik.com/docs/display/ROS/REST+API). .


*Proplist:*

* O '.proplist' é a chave para criar .proplist. Os valores podem ser uma única string com valores separados por vírgula:

```
httpS://api.techlabs.net.br/rest/mikrotik/1/interface/print
data: {".proplist":"name,type"}
```

```
{
	"success": "true",
	"result": [
		{
		        "name": "ether1",
			"type": "ether"
		}
	]
}
```

* ou uma string:

```
https://api.techlabs.net.br/rest/mikrotik/1/interface/print
data: {".proplist":["name","type"]}
```

```
{
	"success": "true",
	"result": [
		{
			"name": "ether1",
			"type": "ether"
		}
	]
}
```

* Por exemplo, retorne o endereço e as propriedades da interface da lista IP/endereço:

```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address/print
data: {"_proplist": ["address","interface"]}
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*1",
			"actual-interface": "ether1",
			"address": "172.23.16.2/24",
			"disabled": "false",
			"dynamic": "false",
			"interface": "ether1",
			"invalid": "false",
			"network": "172.23.16.0"
		},
		{
			".id": "*2",
			"actual-interface": "ether1",
			"address": "192.168.0.1/24",
			"comment": "api_mikrotik",
			"disabled": "false",
			"dynamic": "false",
			"interface": "ether1",
			"invalid": "false",
			"network": "192.168.0.0"
		}
	]
}
```

*Query:*

* A .query é a chave usada para criar uma pilha de consultas. O valor é uma lista de palavras de consulta. Por exemplo, esta solicitação POST:

```
https://api.techlabs.net.br/rest/mikrotik/1/interface/print
data: {".query":["type=ether","type=vlan","#|!"]}
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*2",
			"actual-mtu": "1500",
			"disabled": "false",
			"fp-rx-byte": "0",
			"fp-rx-packet": "0",
			"fp-tx-byte": "0",
			"fp-tx-packet": "0",
			"last-link-up-time": "2023-09-14 17:30:00",
			"link-downs": "0",
			"mac-address": "1A:F4:8C:7E:96:F0",
			"mtu": "1500",
			"name": "teste",
			"running": "true",
			"rx-byte": "0",
			"rx-drop": "0",
			"rx-error": "0",
			"rx-packet": "0",
			"tx-byte": "3666",
			"tx-drop": "0",
			"tx-error": "0",
			"tx-packet": "26",
			"tx-queue-drop": "0",
			"type": "vlan"
		}
	]
}
```

* Por exemplo, vamos combinar 'query' e 'proplist', para retornar as propriedades ' .id ', 'address' e 'interface' para todos os registros dinâmicos e registros com a rede 192.168.0.0:

```
https://api.techlabs.net.br/rest/mikrotik/1/ip/address/print
data: {".proplist": [".id","address","interface"], ".query": ["network=192.168.0.0","dynamic=true","#|"]}
```

```
{
	"success": "true",
	"result": [
		{
			".id": "*2",
			"address": "192.168.0.1/24",
			"interface": "ether1"
		}
	]
}
```

*Tempo esgotado:*

Se o comando for executado indefinidamente, o tempo limite será atingido e a conexão será encerrada com um erro. O intervalo de tempo limite atual é de 60 segundos. Para evitar erros de tempo limite, adicione um parâmetro que limite suficientemente o tempo de execução do comando.

* Por exemplo, vamos ver o que obtemos quando o comando ping excede o tempo limite e como evitar isso adicionando um parâmetro de contagem:

```
https://api.techlabs.net.br/rest/mikrotik/1/ping
data: {"address":"10.155.101.1"}
```

```
Error: Timeout was reached
```

```
https://api.techlabs.net.br/rest/mikrotik/1/ping
data: {"address":"172.23.16.1","count":"4"}
```

```
{
	"success": "true",
	"result": [
		{
			"avg-rtt": "804us",
			"host": "172.23.16.1",
			"max-rtt": "804us",
			"min-rtt": "804us",
			"packet-loss": "0",
			"received": "1",
			"sent": "1",
			"seq": "0",
			"size": "56",
			"time": "804us",
			"ttl": "64"
		},
		{
			"avg-rtt": "740us",
			"host": "172.23.16.1",
			"max-rtt": "804us",
			"min-rtt": "676us",
			"packet-loss": "0",
			"received": "2",
			"sent": "2",
			"seq": "1",
			"size": "56",
			"time": "676us",
			"ttl": "64"
		},
		{
			"avg-rtt": "683us",
			"host": "172.23.16.1",
			"max-rtt": "804us",
			"min-rtt": "570us",
			"packet-loss": "0",
			"received": "3",
			"sent": "3",
			"seq": "2",
			"size": "56",
			"time": "570us",
			"ttl": "64"
		},
		{
			"avg-rtt": "668us",
			"host": "172.23.16.1",
			"max-rtt": "804us",
			"min-rtt": "570us",
			"packet-loss": "0",
			"received": "4",
			"sent": "4",
			"seq": "3",
			"size": "56",
			"time": "622us",
			"ttl": "64"
		}
	]
}
```

##### Erros

O sucesso ou falha das chamadas de API é indicado no código de status HTTP. Em caso de falha o corpo da resposta contém um objeto JSON com o código do erro, uma descrição do erro e detalhes opcionais do erro

* Comando Inválido:
```
{
	"success": "true",
	"result": {
		"error": "no such command"
	}
}
```

* Falha na autenticação:
```
{
	"error": "user or password invalid"
}
```

* Network de autenticação é inválida:
```
{
	"error": "Unable to login via your IP address: 192.168.2.2"
}
```

* Sem permissão para acessar o router:
```
{
	"error": "you do not have permission to access router id 1"
}
```

* Router não existe:
```
{
	"error": "router '5' not exist"
}
```

---

Para mais informações, acesse a [Documentação Oficial da MikroTik](https://help.mikrotik.com/docs/display/ROS/REST+API).