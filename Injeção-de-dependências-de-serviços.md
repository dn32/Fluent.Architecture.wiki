#### Toda injeção de dependência de serviço deve ser feita de um serviço  para um ou mais serviços.

Para injetar dependências em um serviço, basta criar uma propriedade protected virtual dentro do serviço onde deseja injetar. Esse propriedade deve ser do tipo de serviço desejado.

Veja a implementação:

```C++
public class RelatioService : TransactionalService
{
    protected virtual FileService FileService => null;
    protected virtual FluentService<User> UserService => null;

    public string ProcesseRelatorio()
    {
        var arquivo = FileService.ObtenhaArquivo("nome-do-arquivo");
    }
}
```
No exemplo acima, injetamos as dependências de _FileService_ e de _FluentService<User>_.

_FileService_ naturalmente herda de _FluentService<File>_, ou superior.
_FluentService<User>_ se torna um serviço de usuário naturalmente quando não houver ou não um serviço específico para tratamento da entidade User. Veja mais em [Serviços](Serviços).

Após a declaração das propriedades, nem uma ação se faz necessário, basta fazer uso das mesmas que elas serão instanciadas em tempo de execução por meio de um processo de Lazy Loading.

---
