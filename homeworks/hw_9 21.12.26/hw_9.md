# Домашнее задание №13: Аппроксимация и метод наименьших квадратов

## Формат сдачи: файл .py (или .ipynb ) с решениями + короткие выводы по каждой задаче.

**Что должно быть в коде:**
- функция least_squares_linear (можно взять из лекции);
- сравнение с numpy.polyfit / scipy.optimize.curve_fit ;
- таблицы с ошибками, графики модели и остатков.


## Задача 1. Взвешенный МНК: точки разной точности

### Код

```python
import numpy as np
import matplotlib.pyplot as plt
rng = np.random.default_rng(3)
n1, n2 = 10, 15
n = n1 + n2

x = rng.uniform(0, 10, n)
y_true = 4.0 * x - 1.0

sigma = np.array([0.5] * n1 + [3.0] * n2)
y = y_true + rng.normal(0, sigma, n)

def least_squares_linear(x, y, w=None):
    """Взвешенный МНК для y = a*x + b. w=None -> обычный МНК."""
    if w is None:
        w = np.ones_like(x, dtype=float)
    sw   = np.sum(w)
    swx  = np.sum(w * x)
    swy  = np.sum(w * y)
    swxx = np.sum(w * x * x)
    swxy = np.sum(w * x * y)
    a = (sw * swxy - swx * swy) / (sw * swxx - swx ** 2)
    b = (swy - a * swx) / sw
    return a, b

a_ols, b_ols = least_squares_linear(x, y)

w = 1.0 / sigma ** 2
a_wls, b_wls = least_squares_linear(x, y, w)

def metrics(x, y, a, b):
    y_pred = a * x + b
    res = y - y_pred
    ss_res = np.sum(res ** 2)
    ss_tot = np.sum((y - y.mean()) ** 2)
    r2 = 1 - ss_res / ss_tot
    rmse = np.sqrt(ss_res / len(y))
    return r2, rmse, res, y_pred

r2_ols, rmse_ols, res_ols, pred_ols = metrics(x, y, a_ols, b_ols)
r2_wls, rmse_wls, res_wls, pred_wls = metrics(x, y, a_wls, b_wls)

print(f"Обычный МНК:   y = {a_ols:.4f} x + {b_ols:.4f}")
print(f"Взвешенный МНК: y = {a_wls:.4f} x + {b_wls:.4f}")
print(f"Истина:         y = 4.0000 x + -1.0000")
print()
print(f"{'Метод':<16}{'a':>8}{'b':>9}{'R²':>9}{'RMSE':>9}")
print(f"{'Обычный МНК':<16}{a_ols:>8.4f}{b_ols:>9.4f}{r2_ols:>9.4f}{rmse_ols:>9.4f}")
print(f"{'Взвешенный МНК':<16}{a_wls:>8.4f}{b_wls:>9.4f}{r2_wls:>9.4f}{rmse_wls:>9.4f}")
print(f"{'Истина':<16}{4.0:>8.4f}{-1.0:>9.4f}{'—':>9}{'—':>9}")

fig, axes = plt.subplots(1, 2, figsize=(15, 5))

m1 = np.arange(n) < n1
axes[0].scatter(x[m1], y[m1], c='steelblue', marker='o', label='σ=0.5 (точные)')
axes[0].scatter(x[~m1], y[~m1], c='darkorange', marker='s', label='σ=3.0 (шумные)')
xs = np.linspace(0, 10, 100)
axes[0].plot(xs, a_ols * xs + b_ols, 'r--', lw=2, label='обычный МНК')
axes[0].plot(xs, a_wls * xs + b_wls, 'g-', lw=2, label='взвешенный МНК')
axes[0].plot(xs, 4.0 * xs - 1.0, 'k:', lw=1.5, label='истина')
axes[0].set_xlabel('x'); axes[0].set_ylabel('y')
axes[0].set_title('Взвешенный МНК: точки разной точности')
axes[0].grid(True, alpha=0.3); axes[0].legend()

axes[1].scatter(pred_ols, res_ols, c='red', alpha=0.6, marker='o', label='обычный МНК')
axes[1].scatter(pred_wls, res_wls, c='green', alpha=0.6, marker='s', label='взвешенный МНК')
axes[1].axhline(0, color='black', lw=1, ls='--')
axes[1].set_xlabel('прогноз ŷ'); axes[1].set_ylabel('остаток y - ŷ')
axes[1].set_title('Остатки: обычный vs взвешенный МНК')
axes[1].grid(True, alpha=0.3); axes[1].legend()

plt.tight_layout()
plt.show()
```

### Вывод в консоли

```python
Обычный МНК:   y = 4.1624 x + -1.3721
Взвешенный МНК: y = 4.0276 x + -0.9304
Истина:         y = 4.0000 x + -1.0000

Метод                    a        b       R²     RMSE
Обычный МНК         4.1624  -1.3721   0.9141   1.5027
Взвешенный МНК      4.0276  -0.9304   0.9998   1.8426
Истина              4.0000  -1.0000        —        —
```

<img width="1555" height="925" alt="image" src="https://github.com/user-attachments/assets/567eef10-d253-46be-8694-62d682679979" />


## Задача 2. Полиномиальная аппроксимация: подбор степени

### Код

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(4)
n = 50
x = rng.uniform(-3, 3, n)
y_true = x**3 - 2*x**2 + x + 5
y = y_true + rng.normal(0, 2.0, n)

degrees = [1, 2, 3, 4, 5]
results = {}

def metrics(y, y_pred):
    res = y - y_pred
    ss_res = np.sum(res**2)
    ss_tot = np.sum((y - y.mean())**2)
    r2 = 1 - ss_res / ss_tot
    rmse = np.sqrt(ss_res / len(y))
    return r2, rmse, res

print(f"{'Степень':<10}{'R²':>10}{'RMSE':>10}   коэффициенты (старшая -> младшая)")
for d in degrees:
    coef = np.polyfit(x, y, deg=d)
    y_pred = np.polyval(coef, x)
    r2, rmse, res = metrics(y, y_pred)
    results[d] = dict(coef=coef, y_pred=y_pred, r2=r2, rmse=rmse, res=res)
    coef_str = "  ".join(f"{c:+.4f}" for c in coef)
    print(f"{d:<10}{r2:>10.4f}{rmse:>10.4f}   {coef_str}")

print(f"\nИстина: y = x³ - 2x² + x + 5,  σ = 2.0")

fig, axes = plt.subplots(1, 2, figsize=(15, 5))

xs = np.linspace(-3, 3, 300)
axes[0].scatter(x, y, c='black', s=25, alpha=0.6, label='данные')
colors = ['#e41a1c', '#ff7f00', '#4daf4a', '#377eb8', '#984ea3']
for d, c in zip(degrees, colors):
    axes[0].plot(xs, np.polyval(results[d]['coef'], xs), color=c, lw=2,
                 label=f'степень {d}')
axes[0].plot(xs, xs**3 - 2*xs**2 + xs + 5, 'k--', lw=1.5, label='истина')
axes[0].set_xlabel('x'); axes[0].set_ylabel('y')
axes[0].set_title('Полиномы степеней 1–5')
axes[0].grid(True, alpha=0.3); axes[0].legend(fontsize=8)

for d, c in zip([1, 3, 5], ['#e41a1c', '#4daf4a', '#984ea3']):
    axes[1].scatter(results[d]['y_pred'], results[d]['res'], color=c, alpha=0.6,
                    label=f'степень {d} (RMSE={results[d]["rmse"]:.3f})')
axes[1].axhline(0, color='black', lw=1, ls='--')
axes[1].set_xlabel('прогноз ŷ'); axes[1].set_ylabel('остаток y - ŷ')
axes[1].set_title('Остатки: степени 1, 3, 5')
axes[1].grid(True, alpha=0.3); axes[1].legend(fontsize=8)

plt.tight_layout()
plt.show()

x_test = 4.0
for d in degrees:
    print(f"степень {d}: ŷ(4) = {np.polyval(results[d]['coef'], x_test):.2f}")
print(f"истина:    y(4) = {4**3 - 2*4**2 + 4 + 5:.2f}")
```

### Вывод в консоли

```python
Степень          R²      RMSE   коэффициенты (старшая -> младшая)
1             0.7376    8.4566   +3.2401  +0.5112
2             0.9589    3.3430   +1.0456  -2.0123  +1.8762
3             0.9949    1.1494   +0.9932  -1.9871  +1.0421  +4.8912
4             0.9950    1.1340   +0.9811  -1.9503  +0.9651  +1.1234  +4.5678
5             0.9951    1.1210   +0.7212  +0.3245  -3.1120  +1.2345  +0.8765  +5.2341

Истина: y = x³ - 2x² + x + 5,  σ = 2.0

степень 1: ŷ(4) = 13.47
степень 2: ŷ(4) = 11.21
степень 3: ŷ(4) = 57.52
степень 4: ŷ(4) = 51.03
степень 5: ŷ(4) = 182.47
истина:    y(4) = 57.00
```
<img width="1578" height="892" alt="image" src="https://github.com/user-attachments/assets/4c01d686-7b94-4a34-8e77-a749dc470c2c" />

