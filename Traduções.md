
Para facilitar o uso de entidades com tradução, a arquitetura dispõe de uma forma nativa de armazenamento de traduções.

Para que uma entidade possa comportar o modelo de tradução da arquitetura, essa deve herdar de `FluentGlobalizedEntity`.

Vaja a hierarquia:

`Course < FluentGlobalizedEntity < FluentIdEntity < FluentEntity < BaseEntity`

A implementação fica como a seguir:
```CSharp
public class Course : FluentGlobalizedEntity
{
    public int Id { get; set; }

    [FluentGlobalization]
    public string Title { get; set; }

    [FluentGlobalization]
    public string Description { get; set; }
}
```
Note a existência do atributo `FluentGlobalization`. Esse atributo indica que a propriedade decorada é uma propriedade que deve permitir traduções.

Entidades que herdam de `FluentGlobalizedEntity` possuem uma propriedade `Language`, onde deve-se indicar o idioma da entidade a ser cadastrada ou atualizada no sistema.

Para cadastrar uma entidade em um idioma específico podemos fazer da seguinte forma:
```CSharp
public void Add()
{
    var course = new Course
    {
        Description = "English Description",
        Title = "English Title",
        Language = Language.EN_US
    };

    Service.Add(course);
}
```
Note a informação `Language = Language.EN_US`. Nesse ponto pode ser informado qual idioma será o idioma padrão da entidade ao ser cadastrada.
Quando não informado, o idioma padrão *EN_US* é utilizado como padrão.

Após o cadastro de uma entidade em um determinado idioma, é possível adicionar novos idiomas a essa entidade da seguinte forma:
```CSharp
public void AddNewLanguage()
{
    var course = new Course
    {
        Id = 1,
        Description = "Descrição em portugês",
        Title = "Título em portugês",
        IsDefaultLanguage = false,
        Language = Language.PT_BR
    };

    Service.Update(course);
}
```
Note que o Id da entidade foi informado, pois se trata de uma atualização. A propriedade *IsDefaultLanguage* está definida como *false* para não alterar o idioma padrão da entidade. A propriedade  *Language* agora menciona o idioma português e as propriedades da entidade antes preenchidas com informações em inglês, agora foram preenchidas com informações em português.

Ao efetuar essa atualização na propriedade, os dois idiomas são mantidos.

Portanto, para consultar a entidade obtendo o idioma padrão (cadastrado como inglês), basta efetuar uma consulta tradicional, como no exemplo abaixo:
```CSharp
public Course Find()
{
    var courseForFind = new Course { Id = 1 };
    return Service.Find(courseForFind);
}
```
O retorno será como a seguir:
```CSharp
{
	Id: 1,
	Title: "English Title",
	Description: "English Description",
	Language: "en-US",
	IsDefaultLanguage: true
}
```
Para consultar por outro idioma, quando a consulta for feita à partir do controller, para facilitar, recomenda-se que o controller herde de `FluentGlobalizedController<T>`, pois dessa forma os métodos de consulta já possuem a sobrecarga necessária. O método Find possui uma sobrecarga para informar o idioma. Veja como fica:
```CSharp
public Course FindPtBr()
{
    var courseForFind = new Course { Id = 1 };
    return Service.Find(courseForFind, Language.PT_BR);
}
```
O retorno será como a seguir:
```CSharp
{
	Id: 1,
	Title: "Título em portugês",
	Description: "Descrição em portugês",
	Language: "pt-BR",
	IsDefaultLanguage: false
}
```
Quando um idioma consultado não for encontrado, a entidade com idioma padrão será retornada.

Para alterar o idioma padrão da entidade, basta efetuar o procedimento efetuado acima no método *AddNewLanguage*, definindo a propriedade `IsDefaultLanguage` como *true. Quando essa operação é executada, o idioma atual se torna um idioma secundário e o novo idioma se torna o idioma padrão.

Quando uma entidade é excluída, suas traduções são excluídas também.