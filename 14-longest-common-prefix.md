Код в репозитории:  [14_longest_common_prefix.py](https://github.com/solveyga/study_Python/blob/main/byLeetCode/14_longest_common_prefix.py)

[Задача на LeetCode](https://leetcode.com/problems/longest-common-prefix/description/).

### Разбор
**Признаки задачи:**
* Массив строк → работа со строками
* Префикс — общая подстрока → посимвольное сравнение

**Выбор структуры данных и алгоритма:**
* Сортировка (O(n log n)) — упорядочивает слова, упрощая поиск префикса
* Посимвольное сравнение первого и последнего слова (O(n))

Общая сложность O(n log n)