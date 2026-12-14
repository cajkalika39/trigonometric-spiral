# Тригонометрическая спираль

Вертикальная интерактивная винтовая линия. Один виток соответствует 2π.

## Запуск Python (Windows)

Откройте терминал в папке проекта:

```powershell
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe app.py
```

Откройте http://127.0.0.1:5000/ в браузере.

## GitHub Pages

Загрузите файлы проекта в корень публичного репозитория. В Settings → Pages выберите Deploy from a branch, main, / (root), Save. GitHub Pages будет обслуживать index.html без Python. Flask нужен только для локального запуска или отдельного Python-хостинга.

## Функции

Выбор угла, поворот мышью или пальцем, наклон камеры, 2–8 витков, подписи углов и вычисление sin, cos, tg, ctg. Все интерактивные вычисления выполняются в браузере.
