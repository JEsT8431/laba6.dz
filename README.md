# Домашнее задание к работе 6.
## Описание

### Вариант 33

Программа проверяет, попадает ли точка с заданными координатами (x,y) в заштрихованную область на графике.
## 1. Алгоритм и блок-схема 
### Алгоритм 
1. **Начало.**
2. **Ввести** координаты \(x\) и \(y\).
3. **Проверить**, что одновременно:
   - \(y <= x + 5),
   - \(x^2 + y^2 >= 3),
   - \(x <= 0),
   - \(y >= 0).
4. **Если всё верно** — вывести «Лежит», **иначе** — «Не лежит».
5. **Конец.**
### Блок - схема

[6laba.drawio](https://github.com/user-attachments/files/35643101/6laba.drawio)
<mxfile modified="2026-11-30T20:57:11.595Z" host="mhgharieb.github.io" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/154.0.0.0 YaBrowser/26.11.0.0 Safari/537.36" etag="duRfNwa7KgJ8u-4f1_s0" version="11.1.4" type="device"><diagram id="FikkERXkcKzQXIHZFh1E" name="Page-1">5Vhbb5swFP41PK4yNhDy2LTpqqnTKlVTt0c3eMBkYmpMEvrrZ4PNJYQsWUPTbRKy7I9z7ONzBwtdJZuPHKfRZxYQakEQbCx0bUFoOxBa6gFBUSGTybQCQh4HmqgBHuIXokGg0TwOSNYhFIxREaddcMGWS7IQHQxzztZdsh+Mdk9NcUh6wMMC0z76GAciqlAfThr8lsRhZE62PX2/BBtifZMswgFbtyA0t9AVZ0xUs2RzRahSntFLxXcz8LYWjJOlOITB33wBd8nq9usiu8s/PU+C+OXxg7ZOJgpzYRLI++sl4yJiIVtiOm/QGWf5MiBqVyBXDc0dY6kEbQn+JEIU2pg4F0xCkUiofludqQ4avIqGMpbzBdkjv3EJzEMi9tChWuHSUwlLiOCF5OOEYhGvunJg7TJhTVez3rNYSgiBdm/HRhVLYdwddLeo5NJcjW3kpCVGA5UWO8J6WuAVprm+giVtMr1W4wxYUtn+xMzlOCvHed/klMpwUqZdR7EgDykudb6WEb3LcCvCBdnsN11f1ZoBuVsq0xpbN8Flm4iJWoHlg2HjdNR6rA69c0SAVBYvvin+C9csv+vtysX1prMq9OqEkYMOjBz3lZHzKuOg3Q5ejjOo3VmNTulhsPJzv3SvbbPK/JuqqVQWppRQFnKcSJ2mhMdSWsK33903L84RGOjAyPDGiozJX14b3AM93B+lNnimFmh7OuCw2nDJOS5aZKkiyIbPcafdcxBwu23AcfRyUklw0kI1/U9cyQaj+JLtbdlsMo4vQXScL/2Gfhxfcns1QV3Rgh5OVFamQple4VVBgNIPlFhlaZj6Nd3yKUtLJ/FKjicuZ6GabRq2orNz2OyM2vtt8w9IA/bwDJ1T8qCbXvTwiCVPefYmhQlOu4UJOv3CVGPtwlRXsJNXJts5c9M29VGnbbvwYN3HDbRu5arVUpy6n/MPTVHwTcqdC8dJUUPnjJpy/F7KMW2o/MKa7WxGZTQ/56yM5OaTzKQh/SXmlqOne1a1F2yx/WX9q+sP1Kiz9a/m4/xsWQK4/nvLEuZz+1xpYruTGStNDJ0zapowyn1FnvgHE4MN3l1igLvtdNmyjUnYSvk7fhGd8Y+Zc6j+/uCXmVw2P6SrsGh+66P5Lw==</diagram></mxfile>

## 2. Реализация программы
 ```c
#include <stdio.h>
#include <locale.h>

int main() {
    setlocale(LC_ALL, "RUS");
    float x, y;
    printf("Введите x и y: ");
    scanf("%f %f", &x, &y);
    if (y <= x + 5 && x * x + y * y >= 3 && x <= 0 && y >= 0)
        printf("Лежит\n");
    else
        printf("Не лежит\n");
    return 2;
}
 ```
## 3. Реализация работы программы
### Пример 1:
```
Введите x и y: -3 2
Лежит
```
### Пример 2:
```
Введите x и y: -1 1
Не лежит
```
### Пример 3: 
```
Введите x и y: -2 2
Лежит
```
### Пример 4:
```
Введите x и y: -5 5
Не лежит
```
## Информация о разработчике
Щербаков Дмитрий, бИЦТ-261
