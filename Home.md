# Алгоритмы сортировки 

Сравнение алгоритмов сортировки в данном проекте происходит следующим образом : генерируется массив заданной длинны, состоящий из целочисленных значений в диапазоне от 0 до 3-х миллиардов, сортированный как в обе стороны, так и случайный образом. Каждый массив подается в функцию, отдельно разработанную для каждой сортировки, также запускается таймер для определения интервала работы алгоритма. Фактическое время работы каждого из алгоритмов зафиксированы и представлены в очете sortingReport.txt и на графиках ниже.

**Сортировка выбором**

| Кол-во элементов, n| 100 | 500  | 1000 | 5000 | 10000| 50000|100000|
| ------------------ |:---:| ----:|-----:|-----:|-----:|-----:|-----:|
| Худший случай, мс  | 1   |   4  |     1|   13 |   56 |  1349|  4864|
| Лучший случай, мс  | 0   |   0  |     0|    9 |   34 |   830|  3360|
| Средний случай, мс | 0   |   1  |     1|   11 |   36 |   846|  3508|

![alt text](https://4.downloader.disk.yandex.ru/disk/6dc871ee0bb5665b952558919cc5e16b78da9aa8b8ec743f7b71d1d75873df63/5a5ba920/9Ks_sHpv0WTyny6h8Wn7spMubiE5uczBMZ_V7EJCZI-lz2H1kHCR2zUdZOzZn_3Hvx_5jY-VxapW91LQjxC0Bg%3D%3D?uid=431152154&filename=chart.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=16906&hid=e90e572a7c4c08aa600327c0964cc0cb&media_type=image&tknv=v2&etag=44b9ed225a583b334d7d77676f69e0f7)

* Худшее время	О(n^2)
* Лучшее время	О(n)
* Среднее время	О(n^2)

**Выводы:**

Асимтотическая оценка экспериментальных данных совпадает с теоретическими: во всех случаях O(n2). Из графика видно что коэффициент при n больше все же у реверсивного массива.


**Сортировка вставками**

| Кол-во элементов, n| 100 | 500  | 1000 | 5000 | 10000| 50000|100000|
| ------------------ |:---:| ----:|-----:|-----:|-----:|-----:|-----:|
| Худший случай, мс  | 1   |   3  |     1|   7  |   29 |  827 |  3561|
| Лучший случай, мс  | 0   |   0  |     0|    0 |    0 |     0|     1|
| Средний случай, мс | 0   |   1  |     1|    4 |   14 |   413|  1706|

![alt text](https://3.downloader.disk.yandex.ru/disk/33021185c0f35d107654f8b130389b4243194530f2f7c9f0d3403089d5af4472/5a5baa6f/9Ks_sHpv0WTyny6h8Wn7sknLhk29bdG6JyG2XvGPy_lnbpkrE2oaLDFfRhWDk4gcOitt5jugYToLjR3022gjUA%3D%3D?uid=431152154&filename=chart-3.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=14284&hid=7d56e4532239ddc34883ee44cc377070&media_type=image&tknv=v2&etag=181569611bcbb1d96b6e27c909323df5)

* Худшее время	О(n^2)
* Лучшее время	О(n)
* Среднее время	О(n^2)


**Сортировка Шелла**

| Кол-во элементов, n| 100 | 500  | 1000 | 5000 | 10000| 50000|100000|
| ------------------ |:---:| ----:|-----:|-----:|-----:|-----:|-----:|
| Худший случай, мс  | 0   |   0  |     0|   0  |   1  |    6 |  14  |
| Лучший случай, мс  | 0   |   0  |     0|    0 |    0 |     0|     1|
| Средний случай, мс | 0   |   0  |     0|    0 |   0  |   0  |  2   |

![alt text](https://1.downloader.disk.yandex.ru/disk/c49c31edb773fc9c29667afd81a703081547ef00027d3e29e4fcf39bce2b8bcb/5a5bac20/9Ks_sHpv0WTyny6h8Wn7sscpuvGtha8S-RAjC61486OokKV44RFVr9Zq-2Uxv0cZZ4z-6x_QEb6y0ymoeIV8xA%3D%3D?uid=431152154&filename=chart-4.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=13079&hid=c158966559eb29488c2b5c29c8947566&media_type=image&tknv=v2&etag=a4b9c6bc8138368b48f1eb4a2a7eb2aa)

* Худшее время	О(n^2)
* Лучшее время	О(n * log(n)^2)
* Среднее время	зависит от выбранных шагов


**Сортировка быстрая**

| Кол-во элементов, n| 100 | 500  | 1000 | 5000 | 10000| 50000|100000|
| ------------------ |:---:| ----:|-----:|-----:|-----:|-----:|-----:|
| Худший случай, мс  | 0   |   0  |     1|   1  |   1  |    6 |  13  |
| Лучший случай, мс  | 0   |   0  |     0|    0 |    0 |     0|     1|
| Средний случай, мс | 0   |   0  |     1|    1 |   1  |   1  |  2   |

![alt text](https://3.downloader.disk.yandex.ru/disk/584ce0fa0df1bb6574dfe8a8c823f7b660aed6d3310eaee81ae589dd4a9e8d1a/5a5bad45/9Ks_sHpv0WTyny6h8Wn7skTe7Ixp-pm2wTRkTvO39rYrLJaZ2dztZLrPRv1h7nl5Llnba0LsjoyPEjrmV3o6QA%3D%3D?uid=431152154&filename=chart-5.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=14206&hid=19de133e03442e45d5bcf4949ecbcbca&media_type=image&tknv=v2&etag=e956958ca01b6954913693f1710389cc)

* Худшее время	О(n^2)
* Лучшее время	O(n log n) (обычное разделение) или O(n) (разделение на 3 части)
* Среднее время	O(n log n)


**Сортировка слиянием**

| Кол-во элементов, n| 100 | 500  | 1000 | 5000 | 10000| 50000|100000|
| ------------------ |:---:| ----:|-----:|-----:|-----:|-----:|-----:|
| Худший случай, мс  | 0   |   1  |     1|   1  |   1  |    6 |  14  |
| Лучший случай, мс  | 0   |   0  |     0|    1 |    1 |     1|     7|
| Средний случай, мс | 0   |   1  |     1|    1 |   1  |   3  |  7   |

![alt text](https://2.downloader.disk.yandex.ru/disk/6eb50edaf51d93889d56cbfcb8345bc8ccf80d9452fa0dfc43084c14c7a4c41f/5a5bae28/9Ks_sHpv0WTyny6h8Wn7sk0Ps5Iv1BIc3ggfhkLkGvo1f5Yq6bSmjsIboVb437HRXG3hLjHi59LChwrN3Cctnw%3D%3D?uid=431152154&filename=chart-6.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=17186&hid=2dcf32c96abe03f3aeacb277305f8cdd&media_type=image&tknv=v2&etag=44f064f42176b2cb38f90b8bb3e01fbf)

* Худшее время	O(n log n)
* Лучшее время	O(n log n) 
* Среднее время	O(n log n)


**Сортировка поразрядная**

| Кол-во элементов, n| 100 | 500  | 1000 | 5000 | 10000| 50000|100000|
| ------------------ |:---:| ----:|-----:|-----:|-----:|-----:|-----:|
| Худший случай, мс  | 0   |   1  |     1|   3  |   5  |   25 |  50  |
| Лучший случай, мс  | 0   |   0  |     0|    2 |    4 |    25|    48|
| Средний случай, мс | 0   |   0  |     1|    3 |   5  |  25  | 49   |

![alt text](https://3.downloader.disk.yandex.ru/disk/7330b9a96244af6371dd2a06ba4f25128fd5144f886ea1936ae3945de8661c33/5a5baed2/9Ks_sHpv0WTyny6h8Wn7stb7e9_3EFvPCEEEya-ow1t03XoQAOZpNuVgCYiWT4i9sinyVDEiiE04MpqAitNNNg%3D%3D?uid=431152154&filename=chart-7.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&fsize=17543&hid=52214ebfab31dbab1f62dd4f89735bea&media_type=image&tknv=v2&etag=376de82e5d9047e0b8c7b5a8948aeccb)
