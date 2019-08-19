```c#
public interface IRepository
{
    IEnumerable<Pessoa> Pessoa { get; }
    Pessoa this[int id] { get; set; }
}
public class Pessoa
{
    public int PessoaId { get; set; }
    public string Nome { get; set; }
    public string Sobrenome { get; set; }
    public DateTime DataNascimento { get; set; }
    public Endereco EnderecoCasa { get; set; }
    public bool Aprovado { get; set; }
    public Permissao Permissao { get; set; }
}

public enum Permissao
{
    Admin,
    Usuario,
    Convidado
}

public class Endereco
{
    public string Rua { get; set; }
    public string Complmento { get; set; }
    public string Cidade { get; set; }
    public string CEP { get; set; }
    public string Pais { get; set; }
}

public class MemoryRepository : IRepository
{
    private Dictionary<int, Pessoa> pessoas = new Dictionary<int, Pessoa>
    {
        [1] = new Pessoa
        {
            PessoaId = 1,
            Nome = "Maria",
            Sobrenome = "Rodrigues",
            Permissao = Permissao.Admin
        },
        [2] = new Pessoa
        {
            PessoaId = 2,
            Nome = "Leonor",
            Sobrenome = "Nunes",
            Permissao = Permissao.Usuario
        },
        [3] = new Pessoa
        {
            PessoaId = 3,
            Nome = "Matilde",
            Sobrenome = "Henriques",
            Permissao = Permissao.Usuario
        },
        [4] = new Pessoa
        {
            PessoaId = 4,
            Nome = "Beatriz",
            Sobrenome = "Mendes",
            Permissao = Permissao.Convidado
        }
    };
    public IEnumerable<Pessoa> Pessoa => pessoas.Values;
    public Pessoa this[int id]
    {
        get
        {
            return pessoas.ContainsKey(id) ? pessoas[id] : null;
        }
        set
        {
            pessoas[id] = value;
        }
    }
}

public class HomeController : Controller
{
    private IRepository repository;
    public HomeController(IRepository repository)
    {
        this.repository = repository;
    }
    
    public ViewResult Index(int id)
    {
	return   View("Index",repository[id]);
    }
}
```