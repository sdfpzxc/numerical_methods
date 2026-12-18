# Задача 1. Сравнить скорость сходимости при разной степени доминирования
**Условие. Даны три системы  с одной и той же правой частью разными матрицами**

<img width="668" height="380" alt="image" src="https://github.com/user-attachments/assets/656ee73f-16a7-4499-8d5b-65874a4bb34e" />

**Решение:**
```python
import numpy as np
import matplotlib.pyplot as plt

def jacobi(A, b, x0=None, eps=1e-10, max_iter=1000, verbose=False):
    """
    Метод Якоби для решения Ax = b.
    
    Возвращает: (x, journal, status)
      x       — найденное приближение
      journal — список записей {iter, residual, step}
      status  — 'ok' | 'max_iter' | 'diverged'
    """
    A = np.asarray(A, dtype=float)
    b = np.asarray(b, dtype=float)
    n = len(b)
    
    if x0 is None:
        x = np.zeros(n)
    else:
        x = np.array(x0, dtype=float)
    
    diag = np.diag(A)
    if np.any(np.abs(diag) < 1e-15):
        raise ValueError("На диагонали есть нули — метод Якоби неприменим")
    
    journal = []
    prev_residual = None
    
    for k in range(1, max_iter + 1):
        # ── Итерация Якоби ──────────────────────────────────
        x_new = (b - A @ x + diag * x) / diag
        
        # ── Контрольные величины ────────────────────────────
        residual = np.linalg.norm(A @ x_new - b)
        step = np.linalg.norm(x_new - x)
        
        journal.append({
            "iter": k,
            "residual": residual,
            "step": step,
        })
        
        if verbose:
            print(f"iter {k:3d}: residual = {residual:.3e}, "
                  f"step = {step:.3e}")
        
        # ── Проверка расходимости ───────────────────────────
        if prev_residual is not None and residual > 1e6 * prev_residual:
            return x_new, journal, "diverged"
        prev_residual = residual
        
        # ── Условия остановки ───────────────────────────────
        if step < eps or residual < eps:
            return x_new, journal, "ok"
        
        x = x_new
    
    return x, journal, "max_iter"

def plot_convergence(journal, x_exact=None, A=None, b=None):
    """Строит графики невязки и шага по итерациям."""
    iters = [r["iter"] for r in journal]
    residuals = [r["residual"] for r in journal]
    steps = [r["step"] for r in journal]
    
    fig, axes = plt.subplots(1, 2, figsize=(13, 5))
    
    axes[0].semilogy(iters, residuals, 'o-', color='steelblue', lw=2)
    axes[0].set_xlabel("Итерация")
    axes[0].set_ylabel(r"$\|Ax^{(k)} - b\|$")
    axes[0].set_title("Невязка")
    axes[0].grid(True, alpha=0.3)
    
    axes[1].semilogy(iters, steps, 's-', color='crimson', lw=2)
    axes[1].set_xlabel("Итерация")
    axes[1].set_ylabel(r"$\|x^{(k+1)} - x^{(k)}\|$")
    axes[1].set_title("Шаг")
    axes[1].grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.show()

# ── задача  1 ───────────────────────────────────────────────
print("ЗАДАЧА 1")

b = np.array([6.0, 25.0, -11.0])
eps = 1e-10

# Матрицы из условия
A1 = np.array([[10.0, -1.0,  2.0], 
               [-1.0, 11.0, -1.0], 
               [ 2.0, -1.0, 10.0]])

A2 = np.array([[ 5.0, -1.0,  2.0], 
               [-1.0,  6.0, -1.0], 
               [ 2.0, -1.0,  5.0]])

A3 = np.array([[ 3.0, -1.0,  2.0], 
               [-1.0,  4.0, -1.0], 
               [ 2.0, -1.0,  3.0]])

matrices = {"A1": A1, "A2": A2, "A3": A3}
journals = {}

for name, A in matrices.items():
    print(f"\nМатрица {name}:")
    print(A)
    
    # 1
    print("Проверка диагонального преобладания:")
    for i in range(len(A)):
        diag = abs(A[i, i])
        off = np.sum(np.abs(A[i])) - diag
        print(f"  строка {i+1}: |{A[i,i]:+.1f}| = {diag:.1f}, "
              f"сумма остальных = {off:.1f}, "
              f"{'OK' if diag > off else 'ПЛОХО'}")
              
    # 2 
    x, journal, status = jacobi(A, b, eps=eps, max_iter=1000)
    journals[name] = journal
    
    # 4 
    D = np.diag(np.diag(A))
    D_inv = np.linalg.inv(D)
    B_J = np.eye(len(A)) - D_inv @ A
    eigvals = np.linalg.eigvals(B_J)
    rho = np.max(np.abs(eigvals))
    
    # 5
    k_theory = np.log(eps) / np.log(rho) if rho < 1 else float('inf')
    
    print(f"  Статус: {status}")
    print(f"  Итераций (факт): {len(journal)}")
    print(f"  ρ(B_J) = {rho:.6f}")
    print(f"  Теоретическая оценка k: {k_theory:.1f}")
     

# ── график невязок ──────────────────────────
print("\nСтроим общий график невязок для всех трёх систем...")
plt.figure(figsize=(10, 6))
colors = ['steelblue', 'darkorange', 'crimson']

for (name, journal), color in zip(journals.items(), colors):
    iters = [r["iter"] for r in journal]
    residuals = [r["residual"] for r in journal]
    plt.semilogy(iters, residuals, 'o-', color=color, lw=2, label=name)

plt.xlabel("Итерация")
plt.ylabel(r"$\|Ax^{(k)} - b\|$")
plt.title("Сходимость метода Якоби")
plt.grid(True, alpha=0.3)
plt.legend()
plt.tight_layout()
plt.show()
```

**Вывод консоли:**

<img width="452" height="154" alt="image" src="https://github.com/user-attachments/assets/e58bc3f1-07d9-4f6f-87d8-7dec282b87a0" />
<img width="1033" height="694" alt="image" src="https://github.com/user-attachments/assets/b210b778-e3b0-44e8-84e2-31f9eb0533df" />

# Задача 2. Найти точку, где метод расходится
**Условие. Рассмотрите семейство матриц :**

<img width="664" height="449" alt="image" src="https://github.com/user-attachments/assets/8097c6e9-aa7c-4097-87a7-d3c64fbd7cdc" />

**Решение:**
```python
import numpy as np
import matplotlib.pyplot as plt

def jacobi(A, b, x0=None, eps=1e-10, max_iter=1000, verbose=False):
    """Метод Якоби для решения Ax = b."""
    A = np.asarray(A, dtype=float)
    b = np.asarray(b, dtype=float)
    n = len(b)
    
    if x0 is None:
        x = np.zeros(n)
    else:
        x = np.array(x0, dtype=float)
    
    diag = np.diag(A)
    if np.any(np.abs(diag) < 1e-15):
        raise ValueError("На диагонали есть нули — метод Якоби неприменим")
    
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

# ЗАДАЧА 2
print("ЗАДАЧА 2")

b = np.array([1.0, 1.0])
eps = 1e-10
max_iter = 200
alphas = [0.5, 0.8, 0.9, 0.99, 1.01, 1.1, 1.5]

print(f"\n{'alpha':>6} | {'status':>10} | {'iters':>5} | {'final residual':>15}")
print("-" * 45)

for alpha in alphas:
    A = np.array([[1.0, alpha], [alpha, 1.0]])
    
    x, journal, status = jacobi(A, b, eps=eps, max_iter=max_iter)
    
    final_res = journal[-1]["residual"] if journal else float('nan')
    
    print(f"{alpha:6.2f} | {status:>10} | {len(journal):5d} | {final_res:15.3e}")

# 3
print("\nСтроим график зависимости ρ(B_J) от α...")
alphas_range = np.linspace(0, 2, 200)
rhos = np.abs(alphas_range)  # Для этой матрицы rho = |alpha|

plt.figure(figsize=(10, 5))
plt.plot(alphas_range, rhos, color='steelblue', lw=2, label=r'$\rho(B_J) = |\alpha|$')
plt.axhline(1.0, color='crimson', linestyle='--', label=r'$\rho = 1$ (граница)')
plt.axvline(1.0, color='gray', linestyle=':', alpha=0.7)
plt.axvline(-1.0, color='gray', linestyle=':', alpha=0.7)
plt.xlabel(r'$\alpha$')
plt.ylabel(r'$\rho(B_J)$')
plt.title(r'Спектральный радиус $\rho(B_J)$ как функция $\alpha$')
plt.grid(True, alpha=0.3)
plt.legend()
plt.tight_layout()
plt.show()

# 4
print("Строим график невязок ")

plt.figure(figsize=(10, 6))
colors = {'0.99 (сходится)': 'steelblue', '1.01 (расходится)': 'crimson'}

for alpha, label in [(0.99, '0.99 (сходится)'), (1.01, '1.01 (расходится)')]:
    A = np.array([[1.0, alpha], [alpha, 1.0]])
    x, journal, status = jacobi(A, b, eps=eps, max_iter=max_iter)
    
    iters = [r["iter"] for r in journal]
    residuals = [r["residual"] for r in journal]
    
    plt.semilogy(iters, residuals, 'o-', color=colors[label], lw=2, label=label)

plt.xlabel("Итерация")
plt.ylabel(r"$\|Ax^{(k)} - b\|$")
plt.title(r"Невязка: $\alpha = 0.99$ (сходится) vs $\alpha = 1.01$ (расходится)")
plt.grid(True, alpha=0.3)
plt.legend()
plt.tight_layout()
plt.show()
```

**Вывод консоли:**
<img width="377" height="266" alt="image" src="https://github.com/user-attachments/assets/038011bd-3c64-46a1-94d0-7cfd62dccc73" />
<img width="1001" height="579" alt="image" src="https://github.com/user-attachments/assets/d34de185-e828-4d26-b3da-a38e69aa0fd8" />
<img width="1033" height="695" alt="image" src="https://github.com/user-attachments/assets/3916c231-5874-4c1e-856c-d44e2e91b97b" />
