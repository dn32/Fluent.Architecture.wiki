### FluentController é o controlador principal, pai dos controladores customizados da aplicação

#### Controladores que possuem entidade devem herdar diretamente de *FluentController*

Vaja a hierarquia:

`UserController < FluentController<T> < FluentSericeController < BaseController`

A implementação fica assim:
```C++
public class UserController : FluentController<User>
{
    private new UserService Service => base.Service as UserService;
}
```
A propriedade *UserService* pode ser adicionada ao controlador quando um serviço customizados existe para a entidade em uso *User*.
Dessa forma, faz-se um cast para possibilitar acesso aos métodos customizados do serviço.
_Note que User e UserService são exemplos. Poderia ser qualquer outra entidade._
***

Por meio da propriedade **Service** é possível invocar vários métodos nativos de [FluentService](https://github.com/dn32/Fluent.Architecture/wiki/FluentService) e [TransactionalService](https://github.com/dn32/Fluent.Architecture/wiki/TransactionalService).

***

Métodos de propagação também estão disponíveis. São eles:

**Necessário efetuar alguns testes para saber se estão ok**

```C#
protected object Propagate(string methodName, params object[] parameters);
protected object Propagate(params object[] parameters);
protected object Propagate<T2>(string methodName, params object[] parameters) where T2 : BaseEntity;
protected object Propagate<T2>(params object[] parameters) where T2 : BaseEntity;
```
Entenda melhor o conceito de propagação em [Propagacao](Propagacao).

