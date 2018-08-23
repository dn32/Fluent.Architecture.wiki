## [DESATUALIZADO]
O uso do **Propagate** é interessante para agilizar o desenvolvimento no uso de serviços, validações e repositórios genéricos e na garantia do fluxo correto da aplicação.

Use *Propagate* para chamar um método à partir do controller para o serviço, validação e repositório.

Pode-se usar informando o nome do método:

```C+
return Propagate("List", findByTermSpec, FindByTermOrder, pagination) as List<Course>;
```
Neste cenário, o método *List* será invocado no controlador de validação (quando existir) e no serviço (quando existir).

Caso não haja um método com o nome informado e esperando pelos parâmetros passados, o controlador de serviço invocará esse método na camada de repositório.

Outra forma de usar o *Propagate* é simplesmente passando o(s) parâmetro(s):
```C+
Propagate(entity);
```
Nesse cenário, o equivalente ao ocorrido no cenário acima é executado, com a diferença de que o nome do método esperado é o mesmo nome do método de onde o *Propagate* é executado.

No código completo abaixo, o método invocado será o *Add*, pois esse é o nome do método que solicita o *Propagare*.

```C++
using Fluent.Architecture.Sample;
using System.Collections.Generic;

namespace Fluent.Architecture.ServiceTest
{
    public class CourseController : FluentController<Course>
    {
        public List<Course> FindByTerm(string term, int currentPage = 0, int? itemsPerPage = null)
        {
            var findByTermSpec = CourseSpecification.FindByTerm(term);
            var FindByTermOrder = CourseSpecification.FindByTermOrder;
            var pagination = new FluentPagination(currentPage, itemsPerPage);

            return Propagate("List", findByTermSpec, FindByTermOrder, pagination) as List<Course>;
        }

        public void Add(Course entity)
        {
            Propagate(entity);
        }
    }
}
```
**Importante**: Não se pode enviar parâmetros nulos para propagações.

Para que um método possa ser invocado por meio do *Propagate*, esse deve ser decorado com o atributo **Propagate**, conforme exemplo abaixo.

Deve ainda ter o mesmo nome que o chamador informar o a mesma quantidade de parâmetros e com os mesmos tipos que o chamador enviar.

```C++
[Propagate]
public virtual List<T> List(Expression<Func<T, bool>> specification, Expression<Func<T, object>> order, FluentPagination pagination)
{
    return List<T>(specification, order, pagination);
}

[Propagate]
public virtual void Add(T entity)
{
    Query.Add(entity);
}

```