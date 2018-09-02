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
Pendente