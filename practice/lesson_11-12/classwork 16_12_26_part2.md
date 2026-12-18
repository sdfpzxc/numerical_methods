# Аппроксимация и метод наименьших квадратов

## 8. Задачи на отработку

**Задача 1. Линейная аппроксимация с выбросом**
<img width="658" height="554" alt="image" src="https://github.com/user-attachments/assets/46201ace-d390-43cb-a355-5d187a873322" />

### Решение 1 задачи:
```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(0)
n = 30
x = rng.uniform(0, 10, n)
y_true = 3.0 * x + 2.0
y = y_true + rng.normal(0, 1.5, n)
y[15] += 20.0                      

def least_squares_linear(x, y):
    n = len(x)
    sx, sy = np.sum(x), np.sum(y)
    sxx, sxy = np.sum(x*x), np.sum(x*y)
    a = (n*sxy - sx*sy) / (n*sxx - sx**2)
    b = (sy - a*sx) / n
    return a, b

def metrics(x, y, a, b):
    y_pred = a*x + b
    res = y - y_pred
    ss_res = np.sum(res**2)
    ss_tot = np.sum((y - y.mean())**2)
    r2 = 1 - ss_res/ss_tot
    rmse = np.sqrt(ss_res/len(y))
    return y_pred, res, r2, rmse

a1, b1 = least_squares_linear(x, y)
y_pred1, res1, r2_1, rmse_1 = metrics(x, y, a1, b1)

mask = np.ones(n, dtype=bool); mask[15] = False
a2, b2 = least_squares_linear(x[mask], y[mask])
y_pred2, res2, r2_2, rmse_2 = metrics(x[mask], y[mask], a2, b2)

print(f"С выбросом : y = {a1:.4f}x + {b1:.4f} | R²={r2_1:.4f} | RMSE={rmse_1:.4f}")
print(f"Без выброса: y = {a2:.4f}x + {b2:.4f} | R²={r2_2:.4f} | RMSE={rmse_2:.4f}")
print(f"Истина     : y = 3.0000x + 2.0000 | RMSE≈1.5")

fig, axes = plt.subplots(1, 2, figsize=(14, 5))
axes[0].scatter(y_pred1, res1, alpha=0.7, color='crimson')
axes[0].axhline(0, color='k', ls='--')
axes[0].set_title('Остатки: с выбросом'); axes[0].grid(alpha=0.3)
axes[0].set_xlabel('прогноз ŷ'); axes[0].set_ylabel('y − ŷ')

axes[1].scatter(y_pred2, res2, alpha=0.7, color='steelblue')
axes[1].axhline(0, color='k', ls='--')
axes[1].set_title('Остатки: без выброса'); axes[1].grid(alpha=0.3)
axes[1].set_xlabel('прогноз ŷ'); axes[1].set_ylabel('y − ŷ')
plt.tight_layout(); plt.show()
```
<img width="1441" height="742" alt="image" src="https://github.com/user-attachments/assets/358b4e2a-c5b0-4c4b-90af-c39b481dfe8e" />

---

**Задача 2. Выбор модели: линейная или квадратичная**

<img width="703" height="681" alt="image" src="https://github.com/user-attachments/assets/70a3b1b3-c0c1-4590-bcc9-bf406970b6db" />


### Решение 2 задачи:
```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(1)
n = 40
x = rng.uniform(-5, 5, n)
y_true = 0.5*x**2 + x + 3
y = y_true + rng.normal(0, 1.0, n)

def metrics(y, y_pred):
    res = y - y_pred
    ss_res = np.sum(res**2)
    ss_tot = np.sum((y - y.mean())**2)
    return 1 - ss_res/ss_tot, np.sqrt(ss_res/len(y)), res

models = {}
for deg in (1, 2, 3):
    coef = np.polyfit(x, y, deg) 
    y_pred = np.polyval(coef, x)
    r2, rmse, res = metrics(y, y_pred)
    models[deg] = (coef, y_pred, r2, rmse, res)
    print(f"deg={deg}: R²={r2:.4f} | RMSE={rmse:.4f} | coef={np.round(coef, 3)}")

fig, axes = plt.subplots(1, 2, figsize=(14, 5))
for ax, deg, title in zip(axes, (1, 2), ('Линейная', 'Квадратичная')):
    _, y_pred, _, _, res = models[deg]
    ax.scatter(y_pred, res, alpha=0.7)
    ax.axhline(0, color='k', ls='--')
    ax.set_title(f'Остатки: {title} модель'); ax.grid(alpha=0.3)
    ax.set_xlabel('прогноз ŷ'); ax.set_ylabel('y − ŷ')
plt.tight_layout(); plt.show()
```
<img width="1470" height="752" alt="image" src="https://github.com/user-attachments/assets/4304ad3e-8009-4537-88a3-4859a52d561d" />


**Задача 2. Выбор модели: линейная или квадратичная**
<img width="655" height="679" alt="image" src="https://github.com/user-attachments/assets/c4f4233b-6b1f-4b4d-9622-b652ce23f2b6" />
