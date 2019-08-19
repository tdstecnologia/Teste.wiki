```c#
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddSingleton<IRepository, MemoryRepository>();
        services.AddMvc();
    }


    public void Configure(IApplicationBuilder app, IHostingEnvironment env)
    {
        app.UseStatusCodePages();
        app.UseDeveloperExceptionPage();
        app.UseStaticFiles();
        app.UseMvcWithDefaultRoute();
    }
}

services.AddSingleton<IRepository, MemoryRepository>();
services.AddMvc();

app.UseStatusCodePages();
app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseMvcWithDefaultRoute();

public ViewResult Index(int id)
{
    return View(repository[id] ?? repository.Pessoa.First());
}

public IActionResult Index3(int? id)
{
    Pessoa pessoa;
    if (id.HasValue && (pessoa = repository[id.Value]) != null)
    {
        return View(pessoa);
    }
    else
    {
        return NotFound();
    }
}

public ViewResult Cadastro()
{
    return View("Cadastro", new Pessoa());
}

[HttpPost]
public ViewResult Cadastro(Pessoa pessoa)
{
    return View("Index", pessoa);
}

public class EnderecoResumido
{
    public string Cidade { get; set; }

    public string Pais { get; set; }
}
```