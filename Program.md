```c#
class Program
{
    public static void Main(string[] args)
    {
        FormaGeometrica quadrado = new Quadrado();
        quadrado.ExibirTitulo();
        double areaQuadrado =  quadrado.CalcularArea();
        quadrado.ExibirAreaCalculada(areaQuadrado);

        FormaGeometrica triangulo = new Triangulo();
        triangulo.ExibirTitulo();
        double areaTriangulo = triangulo.CalcularArea();
        triangulo.ExibirAreaCalculada(areaTriangulo);
    }
}
```