Код в репозитории: [1_two_sum.py](https://github.com/solveyga/study_Python/blob/main/byLeetCode/1_two_sum.py).

[Задача на LeetCode](https://leetcode.com/problems/two-sum/description/).

### Разбор

<details>
<summary><b>Признаки задачи:</b></summary>

- Поиск пары чисел, сумма которых равна target → вычитание
- Доступ к обработанным числам -> словарь
</details>

<details>
<summary><b>Выбор структуры данных и алгоритма:</b></summary>

- Словарь `{число: индекс}` для хранения ранее встреченных элементов
- Алгоритм: если искомое слагаемое есть в словаре, вернуть его. Если нет - добавить в словарь текущий элемент num.
- Сложность линейного прохода O(n).
</details>