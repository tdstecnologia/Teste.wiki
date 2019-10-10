```c#
public abstract class FormaGeometrica
{
    protected string Nome { get; set; }

    protected FormaGeometrica(string nome)
    {
        Nome = nome;
    }

    public abstract double CalcularArea();

    public void ExibirTitulo()
    {
        Console.WriteLine($"Calculando área do {Nome}", Nome);
    }

    public void ExibirAreaCalculada(double area)
    {
        Console.WriteLine($"Área total {Nome} é: {area}",Nome, area);
    }
}
```