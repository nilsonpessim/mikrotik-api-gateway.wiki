### Para conseguirmos utilizar a API REST através da interface WEB, precisamos acesar a página do roteador.

* Lista de Roteadores MikroTik, clique sobre o nome.

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/5588812a-0080-4a6e-8676-ffbb82ac5bc2)

---

* Clique no botão [ </> ]

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/6682df14-3ec0-4acb-8c90-60d87389a6ac)

---

### É possível utilizar os seguintes Métodos: `GET` - `POST` - `DELETE` - `PATCH` - `PUT`

---

## METÓDOS:

### GET: Enviando `/ip/address`
* Irá receber o retorno conforme a solicitação

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/40acbb41-0cf7-40db-88fc-a48c090632f2)

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/da24e7e1-5690-49b8-8e25-dc5a42f79605)

---

### POST: Enviando `/ping` - BODY: `{"address":"172.23.16.1","count":"2"}`

* "address", "count": Endereço IP no qual deseja pingar, e a quantidade de pings que serão disparados

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/d55ea77a-6caa-407b-9b0f-b4902019ff9f)

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/eb9c02cf-5226-4c47-8a9c-a47bded996cb)


---

### DELETE: Enviando `/ip/address/*10`

* *10: ID do registro que deseja excluir dentro do Roteador.

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/0ae877cf-91e7-4f45-837a-8a2216587a3e)

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/dcff50a5-f8f1-47c2-80d1-f8b0594c6719)


---

### PATCH: Enviando `/ip/address/*10` - BODY: `{"comment": "nilson"}`

* *10, e "comment": ID e Atributo do registro que deseja manipular dentro do Roteador.

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/f449f807-d827-480d-9420-fa45613dca7a)

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/cbea68ac-e1c4-4b15-a412-cf2ad681d6e5)

---

### PUT: Enviando `/ip/address` - BODY: `{"address": "192.168.0.200/24", "interface":"ether1"}`

* Dados que deseja inserir dentro do roteador.
* "address" - "interface"

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/c3b88a95-b9b8-4140-8bac-17c5e9a2e86d)

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/f7fd4ae3-0831-4f27-b8d0-2d19da3e57c8)







 