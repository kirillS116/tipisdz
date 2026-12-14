# Оценка электрической мощности парогазовой электростанции

Учебная модель оценивает среднечасовую электрическую мощность по температуре, атмосферному давлению, влажности воздуха и разрежению на выходе паровой турбины. Результат можно сравнить с показаниями станции, чтобы решить, стоит ли проверять приборы и режим работы.

- `power_plant.ipynb` содержит анализ данных, обучение, сравнение моделей и демонстрацию.
- `data/combined_cycle_power_plant.csv` содержит исходные измерения.
- `requirements.txt` фиксирует версии основных зависимостей.
- `defense.pptx` содержит презентацию для защиты.

## Запуск

Проверено на Python 3.12.14. В PowerShell из папки `individual_project` установите зависимости и запустите JupyterLab.

```powershell
python -m venv .venv
& .\.venv\Scripts\python.exe -m pip install -r requirements.txt
& .\.venv\Scripts\python.exe -m jupyterlab
```

Если используется уже подготовленное локальное окружение `tipisdz`, запустите из той же папки следующую команду.

```powershell
& "$env:LOCALAPPDATA\tipisdz\venv\Scripts\python.exe" -m jupyterlab
```

Откройте `power_plant.ipynb` и выполните все ячейки через **Kernel → Restart Kernel and Run All Cells**. Ноутбук сам обучает обе модели на локальном CSV. Фиксированный seed позволяет повторить разбиение и обучение.

## Результат

| Метод | MAE на 1 906 тестовых строках, МВт |
|---|---:|
| Медиана обучающей выборки | 14,88 |
| Случайный лес | 2,41 |

Случайный лес уменьшил MAE на 83,8%. Наиболее крупное отклонение составило 41,75 МВт. Оценка качества относится к случайно отложенным строкам одной станции при полной нагрузке.

## Источники

Данные Pınar Tüfekci и Heysem Kaya, [Combined Cycle Power Plant](https://archive.ics.uci.edu/dataset/294/combined+cycle+power+plant), UCI Machine Learning Repository, 2014, [DOI 10.24432/C5002N](https://doi.org/10.24432/C5002N), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Исходный CSV](https://archive.ics.uci.edu/static/public/294/data.csv) сохранён без изменений.

Фото на обложке иллюстрирует тип станции. [Kraftwerk Lausward, C. Koennecke / Stadtwerke Düsseldorf AG](https://commons.wikimedia.org/wiki/File:GuD-KWLausward.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

При подготовке кода, пояснений и слайдов использовался ChatGPT (Codex).
