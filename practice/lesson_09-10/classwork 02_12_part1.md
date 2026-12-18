# Задача 1. Система 4×4 с выбором ведущего элемента
**Условие. Дана система уравнений:**

<img width="638" height="98" alt="image" src="https://github.com/user-attachments/assets/ddd820b2-6212-4bae-9fd3-9eec37139982" />

1. Запишите расширенную матрицу 
2. Проверьте, что матрица невырождена: вычислите 
3. Реализуйте метод Гаусса без выбора ведущего элемента. Выведите этапы
преобразования.
4. Реализуйте метод Гаусса с выбором ведущего элемента. Выведите этапы. Сколько раз
строки менялись местами?
5. Убедитесь, что оба варианта дают одинаковый результат. Проверьте через
numpy.linalg.solve .
6. Подставьте решение в каждое уравнение — проверьте сходимость.
Что сдать: скрипт с обоими вариантами, журнал итераций каждого, таблица «метод →
решение → совпадает с NumPy», вывод о том, что даёт pivoting в этой задаче.


**Решение:**

```python
import numpy as np

def print_augmented(A, b, title=""):
    if title:
        print(f"\n{title}")
    n = len(A)
    for i in range(n):
        row = "  ".join(f"{A[i][j]:9.4f}" for j in range(n))
        print(f"[ {row} | {b[i]:9.4f} ]")


def back_substitution(A, b):
    n = len(A)
    x = [0.0] * n
    for i in range(n - 1, -1, -1):
        s = sum(A[i][j] * x[j] for j in range(i + 1, n))
        x[i] = (b[i] - s) / A[i][i]
    return x


# ── без выбора ведущего элемента ──────────────────────────────
def gauss_no_pivot(A_in, b_in, verbose=True, eps=1e-12):
    A = [row[:] for row in A_in]
    b = b_in[:]
    n = len(A)
    swaps = 0
    if verbose:
        print_augmented(A, b, "=== БЕЗ PIVOTING: исходная матрица ===")
    for k in range(n):
        if abs(A[k][k]) < eps:
            raise ValueError(f"Нулевой ведущий элемент в столбце {k+1} — нужен pivoting!")
        for i in range(k + 1, n):
            factor = A[i][k] / A[k][k]
            for j in range(k, n):
                A[i][j] -= factor * A[k][j]
            b[i] -= factor * b[k]
            if verbose:
                print(f"\nШаг {k+1}: R{i+1} = R{i+1} - ({factor:.4f}) · R{k+1}")
                print_augmented(A, b)
    x = back_substitution(A, b)
    if verbose:
        print("\nОбратная подстановка (без pivoting):")
        for i in range(n - 1, -1, -1):
            s = sum(A[i][j] * x[j] for j in range(i + 1, n))
            print(f"x{i+1} = ({b[i]:.4f} - {s:.4f}) / {A[i][i]:.4f} = {x[i]:.4f}")
    return x, swaps


# ── с выбором ведущего элемента ───────────────────────────────
def gauss_pivot(A_in, b_in, verbose=True, eps=1e-12):
    A = [row[:] for row in A_in]
    b = b_in[:]
    n = len(A)
    swaps = 0
    if verbose:
        print_augmented(A, b, "=== С PIVOTING: исходная матрица ===")
    for k in range(n):
        pivot = max(range(k, n), key=lambda i: abs(A[i][k]))
        if abs(A[pivot][k]) < eps:
            raise ValueError("Матрица вырождена или близка к вырожденной")
        if pivot != k:
            A[k], A[pivot] = A[pivot], A[k]
            b[k], b[pivot] = b[pivot], b[k]
            swaps += 1
            if verbose:
                print(f"\nШаг {k+1}: меняем строки {k+1} и {pivot+1}")
                print_augmented(A, b)
        for i in range(k + 1, n):
            factor = A[i][k] / A[k][k]
            if abs(factor) < eps:
                continue
            for j in range(k, n):
                A[i][j] -= factor * A[k][j]
            b[i] -= factor * b[k]
            if verbose:
                print(f"\nШаг {k+1}: R{i+1} = R{i+1} - ({factor:.4f}) · R{k+1}")
                print_augmented(A, b)
    x = back_substitution(A, b)
    if verbose:
        print("\nОбратная подстановка (с pivoting):")
        for i in range(n - 1, -1, -1):
            s = sum(A[i][j] * x[j] for j in range(i + 1, n))
            print(f"x{i+1} = ({b[i]:.4f} - {s:.4f}) / {A[i][i]:.4f} = {x[i]:.4f}")
    return x, swaps


# ── система ────────────────────────────────────────────────────
A = [
    [1.0, 2.0, 3.0, 4.0],
    [2.0, 3.0, 4.0, 1.0],
    [3.0, 4.0, 1.0, 2.0],
    [4.0, 1.0, 2.0, 3.0],
]
b = [30.0, 25.0, 24.0, 27.0]

A_np = np.array(A, dtype=float)
b_np = np.array(b, dtype=float)
Ab_np = np.column_stack([A_np, b_np])

print("det(A)      =", np.linalg.det(A_np))
print("rank(A)     =", np.linalg.matrix_rank(A_np))
print("rank([A|b]) =", np.linalg.matrix_rank(Ab_np))
print("cond(A)     =", np.linalg.cond(A_np))
print("n           =", A_np.shape[0])

x1, _ = gauss_no_pivot(A, b, verbose=True)
print("\nРешение (без pivoting):", [round(v, 6) for v in x1])

x2, swaps = gauss_pivot(A, b, verbose=True)
print("\nРешение (с pivoting):", [round(v, 6) for v in x2])
print("Число перестановок строк:", swaps)

x_np = np.linalg.solve(A_np, b_np)
print("\nNumPy решение:", x_np)
print("Без pivoting совпадает с NumPy:", np.allclose(x1, x_np))
print("С pivoting совпадает с NumPy:  ", np.allclose(x2, x_np))

print("\nПроверка подстановкой (вариант с pivoting):")
for i in range(A_np.shape[0]):
    lhs = sum(A_np[i, j] * x2[j] for j in range(A_np.shape[1]))
    print(f"Уравнение {i+1}: {lhs:.6f} == {b_np[i]:.1f}  →",
          "OK" if np.isclose(lhs, b_np[i]) else "ОШИБКА")
```

**Вывод консоли:**
<img width="665" height="917" alt="image" src="https://github.com/user-attachments/assets/1628781b-2caa-4ccd-83df-6ed85eb3b140" />
<img width="788" height="918" alt="image" src="https://github.com/user-attachments/assets/b5185d75-72c4-44a6-aef8-a84f8428af86" />
<img width="636" height="435" alt="image" src="https://github.com/user-attachments/assets/48037e11-1fa0-406d-bafb-553e8cb19115" />

# Задача 2. Вырожденная и почти вырожденная матрица
**Условие. Рассмотрите три системы:**
### Случай A (вырожденная матрица):
<img width="648" height="72" alt="image" src="https://github.com/user-attachments/assets/b5dd310b-ee40-41b6-bf47-1dfb62c9b035" />

### Случай B (вырожденная матрица, несовместная):
<img width="647" height="68" alt="image" src="https://github.com/user-attachments/assets/41759271-fef5-4dca-8859-011aecc3087d" />

### Случай C (почти вырожденная):
<img width="634" height="60" alt="image" src="https://github.com/user-attachments/assets/2cb077b0-9396-4ce6-9afb-8f7c175b5e8d" />

---
## Что нужно сделать:
<img width="676" height="403" alt="image" src="https://github.com/user-attachments/assets/bbe4ca2e-044f-4f72-941d-37422d3f58db" />

**Решение:**
```python
import numpy as np

def gauss_solve(A, b, verbose=False, eps=1e-12):
    A = [row[:] for row in A]
    b = b[:]
    n = len(A)
    
    if verbose:
        print("Исходная расширенная матрица [A | b]")
        for i in range(n):
            row = " ".join(f"{A[i][j]:9.4f}" for j in range(n))
            print(f"[ {row} | {b[i]:9.4f} ]")
            
  # ── Прямой ход ──────────────────────────────────────────
    for k in range(n):
        # выбор ведущего элемента
        pivot = max(range(k, n), key=lambda i: abs(A[i][k]))
        if abs(A[pivot][k]) < eps:
            raise ValueError("Матрица вырождена или близка к вырожденной")
        
        if pivot != k: 
            A[k], A[pivot] = A[pivot], A[k]
            b[k], b[pivot] = b[pivot], b[k]
            if verbose:
                print(f"\nШаг {k+1}: меняем строки {k+1} и {pivot+1}")
                for i in range(n):
                    row = " ".join(f"{A[i][j]:9.4f}" for j in range(n))
                    print(f"[ {row} | {b[i]:9.4f} ]")
                
        for i in range(k + 1, n):
            factor = A[i][k] / A[k][k]
            if abs(factor) < eps:
                continue
            for j in range(k, n):
                A[i][j] -= factor * A[k][j]
            b[i] -= factor * b[k]
            if verbose:
                print(f"\nШаг {k+1}: R{i+1} = R{i+1} - ({factor:.4f}) · R{k+1}")
                for i2 in range(n):
                    row = " ".join(f"{A[i2][j]:9.4f}" for j in range(n))
                    print(f"[ {row} | {b[i2]:9.4f} ]")
                    
    # — Обратный ход ────────────────────────────────────────
    x = [0.0] * n
    if verbose:
        print("\nОбратная подстановка:")
    for i in range(n - 1, -1, -1):
        s = sum(A[i][j] * x[j] for j in range(i + 1, n))
        x[i] = (b[i] - s) / A[i][i]
        if verbose:
            print(f"x{i+1} = ({b[i]:.4f} - {s:.4f}) / {A[i][i]:.4f} = {x[i]:.4f}")
            
    return x

# — Запуск для всех случаев ────────────────────────────────────────
cases = {
    "A": (np.array([[1.0, 2.0], [2.0, 4.0]]), np.array([3.0, 6.0])),
    "B": (np.array([[1.0, 2.0], [2.0, 4.0]]), np.array([3.0, 7.0])),
    "C": (np.array([[1.0, 1.0], [1.0, 1.000001]]), np.array([2.0, 2.000001]))
}

for name, (A, b) in cases.items():
    print(f"\nСлучай {name}")
    Ab = np.column_stack([A, b])
    print(f"det(A)      = {np.linalg.det(A):.2e}")
    print(f"rank(A)     = {np.linalg.matrix_rank(A)}")
    print(f"rank([A|b]) = {np.linalg.matrix_rank(Ab)}")
    print(f"cond(A)     = {np.linalg.cond(A):.2e}")
    
    print("\nЗапуск gauss_solve:")
    try:
        x = gauss_solve(A, b, verbose=True)
        print("Решение:", [round(v, 6) for v in x])
    except ValueError as e:
        print(f"Исключение: {e}")

# ── Проверка через NumPy ───────────────────────────────────
x_np = np.linalg.solve(np.array(A, dtype=float), np.array(b, dtype=float))
print("NumPy:   ", x_np)
```
**Вывод консоли:**

<img width="494" height="365" alt="image" src="https://github.com/user-attachments/assets/8beedc49-e49f-4338-817c-da6fdfaaef2a" />
<img width="456" height="341" alt="image" src="https://github.com/user-attachments/assets/ceb5176f-187a-4d37-8701-24d3e9dc6c9c" />
<img width="458" height="360" alt="image" src="https://github.com/user-attachments/assets/6468a2a7-82a1-44c5-8dd7-01b5229fb205" />
