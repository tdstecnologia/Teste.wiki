```c#
[HttpGet]
public ViewResult Body()
{
    return View();
}

[HttpPost]
public JsonResult Body([FromBody]Pessoa pessoa)
{
    return Json(pessoa.Nome);
}
```