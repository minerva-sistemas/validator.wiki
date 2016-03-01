Essa validação tem como objetivo verificar se uma string é composta apenas por números. No exemplo abaixo temos um caso onde a string contem o valor da idade, porém foi adicionado espaço e letras, o que irá ocasionar um erro de validação.

```php
$validator->getValidations()->add(function(Validation $v){
     $v->setField(new Field('idade', '21 anos'));
     $v->getRules()->add(new Numeric());
});
```