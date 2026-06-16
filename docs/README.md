# Project Documentation

Ця папка містить документацію по MVP BoardDetection.

## Основні документи

- `ACCEPTED_RESULT_natural_smooth.md` - зафіксований рекомендований алгоритм і його нюанси.
- `CURRENT_ACCEPTED_RESULT.txt` - короткий статус актуального результату.
- `PROJECT_INSTRUCTIONS.md` - початкові вимоги та постановка задачі.

## Звіти

- `reports/final_report.md` - загальний підсумковий звіт.
- `reports/small_unet_best_natural_smooth_report.md` - звіт по прийнятому natural smooth варіанту.
- `reports/best_local_only_report.md` - звіт по local-only U-Net.
- `reports/wps_finetuned_report.md` - звіт по WPS pretrain + local fine-tune.
- `reports/sam_report.md` - експеримент з Segment Anything.

## Метрики

- `metrics/small_unet_best_natural_smooth_metrics.csv` - актуальні рекомендовані метрики.
- `metrics/best_local_only_metrics.csv` - попередній local-only результат.
- `metrics/wps_finetuned_metrics.csv` - WPS-finetuned результат.
- `metrics/sam_metrics.csv` - SAM prompted inference результат.

## Поточний висновок

Найкращий практичний варіант для поточного набору:

```text
small_unet_best.pt + natural_smooth_live_edge
```

Він дає плавний природний контур, прибирає сходинки від масштабування маски, зберігає торці як окремі cap-сегменти і лишається консервативним щодо кори.
