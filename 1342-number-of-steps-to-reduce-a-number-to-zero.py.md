Код в репозитории: [1342_number-of_steps_to_reduce_a_number_to_zero.py](https://github.com/solveyga/study_Python/blob/main/byLeetCode/1342_number-of_steps_to_reduce_a_number_to_zero.py)

[Задача на LeetCode](https://leetcode.com/problems/number-of-steps-to-reduce-a-number-to-zero/description/)

### Разбор

**Признаки задачи:**
* Последовательное уменьшение числа -> цикл
* Деление на 2 -> арифметические операции
* Число шагов -> счетчик

**Структуры данных и алгоритм:**
* Структура: целые числа
* Алгоритм: пока число не равно нулю, делить четное на 2 и отнимать 1 от нечетного. Увеличивать счетчик шагов.

Сложность: O(log n) - в худшем случае каждая итерация уменьшает число в 2 раза