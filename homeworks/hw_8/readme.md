# Домашнее задание: Итерационный метод Якоби для решения СЛАУ
**Формат сдачи: файл .py (или .ipynb ) с решениями. По каждой задаче — короткий вывод (2–3предложения). Не забудьте примеры отработки.**

**Что должно быть в коде:функция jacobi(A, b, eps, max_iter) с журналом итераций (невязка и шаг на каждомшаге);проверка диагонального преобладания до запуска;построение графиков через matplotlib (невязка и шаг по итерациям, log-масштаб).**

---

```python
import numpy as np
import matplotlib.pyplot as plt

np.set_printoptions(precision=10, suppress=True, linewidth=120)

def jacobi(A, b, x0=None, eps=1e-10, max_iter=1000, verbose=False):
    A = np.asarray(A, dtype=float)
    b = np.asarray(b, dtype=float)
    n = len(b)

    if x0 is None:
        x = np.zeros(n)
    else:
        x = np.array(x0, dtype=float)

    diag = np.diag(A)
    if np.any(np.abs(diag) < 1e-15):
        raise ValueError("На диагонали есть нули – метод Якоби неприменим")

    journal = []
    prev_residual = None

    for k in range(1, max_iter + 1):
        x_new = (b - A @ x + diag * x) / diag
        residual = np.linalg.norm(A @ x_new - b)
        step = np.linalg.norm(x_new - x)
        journal.append({"iter": k, "residual": residual, "step": step})

        if verbose:
            print(f"iter {k:3d}: residual = {residual:.3e}, step = {step:.3e}")

        if prev_residual is not None and residual > 1e6 * prev_residual:
            return x_new, journal, "diverged"
        prev_residual = residual

        if step < eps or residual < eps:
            return x_new, journal, "ok"
        x = x_new

    return x, journal, "max_iter"


def plot_convergence(journal, title=""):
    iters = [r["iter"] for r in journal]
    residuals = [r["residual"] for r in journal]
    steps = [r["step"] for r in journal]

    fig, axes = plt.subplots(1, 2, figsize=(13, 5))
    axes[0].semilogy(iters, residuals, 'o-', color='steelblue', lw=2)
    axes[0].set_xlabel("Итерация")
    axes[0].set_ylabel(r"$\|Ax^{(k)} - b\|$")
    axes[0].set_title("Невязка" + (f" — {title}" if title else ""))
    axes[0].grid(True, alpha=0.3)

    axes[1].semilogy(iters, steps, 's-', color='crimson', lw=2)
    axes[1].set_xlabel("Итерация")
    axes[1].set_ylabel(r"$\|x^{(k)} - x^{(k-1)}\|$")
    axes[1].set_title("Шаг" + (f" — {title}" if title else ""))
    axes[1].grid(True, alpha=0.3)
    plt.tight_layout()
    plt.show()


def check_dominance(A, label=""):
    A = np.asarray(A, dtype=float)
    print(f"\nПроверка диагонального преобладания {label}:")
    ok_all = True
    for i in range(len(A)):
        d = abs(A[i, i])
        off = np.sum(np.abs(A[i])) - d
        ok = d > off
        ok_all &= ok
        print(f"  строка {i+1}: |a_ii| = {d:6.2f}, сумма остальных = {off:6.2f}, "
              f"{'OK' if ok else 'ПЛОХО'}")
    print(f"  Строгое диагональное преобладание: {'' if ok_all else 'нет'}")
    return ok_all

print("# ЗАДАЧА 1")

def poisson_system(n):
    h = 1.0 / (n + 1)
    main = 2.0 / h**2 * np.ones(n)
    off = -1.0 / h**2 * np.ones(n - 1)
    A = np.diag(main) + np.diag(off, 1) + np.diag(off, -1)
    b = np.ones(n)
    return A, b, h

def exact_solution(n):
    h = 1.0 / (n + 1)
    x = np.linspace(h, 1 - h, n)
    return x * (1 - x) / 2.0

results = []

for n in [20, 50]:
    print(f"\n{'='*60}")
    print(f"n = {n}")
    print(f"{'='*60}")
    A, b, h = poisson_system(n)
    print(f"Размер A: {A.shape}, трёхдиагональная: "
          f"{np.allclose(np.triu(np.triu(A, 2), 2), 0) and np.allclose(np.tril(np.tril(A, -2), -2), 0)}")
    dom = check_dominance(A, f"(n={n})")

    x, journal, status = jacobi(A, b, eps=1e-8, max_iter=10000)
    print(f"\nСтатус: {status}, итераций: {len(journal)}")

    u_exact = exact_solution(n)
    err = np.max(np.abs(x - u_exact))
    print(f"max|u - u_точн| = {err:.3e}")
    print(f"Невязка: {np.linalg.norm(A @ x - b):.3e}")

    results.append((n, len(journal), err))

    if n == 20:
        plt.figure(figsize=(12, 5))
        plt.subplot(1, 2, 1)
        xx = np.linspace(h, 1 - h, n)
        plt.plot(xx, u_exact, 'b-', lw=2, label='точное')
        plt.plot(xx, x, 'ro', ms=4, label='Якоби')
        plt.xlabel('x'); plt.ylabel('u(x)')
        plt.title(f'Решение (n={n})')
        plt.grid(True, alpha=0.3); plt.legend()
        plt.subplot(1, 2, 2)
        iters = [r["iter"] for r in journal]
        res = [r["residual"] for r in journal]
        plt.semilogy(iters, res, 'o-', color='steelblue', lw=2)
        plt.xlabel('Итерация'); plt.ylabel(r'$\|Ax^{(k)}-b\|$')
        plt.title(f'Невязка (n={n})')
        plt.grid(True, alpha=0.3)
        plt.tight_layout(); plt.show()

print("\nТАБЛИЦА 1:")
print(f"{'n':>4} | {'Итераций':>10} | {'max ошибка':>15}")
for n, it, err in results:
    print(f"{n:4d} | {it:10d} | {err:15.3e}")

print("# ЗАДАЧА 2")

A = np.array([
    [ 1,  2, -3,  1],
    [ 4, -1,  1,  2],
    [ 2,  3,  1, -1],
    [ 1, -2,  3,  5],
], dtype=float)
b = np.array([5, 0, 10, 3], dtype=float)

print("\nЭКСПЕРИМЕНТ 1: как есть")
check_dominance(A, "(исходная)")

x1, j1, st1 = jacobi(A, b, x0=np.zeros(4), eps=1e-10, max_iter=500)
print(f"\nСтатус: {st1}, итераций: {len(j1)}")
print(f"Последняя невязка: {j1[-1]['residual']:.3e}")
plot_convergence(j1, "исходная система")


print("\nЭКСПЕРИМЕНТ 2: перестановка строк 1<->2 и 3<->4")
P = np.array([1, 0, 3, 2])
A_perm = A[P]
b_perm = b[P]
print("A после перестановки:")
print(A_perm)
check_dominance(A_perm, "(переставленная)")

x2, j2, st2 = jacobi(A_perm, b_perm, x0=np.zeros(4), eps=1e-10, max_iter=500)
print(f"\nСтатус: {st2}, итераций: {len(j2)}")
print(f"Решение: {np.round(x2, 10)}")
print(f"Невязка: {np.linalg.norm(A_perm @ x2 - b_perm):.3e}")
plot_convergence(j2, "переставленная система")


print("\nЭКСПЕРИМЕНТ 3: разные x0 на переставленной системе")
rng = np.random.default_rng(0)
starts = {
    "нули": np.zeros(4),
    "единицы": np.ones(4),
    "случайный": rng.normal(size=4),
}
print(f"{'x0':>12} | {'Итераций':>10} | {'Статус':>10}")
print("-" * 40)
for name, x0 in starts.items():
    xs, js, ss = jacobi(A_perm, b_perm, x0=x0, eps=1e-10, max_iter=500)
    print(f"{name:>12} | {len(js):10d} | {ss:>10}")

print("Спектральные радиусы rho(B_J)")

def rho_BJ(A):
    A = np.asarray(A, dtype=float)
    D = np.diag(np.diag(A))
    Dinv = np.diag(1.0 / np.diag(A))
    BJ = np.eye(len(A)) - Dinv @ A
    return np.max(np.abs(np.linalg.eigvals(BJ))), BJ

for name, M in [("исходная", A), ("переставленная", A_perm)]:
    rho, BJ = rho_BJ(M)
    print(f"{name:>15}: rho(B_J) = {rho:.6f}  -> "
          f"{'сходится' if rho < 1 else 'расходится'}")

print("# ЗАДАЧА 3")

b3 = np.array([6, 25, -11], dtype=float)
matrices = {
    "A1 (сильное)": np.array([[10, -1, 2],
                              [-1, 11, -1],
                              [ 2, -1, 10]], dtype=float),
    "A2 (среднее)": np.array([[ 5, -1, 2],
                              [-1,  6, -1],
                              [ 2, -1,  5]], dtype=float),
    "A3 (слабое)":  np.array([[ 3, -1, 2],
                              [-1,  4, -1],
                              [ 2, -1,  3]], dtype=float),
}

print(f"\n{'Матрица':>14} | {'Доминирование':>13} | {'Итераций':>9} | "
      f"{'rho(B_J)':>10} | {'теор. k':>8} | {'статус':>10}")
print("-" * 85)

all_journals = {}
for name, M in matrices.items():
    dom = check_dominance(M, name)
    x, jr, st = jacobi(M, b3, x0=np.zeros(3), eps=1e-10, max_iter=2000)
    rho, _ = rho_BJ(M)
    k_teor = int(np.ceil(np.log(1e-10) / np.log(rho))) if 0 < rho < 1 else float('inf')
    all_journals[name] = (jr, rho)
    
    # ИСПРАВЛЕНИЕ: сохраняем строку в переменную и форматируем её
    dom_str = 'ДА' if dom else 'НЕТ'
    print(f"{name:>14} | {dom_str:>13} | {len(jr):9d} | "
          f"{rho:10.6f} | {k_teor:8d} | {st:>10}")

plt.figure(figsize=(9, 6))
colors = {'A1 (сильное)': 'steelblue', 'A2 (среднее)': 'seagreen', 'A3 (слабое)': 'crimson'}
for name, (jr, rho) in all_journals.items():
    iters = [r["iter"] for r in jr]
    res = [r["residual"] for r in jr]
    plt.semilogy(iters, res, 'o-', color=colors[name], lw=2,
                 label=f"{name}, rho={rho:.3f}")
plt.xlabel("Итерация"); plt.ylabel(r"$\|Ax^{(k)} - b\|$")
plt.title("Сходимость Якоби при разной степени доминирования")
plt.grid(True, alpha=0.3); plt.legend()
plt.tight_layout(); plt.show()
```
![hw_08_1](screens/image.png)
![hw_08_2](screens/image-1.png)
![hw_08_3](screens/image-2.png)
![hw_08_4](screens/image-3.png)
![hw_08_5](screens/image-4.png)
![hw_08_6](screens/image-5.png)
![hw_08_7](screens/image-6.png)
