# Accepted Result: `small_unet_best.pt` + `natural_smooth_live_edge`

## Статус

Цей варіант зафіксовано як поточний рекомендований результат для автоматичного контуру ділової деревини.

## Основні файли

Модель:

```text
output_ml/models/small_unet_best.pt
```

JSON-контури:

```text
output_ml/auto_json_small_unet_best_natural_smooth/
```

Порівняння ручної розмітки і автоматичного контуру:

```text
output_ml/comparison_overlays_small_unet_best_natural_smooth/
```

Метрики:

```text
output_ml/metrics/small_unet_best_natural_smooth_metrics.csv
output_ml/metrics/small_unet_best_natural_smooth_metrics.json
```

Звіт:

```text
output_ml/small_unet_best_natural_smooth_report.md
```

## Що саме зафіксовано

Зафіксована не тільки модель, а комбінація:

```text
small_unet_best.pt + natural_smooth_live_edge post-processing
```

Модель будує binary mask ділової деревини, а post-processing перетворює цю маску в природний плавний векторний контур.

## Модель

Тип:

```text
Small U-Net binary segmentation
```

Задача моделі:

- для кожного пікселя визначити, чи це ділова деревина;
- відкинути фон, кору, обзол, тіні, маркери, рулетку та інші нецільові області.

Навчання:

- 92 фото;
- 92 ручні Label Studio JSON;
- input size: 384 x 384;
- loss: BCEWithLogitsLoss + Dice loss;
- optimizer: AdamW;
- augmentation: horizontal flip, vertical flip, brightness/contrast variation.

## Чому потрібен окремий post-processing

Модель працює у зменшеному розмірі 384 x 384, а оригінальні фото мають 6000 x 4000.

Якщо взяти binary mask у 384 x 384 і розтягнути її до 6000 px через nearest-neighbor, з'являються неприродні "сходинки". Це не помилка U-Net, а артефакт масштабування і перетворення mask -> polygon.

Тому фінальний варіант не використовує nearest-neighbor для binary mask. Замість цього:

1. модель видає probability map;
2. probability map масштабується до розміру оригінального фото через smooth interpolation;
3. тільки після цього застосовується threshold;
4. з отриманої маски будується live-edge contour.

## Алгоритм `natural_smooth_live_edge`

### 1. Probability map замість грубої binary mask

Після U-Net беремо не одразу чорнобілу маску, а карту ймовірностей.

Це важливо, бо probability map має плавні переходи на межі. При масштабуванні вона не створює великих піксельних блоків.

### 2. Побудова сирої верхньої і нижньої межі

Після threshold і очищення маски алгоритм проходить по X-координатах:

- для кожного X знаходить верхній Y маски;
- для кожного X знаходить нижній Y маски.

Так отримуються дві криві:

```text
top edge:    зліва направо
bottom edge: зліва направо
```

### 3. "Широка лінія" через медіану

Щоб прибрати сходинки і одиночні стрибки, кожна крива проходить локальне медіанне згладжування.

Сенс:

- не довіряти одному пікселю межі;
- дивитись на локальний набір сусідніх точок;
- брати типове значення, тобто медіану.

Це добре прибирає:

- різкі зубці;
- сходинки;
- короткі випадкові стрибки;
- артефакти від threshold.

### 4. Gaussian smoothing для природних вигинів

Після медіани застосовується Gaussian smoothing.

Медіана прибирає шум, а Gaussian робить форму природною і плавною.

Це дає не ламану технічну лінію, а криву, схожу на природний край деревини.

### 5. Захист від виходу в кору

Згладжування може випадково посунути контур назовні.

Для виробництва це небезпечно, бо можна залишити кору після обробки.

Тому додано обмеження:

- верхній край не може піти назовні вгору більше допустимого margin;
- нижній край не може піти назовні вниз більше допустимого margin.

Тобто згладжування дозволяє прибрати сходинки, але не дозволяє агресивно зайти в кору.

### 6. Торці

Торці не заокруглюються.

Алгоритм додає їх як окремі cap-сегменти:

- правий торець: зверху вниз;
- лівий торець: знизу вверх.

Це потрібно, щоб контур доходив до кінців дошки і не створював штучно округлених кінців.

## Метрики

Поточний результат:

```text
Average IoU:              0.9732
Median IoU:               0.9760
Average mean deviation:   5.53 px
Status:                   91 good / 1 needs review / 0 bad
```

Кількість точок:

```text
min:     999
max:     1025
average: 1006
median:  1004
```

Порівняння з попередніми варіантами:

```text
OpenCV baseline:
Average IoU ~0.8204
Average mean deviation ~49.22 px

small_unet_best старий sparse polygon:
Average IoU ~0.9706
Average mean deviation ~7.55 px
~36 points per contour

small_unet_best dense polygon:
Average IoU ~0.9715
Average mean deviation ~6.25 px
~588 points per contour

small_unet_best natural_smooth_live_edge:
Average IoU ~0.9732
Average mean deviation ~5.53 px
~1006 points per contour
```

## Виробничі нюанси

### Плюси

- контур плавніший і природніший;
- немає помітних сходинок від масштабування маски;
- контур має багато точок і краще підходить для подальшого CAM/DXF;
- торці не заокруглюються;
- алгоритм консервативний щодо кори.

### Обмеження

- Якщо ручна розмітка містить технологічне рішення, яке не видно тільки з пікселів, модель може не повторити його ідеально.
- `IMG_6728.jpg` все ще має статус `needs review`.
- Масштаб мм/піксель не заданий, тому відхилення в міліметрах не розраховано.

I don't have enough information to confidently assess this: як цей exact contour режим поведеться на новій партії фото з іншим освітленням або іншою камерою без окремого тестового набору.

## Рекомендація

Для поточного MVP використовувати:

```text
output_ml/auto_json_small_unet_best_natural_smooth/
```

Для візуальної перевірки технологом:

```text
output_ml/comparison_overlays_small_unet_best_natural_smooth/
```

Перед CAM/DXF бажано додати окремий технічний QA:

- перевірка самоперетинів;
- перевірка мінімального радіуса;
- перевірка, що торці доходять до краю;
- перевірка проблемного `IMG_6728.jpg`.
