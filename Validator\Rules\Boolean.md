Essa validação tem como objetivo verificar se o valor passado é do tipo boleano. No exemplo abaixo temos um caso onde o valor passado é true, o que não irá gerar erro. Caso o valor for igual 'true', irá gerar erro pois foi passado uma String.

```php
$validator->getValidations()->add(function(Validation $v){
     $v->setField(new Field('ativo', true));
     $v->getRules()->add(new Boolean());
});
```