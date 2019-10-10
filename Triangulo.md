```c#
public class Triangulo : FormaGeometrica
{
    public Triangulo() : base("Triangulo")
    {

    }

    public override double CalcularArea()
    {
        Console.Write("Base: ");
        double baseTriangulo = Convert.ToDouble(Console.ReadLine());

        Console.Write("Altura: ");
        double alturaTriangulo = Convert.ToDouble(Console.ReadLine());

        return (baseTriangulo * alturaTriangulo) / 2;
    }
}
```