## Метод сопряжённых градиентов (для решения СЛАУ)
Метод сопряженных градиентов — численный метод решения систем линейных алгебраических уравнений, является итерационным методом Крыловского типа.
### Постановка задачи
Пусть дана система линейных уравнений: ![](https://upload.wikimedia.org/math/8/1/e/81e6d45a28385d9454465ee4551bd9c7.png). Причём матрица системы — это действительная матрица, обладающая следующими свойствами: ![](https://upload.wikimedia.org/math/b/f/8/bf8506db9595deecff4ea10c3c1a4c09.png) то есть это симметричная положительно определённая матрица. Тогда процесс решения СЛАУ можно представить как минимизацию следующего функционала:

![](https://upload.wikimedia.org/math/f/5/5/f55ed1ef418d695c827ce4ddbb236015.png)

Минимизируя данный функционал, используя подпространства Крылова, получаем алгоритм метода сопряженных градиентов.
###Алгоритм
Подготовка перед итерационным процессом

1.Выберем начальное приближение ![](https://upload.wikimedia.org/math/5/9/b/59b95a7f867ce9d4e0f0b5f86f1260ff.png)

2.![](https://upload.wikimedia.org/math/2/0/a/20a43eebc094b12008d5ddbc55e642ee.png)

3.![](https://upload.wikimedia.org/math/2/c/6/2c65a85fb3c40c978255d7f7d7fca207.png)

k-я итерация метода[1]

1.![](https://upload.wikimedia.org/math/d/c/c/dcca8e145db0e0e8eff8cd65c2abdef8.png)

2.![](https://upload.wikimedia.org/math/7/d/6/7d6986d6894a9a6e9e97e8dcbfd90df5.png)

3.![](https://upload.wikimedia.org/math/9/9/b/99b120b2b2c0373b88e7ea5383ebaa6b.png)

4.![](https://upload.wikimedia.org/math/4/c/a/4ca2def8efc47f3bafd160934b4aebd3.png)

5.![](https://upload.wikimedia.org/math/b/8/5/b85d50206594df36987d5ae8d7bf78ff.png)

###Критерий остановки
Поскольку минимизируемый функционал квадратичный, то процесс должен дать ответ на n-й итерации, однако при реализации метода на компьютере существует погрешность представления вещественных чисел, в результате чего может потребоваться и больше итераций. Так же оценивать точность можно по относительной невязке ![](https://upload.wikimedia.org/math/e/e/5/ee5029cdf4f1a1a200d1f996db73b371.png), и прекращать итерационный процесс когда невязка станет меньше заданного числа.

###Алгоритм для предобусловленной системы
Пусть предобусловленная система имеет вид:  ![](https://upload.wikimedia.org/math/6/e/3/6e30884525f490fa8f72a4e40213f2ca.png ), тогда алгоритм метода для такой системы можно записать следующим образом:

Подготовка перед итерационным процессом

1. Выберем начальное приближение ![](https://upload.wikimedia.org/math/5/9/b/59b95a7f867ce9d4e0f0b5f86f1260ff.png)

2. ![](https://upload.wikimedia.org/math/2/b/e/2bea3f3ce71301386f293d02304f5ff0.png)

3.![](https://upload.wikimedia.org/math/2/c/6/2c65a85fb3c40c978255d7f7d7fca207.png)

4.![](https://upload.wikimedia.org/math/f/8/5/f850898bc7b1b406f3b6271ea03b82fd.png)

k-я итерация метод

1.![](https://upload.wikimedia.org/math/1/4/1/1411c4ccf6f76d4d3e16d237f73386ba.png)

2.![](https://upload.wikimedia.org/math/b/a/2/ba2233c6312d184cb96ed65ca50e417e.png)

3.![](https://upload.wikimedia.org/math/c/b/8/cb898a98cae861cbd3585b890b06aafe.png)

4.![](https://upload.wikimedia.org/math/4/c/a/4ca2def8efc47f3bafd160934b4aebd3.png)

5.![](https://upload.wikimedia.org/math/b/8/5/b85d50206594df36987d5ae8d7bf78ff.png)

После итерационного процесса

![](https://upload.wikimedia.org/math/0/3/e/03e95af0b81a9e6d2615510fe95e84dc.png)

###Критерий останова
* те же
* ![](https://upload.wikimedia.org/math/2/3/8/2387bcaf22e009d82269c2355efa4331.png)
* ![](https://upload.wikimedia.org/math/f/5/0/f50fdf8ddf2ef637e030e1bf2697706b.png)

###Особенности
* работает только с симметричными матрицами
* от матрицы требует только возможность умножать её на вектор
* используется для решения конечноэлементых СЛАУ


Основной материал взят с источника https://ru.wikipedia.org/wiki/Метод_сопряжённых_градиентов_(для_решения_СЛАУ)
__________________________________________________________________________________________________________________________
## Метод бисопряжённых градиентов
Метод бисопряжённых градиентов (англ. Biconjugate gradient method, BiCG) — итерационный численный метод решения СЛАУ крыловского типа. Является обобщением метода сопряжённых градиентов.
###Постановка задачи
Пусть дана система линейных алгебраических уравнений вида: ![](https://upload.wikimedia.org/math/8/1/e/81e6d45a28385d9454465ee4551bd9c7.png). В отличие от МСГ на матрицу не накладывается условие самосопряжённости, то есть возможно, что  ![](https://upload.wikimedia.org/math/9/8/6/9861aad4849d7dd496f95e7aea418422.png) . Для действительной матрицы это означает, что матрица может быть несимметричной.
###Алгоритм для действительных матриц
Подготовка перед итерационным процессом

1.Выберем начальное приближение ![](https://upload.wikimedia.org/math/5/9/b/59b95a7f867ce9d4e0f0b5f86f1260ff.png)

2.![](https://upload.wikimedia.org/math/2/0/a/20a43eebc094b12008d5ddbc55e642ee.png)

3.![](https://upload.wikimedia.org/math/a/3/9/a3989c0929b7ae6095fb17dbcb58f26c.png)

4.![](https://upload.wikimedia.org/math/2/c/6/2c65a85fb3c40c978255d7f7d7fca207.png)

5.![](https://upload.wikimedia.org/math/3/b/3/3b3d5877ba812e2e1f5718bb9fc82876.png)

k-я итерация метода

1.![](https://upload.wikimedia.org/math/7/d/2/7d25c1ac38affdd39093015e82cb3586.png)

2.![](https://upload.wikimedia.org/math/7/d/6/7d6986d6894a9a6e9e97e8dcbfd90df5.png)

3.![](https://upload.wikimedia.org/math/b/f/c/bfca77fb8906fc6b7ceb3269b96d69bc.png)

4.![](https://upload.wikimedia.org/math/d/9/0/d905fd50ed26ee37fc68fc0e965b866d.png)

5.![](https://upload.wikimedia.org/math/8/6/6/866725c302fdd73a402ebecfd757d66b.png)

6.![](https://upload.wikimedia.org/math/b/8/5/b85d50206594df36987d5ae8d7bf78ff.png)

7.![](https://upload.wikimedia.org/math/0/8/5/08564e3216129c0af10088854f97e3d2.png)

###Алгоритм для предобусловленной системы
Пусть дана предобусловленная система ![](https://upload.wikimedia.org/math/4/f/1/4f14c108dcbc8c6d703a97a0c3c3c973.png)

Подготовка перед итерационным процессом

1.Выберем начальное приближение ![](https://upload.wikimedia.org/math/5/9/b/59b95a7f867ce9d4e0f0b5f86f1260ff.png)

2.![](https://upload.wikimedia.org/math/b/1/9/b190862f97e5c99479e7e09c0a2a5eea.png)

3.![](https://upload.wikimedia.org/math/5/9/b/59bcd686edfc6d3b6a9ba4dfee917d98.png)

4.![](https://upload.wikimedia.org/math/a/3/9/a3989c0929b7ae6095fb17dbcb58f26c.png)

5.![](https://upload.wikimedia.org/math/2/c/6/2c65a85fb3c40c978255d7f7d7fca207.png)

6.![](https://upload.wikimedia.org/math/3/b/3/3b3d5877ba812e2e1f5718bb9fc82876.png)

k-я итерация метода

1.![](https://upload.wikimedia.org/math/a/4/e/a4ecdfd1b95b43b2cbcd5ca10a289ea9.png)

2.![](https://upload.wikimedia.org/math/b/a/2/ba2233c6312d184cb96ed65ca50e417e.png)

3.![](https://upload.wikimedia.org/math/5/4/6/5465a5bc5c7d0b812e41d0e106abd518.png)

4.![](https://upload.wikimedia.org/math/2/8/9/289ed0065d594c3a5d2d8325dbd8631b.png)

5.![](https://upload.wikimedia.org/math/8/6/6/866725c302fdd73a402ebecfd757d66b.png)

6.![](https://upload.wikimedia.org/math/b/8/5/b85d50206594df36987d5ae8d7bf78ff.png)

7.![](https://upload.wikimedia.org/math/0/8/5/08564e3216129c0af10088854f97e3d2.png)

После итерационного процесса

![](https://upload.wikimedia.org/math/8/7/5/87564cc0bbc10376d393d73d825589f0.png)
### Критерий остановки итерационного процесса
* по числу итераций
* по невязке
* по отличию приближений

### Особенности
* дополнительно следует ограничивать сверху число итераций
* BiCG является неустойчивым

Основной материал взят с источника https://ru.wikipedia.org/wiki/Метод_бисопряжённых_градиентов
___________
##Стабилизированный метод бисопряжённых градиентов
Стабилизированный метод бисопряжённых градиентов (англ. Biconjugate gradient stabilized method, BiCGStab) — итерационный метод решения СЛАУ крыловского типа. Сходится быстрее, чем обычный метод бисопряженных градиентов.
###Алгоритм
Подготовка перед итерационным процессом

1.Выберем начальное приближение ![](https://upload.wikimedia.org/math/5/9/b/59b95a7f867ce9d4e0f0b5f86f1260ff.png)

2.![](https://upload.wikimedia.org/math/2/0/a/20a43eebc094b12008d5ddbc55e642ee.png)

3.![](https://upload.wikimedia.org/math/9/0/c/90ce47484957af53a84a9316637a06bc.png)

4.![](https://upload.wikimedia.org/math/e/1/8/e1856148e45ac550a347922e0cd293e7.png)

5.![](https://upload.wikimedia.org/math/6/b/0/6b0f39bc8ee0596167341f2a5c1849cf.png)

k-я итерация метода

1.![](https://upload.wikimedia.org/math/0/0/7/0071af1b6100aa80efd1180dca589ba6.png)

2.![](https://upload.wikimedia.org/math/7/a/e/7aeb982ede8dd4bec121836a2127d8d6.png)

3.![](https://upload.wikimedia.org/math/b/b/0/bb071b9f4355d2e48e2be64962f933ab.png)

4.![](https://upload.wikimedia.org/math/8/7/d/87dfdd90ce4f4d23a34c3568c1ae8da6.png)

5.![](https://upload.wikimedia.org/math/f/e/5/fe577645a06c645a83a6a8205d0d59ac.png)

6.![](https://upload.wikimedia.org/math/4/3/5/4355926b5dfb1c334857510b66fe032e.png)

7.![](https://upload.wikimedia.org/math/3/0/2/302755e1241413855e0d04105589d299.png)

8.![](https://upload.wikimedia.org/math/3/0/2/302755e1241413855e0d04105589d299.png)

9.![](https://upload.wikimedia.org/math/2/4/5/245f4c51bd3ba62ced965deb6688a030.png)

10.![](https://upload.wikimedia.org/math/0/9/a/09aed422f55cb11eafe171450cbbf05a.png)

###Критерий остановки итерационного процесса
* ![](https://upload.wikimedia.org/math/9/2/6/9265e1a857302b3a11c383411a4a53e4.png)
* ![](https://upload.wikimedia.org/math/8/4/f/84f882173de86000948cd0bc093120f9.png)
* ![](https://upload.wikimedia.org/math/e/d/a/edaca7654c33ef14e9e3d76b4998bfd4.png)< ![](https://upload.wikimedia.org/math/f/0/3/f03a40d55b36b2e189d6f754eaf94598.png)

___________

## Метод Якоби
Метод Якоби — разновидность метода простой итерации для решения системы линейных алгебраических уравнений.
###  Постановка задачи
Возьмём систему линейных уравнений:
![](https://upload.wikimedia.org/math/e/9/c/e9c8a216f3d7156ee5469f94af04c91d.png),где 

![](https://upload.wikimedia.org/math/b/2/b/b2b2d6da124010e3612f192b6b7cfa7b.png)

Или 

![](https://upload.wikimedia.org/math/6/a/4/6a4dc837d245851d821cca94629d95be.png)

### Описание метода
Для того, чтобы построить итеративную процедуру метода Якоби, необходимо провести предварительное преобразование системы уравнений ![](https://upload.wikimedia.org/math/e/9/c/e9c8a216f3d7156ee5469f94af04c91d.png) к итерационному виду ![](https://upload.wikimedia.org/math/e/9/e/e9edccdd875ed18ec08cd7e314a306e0.png). 
Оно может быть осуществлено по одному из следующих правил:
* ![](https://upload.wikimedia.org/math/a/c/7/ac75bf8dbfb44ddb10150265fa780ebf.png)

* ![](https://upload.wikimedia.org/math/3/e/1/3e11c3f28d2dc751aba3737020929637.png)

* ![](https://upload.wikimedia.org/math/9/0/9/909dd347fc07fb766b1b38e731c5bf64.png)

где в принятых обозначениях D означает матрицу, у которой на главной диагонали стоят соответствующие элементы матрицы A, а все остальные нули; тогда как матрицы U и L содержат верхнюю и нижнюю треугольные части A, на главной диагонали которых нули, E — единичная матрица.
Тогда процедура нахождения решения имеет вид:
![](https://upload.wikimedia.org/math/2/d/c/2dc7c630bf09c99759235ea2f00fdf86.png)

Или в виде поэлементной формулы:
![](https://upload.wikimedia.org/math/f/4/8/f48d1c134d8f1a4957516a0341e22aa7.png)

где k счётчик итерации.

В отличие от метода Гаусса-Зейделя мы не можем заменять ![](https://upload.wikimedia.org/math/c/0/2/c029bf0e28deb171e8eef8ef78db7799.png) на ![](https://upload.wikimedia.org/math/0/a/a/0aaf0b2dd813bf816604c97ef881a7d4.png) в процессе итерационной процедуры, так как эти значения понадобятся для остальных вычислений. Это наиболее значимое различие между методом Якоби и методом Гаусса-Зейделя решения СЛАУ. Таким образом на каждой итерации придётся хранить оба вектора приближений: старый и новый.
Условие сходимости
Приведем достаточное условие сходимости метода.
Теорема
Пусть ![](https://upload.wikimedia.org/math/c/6/3/c639dc4af02586e8e2046b9e87fd2de6.png). Тогда при любом выборе начального приближения ![](https://upload.wikimedia.org/math/d/b/8/db8d690e9618429e0be9f607bed71aac.png):

1. метод сходится;

2. скорость сходимости метода равна скорости сходимости геометрической прогрессии со знаменателем ![](https://upload.wikimedia.org/math/2/b/9/2b972ab195d3682d91e98d35a5fac4ff.png)

3. верна оценка погрешности: ![](https://upload.wikimedia.org/math/e/4/3/e43cb23dd39ed6c5238f560629639ac6.png)

### Условия выхода из итерационного процесса:
* выход по относительной невязке
* защита от зацикливания: k>maxiter,где k – максимальное количество итераций.

Основной материал взят с источника https://ru.wikipedia.org/wiki/Метод_Якоби.

__________________________________________________________________________________________________________________________
## Метод Гаусса-Зейделя
Метод Гаусса—Зейделя -  является классическим итерационным методом решения 
системы линейных уравнений.
###  Постановка задачи
Возьмём систему линейных уравнений:
![](https://upload.wikimedia.org/math/e/9/c/e9c8a216f3d7156ee5469f94af04c91d.png),где 

![](https://upload.wikimedia.org/math/b/2/b/b2b2d6da124010e3612f192b6b7cfa7b.png)

Или 

![](https://upload.wikimedia.org/math/7/1/1/7111fdedb3f2bc8144cc632301d13ca7.png)

И покажем, как её можно решить с использованием метода Гаусса-Зейделя.
### Описание метода
Чтобы пояснить суть метода, перепишем задачу в виде:
![](https://upload.wikimedia.org/math/f/f/c/ffc29ef04acd8c6bfaa2d246d09aa1ff.png)

Здесь в j-м уравнении мы перенесли в правую часть все члены, содержащие 
![](https://upload.wikimedia.org/math/0/5/e/05e42209d67fe1eb15a055e9d3b3770e.png) , 
для i > j. 
Эта запись может быть представлена: 
![](https://upload.wikimedia.org/math/f/8/4/f840827e0f20fffdc7e3a92aa61dc16a.png)

где в принятых обозначениях D означает матрицу, у которой на главной диагонали 
стоят соответствующие элементы матрицы A, а все остальные нули; тогда как матрицы 
U и L содержат верхнюю и нижнюю треугольные части A, на главной диагонали которых нули.

Итерационный процесс в методе Гаусса-Зейделя строится по формуле
![](https://upload.wikimedia.org/math/8/6/b/86b0bf3aae4e36d1dc61fcb8b9a372ab.png)
после выбора соответствующего начального приближения ![](https://upload.wikimedia.org/math/c/4/d/c4d72a6234cc21b05a7a34aecf750fcc.png)

Метод Гаусса-Зейделя можно рассматривать как модификацию метода Якоби. 
Основная идея модификации состоит в том, что новые значения 
![](https://upload.wikimedia.org/math/f/c/e/fcefad48a04f28cf345990557762b762.png) 
используются здесь сразу же по мере получения, в то время как в методе Якоби 
они не используются до следующей итерации:
![](https://upload.wikimedia.org/math/6/e/f/6ef8f9e86d3a87a0a8776a317f1b753a.png)

Таким образом, i-тая компонента (k+1)-го приближения вычисляется по формуле:
![](https://upload.wikimedia.org/math/0/c/8/0c8d49603711aadd8856e2a50394538c.png)

###Условия окончания

Условия выхода из итерационного процесса для рассмотренных методов:
* выход по относительной невязке
* защита от зацикливания: k > maxiter , maxiter – максимальное количество итераций.

__________________________________________________________________________________________________________________________
##Локально-Оптимальная схема
Безусловно, кроме адаптации метода сопряжённых градиентов существуют
 и специальные методы, применимые к СЛАУ с несимметричными матрицами.
Одним из таких методов и является ЛОС.

### Алгоритм
Выбирается начальное приближение ![](https://upload.wikimedia.org/math/4/5/0/450724c03070f90f091a452d9625fdc9.png)и полагается
![](http://files3.vunivere.ru/workbase/00/05/67/97/images/image105.png)
###Критерий остановки
Процесс заканчивается, если величина ![](http://files3.vunivere.ru/workbase/00/05/67/97/images/image106.png)
(квадрат нормы невязки) стала достаточно малой. При этом квадрат нормы
невязки можно вычислять с помощью рекуррентного соотношения 
![](http://files3.vunivere.ru/workbase/00/05/67/97/images/image107.png)
###Алгоритм для предобусловленной системы
Можно показать, что при использовании матриц неполной
факторизации L и U (соответственно нижняя и верхняя треугольные матрицы неполной факторизации исходной матрицы
A ), локально оптимальная схема применяется к СЛАУ: 

![](http://files3.vunivere.ru/workbase/00/05/67/97/images/image109.png) 

 И тогда алгоритм преобразуется к следующему виду:

![](http://files3.vunivere.ru/workbase/00/05/67/97/images/image117.png)

________________________________________
##Метод GMRES
Метод GMRES – один из наиболее надёжно сходящихся итерационных методов решения конечноэлементных СЛАУ с несимметричными разреженными матрицами.
Приведём схему этого метода, использующую предобусловливание СЛАУ неполной факторизацией с матрицами S и Q, то есть для решения СЛАУ вида
 
![](http://puu.sh/n8laC/9914d5fedd.png)

Выбирается начальное приближение и полагается
 
![](http://puu.sh/n8lbH/366c2d3a40.png)

Далее для k=1,2,… выполняются итерации метода.
Пусть V,H – матрицы размерности n x m и (m+1) x m соответственно, m – глубина метода.
Введём обозначение: ![](http://puu.sh/n8lct/b9c7a43cf3.png)– i-й столбец матрицы V.

![](http://puu.sh/n8lcO/4e42a750fd.png)

Для j = 1,2,…,m (для каждой k-й итерации):

![](http://puu.sh/n8let/870b07432e.png)

Если 

![](http://puu.sh/n8lWD/be00d3ad62.png),
то заканчиваем процесс построения матрицы H и полагаем m=j,
иначе 

![](http://puu.sh/n8lfO/e3c694530d.png)

Далее определяем    ![](http://puu.sh/n8lg3/3da028dc74.png):

![](http://puu.sh/n8lgu/3bd750492b.png) (вектор размерности m+1).
Обозначим ![](http://puu.sh/n8lhY/d74d34986d.png)– решение задачи наименьших квадратов:

![](http://puu.sh/n8n7X/a03b7e507b.png)

Итерации продолжаются до тех пор, пока норма вектора ![](http://puu.sh/n8lju/1e80e0858a.png) больше заданной точности в совокупности с ограничением на максимальное число итераций.

Решение задачи наименьших квадратов.

Приводим матрицу H к верхнетреугольному виду с помощью следующих преобразований:

![](http://puu.sh/n8lkj/f157f200ae.png) - матрица вращения (m+1) х (m+1).

![](http://puu.sh/n8lmC/e70dfcb768.png)

Пусть:

![](http://puu.sh/n8lo3/366af02efc.png) - матрица размерности m x m, полученная отбрасыванием последней строки из матрицы ![](http://puu.sh/n8lqu/f586ad5f55.png)

![](http://puu.sh/n8lr8/cd697cd95f.png) - вектор размера m+1, полученный из ![](http://puu.sh/n8lrG/b562c9357c.png) умножением на него слева матриц ![](http://puu.sh/n8luu/963ebfd3d4.png),i = 1,2,…,m+1;

![](http://puu.sh/n8lv3/ae06ec2c81.png) – вектор размера m, полученный из ![](http://puu.sh/n8lr8/cd697cd95f.png) отбрасыванием последнего элемента.
Тогда решением задачи наименьших квадратов будет вектор, полученный из решения следующей СЛАУ:

![](http://puu.sh/n8lvD/cd7d307c1d.png)