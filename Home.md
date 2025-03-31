# Wiki для Simply-DLL

Эта wiki предоставляет документацию для библиотеки `Simply-DLL`, простой C# DLL, предоставляющей сложные математические функции. Она включает информацию о назначении библиотеки, установке, использовании, документацию по методам, примеры и настройку CI/CD.

## Обзор

Simply-DLL - это C# Dynamic Link Library (DLL), предлагающая базовые математические функции.
Эта библиотека предоставляет функциональность для вычисления факториалов, проверки чисел на простоту и нахождения членов арифметической прогрессии.

**Назначение:**

Эта DLL предназначена в качестве простого примера для изучения того, как создавать и использовать DLL в C#. Она может использоваться в приложениях, где требуются эти математические операции.

**Основные возможности:**

•   Вычисляет факториал числа.
•   Определяет, является ли число простым.
•   Вычисляет конкретный член в арифметической прогрессии.

## Установка и использование

1.  **Клонируйте репозиторий:**

```
bash
  git clone [your-repository-url]
```

2. Соберите DLL:
  * Откройте решение в Visual Studio или другой .NET IDE.
  * Соберите проект в конфигурации Release. DLL будет находиться в папке bin\Release (или bin\Debug, если вы собираете в Debug).

3. Добавьте ссылку на DLL: В вашем C# проекте добавьте ссылку на файл Simply-DLL.dll.

4. Используйте библиотеку в вашем C# коде:

  
```

using Simply_DLL;

namespace Simply_unit_test
{
    namespace Simply_DLL.Tests
    {
        public class Class1Tests
        {
            [Fact]
            public void CalculateFactorial_ValidInput_ReturnsCorrectFactorial()
            {
                // Arrange
                double numberToFactorial = 6; // Число, для которого вычисляем факториал
                double expectedResult = 720; // Ожидаемый результат

                // Act
                double actualResult = Class1.CalculateFactorial(numberToFactorial); // Фактический результат

                // Assert
                Assert.Equal(expectedResult, actualResult);
            }
        }
    }
}

```

▌Документация по методам

Этот раздел описывает методы, доступные в классе Class1.

▌CalculateFactorial

Вычисляет факториал заданного числа.

Синтаксис:


```

csharp
public static double CalculateFactorial(double number);

```

Параметры:

•  number (double): Число, для которого нужно вычислить факториал. Должно быть неотрицательным числом.

Возвращает:

•  double: Факториал входного числа.

Исключения:

•  ArgumentOutOfRangeException: Выбрасывается, если входное число number отрицательное.
•  StackOverflowException: Выбрасывается, если входное число number слишком большое, что приводит к переполнению стека.

▌IsPrime

Определяет, является ли заданное число простым.

Синтаксис:


```

csharp
public static bool IsPrime(double num);

```

Параметры:

•  num (double): Число для проверки на простоту.

Возвращает:

•  bool: true, если число простое; иначе, false.

Исключения:

•  ArgumentOutOfRangeException: Выбрасывается, если входное число num отрицательное.

▌ArithmeticProgressionTerm

Вычисляет конкретный член в арифметической прогрессии.

Синтаксис:


```

csharp
public static double ArithmeticProgressionTerm(int termNumber, double firstTerm, double commonDifference);

```

Параметры:

•  termNumber (int): Индекс члена для вычисления (например, 1 для первого члена, 2 для второго и т.д.).
•  firstTerm (double): Первый член в арифметической прогрессии.
•  commonDifference (double): Разность между последовательными членами.

Возвращает:

•  double: Значение указанного члена в арифметической прогрессии.

Исключения:

•  DivideByZeroException: Выбрасывается, если commonDifference равен 0 и termNumber не равен 1.

▌Примеры использования

Этот раздел предоставляет примеры использования методов в библиотеке Simply-DLL.

▌Вычисление факториала


```

csharp
using Simply_DLL;

public class Example
{
  public static void Main(string[] args)
  {
    double number = 5;
    double factorial = Class1.CalculateFactorial(number);
    System.Console.WriteLine($"Факториал числа {number} равен {factorial}"); // Вывод: Факториал числа 5 равен 120
  }
}

```

▌Проверка на простоту


```

csharp
using Simply_DLL;

public class Example
{
  public static void Main(string[] args)
  {
    double number = 17;
    bool isPrime = Class1.IsPrime(number);
    System.Console.WriteLine($"{number} простое число: {isPrime}"); // Вывод: 17 простое число: True
  }
}

```

▌Арифметическая прогрессия


```

csharp
using Simply_DLL;

public class Example
{
  public static void Main(string[] args)
  {
    int termNumber = 10;
    double firstTerm = 2;
    double commonDifference = 3;
    double termValue = Class1.ArithmeticProgressionTerm(termNumber, firstTerm, commonDifference);
    System.Console.WriteLine($"{termNumber}-й член равен {termValue}"); // Вывод: 10-й член равен 29
  }
}

ChatGPT4 | Midjourney, [31.03.2025 23:45]
```

▌Запуск тестов и CI/CD

Этот раздел описывает, как запустить юнит-тесты для библиотеки Simply-DLL и как настроен CI/CD пайплайн с использованием GitHub Actions.

▌Запуск тестов

1. Перейдите в директорию тестового проекта: Откройте решение в Visual Studio или другой .NET IDE. Перейдите в тестовый проект (например, Simply_unit_test).

2. Запустите тесты:
  •  В Visual Studio: Перейдите в Test -> Test Explorer и нажмите "Run All Tests".
  •  Из командной строки:
    
```

bash
    dotnet test

```

▌CI/CD с GitHub Actions

Этот проект использует GitHub Actions для непрерывной интеграции и непрерывной доставки (CI/CD). Конфигурация workflow находится в .github/workflows/dotnet.yml.

Workflow автоматически собирает проект и запускает тесты при каждой отправке кода в ветку main или при создании pull request на ветку main.

Шаги Workflow:

1. Checkout: Извлекает код из репозитория.
2. Setup .NET: Устанавливает требуемый .NET SDK.
3. Restore dependencies: Восстанавливает NuGet пакеты.
4. Build: Собирает проект в конфигурации Release.
5. Test: Запускает юнит-тесты в конфигурации Release.

Просмотр результатов:

Вы можете просмотреть результаты выполнения workflow на вкладке "Actions" в репозитории GitHub.

```