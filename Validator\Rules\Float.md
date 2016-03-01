Essa validação tem como objetivo verificar se o valor passado é do tipo Float. No exemplo abaixo temos um caso onde o número informado possui ponto, mostrando que se trata de um valor decimal, sendo aceito na validação e não ocorrendo erro, ao contrário do que se fosse passado o valor 10, aonde seria um Integer e não um Float.

```php
$validator->getValidations()->add(function(Validation $v){
    $v->setField(new Field('valor', 10.25));
    $v->getRules()->add(new Float());
});
```