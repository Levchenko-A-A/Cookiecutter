Шаблон проекта для быстрого создания Python-приложений с использованием Cookiecutter.

## Описание

Этот шаблон предоставляет базовую структуру проекта. 
Включает в себя настройку окружения разработки, 
базовые зависимости для работы с данными (pandas, numpy, scikit-learn), 
инструменты для тестирования и линтинга, а также Jupyter notebook для исследований.

## Установка

0. Склонируйте проект

```bash
git clone https://github.com/Levchenko-A-A/Cookiecutter.git
```

1. Установите библиотеку `cookiecutter` в виртуальном окружении:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Создайте проект:
```bash
# сначала перейдите в нужную директорию
cookiecutter https://github.com/Levchenko-A-A/Cookiecutter.git
```

## Лицензия

MIT