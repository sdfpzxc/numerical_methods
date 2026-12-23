import numpy as np

# --- Исходные данные (Билет 5) ---
A = np.array([[ 4., -1.,  1.],
              [-1.,  4., -1.],
              [ 1., -1.,  4.]])
b = np.array([7., 1., 3.])
x0 = np.zeros(3)                      # начальное приближение x^(0) = (0,0,0)

# --- 1. Проверка диагонального преобладания ---
diag = np.abs(np.diag(A))
off  = np.abs(A).sum(axis=1) - diag
print("Диагональ:", diag)
print("Вне диагонали:", off)
print("Преобладание:", np.all(diag > off))

# --- Устойчивость / сходимость: коэффициент сжатия q ---
D = np.diag(np.diag(A))               # диагональная часть A
R = A - D                             # внедиагональная часть A
B = -np.linalg.inv(D) @ R             # матрица перехода Якоби: B = -D^{-1} R
q = np.linalg.norm(B, np.inf)         # норма матрицы перехода (inf-норма)
print("Матрица перехода B:\n", B)
print(f"Коэффициент сжатия q = ||B||_inf = {q:.6f}")
print("Сходимость (q < 1):", q < 1)

# --- 2. Метод Якоби: 2 итерации с сохранением истории ---
def jacobi(A, b, x0, iters=2):
    D_vec = np.diag(A)
    R = A - np.diag(D_vec)
    x = x0.copy()
    history = [x.copy()]
    for k in range(iters):
        x = (b - R @ x) / D_vec
        history.append(x.copy())
        print(f"iter {k+1}: x = {x}, невязка = {np.linalg.norm(b - A@x):.3e}")
    return x, history

x2, hist = jacobi(A, b, x0, 2)
x1 = hist[1]                          # приближение после 1-й итерации

# --- 3. Точное решение ---
x_exact = np.linalg.solve(A, b)
print("Точное решение:", x_exact)

# --- 4. Оценка погрешности и невязка ---
err_true = np.linalg.norm(x2 - x_exact)
resid    = np.linalg.norm(b - A @ x2)
print(f"Истинная ошибка ||x2 - x*|| = {err_true:.6e}")
print(f"Невязка ||b - A x2||        = {resid:.6e}")

# Априорная оценка: ||x^(k) - x*|| <= q^k * ||x^(0) - x*||
apr_prior = q**2 * np.linalg.norm(x0 - x_exact)
print(f"Априорная оценка (k=2):     <= {apr_prior:.6e}")

# Апостериорная оценка: ||x^(k) - x*|| <= q/(1-q) * ||x^(k) - x^(k-1)||
apr_post = (q / (1 - q)) * np.linalg.norm(x2 - x1)
print(f"Апостериорная оценка (k=2): <= {apr_post:.6e}")

# Связь невязки и ошибки: ||x - x*|| <= ||A^{-1}|| * ||b - A x||
A_inv_norm = np.linalg.norm(np.linalg.inv(A), np.inf)
print(f"||A^-1||_inf = {A_inv_norm:.6f}")
print(f"Оценка ошибки через невязку: <= {A_inv_norm * resid:.6e}")
