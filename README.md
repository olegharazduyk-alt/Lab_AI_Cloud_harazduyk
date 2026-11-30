# Аналіз активності користувачів мобільного застосунку

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<ваш-логін>/<назва-репозиторію>/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту
Навчальний проєкт до лабораторної роботи № 11 «Gemini Notebook, Google Colab і GitHub» (варіант 5). У роботі виконано аналіз тривалості сесій користувачів мобільного застосунку за платформами (`iOS`, `Android`) із використанням бібліотек `pandas` та `matplotlib`.

## Структура репозиторію
- `notebooks/` — Google Colab notebook із кодом, аналізом даних, діаграмами та «Журналом AI» (`lab_analysis.ipynb`)
- `data/` — навчальний синтетичний набір даних (`mobile_users.csv`)
- `docs/` — збережені графіки (`chart.png`) та допоміжні матеріали

## Як запустити
1. Натисніть кнопку **Open In Colab** у верхній частині цього файлу.
2. У середовищі Google Colab виконайте **Runtime → Run all** (або **Restart session and run all**).

## Дані
Набір даних є навчальним (синтетичним) і містить 30 записів та 5 полів:
- `user_id` — ідентифікатор користувача;
- `platform` — мобільна платформа (`iOS` або `Android`);
- `session_min` — тривалість сесії у хвилинах;
- `screens_viewed` — кількість переглянутих екранів;
- `country` — код країни користувача.

## Результати
![Середня тривалість сесії за платформами](docs/chart.png)

## Автор
Клим'юк Святослав, група ПІ-25-01
