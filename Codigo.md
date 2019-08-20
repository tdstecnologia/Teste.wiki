```c#
public class Startup
{
public IConfiguration Configuration { get; }

public Startup(IConfiguration configuration)
{
    Configuration = configuration;
}

public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();
    services.AddEntityFrameworkNpgsql()
 .AddDbContext<AppContexto>(options => options.UseNpgsql(Configuration.GetConnectionString("AppConnection")));
}

public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    app.UseDeveloperExceptionPage();
    app.UseStaticFiles();
    app.UseCookiePolicy();
    app.UseMvcWithDefaultRoute();
}
}

public class EnumDescricao : Attribute
{
    public string Value { get; private set; }

    public EnumDescricao(string value)
    {
        Value = value;
    }
}

[Table("tb01_curso")]
public class Curso
{
    [Key]
    [Column("id")]
    public int Id { get; set; }

    [Column("nome")]
    public string Nome { get; set; }

    [Column("descricao")]
    public string Descricao { get; set; }

    [Column("quantidade_aula")]
    public int QuantidadeAula { get; set; }

    [Column("data_inicio")]
    public DateTime DataInicio { get; set; }

    [Column("turno")]
    public DomTurno Turno { get; set; }

    [Column("banner")]
    public byte[] Banner { get; set; }

    [NotMapped]
    public string BannerBase64 { get; set; }
}

public enum DomTurno
{
    [EnumDescricao("Matutino")]
    MATUTINO,
    [EnumDescricao("Vespertino")]
    VESPERTINO,
    [EnumDescricao("Noturno")]
    NOTURNO,
    [EnumDescricao("Integral")]
    INTEGRAL
}
```