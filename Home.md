## Класс FuzzyLogicSystem

Расположение: **fuzzySet.js**

### Пример использования

Построим систему нечеткой логики для задачи изменения скорости груза.

**Конструктор:**
~~~javascript
var flSystem = new FuzzyLogicSystem();
~~~
**Добавление входных множеств:**

Чтобы задать систему, определяющую расстояние до палубы, как на рисунке, нужно выполнить следующие действия:
![example.png](https://github.com/xamgore/port-crane/blob/master/assets/example.png)

~~~javascript
flSystem.addInputSet("Близко", new FuzzyInterval(0, 0, 5, 10));    //трапеция
flSystem.addInputSet("Средне", new FuzzyNumber(5, 10, 15));        //треугольник
flSystem.addInputSet("Далеко", new FuzzyInterval(10, 15, 20, 20)); //трапеция
~~~

**Добавление выходных множеств**

Система, определяющая изменение скорости груза. Задается аналогично.
~~~javascript
flSystem.addOutputSet("Медленно", new FuzzyInterval(0, 0, 5, 10));
flSystem.addOutputSet("Быстро", new FuzzyInterval(5, 10, 15, 15));
~~~

**Определение правил**
~~~javascript
flSystem.setRule("Близко", "Медленно"); //Если расстояние == "Близко", то изменение скорости = "Медленно"
flSystem.setRule("Средне", "Медленно");
flSystem.setRule("Далеко", "Быстро");
~~~

**Задание точности**

Точность определяется количеством прямоугольников, на которые разбивается выходная система при вычислении площадей.

_Больше прямоугольников => выше точность._
~~~javascript
flSystem.setAccuracy(100);
~~~

**Получение данных**

Предположим, что система настроена. Чтобы получить изменение скорости, при условии что до палубы 9 метров, достаточно сделать следующее:

~~~javascript
var result = flSystem.calc(9);
~~~