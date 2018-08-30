
# Fluent Architecture
#### Uma arquitetura que pretende simplificar a forma como se escreve códigos para o dia-a-dia
Ferramentas necessárias:
- Visual Studio 2015/2017
- SQL Managment Studio

---

### 1° Passo:
Crie uma aplicação web por meio do Visual Studio, utilizando o **Net Framework 4.6.1**, ou **~~~Net Core 2.1~~~**.

### 2° Passo:
Adicione a referencia do pacote ao seu projeto por meio do gerenciador de pacotes do nuget
```nuget
Install-Package Fluent.Architecture -Version 1.0.0-beta86
```
*Veja a última versão disponível em [Nuget](https://www.nuget.org/packages/Fluent.Architecture/)*

### 3° Passo:
Adicione a chave de endereço do banco de dados no *web.config* da aplicação dentro da tag *configuration*, logo após a tag *configSections*. `Em net core, faça o equivalente, considerando o passo seguinte.`
Informe os dados corretos de conexão com SQL Server e um nome para um banco de dados que ainda não existe. O banco de dados será criado pela aplicação.
```XML
<connectionStrings>
    <add name="DefaultConnection" connectionString="Data Source=localhost\SQLEXPRESS; Database=test_db; Integrated Security=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```
### 4° Passo:
Inicialize a arquitetura por meio do método de start de sua aplicação informando a string de conexão do banco de dados:

```C++
public class Program
{
    // ou Application_Start caso esteja utilizando .Net framework    
    public static void Main(string[] args) 
    {
       var connectionString = ConfigurationManager.ConnectionStrings["DefaultConnection"].ConnectionString;
       Fluent.Architecture.Setup.Initialize(connectionString, createDatabaseIfNotExists: true);
    }
}
```
### 5º Passo:
Crie uma entidade:
```C++
[Table("Users")]
public class User : FluentEntity
{
    public int Id { get; set; }
    
    public string Name { get; set; }
    
    [FluentUniqueKey]
    public string Email { get; set; }
}
```

### 6° passo:
Crie um controller
```C++
public class UserController : FluentController<User>
{
    public JsonResult GetUserById(int id)
    {
        return Json(Service.Find(new User { Id = id }));
    }
}
```

### 7° Passo:
Adicione dados ao seu banco de dados executando esses comandos no SQL Managment Studio:
```SQL
insert into users values ('Alex', 'alex@mail.com');
insert into users values ('Maria', 'maria@mail.com');
insert into users values ('Stive', 'stive@mail.com')
```
### 8° Passo:
Execute a aplicação e acesse o endereço da aplicação.
Exemplo: http://localhost:13608/User/GetUserById?id=2
Note que a porta que está *13608* deve ser alterada para a porta correta de sua aplicação.
O banco de dados será criado agora baseado na entidade já criada.

O resultado deve ser algo como:
```C++
{
   Id: 2,
   Name: "Maria",
   Email: "maria@mail.com"
}
```
---
Vamos avançar um pouco, criando uma especificação de consulta:

---

### 9° Passo:
Crie um specification
```C++
public class UserByEmail : FluentSpecification<User>
{
    private readonly string _email;

    public UserByEmail(TransactionalService service, string email) : base(service)
    {
        _email = email;
    }

    public override Expression<Func<User, object>> Order()
    {
        return x => x.Name;
    }

    public override IQueryable<User> Spec(IQueryable<User> query)
    {
        return query.Where(x => x.Email.Equals(_email, System.StringComparison.InvariantCultureIgnoreCase));
    }
}
```

### 10° passo:
Adicione esse novo método ao seu controller:
```C++
 public JsonResult GetUserByEMail(string email)
 {
     return Json(Service.SpecOne(new UserByEmail(Service, email)), JsonRequestBehavior.AllowGet);
 }
```
Execute a aplicação e acesse o endereço da aplicação.
Exemplo: http://localhost:13608/User/GetUserByEMail?id=2

---
Agora que conseguimos buscar por e-mail, vamos fazer um cadastro:

Adicione o código abaixo ao seu controller:
```C++
 public JsonResult Add(User user)
 {
     return Json(Service.Add(user));
 }
```
Execute e tente: http://localhost:9054/User/Add?Name=Max&Email=max@mail.com
`Note que estamos utilizando o método GET para cadastro apenas para exemplo,`

O resultado:
```C++
{
   Id:  4,
   Name:  "Max",
   Email:  "max@mail.com"
}
```
É possível fazer a busca a esse elemento agora: http://localhost:13608/User/GetUserByEMail?id=4

### 11° passo:
Adicione o filtro **FluentExceptionHandlerAttribute** de controle de exceções à classe FilterConfig ou equivalente, ficando como a seguir:

```C++
public class FilterConfig
{
    public static void RegisterGlobalFilters(GlobalFilterCollection filters)
    {
        filters.Add(new HandleErrorAttribute());
        filters.Add(new FluentExceptionHandlerAttribute());
    }
}
```
Note que ao executar a insersão novamente teremos um erro serializado em Json.

Execute e tente: http://localhost:9054/User/Add?Name=Max&Email=max@mail.com

```C++
{
    Message:  "An entity with any of these keys already exists in the database: {Id:0}, {Email:'max@mail.com'}",
    ValidationError:  true
}
```
O erro de validação refere-se ao e-mail repetido no banco de dados. Quando decoramos a propriedade Email de User com **FluentUniqueKey**, informamos para o sistema que não é permitido duplicação do valor desse campo.

Veja mais sobre validação em [Validação](Validação).

### Está tudo pronto para iniciar o trabalho.
---
Não é obrigatória a criação de mais nenhum arquivo para o funcionamento básico da entidade *User*, mas se for necessário tratar uma regra de validação, regra de negócio, ou algo mais específico, faz-se necessário criar itens customizador.

É necessário entender cada ponto da arquitetura para executar com sucesso os procedimentos necessários para o desenvolvimento de um sistema limpo e bem feito com ela.
Vamos fazer uma abordagem mais detalhada nos próximos tópicos.

Sempre no rodapé da página será apresentado o item que deve ser visto após o atual para facilitar a sequência de atendimento.

Para facilitar o fluxo de aprendizado, sempre que uma informação não necessária para o entendimento geral da arquitetura, esse será marcado como Referência.
Veja um exemplo abaixo:

> **Referência**:
> Informações de referência são para consulta em momentos de necessidade e não para aprendizado imediato.

---
Pra prosseguir, veja o item [Entidade](Entidade)