### Serviços que **não** possuem relacionamento direto com entidade do banco de dados devem herdar diretamente de *TransactionalService*

Vaja a hierarquia:

`RelatioService < TransactionalService < BaseService`

A implementação fica assim:
```C++
public class RelatioService : TransactionalService
{
    protected virtual FileService FileService => null;
    protected virtual FluentService<User> UserService => null;
}
```
#### _Note que no exemplo anterior adicionamos algumas propriedades como serviços no *RelatioService*. Esse é o modelo de injeção de dependência da arquitetura._

Basta adicionar uma propriedade do tipo de serviço desejado, *protected virtual* que estes estarão instanciados quando necessitar utilizar por meio do padrão Lazy loading.

Veja mais sobre o assunto em  [Injeção de dependências](Injeção-de-dependências-de-serviços).
