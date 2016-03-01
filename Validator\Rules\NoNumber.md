Essa validação tem como objetivo verificar se a String informada não possui números. No exemplo abaixo temos um caso onde o valor passado se trata de um nome no qual não poderia haver números, mas o fato de conter o "23" ocasionará um erro de validação.

```php
$validator->getValidations()->add(function(Validation $v){
     $v->setField(new Field('nome', "Luan Maik 23"));
     $v->getRules()->add(new NoNumber());
});
```