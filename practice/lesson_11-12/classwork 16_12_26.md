# Интерполяция по табличным данным
## Задачи на отработку
**Задача 1. Восстановить значение по таблице**
<img width="531" height="527" alt="image" src="https://github.com/user-attachments/assets/2d3c3610-4bb4-4676-b28e-cf7a2a257113" />
### Решение 1 задачи:
```python
import numpy as np
import matplotlib.pyplot as plt

def linear_interp(x_nodes, y_nodes, x):
    for i in range(len(x_nodes) - 1):
        if x_nodes[i] <= x <= x_nodes[i + 1]:
            t = (x - x_nodes[i]) / (x_nodes[i + 1] - x_nodes[i])
            return y_nodes[i] + t * (y_nodes[i + 1] - y_nodes[i])
    raise ValueError(f"x={x} вне диапазона [{x_nodes[0]}, {x_nodes[-1]}]")

def lagrange(x_nodes, y_nodes, x):
    n = len(x_nodes)
    result = 0.0
    for i in range(n):
        L_i = 1.0
        for j in range(n):
            if i != j:
                L_i *= (x - x_nodes[j]) / (x_nodes[i] - x_nodes[j])
        result += y_nodes[i] * L_i
    return result

x_table = np.array([0., 1., 2., 3., 4.])
y_table = np.array([1.0, 2.718, 7.389, 20.086, 54.598])

x_test = np.array([0.5, 1.5, 2.5, 3.5])

print("Задача 1. Таблица:")
print(f"{'x':>5} | {'e^x':>10} | {'линейно':>10} | {'ошибка лин':>12} | "
      f"{'Лагранж':>10} | {'ошибка Лагр':>12}")
for x in x_test:
    true_val = np.exp(x)
    lin = linear_interp(x_table, y_table, x)
    lag = lagrange(x_table, y_table, x)
    print(f"{x:>5.1f} | {true_val:>10.4f} | {lin:>10.4f} | "
          f"{abs(lin-true_val):>12.2e} | {lag:>10.4f} | {abs(lag-true_val):>12.2e}")

x_dense = np.linspace(0, 4, 300)
y_lin = np.array([linear_interp(x_table, y_table, x) for x in x_dense])
y_lag = np.array([lagrange(x_table, y_table, x) for x in x_dense])

plt.figure(figsize=(10, 6))
plt.plot(x_dense, np.exp(x_dense), 'k--', lw=1, label='e^x — истина')
plt.plot(x_dense, y_lin, 'b-', lw=2, label='линейная интерполяция')
plt.plot(x_dense, y_lag, 'r-', lw=1.5, label='полином Лагранжа')
plt.plot(x_table, y_table, 'ko', markersize=8, label='узлы таблицы')
plt.grid(True, alpha=0.3); plt.legend()
plt.title('Задача 1: Интерполяция e^x')
plt.xlabel('x'); plt.ylabel('y'); plt.tight_layout(); plt.show()

def runge(x):
    return 1.0 / (1.0 + 25.0 * x**2)

ns = [4, 8, 12, 16]
x_dense = np.linspace(-1, 1, 500)
y_true = runge(x_dense)

max_errors = []
for n in ns:
    x_nodes = np.linspace(-1, 1, n + 1)
    y_nodes = runge(x_nodes)
    y_lag = np.array([lagrange(x_nodes, y_nodes, x) for x in x_dense])
    err = np.max(np.abs(y_lag - y_true))
    max_errors.append(err)
```
<img width="1684" height="670" alt="image" src="https://github.com/user-attachments/assets/545c3172-58d3-4421-bcf1-b6516b875d77" />

## Задача 2. Феномен Рунге

<img width="546" height="561" alt="image" src="https://github.com/user-attachments/assets/714e27ed-2cd5-4366-a680-1e2689be3950" />

### Решение 2 задачи:
```python
print("\nЗадача 2. Феномен Рунге:")
print(f"{'n':>4} | {'Узлов':>6} | {'Макс. ошибка':>14}")
for n, err in zip(ns, max_errors):
    print(f"{n:>4} | {n+1:>6} | {err:>14.3e}")

fig, axes = plt.subplots(2, 2, figsize=(12, 10))
for ax, n, err in zip(axes.flat, ns, max_errors):
    x_nodes = np.linspace(-1, 1, n + 1)
    y_nodes = runge(x_nodes)
    y_lag = np.array([lagrange(x_nodes, y_nodes, x) for x in x_dense])
    ax.plot(x_dense, y_true, 'k--', lw=1, label='f(x) — истина')
    ax.plot(x_dense, y_lag, 'r-', lw=1.5, label=f'Лагранж, n={n}')
    ax.plot(x_nodes, y_nodes, 'ko', markersize=4, label='узлы')
    ax.set_title(f'n={n} (узлов {n+1}), max err = {err:.3e}')
    ax.set_ylim(-0.5, 1.2); ax.grid(True, alpha=0.3); ax.legend()
plt.tight_layout(); plt.show()
```
<img width="1839" height="1121" alt="image" src="https://github.com/user-attachments/assets/0094bbd7-250c-43a9-a811-e4deb2d48896" />
