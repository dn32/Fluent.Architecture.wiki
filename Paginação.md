
Sempre que for executar consultas de banco de dados que trouxer uma lista de resultados, opte por usar paginação para não sobrecarregar o sistema.

Os métodos genéricos fazem uso da de um parâmetro do tipo *FluentPagination* que oferece o recurso de paginação.

Sempre que um parâmetro do tipo FluentPagination for exigido em um método, implemente conforme exemplo:

```C++
var pagination = new FluentPagination(currentPage: 1, itemsPerPage: 20);
var users = UserService.Spec(mySpecification, pagination);
var total = pagination.TotalQuantityOfItems;
```
Note que ao solicitar uma consulta, fora pedido 20 itens por página e indicado estar na página de número 1.

Ao retornar a consulta, a propriedade TotalQuantityOfItems do objeto pagination é preenchido com a quantidade total de itens de acordo com mySpecification informada (o filtro da solicitação).
Veja mais sobre especificação em [Especificação](Especificação).

_FluentPagination tem como primeira página a página 1._

_Quando não informada, a quantidade padrão de itens por página é 10._

---

Pra prosseguir, veja o item [HttpContext](HttpContext)