# Лабораторная работа № 2. Статистический анализ взаимосвязи (Вариант 4)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/lab2-statistical-analysis/blob/main/lab2_var4_analysis.ipynb)

> **Уфимский университет науки и технологий (УУНиТ)**  
> Кафедра автоматизированных систем управления  
> Дисциплина: **Бизнес-аналитика и большие данные**  
> Выполнил: студент гр. ПИ-403Б **Давлетбаев А.Р.**  
> Проверил: преподаватель **Зиязетдинов Д.С.**

Полный перенос лабораторной работы № 2 из Excel в Python / Google Colab с пошаговыми пояснениями, математическими формулами, графиками и проверкой всех расчётов.

---

## Структура проекта

```text
lab2-statistical-analysis/
├── lab2_var4_analysis.ipynb   # Основной Jupyter/Colab-ноутбук (пошаговый разбор всех листов)
├── data/
│   ├── synthetic_data.csv     # Сгенерированные выборки X, E, Y, Y2 (n = 200)
│   ├── moextl.csv             # Котировки индекса MOEXTL (2009–2019, 2675 записей)
│   ├── mtss.csv               # Котировки акции MTSS (2011–2019, 1960 записей)
│   └── monitors.csv           # Мониторы Samsung с nix.ru (20 моделей)
├── requirements.txt           # Зависимости Python
├── .gitignore
└── README.md
```

---

## Как загрузить на GitHub и открыть в Google Colab

### Вариант А: Через веб-интерфейс GitHub (без консоли)
1. Создайте новый репозиторий на [GitHub](https://github.com/new) (например, `lab2-statistical-analysis`).
2. Нажмите **Add file → Upload files** и перетащите туда всё содержимое папки проекта (`lab2_var4_analysis.ipynb`, папку `data/`, `README.md`, `requirements.txt`, `.gitignore`).
3. Нажмите **Commit changes**.
4. Откройте файл `lab2_var4_analysis.ipynb` прямо на GitHub и в первой кодовой ячейке замените `USERNAME` в строке `GITHUB_RAW_BASE` на ваш логин GitHub:
   ```python
   GITHUB_RAW_BASE = "https://raw.githubusercontent.com/<ВАШ_ЛОГИН>/lab2-statistical-analysis/main/data"
   ```
   *(Также замените `USERNAME` в ссылке бейджа `Open In Colab` в этом `README.md`.)*
5. Откройте [Google Colab](https://colab.research.google.com/), выберите вкладку **GitHub**, вставьте ссылку на ваш репозиторий и нажмите **Запустить всё** (`Runtime → Run all`).

### Вариант Б: Через Git в терминале
```bash
cd lab2-statistical-analysis
git init
git add .
git commit -m "Lab 2 (Variant 4): Excel to Python/Colab"
git branch -M main
git remote add origin https://github.com/<ВАШ_ЛОГИН>/lab2-statistical-analysis.git
git push -u origin main
```
После `git push` замените `USERNAME` в `GITHUB_RAW_BASE` внутри ноутбука (и в `README.md`), затем нажмите на бейдж **Open In Colab**.

---

## Локальный запуск

```bash
pip install -r requirements.txt
jupyter notebook lab2_var4_analysis.ipynb
```
