# Лабораторные работы по программированию на Python

Материалы курса «Программирование и обработка данных на Python» (ИТМО):

1. [Анализ велопроката в Сеуле с NumPy](lab-01-seoul-bike-sharing-numpy/README.md)
2. [Анализ временных рядов велопроката](lab-02-seoul-bike-sharing-time-series/README.md)
3. [Подготовка данных Stack Overflow](lab-03-stack-overflow-data-preparation/README.md)
4. [Поиск BM25 по Stack Overflow](lab-04-stack-overflow-bm25-search/README.md)
5. [Векторный поиск по Stack Overflow](lab-05-stack-overflow-vector-search/README.md)
6. [RAG-система с Gemini](lab-06-stack-overflow-rag-gemini/README.md)

## Структура проекта

```text
data/                       # локальные данные, результаты и секреты (не входят в Git)
lab-01-.../
  README.md
  notebooks/
    lab-01.ipynb
...
```

Для всех ноутбуков используется общий каталог `data/` в корне репозитория.
Датасеты и результаты не хранятся в Git: положите файлы, перечисленные в README
соответствующей работы, в этот каталог. Ноутбуки запускайте из корня репозитория,
чтобы относительные пути работали одинаково.

Для запуска ноутбуков установите Jupyter и зависимости, указанные в README
нужной лабораторной работы. Некоторые исходные датасеты необходимо получить
отдельно; они не включены в репозиторий.
