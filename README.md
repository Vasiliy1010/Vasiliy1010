# Василий · Data Science

Изучаю машинное обучение. Особенно интересуюсь рекомендательными системами, ранжированием и оценкой качества моделей на данных с временной структурой.

## 🛠 Технологический стек

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-BA4A00?style=flat-square&logo=openjdk&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 📌 Избранный проект

### [Avito i2i Recsys](https://github.com/Vasiliy1010/avito-i2i-recsys)

Рекомендательная система для карточки объявления. По истории просмотров, добавлений в избранное и сообщений она подбирает до 10 объявлений, по которым покупатель с наибольшей вероятностью впервые напишет продавцу в ближайшие 24 часа.

- **Подход.** Поиск кандидатов по истории и графу взаимодействий, ранжирование ансамблем LightGBM и нейросетей, попарное сравнение первых двух кандидатов.
- **Качество.** NDCG@10 **0.18679** на 18 679 запросах из двух исторических срезов. Recall@100 генерации кандидатов **0.43661** на последнем срезе.
- **Воспроизводимость.** Опубликованы код, веса финального ранкера и предикты. Повторный запуск воспроизводит отправленный на Stepik `answer.csv` с тем же SHA‑256.

[Код и описание решения →](https://github.com/Vasiliy1010/avito-i2i-recsys#readme)

## Другие проекты

### [First Lab · Парсер на Java](https://github.com/Vasiliy1010/Repository_for_first_lab)

Учебное приложение импортирует записи о миссиях из JSON, XML, YAML и TXT. Фабрика выбирает парсер по расширению файла, а веб-интерфейс позволяет просматривать записи и формировать отчёты. Стек — Java, Spring Boot, Jackson, PostgreSQL.

### [Alfa · Помощник для предпринимателей](https://github.com/Vasiliy1010/Repository_for_Alfa_Bank)

Хакатонный веб-прототип для Альфа-Банка. Интерфейс демонстрирует экспресс-аудит бизнеса, прогноз кассовых разрывов, аналитику посещаемости и сценарий распределения платежей. Стек — Java, Spring Boot, HTML, CSS и JavaScript.
