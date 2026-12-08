# В2: проверка инварианта ловушки F1

Здесь проверяется утверждение: правило LST (и MTS) проигрывает тогда и только тогда, когда в
проекте есть свойство ловушки F1 «ресурсно-слепой резерв» (описание и пример:
`src/generators/traps/resource_blind_slack.md`). Три скрипта запускаются по порядку:

```
python experiments/v2_counterexamples/make_instances.py [--seeds 20] [--out instances.json]
python experiments/v2_counterexamples/run_rules.py --run R [--samples 100] [--workers 8]
python experiments/v2_counterexamples/run_rules.py --run R --psplib
python experiments/v2_counterexamples/check_invariants.py --run R
python experiments/v2_counterexamples/fit_triggers.py --run R [--no-psplib]
```

## `make_instances.py` — сетка проектов

Пишет манифест `instances.json`: параметры каждого проекта и хэш его содержимого.

Сетка: окружение (`isolated` — отдельный ресурс ловушки, `shared` — общий с фоном) × n ∈ {30, 60,
120} × n_res ∈ {2, 4} × s ∈ {0, 0.25, 0.5, 0.75, 1} × вид контроля (`fits`, `short_delay`) ×
seed. При s = 1 все блоки — ловушки и вид контроля ни на что не влияет, поэтому такой проект один
(control `fits`); в анализе он входит в оба вида контроля. При 20 seed — 2160 проектов.

Сами проекты на диск не пишутся: генератор детерминирован, проект восстанавливается по
параметрам за миллисекунды. Хэш нужен, чтобы изменение генератора не прошло незамеченным
(`run_rules.py` сверяет его), и для кэша результатов.

## `run_rules.py` — прогон правил

**Сетка** (по `instances.json`). Для каждого проекта:
- пять правил RULES_V2 (LFT, LST, MTS, GRPW, GP1) в SSGS, makespan из независимого чекера;
- эталон `best_known` (правила в SSGS и PSGS плюс `--samples` проходов сэмплирования) и LB;
- опоздание цепочки ловушки у каждого правила и неизбежная задержка (сумма длительностей h,
  которые не помещаются рядом со своей работой цепочки);
- 12 индикаторов guo2021.

Пишет `results/R/instances.csv` (строка на проект) и `results/R/rules.csv` (строка на
«проект × правило»). Проекты, уже посчитанные с тем же хэшем, пропускаются. `--workers 1` —
без пула процессов.

**`--psplib`.** Те же правила на 108 инстансах выборки В1 (`experiments/v1_pilot/sample.json`),
эталон — BKS. Пишет `results/R/psplib_rules.csv`.

Основная мера — `gap_vs_others`: на сколько процентов makespan правила хуже лучшего из остальных
правил на том же проекте. Эталон для неё не нужен. `rpd_best` — отклонение от `best_known`.

## `check_invariants.py` — критерии

Пишет `results/R/invariants.md` (отчёт для чтения) и `results/R/invariants.json`.

Критерии зафиксированы до первого прогона сетки. Ячейка — (окружение, n, n_res); для каждого
целевого правила R (LST, MTS) в каждой ячейке:

|    | Критерий             | Как проверяется                                                                                                               |
|----|----------------------|-------------------------------------------------------------------------------------------------------------------------------|
| C1 | Проигрыш заметный    | медиана `gap_vs_others(R)` при s ≥ 0.5 не меньше 5 п. п.                                                                      |
| C2 | Проигрывает именно R | R хуже защищённого правила LFT: парный Уилкоксон по `rpd_best` на проектах с s ≥ 0.5, средняя разность > 0, p по Холму < 0.05 |
| C3 | Доза — ответ         | Спирмен(s, `gap_vs_others(R)`) > 0, p по Холму < 0.05, при каждом виде контроля (проекты этого контроля плюс проекты с s = 1) |
| C4 | Контроль чистый      | при s = 0 медиана `gap_vs_others(R)` меньше 1 п. п. при каждом виде контроля                                                  |

Поправка Холма делается по всем проверкам C2 и C3 отчёта сразу. Ячейка подтверждена, если
выполнены все четыре критерия.

Справочно, без зачёта: проигрыш правил на PSPLIB, доля проектов, где цепочка опоздала сверх
неизбежного, и качество эталона (доля доказанных оптимумов, разрыв с LB).

## `fit_triggers.py` — пороги метахарактеристик

Пишет `results/R/triggers.md` (отчёт), `results/R/triggers.json` (правило → признак, направление,
порог, объяснение для маршрутизатора), `results/R/triggers_report.json` (все числа) и кэш
признаков `results/R/features.csv` по хэшу проекта.

- Признаки — `src/rule_features.py` и 12 индикаторов
  guo2021 из `instances.csv`.
- Метка: правило (LST, MTS) проиграло, если его makespan хуже лучшего из остальных правил на
  5 п. п. и больше.
- Для каждого признака подбирается порог с направлением (решающий пень), лучший по
  сбалансированной точности на проектах n = 30 и 60 обоих окружений. Триггер правила —
  метахарактеристика с лучшей точностью на обучении; проверочные данные в выбор не входят.
- Проверка: n = 120 отдельно по окружениям и 108 инстансов PSPLIB (если есть `psplib_rules.csv`).

## `run_benchmarks.py` — перенос триггера на RCPLIB (ADR 0005)

```
python experiments/v2_counterexamples/run_benchmarks.py --run rcplib-transfer [--sets sD CV] [--workers 8]
```

Проверка триггера на эталонных наборах RCPLIB v2.4 (`src/rcplib.py`, данные —
`data/rcplib/SOURCES.md`) без подбора порога: порог и направление берутся из
`results/f1-grid/triggers.json`, метка та же, что в `fit_triggers.py` (проигрыш ≥ 5 п. п.
лучшему из остальных правил). LLM не вызывается.

Набор `DSLIB` (`--sets DSLIB`) — реальные проекты, сконвертированные `src/dslib.py` в
`data/dslib/instances/`; эталонов у него нет, BKS и RPD пустые. По умолчанию прогоняются
только наборы RCPLIB.

Пишет в `results/R/`:
- `bench_instances.csv` — по инстансу: признаки F1, сработал ли триггер LST/MTS, проигрыш
  и метка, лучший makespan правил, CPM, BKS (UB-lit Excel), оптимальность;
- `bench_rules.csv` — makespan каждого правила (чекер), RPD к BKS, проигрыш;
- `bench_triggers.md` / `.json` — по наборам и всего: сработал, проиграл, precision,
  recall, specificity, BA, ρ Спирмена признака с проигрышем;
- `candidates.json` — инстансы, где сработал триггер LST (кандидаты для LLM);
- `summary.json` — число инстансов и срабатываний по наборам, время.

## В2-LLM: маршрутизатор и генерация (ADR 0004)

```
python experiments/v2_counterexamples/llm_generate.py --run R --part pilot|main --gens K \
    --model anthropic/claude-haiku-5-5 [--dry-run]
python experiments/v2_counterexamples/run_rules.py --run llm-ref \
    --manifest experiments/v2_counterexamples/llm_sample.json
python experiments/v2_counterexamples/llm_run_kernel.py --run R --ref llm-ref
python experiments/v2_counterexamples/llm_evaluate.py --runs experiments/v2_counterexamples/results/R/runs.csv
```

- `llm_generate.py` — при первом запуске пишет `llm_sample.json`: пилот (seed 90–91,
  12 проектов) и основная выборка (seed 20–24, 60 проектов), с решением маршрутизатора
  (`src/router.py`) по каждому проекту. LLM вызывается для уровня `b` и для `v`, `g` только
  на сработавших проектах; на остальных `v`, `g` — копии `b` (`copied_from`). Ответы — в
  `generations/R/` (вне git). `--dry-run` печатает число вызовов и промпты трех уровней. `--reasoning-max-tokens N`
  ограничивает скрытое рассуждение модели (нужно Qwen, ADR 0004 п. 15), `--limit N` — не больше
  N вызовов (проба).
- `llm_run_kernel.py` — каждая генерация в SSGS на своем проекте, makespan из чекера, RPD к
  `best_known` и сравнение с LFT по эталону `results/llm-ref/`. Пишет `results/R/runs.csv`,
  `summary.json`, `report.md`.
- `llm_evaluate.py` — сравнения по ADR 0004, п. 8: значение проекта — среднее RPD допустимых
  генераций; v−b и g−b на сработавших проектах (Уилкоксон, Холм, δ = 0,5 п. п.), остальное —
  без зачета. Пишет `eval.md` и `eval.json` рядом с `runs.csv`.

### Воспроизведение шага 6

Для каждого запуска опубликованы входные строки для оценки
([Haiku](results/main-haiku/runs.csv), [Qwen](results/main-qwen/runs.csv)) и таблицы
по проектам ([Haiku](results/main-haiku/per_project.csv), [Qwen](results/main-qwen/per_project.csv)).
В таблицах 60 строк, из которых 38 имеют `fired=True`. Для каждого уровня приведены
число допустимых генераций, знаменатель и средний RPD к `best_known`. В строках без
срабатывания `v_copied` и `g_copied` показывают число копий уровня `b`.

Из корня репозитория в PowerShell можно пересчитать сводки в отдельный каталог:

```powershell
foreach ($run in @('main-haiku', 'main-qwen')) {
    $out = Join-Path ([IO.Path]::GetTempPath()) ("v2-" + [guid]::NewGuid())
    New-Item -ItemType Directory -Path $out | Out-Null
    python experiments/v2_counterexamples/llm_evaluate.py --runs "experiments/v2_counterexamples/results/$run/runs.csv" --out $out
}
```

## Сокращения

- **BKS** — Best Known Solution — лучшее известное решение инстанса из литературы.
- **BA** — сбалансированная точность: среднее долей верно угаданных проигрышей и не-проигрышей.
- **CSV** — текстовая таблица с разделителем-запятой.
- **GP1** — правило приоритета из статьи Luo et al. (2022), найденное генетическим программированием.
- **GRPW** — Greatest Rank Positional Weight — первой ставится работа с наибольшей суммой своей длительности и длительностей прямых преемников.
- **LB** — Lower Bound — нижняя граница makespan.
- **LFT** — Latest Finish Time — первой ставится работа с самым ранним поздним сроком окончания.
- **LST** — Latest Start Time — первой ставится работа с самым ранним поздним стартом.
- **MTS** — Most Total Successors — первой ставится работа с наибольшим числом всех последующих работ.
- **PSGS** — Parallel Schedule Generation Scheme — параллельная схема построения расписания.
- **PSPLIB** — Project Scheduling Problem Library — стандартная библиотека тестовых проектов RCPSP.
- **RCPSP** — Resource-Constrained Project Scheduling Problem — задача календарного планирования проекта с ограниченными ресурсами.
- **SSGS** — Serial Schedule Generation Scheme — последовательная схема построения расписания (каркас проекта).
- **п. п.** — процентные пункты.
