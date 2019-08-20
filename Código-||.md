```c#
public ViewResult EnderecoResumido(EnderecoResumido endereco)
{
    return View("EnderecoResumido", endereco);
}

public ViewResult EnderecoBasico3([Bind(nameof(EnderecoResumido.Cidade), Prefix = nameof(Pessoa.EnderecoCasa))] EnderecoResumido endereco)
{
   return View("EnderecoBasico", endereco);
}

[Bind(nameof(Cidade))]
public class EnderecoResumido
{
  ...
}

[BindNever]
public string Pais { get; set; }

public ViewResult Nomes(string[] nomes)
{
   return View(nomes ?? new string[0]);
}

```