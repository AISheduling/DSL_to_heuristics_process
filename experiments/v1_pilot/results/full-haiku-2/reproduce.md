# Воспроизведение В1 из сохранённых результатов

- [`per_instance.csv`](per_instance.csv) содержит 108 общих инстансов, допустимые
  прогоны из 5 на каждый уровень, средние RPD к BKS, LST и три парные разности.
  Уровень (а) дал 535/540 допустимых результатов, (б) — 539/540. Разность ARPD по
  допустимым генерациям равна 0,76995 п. п. Среднее `a_minus_b` по 108 строкам
  равно 0,81971 п. п. Тест Уилкоксона выполняется по инстансам, после усреднения
  допустимых повторов внутри инстанса. При отсутствии допустимых попыток
  этот инстанс не попадает в соответствующее сравнение. Здесь доступны все 108 пар.
- [`calls_manifest.csv`](calls_manifest.csv) описывает 2 160 сохранённых записей из
  `full-haiku` и `full-haiku-2`. `included=True` обозначает включение в итоговый
  набор, `evaluation_status=ok` — допуск в ARPD. В исходном уровне (б) 9 разных
  SHA-256 и 521 из 540 быстрых ответов (< 2 с). Эти ответы исключены. Уровень (а)
  переиспользован через `copied_from`, уровень (б) получен заново. Совпадения хэшей
  и короткая задержка — наблюдаемые признаки кэша. Манифест отражает число попыток
  в каждом сохранённом файле, промежуточные ответы и отдельные записи прокси в
  нём отсутствуют. У 540 копий в `full-haiku-2` нет нового вызова.
- Около $2,82 по Spend включают $1,1523 за новую генерацию (б) и оценку $1,67
  по предыдущему списанию за вычетом пилота и проб. В $1,67 входят около $0,04
  за фактически оплаченные ответы старого (б), исключённые из анализа. Число
  1 080 в отчёте указывает размер итогового набора записей и включает 540 копий
  с предыдущего запуска.

Команды PowerShell ниже пересчитывают `per_instance.csv`, `report.md` и `report.json`
из `runs.csv` и `baselines.csv` без обращений к модели. Запустите их из корня
репозитория. Новые файлы появятся в `$results/full-haiku-2`.

```powershell
$saved = 'experiments/v1_pilot/results/full-haiku-2'
$work = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
$results = Join-Path $work 'results'
$metadata = Join-Path $work 'metadata'
New-Item -ItemType Directory -Path "$results/full-haiku-2","$metadata/full-haiku-2" -Force | Out-Null
Copy-Item -LiteralPath "$saved/runs.csv","$saved/baselines.csv" -Destination "$results/full-haiku-2"
Copy-Item -Path "$saved/generation-metadata/*.json" -Destination "$metadata/full-haiku-2"
python experiments/v1_pilot/evaluate.py --run full-haiku-2 --results $results --generations $metadata --spent-usd 2.82
```

Для перепрогона кода нужен вне-репозиторный каталог с сохранёнными ответами
`<generations>/full-haiku-2/` и подготовленные данные PSPLIB. Получение доступа к
архиву согласуется отдельно. После распаковки каталогов используйте:

```powershell
python experiments/v1_pilot/run_kernel.py --run full-haiku-2 --generations $generations --out $results
python experiments/v1_pilot/evaluate.py --run full-haiku-2 --generations $generations --results $results --spent-usd 2.82
```

Запуски `evaluate.py` и `run_kernel.py` используют сохранённые данные и код.
Запуск `generate.py` для воспроизведения не нужен.
