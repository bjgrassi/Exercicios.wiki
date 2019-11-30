* **INLINE STYLE** - Protótipos, projetos simples
> app/
>> index.html
>> app.css

* **STEREOTYPED STYLE** - Componentes do mesmo tipo juntos; projeto pequeno, com poucos componentes
> app/
>> css/
>>> app.css

>> js/
>>> controllers, directives.js

>> html/

* **SPECIFIC STYLE** - Um arquivo para cada componente; projeto médio, muitos componentes
> app/
>> css/
>>> app.css

>> js/
>>> controllers/
>>>> loginCtrl.js, listaCtrl.js

>>> directives/

>> view/

* **DOMAIN STYLE** - Arquivos separados por domínio; projeto grande (Um pouco mais difícil de conectar com ferramentas de automatização)
> app/
>> login/
>>> css, html, js

>> lista/
>>> css, html, js


**Meu estilo: Domain Style**
> app
>> chat, a conversa selecionada
>> chat.component.ts; chat.service.ts; html

>> menu/perfil
>> menu.component.ts

>> carona
>>adicionar carona; caronas temporarias; caronas favotitas