Essa validação tem como objetivo validar se uma string ultrapassou o tamanho máximo de caracteres permitidos. No exemplo abaixo temos um caso onde o numero máximo de caracteres permitidos é 10 e o usuário informa uma string com 15 caracteres, assim ocasionando um erro de validação.

'''php
$validator->getValidations()->add(function (Validation $v) {
   $v->setField(new Field('nome', 'NathanCambiriba'));
   $v->getRules()->add(new MaxLength(10));
});
'''