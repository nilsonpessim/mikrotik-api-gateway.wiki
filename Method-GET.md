## Os comandos utilizados, foram usados com o POSTMAN

---

### Home da API
* Retorna as informaçoes da API

/rest

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/e4c037b2-1beb-491d-b9ae-de6aab23e4fe)

---

### Listar todos os MikroTik
* Retorna todos os roteadores cadastrados no sistema, no qual o usuário possui permissões.

/rest/mikrotik

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/e4c22a60-d559-4570-a2cf-6424e8841328)

--- 

### Ver Informações do Roteador
* Retorna o *system > resource* do equipamento.
* o `1` é o ID do registro do roteador dentro do sistema, também é possível usar o seu código `chr_01`

/rest/mikrotik/1

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/716836f0-4a51-4769-b7ce-5adb900b4cba)

---

### Passagem de comandos e retorno de informações
* Retorna a lista de IPS do equipamento.
* o `1` é o ID do registro do roteador dentro do sistema, também é possível usar o seu código `chr_01`.
* o `/ip/address` é o comando para retornar a informação, pode utilizar qualquer outro comando, como por exemplo listar a tabela de rotas `/ip/route`

/rest/mikrotik/1/ip/address

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/8bfd9265-16df-4ce2-bbcd-2ace7aab5b33)


