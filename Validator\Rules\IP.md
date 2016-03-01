Essa validação tem como objetivo verificar se a String informada se trata de um número de IP válido. No exemplo abaixo temos um caso onde o IP informado está incorreto, o que irá ocasionar um erro de validação pelo fato de que cada conjunto não pode ultrapassar 255.

```php
$validator->getValidations()->add(function(Validation $v){
      $v->setField(new Field('ip', '285.254.189.133'));
      $v->getRules()->add(new IP());
});
```