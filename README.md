# ⚡ Лабораторная работа №5: Пул потоков и Потокбезопасная очередь (Thread-Safe Queue)

<div align="center">

![C++11](https://img.shields.io/badge/C%2B%2B-11-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Queue](https://img.shields.io/badge/Task--Queue-ThreadPool-green?style=for-the-badge)
![BSU](https://img.shields.io/badge/ВГУ-ПММ-0055A5?style=for-the-badge)

*Организация пула рабочих потоков и шаблон проектирования Task Queue для динамической балансировки нагрузки.*

</div>

---

## 📌 Описание проекта
Пятая лабораторная работа по дисциплине **"Параллельное программирование"** (ПММ ВГУ). Демонстрирует разделение большой задачи на подзадачи (чанки) и их распределение через потокбезопасную очередь задач.

---

## 🎯 Архитектура решения

1. **Класс `ThreadSafeQueue`:**
   - Инкапсулирует `std::queue<Task>`.
   - Защита критической секции очереди реализована через системный семафор WinAPI (`CreateSemaphore`, `WaitForSingleObject`, `ReleaseSemaphore`).
   - Предоставляет методы `push()` и `try_pop()` для безопасного доступа из нескольких процессов.
2. **Пул рабочих потоков (`worker_task`):**
   - Потоки непрерывно извлекают подзадачи из очереди до тех пор, пока очередь не опустеет.
   - Позволяет эффективно сбалансировать нагрузку независимо от количества ядер ЦП.

---

## 💻 Пример работы программы

```text
--- Non-parallel ---
Result: 15

--- Parallel (Thread-Safe Queue & Thread Pool) ---
Aggregated result: 15

================================
Final comparison:
Non-parallel result = 15
Parallel result     = 15
================================
```

---

<div align="center">
  <sub>Разработано в рамках курса "Параллельное программирование" на факультете ПММ ВГУ.</sub>
</div>
