Код в репозитории: [383_ransom_note.py](https://github.com/solveyga/study_Python/blob/main/byLeetCode/383_ransom_note.py)
[Задача на LeetCode](https://leetcode.com/problems/ransom-note/description/)

### Разбор

<details>
<summary><b>Идея:</b></summary> 

Подсчитать количество букв в каждой строке и сравнить. 
</details>

<details>
<summary><b>Структура данных и алгоритм:</b></summary> 

- Структура: словарь `{буква: количество_повторений}`
- Алгоритм: заполнить словари для обеих строк, сравнить количество каждой буквы
- Сложность: O(n)
</details>

<details>
<summary>Напоминание:</summary> 

counter по умолчанию считает, что если буква не встретилась, то значение в словаре - 0. При ручном заполнении и проверке не пропустить проверку на существование ключа
</details>