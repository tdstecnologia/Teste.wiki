```c#
public class Quadrado : FormaGeometrica
{

    public Quadrado():base("Quadrado")
    {

    }

    public override double CalcularArea()
    {
        Console.Write("Lado: ");
        double lado = Convert.ToDouble(Console.ReadLine());
        return lado * lado;
    }
}
```