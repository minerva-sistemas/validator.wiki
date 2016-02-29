O validator trabalha com as collections do easyframework, portanto, não retornamos arrays, retornamos uma coleção de objetos, onde estarão contidos todos os erros gerados pelo processo de validação, caso queira saber mais cobre coleções, veja em [easyframework/collections](https://github.com/italolelis/collections).

No exemplo abaixo, criei uma condição de que o usuário deve inserir uma string que satisfaça o número minimo de cinco caracteres, gerando assim um erro em função do valor inválido que informei ('Luca').

```php
// Instanciamento da classe validadora
$validator = new Validator();

// Regra de validação para nome
$validator->getValidations()->add(function(Validation $v){
   $v->setField(new Field('nome', 'Luca'));
   $v->getRules()->add(new MinLength(05));
});

// Executa a validação dos dados
$validator->execute();

// Verifica se foi gerado um erro
$this->assertEquals(1, $validator->getErrors()->count());
```