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
```

Ao chamar o método `Validator::execute()`, todos os erros de validação serão enumerados, criando assim uma lista de objetos do tipo [ValidationException](https://github.com/minerva-sistemas/validator/blob/master/src/Validator/Exception/ValidationException.php), que podera ser acessada através do método `Validator::getErrors()`.

```php
// Verifica se o número de erros gerados é maior que zero
if($validator->getErrors()->count() > 0){
   // Exibe todos os erros
   $validator->getErrors()->map(function(ValidationException $error){
      echo $error->getMessage();           // mensagem de erro
      echo $error->getField()->getName();  // nome do input com erro
      echo $error->getField()->getValue(); // valor do input que apresenta erro
   });
}
```