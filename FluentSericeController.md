~~~### Controladores que **não** possuem entidade devem herdar diretamente de *FluentSericeController*~~~

~~~Vaja a hierarquia:~~~

~~~`RelatorioController < FluentSericeController<RelatorioService> < BaseController`~~~

~~~A implementação fica assim:~~~
```C++
~~~public class RelatorioController : FluentSericeController<RelatorioService>
{
}~~~
```
~~~Note que para essa implementação, faz-se necessário a criação de um serviço customizado para atender a esse controlador.
Veja mais sobre a criação de serviços em [Serviços](Serviços).~~~
