\# 🧠 Marketing Masterskaya 2



\## 📋 Описание проекта

Проект посвящён анализу маркетинговых данных и построению моделей машинного обучения для прогнозирования вероятности покупки клиентами.



Используются библиотеки:

\- pandas, numpy, matplotlib, seaborn  

\- scikit-learn (RandomForest, LogisticRegression, Pipeline, ColumnTransformer и др.)  

\- LightGBM, XGBoost  

\- Phik для корреляционного анализа  



---



\## 📂 Датасеты



| Файл | Описание |

|------|-----------|

| \*\*apparel-purchases.csv\*\* | Данные о покупках клиентов по дням и по товарам. В каждой записи указана покупка определённого товара, его цена и количество. |

| \*\*apparel-messages.csv\*\* | Рассылки, которые были отправлены клиентам из таблицы покупок. |

| \*\*full\_campaign\_daily\_event.csv\*\* | Агрегация общей базы рассылок по дням и типам событий. |

| \*\*full\_campaign\_daily\_event\_channel.csv\*\* | Агрегация по дням с учётом событий и каналов рассылки. |

| \*\*target.csv\*\* | Таблица с целевым признаком: <br> • `client\_id` — идентификатор клиента <br> • `target` — совершил ли клиент покупку в целевом периоде. |



📎 Все датасеты можно скачать по ссылке:  

👉 \[Google Drive](https://drive.google.com/drive/folders/1vgpezxZ0WbO6N6o7mfuQ3ODNO33GGeF-?usp=drive\_link)


Как запустить проект



Склонировать репозиторий:



git clone https://github.com/misterbake/marketing\_masterskaya2.git

cd marketing\_masterskaya2





(Опционально) создать виртуальное окружение:



python -m venv venv

source venv/Scripts/activate  # Windows

\# или

source venv/bin/activate      # Linux/Mac





Установить зависимости:



pip install -r requirements.txt





Запустить ноутбук:



jupyter notebook main.ipynb



🧠 Цель проекта



Разработать пайплайн машинного обучения, объединяющий данные из нескольких таблиц (покупки, рассылки, события), провести агрегацию, фиче-инжиниринг и подобрать оптимальную модель с метрикой ROC-AUC.



✍️ Автор



Бекзат Уанассов

