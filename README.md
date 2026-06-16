# BoardDetection

Документація MVP для автоматичного визначення контуру ділової деревини на фото необрізних дубових дощок.

## Поточний прийнятий результат

Рекомендований варіант:

```text
small_unet_best.pt + natural_smooth_live_edge post-processing
```

Ключові метрики на локальному наборі з 92 фото:

```text
Average IoU:            0.9732
Median IoU:             0.9760
Average mean deviation: 5.53 px
Status:                 91 good / 1 needs review / 0 bad
Points per contour:     ~1000
```

Детальний опис алгоритму:

```text
docs/ACCEPTED_RESULT_natural_smooth.md
```

Короткий статус:

```text
docs/CURRENT_ACCEPTED_RESULT.txt
```

## Що робить алгоритм

1. Small U-Net будує binary mask ділової деревини.
2. Probability map масштабується до оригінального розміру фото без nearest-neighbor артефактів.
3. З маски витягуються верхня і нижня live-edge межі.
4. Межі згладжуються через локальну медіану і Gaussian smoothing.
5. Згладження обмежене, щоб контур не виходив назовні в кору.
6. Торці формуються окремими cap-сегментами без заокруглення.
7. Результат експортується як послідовність точок контуру.

## Структура документації

```text
docs/
  ACCEPTED_RESULT_natural_smooth.md
  CURRENT_ACCEPTED_RESULT.txt
  PROJECT_INSTRUCTIONS.md
  metrics/
    small_unet_best_natural_smooth_metrics.csv
    best_local_only_metrics.csv
    wps_finetuned_metrics.csv
    sam_metrics.csv
  reports/
    final_report.md
    small_unet_best_natural_smooth_report.md
    best_local_only_report.md
    wps_finetuned_report.md
    sam_report.md
```

## Важливо

У репозиторій перенесено тільки документацію та легкі CSV-метрики.

Не перенесено:

- фото;
- моделі `.pt`;
- Kaggle `archive.zip`;
- full output overlays;
- JSON-контури для кожного фото;
- великі generated artifacts.

Ці файли треба зберігати окремо як data/model artifacts, а не як звичайну GitHub-документацію.

## Обмеження

I don't have enough information to confidently assess this: як зафіксований алгоритм поводитиметься на новій партії фото з іншим освітленням або іншою камерою без окремого тестового набору.
