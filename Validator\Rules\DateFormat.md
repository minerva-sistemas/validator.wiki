Essa validação tem como objetivo verificar se uma data possui o formato especificado. No exemplo abaixo temos um caso onde a data informada está no formato americano assim como o formato a ser exigido, resultando em sucesso.

```php
$validator->getValidations()->add(function(Validation $v){
    $v->setField(new Field('data', '1994-08-23'));
    $v->getRules()->add(new DateFormat("Y-m-d"));
});
```