Essa validação tem como objetivo verificar se uma string se refere a uma URL válida. No exemplo abaixo temos um caso onde o 
caminho especificado está correto, o que não irá ocasionar um erro de validação.

**Obs:** esta validação não verifica se o caminho existe, mas apenas se o caminho possui uma composição válida

```php
$validator->getValidations()->add(function(Validation $v){
      $v->setField(new Field('caminho', 'http://localhost/meuprojeto/'));
      $v->getRules()->add(new URL());
});
```