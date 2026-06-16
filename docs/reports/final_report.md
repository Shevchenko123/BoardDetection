# Підсумок ML-pipeline для сегментації ділової деревини

## 1. Що зроблено

БЕЗПЕЧНО:
- Створено `wood_segmentation_pipeline.py`.
- Конвертовано 92 ручні Label Studio JSON у binary mask PNG.
- Прийнято локальний Kaggle архів `archive.zip`.
- Конвертовано 500 WPS TIFF+JSON пар з `archive.zip` у компактний resized dataset.
- Виконано WPS pretrain на 500 WPS samples.
- Виконано fine-tune WPS-pretrained моделі на наших 92 ручних масках.
- Натреновано локальну Small U-Net модель на наших ручних масках.
- Згенеровано ML-контури для 92 фото.
- Збережено ML JSON, overlays, comparison overlays і метрики.
- Оригінальні `photos/` і `json/` не змінювались.

НЕБЕЗПЕЧНО / потребує дозволу:
- Kaggle dataset download потребує інтернету і Kaggle API token.
- Навчання моделі навантажує CPU/GPU і може тривати довго.

## 2. Kaggle / WPS dataset

Архів:

```text
D:\CodexThisPC\ForNewPrompt\archive.zip
```

Стан:
- Kaggle CLI встановлено.
- API-завантаження більше не потрібне, бо архів був завантажений вручну.
- В архіві знайдено 500 JSON і 500 TIFF.
- LabelMe label: `panel_veneer`.
- Підготовлено 500 resized image/mask pairs у `output_ml/wps_prepared/`.

Команда, яка була виконана:

```powershell
python wood_segmentation_pipeline.py prepare-wps-zip --zip archive.zip --image-size 512
```

Примітка: OpenCV надрукував TIFF codec warnings `Using code not yet in table`, але всі 500 samples були створені.

## 3. Локальні маски

Створено:
- `output_ml/masks/` - 92 binary mask PNG.
- `output_ml/dataset/local_labelstudio_masks.json` - manifest фото/масок.

У масках:
- білий = ділова деревина;
- чорний = фон, кора, обзол, тіні, маркери, рулетка та інші нецільові області.

## 4. Навчання

Local-only модель:
- Small U-Net;
- image size: 384;
- epochs: 8;
- batch size: 2;
- device: CPU;
- best validation IoU: 0.9811 на epoch 6.

Файл моделі:

```text
output_ml/models/small_unet_best.pt
```

WPS pretrain:
- dataset: WPS only;
- samples: 500;
- image size: 256;
- epochs: 2;
- batch size: 4;
- best validation IoU: 0.9215.

```text
output_ml/models/small_unet_wps_pretrain.pt
```

WPS -> local fine-tune:
- init model: `small_unet_wps_pretrain.pt`;
- dataset: local only;
- samples: 92;
- image size: 384;
- epochs: 5;
- batch size: 2;
- best validation IoU: 0.9854 на epoch 3.

```text
output_ml/models/small_unet_wps_finetuned.pt
```

## 5. Prediction і метрики

Поточні `output_ml/auto_json/`, `output_ml/overlays/`, `output_ml/comparison_overlays/` відповідають WPS -> local fine-tuned моделі.

WPS-finetuned результати на 92 наших фото:
- processed photos: 92;
- average IoU: 0.9686;
- median IoU: 0.9718;
- average mean deviation: 7.79 px;
- statuses: 91 good / 1 needs review / 0 bad.

Попередній local-only результат на тих самих 92 фото:
- average IoU: 0.9706;
- median IoU: 0.9733;
- average mean deviation: 7.55 px;
- statuses: 91 good / 1 needs review / 0 bad.

Для порівняння, попередній OpenCV pipeline:
- average IoU: 0.8204;
- median IoU: 0.8264;
- average mean deviation: 49.22 px;
- statuses: 33 good / 34 needs review / 25 bad.

Висновок: обидві U-Net моделі значно краще повторюють ручну розмітку, ніж класичний OpenCV-пороговий підхід. Local-only трохи краща на all-photo score, але WPS-finetuned має кращий validation IoU під час fine-tune і потенційно кращу узагальнюваність поза цими 92 фото.

## 6. Найпроблемніше фото

Єдине `needs review`:

```text
IMG_6728.jpg
```

Метрики:
- mean deviation: 37.58 px;
- max deviation: 101.18 px;
- IoU: 0.8620.

Візуальна причина:
- ML-контур місцями проходить трохи всередині ручного контуру;
- це схоже на різницю технологічного стандарту межі, а не на захоплення фону чи рулетки.

## 7. Вихідні файли

Основні результати:

```text
output_ml/auto_json/
output_ml/overlays/
output_ml/comparison_overlays/
output_ml/metrics/ml_metrics.csv
output_ml/metrics/ml_metrics.json
output_ml/ml_report.md
output_ml/wps_finetuned_report.md
output_ml/metrics/wps_finetuned_metrics.csv
output_ml/metrics/wps_finetuned_metrics.json
```

Класичний OpenCV baseline лишився тут:

```text
output/
```

## 8. Рекомендації

1. Для поточного набору фото використовувати ML JSON з `output_ml/auto_json/`.
2. `IMG_6728.jpg` перевірити технологу вручну.
3. Для максимальної якості саме на цих 92 фото можна також використовувати `small_unet_best.pt`.
4. Для нових партій фото краще тестувати `small_unet_wps_finetuned.pt`, бо вона бачила більше різноманітних WPS прикладів.
5. Для CAM/DXF перед виробничим використанням додати окремий QA-крок: перевірка самоперетинів, плавності, мінімального радіуса і доходження до торців.

## 9. Обмеження

I don't have enough information to confidently assess this: масштаб мм/піксель не заданий, тому відхилення в міліметрах не розраховано.

I don't have enough information to confidently assess this: WPS label `panel_veneer` не є повністю тим самим технологічним класом, що наша `business_wood`, тому WPS варто використовувати як pretrain/regularization, а остаточну межу все одно задавати нашими ручними розмітками.
