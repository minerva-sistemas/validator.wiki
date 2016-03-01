Essa validação tem como objetivo verificar se o valor informado é do tipo Integer. No exemplo abaixo temos um caso onde o valor informado é 23, o que não irá ocasionar um erro de validação, ao contrário do que se fosse passado 10.25 que seria Float ou "23" que seria String.

```php
$validator->getValidations()->add(function(Validation $v){
     $v->setField(new Field('numero', 23));
     $v->getRules()->add(new Int());
});
```