# Обзор механизмов работы фреймворка OpenNMT-tf

![](https://lena-voita.github.io/resources/lectures/seq2seq/transformer/model-min.png){width=900 height=450px}

# Содержание

- ## [Создание тренировочного датасета](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Создание-тренировочного-датасета)
  - ### [Механизм формирования тренировочного датасета](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Создание-тренировочного-датасета#механизм-формирования-тренировочного-датасета)
  - ### [Механизм преобразования тренировочного датасета](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Создание-тренировочного-датасета#механизм-преобразования-тренировочного-датасета)
  - ### [Механизм формирования матрицы алайнмента](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Создание-тренировочного-датасета#механизм-формирования-матрицы-алайнмента)

<br>

- ## [Механизм тренировочного процесса](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса)
  - ### [Инициализация](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#инициализация)
  - ### [Тренировочный процесс](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#тренировочный-процесс)
     - #### [Энкодер](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#в-энкодере-векторное-представлнение-токенов-source-языка)
     - #### [Декодер](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#в-декодере-векторное-представлнение-токенов-target-языка)
     - #### [Расчет функции потерь](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#рассчет-функции-потерь)
     - #### [Механизм алайнмента](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#механизм-алайнмента)
     - #### [Механизм расчета и применения градиентов](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#механизм-расчета-и-применения-градиентов)
     - #### [Применение экспоненциального скользящего среднего](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#применение-экспоненциального-скользящего-среднего)
     - #### [Механизм затухания коэффициента скорости обучения](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#meханизм-затухания-коэффициента-скорости-обучения)
     - #### [Механизм усреднения чекпойнтов](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-тренировочного-процесса#meханизм-усреднения-чекпойнтов)

- ## [Механизм инференса](https://git.nordicwise.com/infra/machine-translate-utils/-/wikis/Механизм-инференса)