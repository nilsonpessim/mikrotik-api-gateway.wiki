## Ocultar informações da Página Home

![image](https://github.com/nilsonpessim/mikrotik-api-gateway/assets/6774062/d267f29d-925b-4d1c-ae03-c18f8f7af231)

---

As informações contidas na página Home é apenas para demonstrar as funcionalidades e informações sobre o projeto, porém podem ser desativadas, sem a necessidade de grandes alterações de código.

Desde o início do desenvolvimento já estava previsto essa funcionalidade, para desativar é muito simples:

* Abra o arquivo ```app.php``` na raiz do projeto, e altere o valor da constante ```HOME``` para ```false```:

```
// CONFIGURAÇÕES DA PAGINA HOME
define("HOME", false);
```

Após a alteração, quando a rota ```/``` for chamada, será redirecionado para ```/mikrotik```, página que contém a listagem dos roteadores MikroTiks.