## Отчёт по лабораторной работе

Выполнили:


Студент (ФИО) | Роль в проекте   | Оценка
-------------|---------------------|------
Немкова Анастасия | обучал pre-traing GPT | 


## До-обучение предобученной GPT-сети

Использовалась модель `GPT-2 Medium`, которая  обучалась на датасете статей с medium ([датасет](https://www.kaggle.com/datasets/fabiochiusano/medium-articles))

Тексты статей были очищены от лишних переносов строк и приводились к единому формату. Каждая статья обрезалась до 256 токенов для экономии памяти и ускорения обучения, при этом сохранялась смысловая целостность абзацев.

Токенизация проводилась с помощью встроенного токенизатора GPT-2. Для эффективной работы с памятью использовался динамический паддинг - заполнение коротких текстов только в пределах одного батча.

Для обучения были подобраны оптимальные гиперпараметры: learning rate - 3e-5, размер батча 1 с накоплением градиентов (effective batch size=8), 3 эпохи обучения. Для экономии памяти использовались gradient checkpointing и mixed precision training (FP16).

Модель обучалась с валидацией после каждой эпохи, отслеживались метрики loss и perplexity. Для предотвращения переобучения использовалась стратегия сохранения лучшей модели по итогам валидации

**Результаты**
Метрики на валидации:

Loss: 3.1669

Perplexity: 23.73

**Примеры генерации**

__Промпт__: 'Artificial intelligence is'

__Результат__: Artificial intelligence is a huge topic in the tech industry. People believe that AI will improve our lives, but the truth is that it is not possible. The problem is that machines can not master all the knowledge and skills we have, and this is the reason why there are many problems in AI such as the 'brain drain' and the shortage of skilled AI engineers. The next steps in AI are:. 1. Artificial intelligence will be a revolution


__Промпт__: 'The future of machine learning'

__Результат__: The future of machine learning: a survey of the current state of the art. In this article, I will provide an overview of the most common questions and concerns about machine learning. I will also discuss some of the best ways to use machine learning in your professional career.. What is Machine Learning?. Machine learning refers to the process of learning how to make predictions, using data and algorithms, from data. Machine learning requires the use of large amounts of


__Промпт__: 'Generative networks is'

__Результат__: Generative networks is a technique that uses deep learning to analyze large data sets. It is used in the area of machine learning and machine learning applications. This technique uses the model that the algorithm is trained on and can be used in a number of applications. In this article, I will show you how to use it in Python. We are going to use it to analyze a dataset and we are going to use it to generate a new data set.

**Что получилось**

✅ Адаптация к данным: Модель научилась генерировать текст в стиле статей из датасета.

✅ Сохранение связности: Нет явной деградации логики текста.

✅ Экономия памяти: Adafactor и gradient checkpointing позволили обучать модель на одном GPU.

**Что не получилось**

❌Показатели метрик требуют доработки

❌ Нестабильность процесса генерации

❌ Медленная скорость обучения

❌ Ограничение длины текста(максимум 256 токенов)


**Что можно улучшить**

🔧 Увеличить датасет (минимум 50 тыс. статей).

🔧 Добавить более разнообразные тексты.

🔧 Увеличить число эпох до 10 -15.

🔧 Протестировать AdamW с lr=2e-5.