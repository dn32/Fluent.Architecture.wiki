
#### Especificação ou Specification é um padrão de projeto que separa o código de especificação de consulta do repositório, de forma a organizar melhor as regras de negócio da aplicação

A arquitetura possui um modelo customizado de especificação que fornece duas implementações básicas.

Basicamente, o que se faz é criar especificações de consulta para cada necessidade de consulta do sistema e reutiliza-las sempre que necessário.

Especificações podem ser utilizadas à partir do *Controller* ou do *Serviço*.

##### A implementação padrão é como código abaixo:

```C++
public class UserByEmail : SpecificationIQueryableSpec<User>
{
    private readonly string _email;

    public UserByEmail(TransactionalService service, string email) : base(service)
    {
        _email = email;
    }

    public override IQueryable<User> Spec(IQueryable<User> query)
    {
        return query.Where(x => x.Email == _email);
    }
}
```
Ao implementar a classe *SpecificationIQueryableSpec<T>*, deve-se informar a entidade para a qual se deseja uma especificação. No exemplo acima *User* é a entidade.

**UserByEmail** agora é a especificação de como se consulta no banco de dados a entidade *User* por meio do e-mail.

Eventuais parâmetros necessários para a especificação devem ser passados no construtor como é o caso do *email*.

O método *Spec* é de implementação obrigatória e deve nesse caso retornar a expressão Iqueryable que especifica a consulta desejada.

Após a criação dessa classe, usa-se no controlador ou serviço da seguinte forma:

```C++
public class UserService : FluentService<User>
{
    public User GetUserByEmail()
    {
        return UserService.SpecOne(new UserByEmail(this, "mail@test.com.br"));
    }
}
```
_SpecOne é um método nativo da arquitetura que retorna apenas o primeiro registro encontrado, ou null caso não encontre nenhum registro. Ha vários outro métodos como esse em [FluentService](FluentService)._

---
##### A segunda forma de implementação é para cenários em que o retorno é diferente do objeto solicitado.
Para tal vamos ver dois exemplos:

```C++
public class UserIdByEmail : SpecificationSelectIQueryableSpec<User, int>
{
    private readonly string _email;

    public UserIdByEmail(TransactionalService service, string email) : base(service)
    {
        _email = email;
    }

    public override IQueryable<int> Spec(IQueryable<User> query)
    {
        return query.Where(x => x.Email == _email).Select(x => x.Id);
    }
}

....

public class UserService : FluentService<User>
{
    public int GetUserByEmail()
    {
        return UserService.SpecOne(new UserIdByEmail(this, "mail@test.com.br"));
    }
}
```
Note que o exemplo acima é muito parecido com o anterior, mas dessa vez retornamos apenas o Id do usuário.

Agora o `UserIdByEmail` herda de **SpecificationSelectIQueryableSpec** que exige dois parâmetros. O tipo de entidade de consulta e o tipo de retorno. O tipo de retorno pode ser um objeto complexo, ou um tipo primitivo como o do exemplo.

O método `Spec` agora deve retornar `IQueryable<int>` e um `Select(x => x.Id)` foi adicionado para oferecer isso.

---
##### O último exemplo mostra uma forma mais complexa de implementação:

```C++
public class UserByEmail: SpecificationSelectIQueryableSpec<User, UserDto>
{
    private readonly string _email;

    public UserByEmail(TransactionalService service, string email) : base(service)
    {
        _email = email;
    }

    public override IQueryable<UserDto> Spec(IQueryable<User> query)
    {
        var authorizations = Get<Authorization>();

        return query
            .Where(x => x.Email == _email)
            .Join(authorizations, user => user.Id, autorization => autorization.UserId, (user, autorization) =>
                new UserDto
                {
                    Id = user.Id,
                    Email = user.Email,
                    AutorizationId = autorization.Id
                });
    }
}

....

public class UserService : FluentService<User>
{
    public UserDto GetUserByEmail()
    {
        return UserService.SpecOne(new UserByEmail(this, "mail@test.com.br"));
    }
}
```

Note que o exemplo acima é parecido com o anterior, mas dessa vez retornamos *UserDto*.

Agora o **SpecificationSelectIQueryableSpec** recebe `UserDto` como segundo parâmetro e o retorno de `Spec` é `IQueryable<UserDto>`.

Observe ainda que por meio da instrução `var authorizations = Get<Authorization>()` conseguimos obter a referência ao registros de *Authorization*, o que nos permite fazer Join durante nossas especificações Linq.

---

**Muito Importante:** Jamais execute uma operação de materialização, como `First`, `FirstOrDefault`, ou `ToList` dentro de uma especificação, pois toda especificação é traduzida em linguagem de consulta e executada no banco de dados. Uma materialização nesse ponto degradaria a performance de forma drástica.

---

Pra prosseguir, veja o item [Controlador](Controlador)
