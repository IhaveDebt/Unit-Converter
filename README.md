using System;

class UnitConverter
{
    static void Main(string[] args)
    {
        while (true)
        {
            Console.WriteLine("\n==== Simple Unit Converter ====");
            Console.WriteLine("1. Length (meters <-> kilometers)");
            Console.WriteLine("2. Weight (kg <-> lbs)");
            Console.WriteLine("3. Temperature (Celsius <-> Fahrenheit)");
            Console.WriteLine("4. Currency (EUR <-> USD)");
            Console.WriteLine("5. Exit");
            Console.Write("Choose an option: ");
            
            string choice = Console.ReadLine();

            switch (choice)
            {
                case "1":
                    ConvertLength();
                    break;
                case "2":
                    ConvertWeight();
                    break;
                case "3":
                    ConvertTemperature();
                    break;
                case "4":
                    ConvertCurrency();
                    break;
                case "5":
                    return;
                default:
                    Console.WriteLine("Invalid choice, try again!");
                    break;
            }
        }
    }

    static void ConvertLength()
    {
        Console.Write("Enter meters: ");
        double meters = double.Parse(Console.ReadLine());
        Console.WriteLine($"{meters} meters = {meters / 1000} kilometers");
    }

    static void ConvertWeight()
    {
        Console.Write("Enter kilograms: ");
        double kg = double.Parse(Console.ReadLine());
        Console.WriteLine($"{kg} kg = {kg * 2.20462} lbs");
    }

    static void ConvertTemperature()
    {
        Console.Write("Enter Celsius: ");
        double celsius = double.Parse(Console.ReadLine());
        Console.WriteLine($"{celsius} °C = {(celsius * 9 / 5) + 32} °F");
    }

    static void ConvertCurrency()
    {
        const double rate = 1.08; // Example rate: 1 EUR = 1.08 USD
        Console.Write("Enter EUR: ");
        double eur = double.Parse(Console.ReadLine());
        Console.WriteLine($"{eur} EUR = {eur * rate} USD");
    }
}
