Validação é o centralizador de checagem de validade das regras do sistema.

Cada serviço tem um controlador de validações por padrão vinculado por meio da herança de `FluentService<T>`.
O controlador de validações é disponibilizado por meio da propriedade de nome `Validation` e é do tipo `FluentValidation<T>`.

O vinculo entre o serviço e o controlador de validações é automático, portanto, todo serviço pode a qualquer momento chamar seu controlador de validação, simplesmente mencionando o termo `Validation.xtpo`, onde *xpto* é  o método ou propriedade do controlador de validação desejado.

Vamos avaliar alguns exemplos para um melhor detalhamento:
```C++
public class UserValidation : FluentValidation<User>
{
    public override void Add(User entity)
    {
        UserMustHaveFullName(entity);
        base.Add(entity);
    }

    public override void Update(User entity)
    {
        UserMustHaveFullName(entity);
        base.Update(entity);
    }

    private void UserMustHaveFullName(User user)
    {
        if (string.IsNullOrWhiteSpace(user?.Name) || !user.Name.Trim().Contains(" "))
        {
            AddInconsistency(new FluentPropertyValidationException(nameof(user.Name), "User must have full name"));
        }
    }

    public void FindById(int id)
    {
        if (id == 0)
        {
            AddInconsistency(new FluentParameterValidationException(nameof(id), $"The {nameof(id)} parameter can not be 0 for this operation."));
        }

        RunTheContextValidation();
    }
}
```


**++++++++++++++++++++++++++++++++++++++++++++++++++++**
**++++++++++++++++++++++++++++++++++++++++++++++++++++**
**++++++++++++++++++++++++++++++++++++++++++++++++++++**


No exemplo acima, Service é um `FluentService<User>`. Se isso não está claro, reinicie a leitura dessa página à partir do topo.

Quando criamos um serviço para tratar operações da entidade acima:

```C++
public class UserController : FluentController<User>
{
   public void Add(User user)
   {
        Service.Add(user);
   }
}

public class UserService : FluentService<User>
{
    public override void Add(User entity)
    {
        Validation.Add(entity); // Esse método não está implementado ainda (:. É somente um exemplo. 
        base.Add(entity);
    }
}
```
Temos que à partir de agora, `Service` passa a ser do tipo `UserService` que é um `FluentService<User>`.

Somente o fato de ter criado um serviço que herde de `FluentService<User>` já fez com que o *Service* do crontroller *entendesse* esse updage.

Portanto, quando um serviço customizado existir, esse automaticamente será o serviço padrão dessa entidade. Quando não existir, o serviço padrão é o serviço genérico para a entidade.

Se um método novo é criado no serviço customizado, o controller à partir de ter `Service`como um serviço customizado `UserService`, não está tipado dessa forma, portanto, para chamar esse novo método, faz-se necessário fazer um cast para o tipo de serviço em questão.
```C++
public class UserController : FluentController<User>
{
   public new UserService Service => base.Service as UserService;

   public void Add(string email, string name)
   {
        Service.Add(email, name);
   }
}

public class UserService : FluentService<User>
{
    public void Add(string email, string name)
    {
       var user = new User
       {
           Email = email,
           Name = name
       };

       base.Add(user);
   }
}
```
Veja como ficou: `public new UserService Service => base.Service as UserService;`agora está explicitamente indicando que o *Service* é um *UserService* e portanto tem acesso facilitado a todos os recursos do serviço customizado.

Com isso entendemos como acessar um serviço padrão ou customizado de uma entidade à partir do controller de uma entidade.

Vaja a como ficou a hierarquia do serviço customizado:

`FluentService<User> < TransactionalService < BaseService`

---
Vamos avaliar uma segunda situação:
Um controller nem sempre tem uma entidade relacionada ao banco de dados. 

Como exemplo vamos citar um controller de relatórios que não tem relacionamento direto com qualquer entidade.

Para este caso, devemos criar um serviço customizado ao mesmo tempo que criarmos o controller, pois se o controller não tem entidade, não tem por que haver um serviço padrão para ele. Vamos ao exemplo:

```C++
public class ReportController : FluentServiceController<ReportService>
{
    public int GetDataCount()
    {
        return Service.GetDataCount();
    }
}

public class ReportService : TransactionalService
{
    public int GetDataCount()
    {
        return 10;
    }
}
```
Note que esse controller herda de `FluentServiceController<ReportService>` que já aponta para o serviço customizado, logo podemos entender que *Service* será do tipo *ReportService* que indicamos.

Então para acessarmos os métodos e propriedades desse serviço customizado, basta mencionarmos sem qualquer necessidade de cast: `Service.GetDataCount()`.


Vaja a hierarquia do serviço customizado sem entidade:

`TransactionalService < BaseService`

Finalizamos aqui a explicação de como ter acesso a recursos de um serviço à partir de um controller.

---

#### Serviços dentro de serviços e Injeção de dependência
Note que um controller só consegue acessar ao serviço que lhe represente.
Logo se um serviço necessita ter acesso a dados de uma entidade que não representa, esse deve solicitar os dados ao serviço responsável pela entidade desejada.

Vamos entender como isso funciona com mais um exemplo:

```C++
public class ReportService : TransactionalService
{
    protected virtual UserService UserService => null;
    
    public int GetDataCount()
    {
        var userCount = UserService.GetUserCount();
        return userCount;
    }
}
public class UserService : FluentService<User>
{
    public int GetUserCount()
    {
        return 10;
    }
}
```
No exemplo acima, o serviço `ReportService` obtém a quantidade de *Users* por meio do método `GetUserCount` que está no serviço de usuário.
Isso é possível por meio da propriedade  `protected virtual UserService UserService => null;` adicionada ao serviço `ReportService`.

Como a propriedade é do tipo `UserService `, fica fácil compreender por que é possível fazer a chamada ao serviço *UserService *, o que não está claro nesse código é o momento em que a propriedade *UserService* será instanciada.

>**Referência:**
>Basta adicionar uma propriedade do tipo de serviço desejado, que tenha os modificadores *protected virtual* que esta estará instanciada quando necessitar utilizar por meio do padrão Lazy loading.
>Pontanto, toda e qualquer propriedade de dentro de um serviço que tenha como tipo um serviço padrão ou customizado, deve possuir os modificadores `protected virtual` e poderão ser acessadas a qualquer momento que a arquitetura cuidará de injetar as dependências em tempo de execução.
>
>Veja mais sobre o assunto em  [Injeção de dependências](Injeção-de-dependências-de-serviços).

---

Pra prosseguir, veja o item [FluentService](FluentService)
