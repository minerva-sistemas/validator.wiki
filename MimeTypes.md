Essa validação tem como objetivo verificar se um arquivo contém um [MimeType](http://www.freeformatter.com/mime-types-list.html) que esteja definido na validação, permitindo assim criar regras em uploads de imagens, arquivos de textos, entre outros. No exemplo abaixo temos um caso onde só é permitido arquivos de áudio **midi**, e o usuário tenta inserir um arquivo de imagem, o que irá ocasionar um erro de validação.

```php
$validator->getValidations()->add(function(Validation $v)
{
   // Simulamos um arquivo setado na variável global $_FILES
   $_FILES['imagem'] =
            [
                'name' => 'base.jpg',
                'type' => 'jpg',
                'tmp_name' => 'Libraries/Music/arquivo.png',
                'error' => 0
            ];
   $v->setField(new Field('imagem', '$_FILE['imagem']'));
   $v->getRules()->add(new MimeTypes(['audio/midi']));
});
```

