### SelectSort.

Находим **наименьший элемент** массива и переставляем его на **первое** место. 
**Среди оставшихся** элементов(начиная со 2-ого) находим **наименьший элемент** и переставляем его на **второе** место в массиве.
**Среди оставшихся** элементов(начиная с 3-ого) делаем тоже самое.

Трудоемкость:

**Пересылки: М = 3(n-1)**
**Сравнения: С = (n^2 - n)/2**

Метод **не зависит от исходной упорядоченности массива** и **не устойчив**.
Квадратичная трудоемкость **O(n^2), n -> inf**. 

***

Find **the smallest element** of the array and move it to the **first** place.
**Among the remaining elements** (starting from the 2nd), we find the **smallest element** and rearrange it to the **second** place in the array.
**Among the remaining elements** (starting from the 3rd), we do the same.

Labor intensity:

**Shipments: M = 3 (n-1)**
**Comparisons: C = (n ^ 2 - n) / 2**

The method **does not depend on the initial ordering of the arra**y and **is not stable**.
Quadratic complexity **O (n ^ 2), n -> inf**.
