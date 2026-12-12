# Василий · Data Science

Изучаю машинное обучение. Особенно интересуюсь рекомендательными системами, ранжированием и оценкой качества моделей на данных с временной структурой.

## 🛠 Технологический стек

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-2C63AC?style=flat-square&logo=polars&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-287D63?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 📌 Избранный проект

### [Avito i2i Recsys](https://github.com/Vasiliy1010/avito-i2i-recsys)

Рекомендательная система для карточки объявления. По истории просмотров, добавлений в избранное и сообщений она подбирает до 10 объявлений, по которым покупатель с наибольшей вероятностью впервые напишет продавцу в ближайшие 24 часа.

- **Подход.** Поиск кандидатов по истории и графу взаимодействий, ранжирование ансамблем LightGBM и нейросетей, попарное сравнение первых двух кандидатов.
- **Качество.** NDCG@10 **0.18679** на 18 679 запросах из двух исторических срезов. Recall@100 генерации кандидатов **0.43661** на последнем срезе.
- **Воспроизводимость.** Опубликованы код, веса финального ранкера и предикты. Повторный запуск воспроизводит отправленный на Stepik `answer.csv` с тем же SHA‑256.

[Код и описание решения →](https://github.com/Vasiliy1010/avito-i2i-recsys#readme)
