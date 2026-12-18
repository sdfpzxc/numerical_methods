# Домашнее задание: Метод Ньютона и метод секущих

**Формат сдачи:** файл `.py` с решениями. По каждой задаче — короткий вывод (2–3 предложения).

**Что должно быть в коде:**
- функции `newton`, `secant` (можно взять из лекции);
- журнал итераций для каждого метода;
- вывод таблицы: метод → корень → число итераций.

---

## Решение задач

```python
import numpy as np
import matplotlib.pyplot as plt

def bisection(f, a, b, eps=1e-10, max_iter=100):
    if f(a) * f(b) > 0:
        raise ValueError("На концах отрезка функция должна иметь разные знаки")
    journal = []
    for k in range(1, max_iter + 1):
        c = (a + b) / 2
        fc = f(c)
        journal.append({"k": k, "a": a, "b": b, "c": c, "f(c)": fc, "b-a": b - a})
        if abs(fc) < eps or (b - a) / 2 < eps:
            return c, journal
        if f(a) * fc < 0:
            b = c
        else:
            a = c
    return (a + b) / 2, journal

def newton(f, df, x0, eps=1e-10, max_iter=100):
    x = x0
    journal = []
    for k in range(1, max_iter + 1):
        fx = f(x)
        dfx = df(x)
        if abs(dfx) < 1e-15:
            raise ValueError("Производная близка к нулю — метод не работает")
        x_new = x - fx / dfx
        step = abs(x_new - x)
        journal.append({"k": k, "x": x, "f(x)": fx, "df(x)": dfx, "step": step})
        if step < eps or abs(f(x_new)) < eps:
            return x_new, journal
        x = x_new
    return x, journal

def secant(f, x0, x1, eps=1e-10, max_iter=100):
    journal = []
    x_prev, x_curr = x0, x1
    for k in range(1, max_iter + 1):
        f_prev = f(x_prev)
        f_curr = f(x_curr)
        if abs(f_curr - f_prev) < 1e-15:
            raise ValueError("Деление на ноль в секущих")
        x_new = x_curr - f_curr * (x_curr - x_prev) / (f_curr - f_prev)
        step = abs(x_new - x_curr)
        journal.append({"k": k, "x": x_new, "f(x)": f(x_new), "step": step})
        if step < eps or abs(f(x_new)) < eps:
            return x_new, journal
        x_prev, x_curr = x_curr, x_new
    return x_curr, journal

print("ЗАДАЧА 1")

def f1(x): return x**3 - 2*x - 5
def df1(x): return 3*x**2 - 2

print(f"f(2) = {f1(2):.4f}")
print(f"f(3) = {f1(3):.4f}")
print(f"Знаки разные: {f1(2) * f1(3) < 0}\n")

eps1 = 1e-10
root_b, jr_b = bisection(f1, 2, 3, eps=eps1)
root_n, jr_n = newton(f1, df1, 2.0, eps=eps1)
root_s, jr_s = secant(f1, 2.0, 3.0, eps=eps1)

print("Журнал метода Ньютона:")
print(f"{'k':>3} | {'x':>15} | {'f(x)':>15} | {'df(x)':>15} | {'step':>15}")
print("-" * 75)
for r in jr_n:
    print(f"{r['k']:3d} | {r['x']:15.10f} | {r['f(x)']:15.6e} | "
          f"{r['df(x)']:15.6f} | {r['step']:15.6e}")

print("\nЖурнал метода секущих:")
print(f"{'k':>3} | {'x':>15} | {'f(x)':>15} | {'step':>15}")
print("-" * 60)
for r in jr_s:
    print(f"{r['k']:3d} | {r['x']:15.10f} | {r['f(x)']:15.6e} | {r['step']:15.6e}")

print("\n ТАБЛИЦА:")
print(f"{'Метод':>10} | {'Корень':>20} | {'Итераций':>9}")
print("-" * 45)
print(f"{'Бисекция':>10} | {root_b:20.12f} | {len(jr_b):9d}")
print(f"{'Секущие':>10} | {root_s:20.12f} | {len(jr_s):9d}")
print(f"{'Ньютон':>10} | {root_n:20.12f} | {len(jr_n):9d}")

print("ЗАДАЧА 2")

def f2(x): return x**3 - 2*x + 2
def df2(x): return 3*x**2 - 2

xx = np.linspace(-3, 3, 400)
plt.figure(figsize=(8, 5))
plt.plot(xx, f2(xx), 'b-', lw=2, label='$f(x) = x^3 - 2x + 2$')
plt.axhline(0, color='gray', lw=1)
plt.axvline(-1.769, color='r', ls='--', alpha=0.5, label='Корень ≈ -1.769')
plt.xlabel('x'); plt.ylabel('f(x)')
plt.title('График $f(x) = x^3 - 2x + 2$')
plt.grid(True, alpha=0.3); plt.legend(); plt.tight_layout(); plt.show()

print("\n1. Ньютон, x0 = 0:")
try:
    r_n0, j_n0 = newton(f2, df2, 0.0, eps=1e-10, max_iter=20)
    for r in j_n0:
        print(f"  k={r['k']:2d}: x={r['x']:10.6f}, f'(x)={r['df(x)']:10.6f}, step={r['step']:.3e}")
except Exception as e:
    print(f"  Ошибка: {e}")

print("\n2. Ньютон, x0 = -2:")
r_n2, j_n2 = newton(f2, df2, -2.0, eps=1e-10)
print(f"  Корень: {r_n2:.10f}, итераций: {len(j_n2)}")

print("\n3. Секущие, x0 = -2, x1 = -1:")
r_s2, j_s2 = secant(f2, -2.0, -1.0, eps=1e-10)
print(f"  Корень: {r_s2:.10f}, итераций: {len(j_s2)}")

print("\n4. Бисекция на [-2, -1]:")
r_b2, j_b2 = bisection(f2, -2.0, -1.0, eps=1e-10)
print(f"  Корень: {r_b2:.10f}, итераций: {len(j_b2)}")

print("\nИТОГОВАЯ ТАБЛИЦА:")
print(f"{'Метод':>10} | {'Старт':>12} | {'Корень':>20} | {'Итераций':>9}")
print("-" * 60)
print(f"{'Ньютон':>10} | {'0':>12} | {'не сошёлся':>20} | {'-':>9}")
print(f"{'Ньютон':>10} | {'-2':>12} | {r_n2:20.10f} | {len(j_n2):9d}")
print(f"{'Секущие':>10} | {'-2, -1':>12} | {r_s2:20.10f} | {len(j_s2):9d}")
print(f"{'Бисекция':>10} | {'[-2, -1]':>12} | {r_b2:20.10f} | {len(j_b2):9d}")

print("ЗАДАЧА 3")

def f3(x, k): return np.cos(x) - k*x
def df3(x, k): return -np.sin(x) - k

k = 0.5
print(f"\n1. k = {k}, отрезок [0, 2]:")
print(f"  f(0) = {f3(0, k):.4f} > 0")
print(f"  f(2) = {f3(2, k):.4f} < 0")

r_b3, j_b3 = bisection(lambda x: f3(x, k), 0, 2, eps=1e-10)
r_n3, j_n3 = newton(lambda x: f3(x, k), lambda x: df3(x, k), 0.0, eps=1e-10)
r_s3, j_s3 = secant(lambda x: f3(x, k), 0.0, 2.0, eps=1e-10)

print(f"{'Метод':>10} | {'Корень':>20} | {'Итераций':>9}")
print("-" * 45)
print(f"{'Бисекция':>10} | {r_b3:20.12f} | {len(j_b3):9d}")
print(f"{'Ньютон':>10} | {r_n3:20.12f} | {len(j_n3):9d}")
print(f"{'Секущие':>10} | {r_s3:20.12f} | {len(j_s3):9d}")

print("\n2. Зависимость от k:")
ks = [0.5, 1.0, 2.0, 5.0]
print(f"{'k':>6} | {'Корень':>20} | {'Итераций Ньютона':>16}")
print("-" * 50)
for k_val in ks:
    r, jr = newton(lambda x: f3(x, k_val), lambda x: df3(x, k_val), 0.0, eps=1e-10)
    print(f"{k_val:6.1f} | {r:20.12f} | {len(jr):16d}")

print("\n3. Зависимость от eps (k = 0.5, x0 = 0):")
eps_vals = [1e-4, 1e-8, 1e-12]
print(f"{'eps':>10} | {'Итераций':>9} | {'Факт. ошибка':>15}")
print("-" * 45)
for eps in eps_vals:
    r, jr = newton(lambda x: f3(x, 0.5), lambda x: df3(x, 0.5), 0.0, eps=eps)
```

**Вывод консоли:**
<img width="602" height="509" alt="image" src="https://github.com/user-attachments/assets/c6ac93ab-b64d-4dc6-9194-f4631df0fc80" />
<img width="824" height="586" alt="image" src="https://github.com/user-attachments/assets/0d1b04c3-6bd7-4210-8fe0-0df5e38462d4" />
<img width="580" height="962" alt="image" src="https://github.com/user-attachments/assets/e9c9656f-16f8-4e47-b526-c20e838ee3ce" />
<img width="877" height="275" alt="image" src="https://github.com/user-attachments/assets/37cc69ae-60e4-4d2f-b3cd-7b4859ad37e6" />

**Ответы: **
### Задача 1

**Во сколько раз Ньютон быстрее бисекции? Совпадают ли корни до \(10^{-10}\)?**  
Ньютон сходится за 5 итераций против 33 у бисекции — примерно в 6.6 раза быстрее, все три метода дают один и тот же корень \(x \approx 2.0945514815\), совпадение до \(10^{-10}\) подтверждено

### Задача 2

**Почему Ньютон с \(x_0 = 0\) не сходится? Связано ли это с \(f'(x_k)\)?**  
При \(x_0 = 0\) метод попадает в цикл: \(0 \to 1 \to 0 \to 1 \dots\), в точке \(x = 0\) производная \(f'(0) = -2\), и шаг \(x_1 = 0 - f(0)/f'(0) = 1\). Затем из \(x=1\): \(f(1) = 1\), \(f'(1) = 1\), шаг \(x_2 = 0\) метод зацикливается, потому что производная не равна нулю, но шаг уводит точку в симметричную позицию, это классический пример чувствительности Ньютона к стартовому приближению: при неудачном выборе \(x_0\) метод может не сходиться, даже если корень существует

### Задача 3

**Как параметр \(k\) и точность \(\varepsilon\) влияют на число итераций? Совпадает ли рост числа итераций с теоретической оценкой?**  
Параметр \(k\) почти не влияет на число итераций Ньютона: для \(k = 0.5, 1, 2, 5\) метод сходится за 4 итерации, точность \(\varepsilon\) влияет слабо: при переходе от \(10^{-4}\) к \(10^{-8}\) добавляется 1 итерация, от \(10^{-8}\) к \(10^{-12}\) — еще 1, это согласуется с квадратичной сходимостью ньютона: примерно +1 итерация на каждые два знака точности (то есть каждое удесятерение точности требует не более одной дополнительной итерации, а удвоение числа верных знаков — ровно одну)
