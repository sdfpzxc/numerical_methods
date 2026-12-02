# Домашнее задание: Локализация корня и метод половинного деления
Формат сдачи: один файл .py с решениями и короткие ответы на вопросы после каждойзадачи. Не забудьте оформить все в m

**Решение задач:**
```python
import numpy as np
import matplotlib.pyplot as plt

def bisection(f, a, b, eps=1e-6, max_iter=100):
    """
    Метод половинного деления (бисекция)
    Возвращает: (корень, журнал итераций)
    """
    if f(a) * f(b) > 0:
        raise ValueError("На концах отрезка функция должна иметь разные знаки")
    
    journal = []
    for k in range(1, max_iter + 1):
        c = (a + b) / 2
        fc = f(c)
        journal.append({
            "k": k, "a": a, "b": b, "c": c, "f(c)": fc, "b-a": b - a
        })
        
        if abs(fc) < eps or (b - a) / 2 < eps:
            return c, journal
            
        if f(a) * fc < 0:
            b = c
        else:
            a = c
            
    return (a + b) / 2, journal

print("ЗАДАЧА 1")

def f1(x): return x**3 - 2*x - 5

print(f"Проверка смены знака:")
print(f"   f(2) = {f1(2):.4f}")
print(f"   f(3) = {f1(3):.4f}")
print(f"   Знаки разные: {f1(2) * f1(3) < 0}\n")

eps1 = 1e-6
root1, journal1 = bisection(f1, 2, 3, eps=eps1, max_iter=100)

print(f"3. Журнал итераций (eps = {eps1}):")
print(f"{'k':>3} | {'a':>10} | {'b':>10} | {'c':>10} | {'f(c)':>12} | {'b-a':>12}")
print("-" * 70)
for r in journal1:
    print(f"{r['k']:3d} | {r['a']:10.6f} | {r['b']:10.6f} | "
          f"{r['c']:10.6f} | {r['f(c)']:12.6e} | {r['b-a']:12.6e}")

print(f"\n4. Найденный корень: x = {root1:.8f}")
print(f"   f(x) = {f1(root1):.3e} (должно быть < {eps1})")
print(f"   Корень сошёлся: {abs(f1(root1)) < eps1}")

delta0 = 3 - 2
theory_iters1 = np.log2(delta0 / eps1)
print(f"\nТеоретическая оценка итераций: log2({delta0}/{eps1}) = {theory_iters1:.2f}")

print("ЗАДАЧА 2")

def f2(x): return x**3 - 4*x

print("Таблица значений на [-3, 3]:")
xs = np.arange(-3, 3.5, 0.5)
for x in xs:
    print(f"   x = {x:5.1f}, f(x) = {f2(x):8.4f}")

print("\nЛокализация корней:")
print(f"   f(-3) = {f2(-3)}, f(-1) = {f2(-1)}  смена знака на [-3, -1]")
print(f"   f(-1) = {f2(-1)}, f(1)  = {f2(1)}   смена знака на [-1, 1]")
print(f"   f(1)  = {f2(1)},  f(3)  = {f2(3)}   смена знака на [1, 3]")

intervals = [(-3, -1), (-1, 1), (1, 3)]
eps2 = 1e-8

print(f"\nБисекция с eps = {eps2}:")
print(f"{'Интервал':>15} | {'Корень (числ)':>15} | {'Корень (аналит)':>15} | {'|Δ|':>10} | {'Итераций':>9}")

for a, b in intervals:
    root, jr = bisection(f2, a, b, eps=eps2, max_iter=100)
    analytic = round(root)  
    
    if root < -1: analytic_root = -2.0
    elif -1 <= root <= 1: analytic_root = 0.0
    else: analytic_root = 2.0
    
    diff = abs(root - analytic_root)
    print(f"{f'[{a}, {b}]':>15} | {root:15.8f} | {analytic_root:15.8f} | "
          f"{diff:10.2e} | {len(jr):9d}")

print("\nАналитические корни: x(x-2)(x+2) = 0  {-2, 0, 2}")

print("\nБисекция на всём отрезке [-3, 3]:")
try:
    root_all, jr_all = bisection(f2, -3, 3, eps=eps2, max_iter=100)
    print(f"   корень: x = {root_all:.8f}, итераций: {len(jr_all)}")
    nearest = min([-2, 0, 2], key=lambda v: abs(v - root_all))
    print(f"   Ближайший аналит корень: {nearest}")
except ValueError as e:
    print(f"   Ошибка: {e}")

print("\nСтроим график f(x) = x^3 - 4x...")
xx = np.linspace(-3, 3, 400)
plt.figure(figsize=(8, 5))
plt.plot(xx, f2(xx), 'b-', lw=2, label='$f(x) = x^3 - 4x$')
plt.axhline(0, color='gray', lw=1)
plt.axvline(-2, color='r', ls='--', alpha=0.5, label='Корни: -2, 0, 2')
plt.axvline(0, color='r', ls='--', alpha=0.5)
plt.axvline(2, color='r', ls='--', alpha=0.5)
plt.scatter([-2, 0, 2], [0, 0, 0], color='red', zorder=5)
plt.xlabel('x'); plt.ylabel('f(x)')
plt.title('График $f(x) = x^3 - 4x$')
plt.grid(True, alpha=0.3)
plt.legend(); plt.tight_layout(); plt.show()

print("ЗАДАЧА 3")

def f3(x): return np.exp(x) - 3*x

print("Проверка [0, 1]:")
print(f"   f(0) = {f3(0):.4f} > 0")
print(f"   f(1) = {f3(1):.4f} < 0")

eps_list = [1e-2, 1e-4, 1e-6, 1e-8, 1e-10]
print(f"\nТаблица зависимости от eps:")
print(f"{'eps':>10} | {'Итераций':>9} | {'Длина интервала':>16} | {'|f(c)|':>12}")
print("-" * 60)

iter_counts = []
for eps in eps_list:
    root, jr = bisection(f3, 0, 1, eps=eps, max_iter=200)
    iters = len(jr)
    iter_counts.append(iters)
    length = jr[-1]['b-a'] if jr else 0
    print(f"{eps:10.0e} | {iters:9d} | {length:16.3e} | {abs(f3(root)):12.3e}")

print(f"\nТеорет оценка (Δ₀ = 1):")
for eps, iters in zip(eps_list, iter_counts):
    theory = np.log2(1.0 / eps)
    print(f"   eps = {eps:.0e}: теория = {theory:.1f}, факт = {iters}")

print("\nСтроим график зависимости итераций от eps...")
plt.figure(figsize=(8, 5))
plt.semilogx(eps_list, iter_counts, 'o-', color='purple', lw=2, label='Фактическое число итераций')
eps_theory = np.logspace(-10, -2, 100)
theory_iters = np.log2(1.0 / eps_theory)
plt.semilogx(eps_theory, theory_iters, '--', color='orange', label='Теория $\\log_2(1/\\varepsilon)$')
plt.xlabel('$\\varepsilon$ (логарифмическая шкала)')
plt.ylabel('Число итераций')
plt.title('Зависимость числа итераций бисекции от точности')
plt.grid(True, alpha=0.3)
plt.legend(); plt.tight_layout(); plt.show()
```

**Вывод консоли:**
<img width="601" height="613" alt="image" src="https://github.com/user-attachments/assets/86283630-65ad-42ef-a605-15918346db89" />
<img width="831" height="597" alt="image" src="https://github.com/user-attachments/assets/7529192f-235f-49d9-9e21-33882645f4d6" />
<img width="694" height="964" alt="image" src="https://github.com/user-attachments/assets/59811a25-0de8-4625-b4ec-d20ac33bf579" />
<img width="798" height="571" alt="image" src="https://github.com/user-attachments/assets/e0cca08e-61e2-4bdc-ab68-0622fe1f15f9" />

**Ответы на вопрсоы:**

# Ответы на вопросы

## Задача 1

**На какой итерации длина интервала впервые стала меньше 10^-6?**
На 19-й итерации (длина интервала примерно 9.5 * 10^-7).

**Совпадает ли это число с теоретической оценкой log₂(Δ₀ / e)?**
Да, оценка даeт log₂(1 / 10^-6) ~ 19.93, то есть около 20 итераций. Фактические 19 итераций отлично согласуются с теорией (точность достигнута чуть раньше за счёт проверки |f(c)| < ε).

## Задача 2

**Одинаковое ли число итераций для всех трёх корней? Почему?*
Почти одинаковое (в пределах 1–2 итераций)? число итераций зависит от начальной длины интервала Δ₀. Для интервалов [-3, -1], [-1, 1], [1, 3] длины равны 2, 2, 2 поэтому количество шагов примерно одинаково. Точное совпадение может отличаться на единицу из-за попадания середины интервала точно в корень

**Что произойдёт, если применить бисекцию к интервалу [-3, 3] целиком?**
На этом интервале f(-3) = -15 < 0, f(3) = 15 > 0 — смена знака есть, метод сработает. Но бисекция найдёт только один корень, вданном случае середина интервала c = 0 сразу попадает в корень x = 0, и метод завершится на первой же итерации, если бы середина не была корнем, метод нашёл бы один из крайних корней (-2 или 2) в зависимости от того, в какую половину он попадает

## Задача 3

**Каждое увеличение точности на 2 порядка (например, 10^-6 -> 10^-6) — на сколько итераций увеличивает работу?**
Увеличение точности на 2 порядка (в 100 раз) добавляет log₂(100) ≈ 6.64, то есть примерно 6–7 итераций. Это совпадает с теорией

**Почему метод бисекции называют «гарантированно сходящимся, но медленным»?**
Он гарантированно сходится, если на концах отрезка функция имеет разные знаки: на каждом шаге интервал сужается ровно в 2 раза, и корень всегда остаётся внутри. Но это медленный метод: для достижения точности e нужно O(log(1/ε)) итераций (линейная сходимость) для е = 10^-10 потребуется около 33 итераций, а, например, метод Ньютона сделает это за 4–5 шагов
