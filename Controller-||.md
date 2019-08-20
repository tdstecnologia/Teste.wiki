```c#
[HttpGet]
public ViewResult Body()
{
    return View();
}

[HttpPost]
public Pessoa Body([FromBody]Pessoa pessoa)
{
    return pessoa;
}
```