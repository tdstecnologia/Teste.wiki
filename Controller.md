```c#
public ViewResult Nomes(string[] nomes)
{
    return View("Nomes", nomes ?? new string[0]);
}

public ViewResult Nomes2(IList<string> nomes)
{
    return View("Nomes2", nomes ?? new List<string>());
}

public ViewResult Enderecos(IList<EnderecoResumido> enderecos)
{
    return View("Enderecos", enderecos ?? new List<EnderecoResumido>());
}
```