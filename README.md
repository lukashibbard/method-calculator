# method-calculator
using System.Data.Common;
using System.Linq.Expressions;
using System.Runtime.CompilerServices;
using System.Runtime.InteropServices.Marshalling;
namespace method_calculator;
//var 1 input first number var 2 
class Program
{
    static void Main(string[] args)
    {
        while (true)
        {
            ui();
            bool againagainagain = true;
            Console.WriteLine("would you like to calculate again?");
            bool loop = true;
            while (loop == true)
            {
                Console.WriteLine("yes)1 no)2");
                Console.Write("Enter here:");
                string yesno = Console.ReadLine() + "";
                if (yesno == "1")
                {
                    Console.WriteLine("aww sheet here we go again");
                    loop = false;
                }
                else if (yesno == "2")
                {
                    Console.WriteLine("cool see ya");
                    againagainagain = false;
                    loop = false;
                }
                else
                {
                    Console.WriteLine("please try again invalid answer");
                }

            }
            if (againagainagain == false)
            {
                break;
            } 
        }
    
    }
    static void ui()
    {
        Console.WriteLine("texas dynamic T69");
        bool tried = false;
        int var1 = 0;
        int var2 = 0;
        int equation = 0;
        int ans = 0;
        while (tried == false)
        {
            Console.Write("Enter first number here:");
            string var1s = Console.ReadLine() + "";
            if (int.TryParse(var1s, out int result))
            {
                var1 = Convert.ToInt32(var1s);
                tried = true;
            }
            else
            {
                Console.WriteLine("Invalid input please try again.");
            }
        }
        tried = false;
        while (tried == false)
        {
            Console.Write("Enter second number here:");
            string var2s = Console.ReadLine() + "";
            if (int.TryParse(var2s, out int result))
            {
                var2 = Convert.ToInt32(var2s);
                tried = true;
            }
            else
            {
                Console.WriteLine("Invalid input please try again.");
            }
        }
        tried = false;
        while (tried == false)
        {
            Console.WriteLine("which equation would you like to use.");
            Console.WriteLine("+)1 -)2 \u00f7)3 *)4");
            Console.Write("Enter symbol here:");
            string equations = Console.ReadLine() + "";
            if (int.TryParse(equations, out int result))
            {
                equation = Convert.ToInt32(equations);
                tried = true;
            }
            else
            {
                Console.WriteLine("Invalid input please try again.");
            }
        }
        switch (equation)
        {
            case 1:
                addition(var1, var2, ans);
                break;
            case 2:
                subtract(var1, var2, ans);
                break;
            case 3:
                divide(var1, var2, ans);
                break;
            case 4:
                multiplication(var1, var2, ans);
                break;
        }
    }
    static void divide(int var1, int var2, int ans)
    {
        if (!(var2 == 0))
        {
            ans = var1 / var2;
        }
        else
        {
            Console.WriteLine("Cannot divide by zero");
        }
        Console.WriteLine(ans);
    }
    static void subtract(int var1, int var2, int ans)
    {
        ans = var1 - var2;
        Console.WriteLine(ans);
    }
    static void addition(int var1, int var2, int ans)
    {
        ans = var1 + var2;
        Console.WriteLine(ans);
    }
    static void multiplication(int var1, int var2, int ans)
    {
        ans = var1 * var2;
        Console.WriteLine(ans);
    }
}
