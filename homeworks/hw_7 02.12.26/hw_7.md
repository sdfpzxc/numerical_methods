
# Домашнее задание: СЛАУ и метод Гаусса

**Формат сдачи: файл .py (или .ipynb ) с решениями + короткие выводы по каждой задаче. Незабудьте результаты отработки.**

**Что должно быть в коде: функция gauss_solve из лекции (с выводом этапов и выбором ведущего элемента);проверка решения через numpy.linalg.solve ;проверка вырожденности через numpy.linalg.cond .numpy**

---

Решение:

```python
import numpy as np

np.set_printoptions(precision=6, suppress=True, linewidth=120)


def print_augmented(A, b, title=""):
    if title:
        print(f"\n{title}")
    n = len(A)
    for i in range(n):
        row = " ".join(f"{A[i][j]:9.4f}" for j in range(n))
        print(f"[ {row} | {b[i]:9.4f} ]")


def gauss_solve(A, b, verbose=True, eps=1e-12, pivoting=True):
    A = [row[:] for row in A]
    b = b[:]
    n = len(A)
    swaps = 0

    if verbose:
        print_augmented(A, b, "Исходная расширенная матрица [A | b]")

    for k in range(n):
        if pivoting:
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
        else:
            if abs(A[k][k]) < eps:
                raise ValueError(f"Нулевой ведущий элемент на шаге {k+1}")

        for i in range(k + 1, n):
            factor = A[i][k] / A[k][k]
            if abs(factor) < eps:
                continue
            for j in range(k, n):
                A[i][j] -= factor * A[k][j]
            b[i] -= factor * b[k]
            if verbose:
                print(f"\nШаг {k+1}: R{i+1} = R{i+1} – ({factor:.4f}) · R{k+1}")
                print_augmented(A, b)

    x = [0.0] * n
    if verbose:
        print("\nОбратная подстановка:")
    for i in range(n - 1, -1, -1):
        s = sum(A[i][j] * x[j] for j in range(i + 1, n))
        x[i] = (b[i] - s) / A[i][i]
        if verbose:
            print(f"x{i+1} = ({b[i]:.4f} - {s:.4f}) / {A[i][i]:.4f} = {x[i]:.4f}")

    return np.array(x), swaps


def check_solution(A, b, x, label=""):
    A = np.array(A, dtype=float)
    b = np.array(b, dtype=float)
    r = A @ x - b
    print(f"[{label}] max|A@x - b| = {np.max(np.abs(r)):.3e}")

print("# ЗАДАЧА 1")

A1 = [[1, 2, 3, 4],
      [2, 3, 4, 1],
      [3, 4, 1, 2],
      [4, 1, 2, 3]]
b1 = [30, 25, 24, 27]

A1_np = np.array(A1, dtype=float)
b1_np = np.array(b1, dtype=float)

print("\nРасширенная матрица [A|b]:")
print_augmented(A1, b1)

print("\nСвойства матрицы:")
print(f"  det(A)  = {np.linalg.det(A1_np):.6f}")
print(f"  rank(A) = {np.linalg.matrix_rank(A1_np)}")
print(f"  cond(A) = {np.linalg.cond(A1_np):.6f}")

print("Метод гаусса без pivoting")

x1_nopiv, sw1_nopiv = gauss_solve(A1, b1, verbose=True, pivoting=False)

print("\n" + "-" * 62)
print("Метод Гаусса с pivoting")
print("-" * 62)
x1_piv, sw1_piv = gauss_solve(A1, b1, verbose=True, pivoting=True)

x1_np = np.linalg.solve(A1_np, b1_np)
print(f"\nNumPy: x = {x1_np}")
print(f"Без pivoting : {x1_nopiv}, совпадает: {np.allclose(x1_nopiv, x1_np)}")
print(f"С pivoting   : {x1_piv},   совпадает: {np.allclose(x1_piv,   x1_np)}")
print(f"Перестановок без pivoting: {sw1_nopiv}")
print(f"Перестановок с pivoting  : {sw1_piv}")

check_solution(A1, b1, x1_nopiv, "Задача1 без piv")
check_solution(A1, b1, x1_piv,   "Задача1 с piv")
check_solution(A1, b1, x1_np,    "Задача1 numpy")

print("# ЗАДАЧА 2")

cases = {
    "вырожденная, совместная": (
        [[1, 2],
         [2, 4]],
        [3, 6]
    ),
    "вырожденная, несовместная": (
        [[1, 2],
         [2, 4]],
        [3, 7]
    ),
    "почти вырожденная": (
        [[1, 1],
         [1, 1.000001]],
        [2, 2.000001]
    ),
}

summary = []

for name, (A, b) in cases.items():
    print("\n" + "=" * 62)
    print(f"слцчай {name}")
    print("=" * 62)

    A_np = np.array(A, dtype=float)
    b_np = np.array(b, dtype=float)
    Ab_np = np.column_stack([A_np, b_np])

    det = np.linalg.det(A_np)
    rank_A = np.linalg.matrix_rank(A_np)
    rank_Ab = np.linalg.matrix_rank(Ab_np)
    cond = np.linalg.cond(A_np)

    print(f"[1] det(A)     = {det:.6e}")
    print(f"    rank(A)    = {rank_A}")
    print(f"    rank([A|b])= {rank_Ab}")
    print(f"    cond(A)    = {cond:.6e}")

    n = A_np.shape[0]
    if rank_A < rank_Ab:
        tip = "решений нет"
    elif rank_A == rank_Ab == n:
        tip = "единственное решение"
    else:
        tip = "бесконечно много решений"
    print(f" По кк: {tip}")

    print("Запуск gauss_solve:")
    result = None
    try:
        x, sw = gauss_solve(A, b, verbose=False, eps=1e-12, pivoting=True)
        print(f"    решение: {x}, перестановок: {sw}")
        result = x
        if name.startswith("C"):
            print(f"    точное решение: [1, 1]")
            print(f"    ошибка vs точного: {np.max(np.abs(x - np.array([1.0, 1.0]))):.3e}")
    except ValueError as e:
        print(f"    искл: {e}")

    summary.append((name, det, rank_A, rank_Ab, cond, tip, result))

print("b = (2, 2.000002)")
A_C = [[1, 1], [1, 1.000001]]
b_C2 = [2, 2.000002]
A_C_np = np.array(A_C, dtype=float)
x_C2_np = np.linalg.solve(A_C_np, np.array(b_C2, dtype=float))
print(f"NumPy решение: {x_C2_np}")
x_C2, _ = gauss_solve(A_C, b_C2, verbose=False, eps=1e-12)
print(f"gauss_solve : {x_C2}")
print(f"Изменение правой части: db = 1e-6")
print(f"Изменение решения     : dx = {np.max(np.abs(x_C2 - np.array([1.0, 1.0]))):.6f}")
print(f"cond(A) = {np.linalg.cond(A_C_np):.3e}")

print("#  ТАБЛИЦЫ")

print("\nЗадача 1")
print(f"{'Вариант':<16}{'Решение':<40}{'Совпадает с NumPy':<20}{'Перестановок'}")
print("-" * 90)
print(f"{'Без pivoting':<16}{str(np.round(x1_nopiv, 6)):<40}"
      f"{str(np.allclose(x1_nopiv, x1_np)):<20}{sw1_nopiv}")
print(f"{'С pivoting':<16}{str(np.round(x1_piv, 6)):<40}"
      f"{str(np.allclose(x1_piv, x1_np)):<20}{sw1_piv}")
print(f"{'NumPy':<16}{str(np.round(x1_np, 6)):<40}{'-':<20}{'-'}")

print("\nЗадача 2")
print(f"{'Случай':<28}{'det':<14}{'rank A':<8}{'rank [A|b]':<12}{'cond':<14}{'Тип решения'}")
print("-" * 110)
for name, det, rA, rAb, cond, tip, res in summary:
    print(f"{name:<28}{det:<14.3e}{rA:<8}{rAb:<12}{cond:<14.3e}{tip}")
```
![hw_7_1](screens/image.png)
![hw_7_2](screens/image-1.png)
![hw_7_3](screens/image-2.png)
![hw_7_4](screens/image-3.png)
