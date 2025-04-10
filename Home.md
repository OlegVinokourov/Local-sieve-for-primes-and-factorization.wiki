# Алгоритм решета для поиска простых чисел и факторизации на промежутке [x^2; (x+1)^2)

## Описание проблематики
Обычно для понимания поиска простых чисел и факторизации (разложение на составные числа) используется решето Эратосфена как интуитивно понятное.
Остальные методы факторизации целых чисел используют более быстрые подходы, но все они работают на пространстве [2; N), то есть всегда учитываются какие-то произвольные натуральные числа, меньшие N.

## Новое решето факторизации на локальном блоке данных
Предлагается новый подход к факторизации.
Суть его простыми словами в следующем:

1. Выделяем блок данных между двумя соседними квадратами целых чисел x^2 <= n < (x=1)^2 -это простая операция с квадратным корнем n.
2. Число n представляем в виде n = n^2 + k, где 0 <= k <= 2 * x (_очевидно_)
3. Для каждого числа проводим операцию перебора множителей - но только не начиная с 2, а начиная с x. Если фиксируем, что остаток k=0, добавляем в массив значение инкремента (x - c), с меняется с 0 до (x-2). Следовательно, по перечню всех значений в массиве можно восстановить значение одного из множителей.
4. PROFIT!!!

Пример кода - для понимания как это работает
```python
def primeTest(num):
# Negative numbers, 0 and 1 are not primes
    if num < 1:
        return False
    # Iterate from 2 to n // 2
    for i in range(2, (num // 2) + 1):
            # If num is divisible by any number between
            # 2 and n / 2, it is not prime
            if (num % i) == 0:
                return False
    return True

def inRed(prt):
    return f"\033[91m{prt}\033[00m"

def inGreen(prt):
    return f"\033[92m{prt}\033[00m"

def checkBounds(size, x):
    if x < 0 or x >= size:
        return False
    return True

import math

hops = [1000]

for n in range(29, 30, 1):
    # Calculating base square number n^2
    base_sqr = n * n
    # Calculating next square number (n+1)^2
    sqr_next = (n+1) * (n+1)
    print(inGreen("Base=["), base_sqr, ", ", sqr_next, ")")
    for k in range(base_sqr, sqr_next):
        # начинаем разложение с базового квадрата min((k-n^2))
        x = n
        z = k % x
        h = 0
        lineage = f"({x}*{k//x}{z:+}) "
        hops = ""

        isPrimeNotFinded = True

        while(x > 1):
            if z == 0:
                hops += f"{h}, "
                isPrimeNotFinded = False
            x -= 1
            z = k % x
            lineage += f"({x}*{k//x}{z:+}) "
            h += 1

        if isPrimeNotFinded:
            if not primeTest(k):
                raise Exception("Error - is not prime!")
            hops = str(h)
            # print(inRed(k), hops, "-> ", lineage) # verbose
            print(inRed(k), hops) # only pattern
        else:
            if primeTest(k):
                raise Exception("Error - is prime!")
            # print(k, hops, "-> ", lineage) # verbose
            print(k, hops) # only pattern
```

Если посмотреть результат работы на любом блоке, сразу бросается в глаза закономерность - два цикла, начинающихся с 0, пример:
```
Base=[ 36 ,  49 )
36 0, 4, 6, 8, 
37 10
38 9, 
39 7, 
40 3, 5, 9, 
41 10
42 1, 7, 9, 
43 10
44 5, 9, 
45 3, 7, 
46 9, 
47 10
48 1, 5, 7, 9, 
Base=[ 49 ,  64 )
49 0, 
50 5, 11, 
51 9, 
52 7, 11, 
53 12
54 3, 9, 11, 
55 5, 
56 1, 7, 11, 
57 9, 
58 11, 
59 12
60 3, 5, 7, 9, 11, 
61 12
62 11, 
63 1, 9, 
```