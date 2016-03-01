Essa validação tem como objetivo validar se o e-mail informado é válido. No exemplo abaixo temos um caso onde é informado um e-mail inválido, assim ocasionando um erro de validação pela falta do @ no e-mail.

```php
$validator->getValidations()->add(function(Validation $v){
     $v->setField(new Field('email', 'luanmaik1994gmail.com'));
     $v->getRules()->add(new Email());
});
```