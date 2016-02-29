Essa validação tem como objetivo verificar se uma string tem ao menos o tamanho mínimo permitido. No exemplo abaixo temos um caso onde o número minimo de caracteres permitido é cinco, e o usuário informa uma string com quatro para validação, o que irá ocasionar um erro de validação.

```php
$validator->getValidations()->add(function(Validation $v){
   $v->setField(new Field('nome', 'Luca'));
   $v->getRules()->add(new MinLength(05));
});
```