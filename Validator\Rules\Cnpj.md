Essa validação tem como objetivo assegurar que os valores de CNPJ informados pelos usuários sejam válidos. No exemplo abaixo temos um caso onde passo um CNPJ válido, e em seguida verifico a validade do mesmo.

```php
$validator = new Validator();

$validator->getValidations()->add(function(Validation $v){
    $v->setField(new Field('cnpj', '15.234.350/0001-90'));
    $v->getRules()->add(new Cnpj());
});

$validator->execute();
```