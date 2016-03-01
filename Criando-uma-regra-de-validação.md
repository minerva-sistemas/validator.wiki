Para criar uma interface basta implementar a [RuleInterface](https://github.com/minerva-sistemas/validator/blob/master/src/Validator/Rules/RuleInterface.php).No exemplo abaixo vou criar uma regra de validação que não permite números maiores que o especificado, acompanhe.

```php
<?php

class NotGreaterThan implements RuleInterface
{
    /**
     * Dado a ser validado
     * @var String
     */
    private $data;

    /**
     * Número máximo permitido
     * @var float
     */
    private $greaterNumberAllowed;

    /**
     * @param float $greaterNumberAllowed
     */
    public function __construct($greaterNumberAllowed)
    {
        $this->greaterNumberAllowed = $greaterNumberAllowed/
    }

    /**
    * @return mixed
    */
    public function getData()
    {
        return (float)$this->data;
    }

    /**
     * @param mixed $data
     */
    public function setData($data)
    {
        $this->data = $data;
    }

    /**
     * Executa a regra de validação
     * @throw ValidationException
     */
    public function execute()
    {
       if($this->getData() > $this->greaterNumberAllowed){
          throw new ValidationException("O valor informado é maior que o máximo permitido.");
       }
    }
}
```

Agora vamos utilizar essa regra criada em nossa validação:

```php

$validator = new Validator();

$validator->getValidations()->add(function(Validation $v){
   $v->setLabel(new Label('idade', '15'));
   $v->getRules()->add(new NotGreaterThan(10));
});

$validator->execute();
$validator->getErrors();

```