# Анализ резюме HeadHunter

Учебный проект по анализу данных на Python. В ноутбуке я исследую,
как зарплатные ожидания соискателей связаны с городом, образованием
и опытом работы.

## Что сделано

- Из исходных полей выделены возраст, стаж, город и другие признаки.
- Желаемые зарплаты переведены в рубли по курсу на дату обновления резюме.
- Построены графики распределений и сравнений между группами.
- Обработаны дубликаты, пропуски и выбросы.

## Как запустить

1. Положите `dst-3.0_16_1_hh_database (1).csv` и `ExchangeRates (1).zip`
   рядом с ноутбуком.
2. Установите библиотеки: `python -m pip install pandas numpy matplotlib seaborn plotly ipykernel`.
3. Откройте ноутбук и выполните все ячейки по порядку.

## Графики

- [Распределение стажа](Графики/experience_distribution.png)
- [Распределение желаемой зарплаты](Графики/salary_distribution.png)
- [Желаемая зарплата по образованию](Графики/salary_by_education.png)
- [Желаемая зарплата по городам](Графики/salary_by_city.png)
- [Желаемая зарплата по готовности к переезду и командировкам](Графики/salary_by_mobility.png)
- [Тепловая карта зарплаты по возрасту и образованию](Графики/salary_by_age_and_education.png)
- [Стаж и возраст соискателей](Графики/experience_vs_age.png)
- [Удалённая работа по городам](Графики/remote_work_by_city.png)
- [Желаемая зарплата по стажу](Графики/salary_by_experience.png)
- [Распределение логарифма возраста и границы выбросов](Графики/log_age_distribution.png)

## Интерактивные графики

Откройте график по ссылке. Наведите курсор на график, чтобы увидеть значения.

- [Распределение возраста](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/age_distribution.html)
- [Распределение стажа](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/experience_distribution.html)
- [Распределение зарплаты — гистограмма до 300 тыс. и полный разброс](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/salary_distribution.html)
- [Медианная зарплата по образованию](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/salary_by_education.html)
- [Желаемая зарплата по городам](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/salary_by_city.html)
- [Зарплата по готовности к переезду и командировкам](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/salary_by_mobility.html)
- [Зарплата по возрасту и образованию](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/salary_by_age_and_education.html)
- [Стаж и возраст соискателей](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/experience_vs_age.html)
- [Удалённая работа по городам](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/remote_work_by_city.html)
- [Медианная зарплата по стажу](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/salary_by_experience.html)
- [Логарифм возраста и границы выбросов](https://romababushkin.github.io/hh-resume-analysis/%D0%93%D1%80%D0%B0%D1%84%D0%B8%D0%BA%D0%B8/log_age_distribution.html)

## Исходные данные

[Скачать датасет HeadHunter (ZIP)](https://drive.google.com/file/d/1GY_cI31IdS48U5gt2jJFDpyKH1Y-vo9F/view)

Распакуйте архив и положите CSV рядом с ноутбуком.

