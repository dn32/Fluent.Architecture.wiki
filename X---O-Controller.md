## [DESATUALIZADO]
Todos os controllers devem herdar de FluentController<T>, onde T é o tipo de entidade a ser tratada nesse controller e T deve herdar de FluentEntity.

Um controller não deve tratar regras de negócio, mas pode obter *specification* referente à entidade que trata para fazer solicitações ao seu serviço.

Todo controller tem acesso ao seu e somente o seu serviço. Caso haja um serviço criado especificamente para a entidade tratada no controller, pode ser criada uma property de cast como o exemplo abaixo:

```C++
private new CourseService Service => base.Service as CourseService;
```
Essa property nada mais é do que um cast do serviço desse controller para o serviço específico da entidade que ele trata.

Um controller não pode consultar serviços que não correspondam à entidade direta de seu tratamento. Por exemplo: CourseController não consegue consultar o serviço UserService. Essa necessidade por ser atendida por meio do CourseService. Veja mais detalhes em [Serviços](https://github.com/dn32/Fluent.Architecture/wiki/Servicos).



Um controller pode a qualquer momento chamar seu serviço como no exemplo abaixo:
```C++
return Service.FindByTerm(findByTermSpec, FindByTermOrder, pagination);
```
Um controller pode ainda chamar um método à partir de propagação. Para saber mais sobre o assunto, consulte o tópico [Propagation a partir do controller](https://github.com/dn32/Fluent.Architecture/wiki/Propagation-a-partir-do-controller).

Veja abaixo um exemplo completo de controller.

```C++
using Fluent.Architecture.Sample;
using System.Collections.Generic;

namespace Fluent.Architecture.ServiceTest
{
    public class CourseController : FluentController<Course>
    {
        private new CourseService Service => base.Service as CourseService;

        public List<Course> FindByTerm(string term, int currentPage = 0, int? itemsPerPage = null)
        {
            var findByTermSpec = CourseSpecification.FindByTerm(term);
            var FindByTermOrder = CourseSpecification.FindByTermOrder;
            var pagination = new FluentPagination(currentPage, itemsPerPage);

            return Service.FindByTerm(findByTermSpec, FindByTermOrder, pagination);
        }

        public void Add(Course entity)
        {
            Propagate(entity);
        }
    }
}
```