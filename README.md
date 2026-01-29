# Название: Home Credit Default Risk – Banking Scoring Pipeline

## Обзор проекта
Разработка интерпретируемой модели кредитного скоринга для оценки вероятности дефолта заемщика. Решение реализовано с соблюдением банковских стандартов: строгая фильтрация признаков, работа с WOE-преобразованием и детальный анализ бизнес-метрик.

## Стек технологий
* Data Processing: Pandas, NumPy, Pyarrow (для работы с parquet).
* Modeling: Scikit-learn, Statsmodels (VIF, Logistic Regression).
* Credit Scoring Tools: optbinning (Optimal Binning, Scorecard).
* Visualization: Matplotlib, Seaborn.

## Структура проекта
Решение разделено на модули для удобства поддержки:
1. `EDA notebook (1).ipynb` — Очистка и обработка основных анкетных и внешних данных.
2. `EDA notebook (2).ipynb` — Очистка и обработка дополнительных данных.
3. `modeling notebook.ipynb` — Финальный пайплайн: расчет IV, PSI, VIF, построение логистической регрессии и перевод модели в формат Scorecard.

## Инструкция по репликации
Для воспроизведения решения выполните следующие шаги:

1. Скачайте данные с сайта Kaggle: https://www.kaggle.com/c/home-credit-default-risk
2. Поместите исходные файлы в папку `raw-data/`.
3. Последовательно запустите `EDA notebook (1)` и `EDA notebook (2)`. Обработанные таблицы будут сохранены в папку `processed-data/` в формате `.parquet`.
4. Запустите `modeling notebook.ipynb` для построения и валидации модели.

## Ключевые этапы моделирования
* Однофакторный анализ: расчет PSI, оптимальный биннинг и WOE-преобразование, расчет IV.
* Многофакторный анализ: контроль мультиколлинеарности через VIF, проверка p-values, метод Forward Stepwise Selection.
* Валидация: Достигнут показатель Gini = 0.46. Реализован расчет таблицы порогов (Threshold Table) с метриками Approval Rate и Bad Rate.

## Статус
В процессе реализации сервиса прогнозирования с использованием FastAPI и Docker.
