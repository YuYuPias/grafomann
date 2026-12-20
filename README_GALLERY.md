# GRAFOMANN — GALLERY GUIDE

Фотографии в ГрафоМанне не иллюстрируют текст. Они являются его абзацами.

Галерея — это композиционный модуль страницы.  
CSS определяет форму композиции, а роль фотографии определяется её местом
в повествовании.

Все галереи строятся на базовом классе `gallery`.

```html
<div class="gallery">
    ...
</div>
```

К нему добавляется класс, определяющий тип композиции, и при необходимости
дополнительные модификаторы ширины, ориентации, кадрирования или мобильного
поведения.

## Разметка фотографий и подписи в Кинозале

В новых публикациях и во всех трёх шаблонах у каждого изображения указываются
оба атрибута — `alt` и `title`. Они ставятся на `<img>` внутри ссылки `<a>`.
Каждая ссылка охватывает одну фотографию и закрывается тегом `</a>`.

```html
<a href="image-01.jpg">
    <img src="image-01.jpg"
         alt="Застава Трон со стороны площади Насьон"
         title="Barrière du Trône, vue depuis la place de la Nation">
</a>
```

- `href` — путь к изображению, которое откроется в Кинозале.
- `src` — путь к изображению на странице. В примерах используется тот же файл.
- `alt` — текстовое описание изображения. Опишите то, что важно для понимания рассказа.
- `title` — авторская подпись в Кинозале. Она может совпадать с `alt` или отличаться от него.

Если подпись не нужна, оставьте `title=""`. Отсутствие подписи само по себе
не повод оставлять пустым описание. В примерах ниже пустые значения служат
заготовками для заполнения.

При открытии и перелистывании Кинозал берёт подпись из `title` текущего
изображения. Если атрибут пуст или отсутствует, подпись не выводится.
Значение `alt` вместо неё не подставляется. Старые публикации продолжают работать.

Элемент `.lightbox-caption` создаёт общий скрипт `js/lightbox.js`.
Добавлять его в разметку галереи не нужно. Расположением подписи и её
видимостью при увеличении управляет `css/lightbox.css`.

## Основные модули

### single

Одна самостоятельная фотография с естественными пропорциями. Базовое ограничение ширины — 900 px.

```html
<div class="gallery single">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

### diptych

Две фотографии, образующие единую композицию. По умолчанию обе ячейки имеют пропорции 4:3. Изображения кадрируются через `object-fit: cover`. Промежуток между ними — 12 px.

```html
<div class="gallery diptych">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### triptych

Три фотографии в один ряд. Высота кадра — 220 px, в том числе на телефоне.

```html
<div class="gallery triptych">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
    <a href="image-03.jpg"><img src="image-03.jpg" alt="" title=""></a>
</div>
```

### quartet

Четыре фотографии в один ряд на большом экране. Базовая высота кадра — 170 px.

```html
<div class="gallery quartet">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
    <a href="image-03.jpg"><img src="image-03.jpg" alt="" title=""></a>
    <a href="image-04.jpg"><img src="image-04.jpg" alt="" title=""></a>
</div>
```

### contact-sheet

Компактная сетка из трёх колонок. Высота кадра на большом экране — 190 px.

```html
<div class="gallery contact-sheet">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
    <a href="image-03.jpg"><img src="image-03.jpg" alt="" title=""></a>
    <a href="image-04.jpg"><img src="image-04.jpg" alt="" title=""></a>
    <a href="image-05.jpg"><img src="image-05.jpg" alt="" title=""></a>
    <a href="image-06.jpg"><img src="image-06.jpg" alt="" title=""></a>
</div>
```

### stamp-sheet

Плотная сетка небольших изображений. На большом экране — шесть колонок с промежутками 6 px. Каждая марка имеет пропорции 4:3. Изображение заполняет ячейку с кадрированием.

```html
<div class="gallery stamp-sheet">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
    <a href="image-03.jpg"><img src="image-03.jpg" alt="" title=""></a>
    <a href="image-04.jpg"><img src="image-04.jpg" alt="" title=""></a>
    <a href="image-05.jpg"><img src="image-05.jpg" alt="" title=""></a>
    <a href="image-06.jpg"><img src="image-06.jpg" alt="" title=""></a>
</div>
```

### stamp-sheet-5

Модификатор `stamp-sheet-5` добавляется к `stamp-sheet`. Вместе они дают пять марок в ряд при ширине экрана больше 700 px. Без `stamp-sheet` правило для пяти колонок не сработает. Пример использования — архивные фотографии в публикации о резервуаре Сен-Мор.

```html
<div class="gallery stamp-sheet stamp-sheet-5">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
    <a href="image-03.jpg"><img src="image-03.jpg" alt="" title=""></a>
    <a href="image-04.jpg"><img src="image-04.jpg" alt="" title=""></a>
    <a href="image-05.jpg"><img src="image-05.jpg" alt="" title=""></a>
</div>
```

## Варианты показа и ориентации

### cropped

Одиночная фотография с принудительным кадрированием в пропорции 16:9. Изображение заполняет весь блок через `object-fit: cover`.

```html
<div class="gallery single cropped">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

### horizontal-crop

Горизонтальный фрагмент вертикальной фотографии на ширину полосы. Используется, когда целый вертикальный кадр занял бы слишком много места по высоте. Пример — кадр № 40 в Jardin Atlantique.

```html
<div class="gallery single horizontal-crop">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

В `href` и `src` указывается исходная фотография. На странице виден фрагмент, а в Кинозале открывается полный кадр.

Высота блока задаётся формулой `clamp(260px, 65vw, 550px)`. Она составляет 65% ширины окна, но не меньше 260 px и не больше 550 px. При ширине окна 412 px высота составляет около 268 px. На телефоне действует та же формула.

Изображение кадрируется по центру через `object-fit: cover`. Пропорции кадра зависят от ширины полосы и высоты блока. Для постоянных пропорций 16:9 используйте `single cropped`.

### contain

Обе фотографии должны быть показаны полностью, без принудительного кадрирования.

```html
<div class="gallery diptych contain">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### hh

Две горизонтальные фотографии. Фотографии показываются полностью, без фиксированной высоты.

```html
<div class="gallery diptych hh">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### vv

Две вертикальные фотографии. Фотографии показываются полностью, без фиксированной высоты.

```html
<div class="gallery diptych vv">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### hv

Слева горизонтальная фотография, справа вертикальная. На большом экране левая колонка шире правой.

```html
<div class="gallery diptych hv">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### vh

Слева вертикальная фотография, справа горизонтальная. На большом экране правая колонка шире левой.

```html
<div class="gallery diptych vh">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

Для `hv` и `vh` на большом экране обе ячейки имеют высоту 430 px. Ширина колонок задаётся в соотношении 1,6 к 1 для `hv` и 1 к 1,6 для `vh`. Изображения заполняют ячейки
и кадрируются через `object-fit: cover`.

## Модификаторы ширины

### small

Очень узкий визуальный блок. Максимальная ширина — 460 px на большом экране и 320 px на телефоне.

```html
<div class="gallery single small">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

### narrow

Узкая галерея. Максимальная ширина — 620 px.

```html
<div class="gallery single narrow">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

### medium

Средняя ширина. Максимальная ширина — 800 px.

```html
<div class="gallery single medium">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

### wide

Широкая галерея. Максимальная ширина — 1000 px.

```html
<div class="gallery single wide">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

### Как сочетаются ограничения ширины

Указанные значения задают верхнюю границу ширины. На итоговую ширину также влияют родительский контейнер и приоритет правил в `gallery.css`.

- Внутри `.post.wide` у `.gallery.single` максимальная ширина 1000 px. Здесь `narrow` и `medium` не сужают одиночный кадр. Модификатор `small` сохраняет ограничение 460 px, а при ширине экрана до 800 px включительно — 320 px.
- У `single cropped` собственный предел 1000 px. Вне `.post.wide` он имеет приоритет и над `small`.
- При ширине экрана до 800 px включительно для `single`, `diptych`, `contact-sheet` и `stamp-sheet` задано `max-width: 100%`. Это правило перекрывает обычные `narrow`, `medium` и `wide`, но сохраняются более специфичные ограничения для `single cropped` и `.post.wide .gallery.single`.
- У обычных `single`, `diptych` и `contact-sheet` на телефоне `small` ограничивает ширину до 320 px. Для `stamp-sheet` вне `.post.wide` приоритет получает более позднее мобильное правило `max-width: 100%`.

## Модификаторы кадрирования

Модификаторы `crop-*` управляют тем, какая часть изображения остаётся в кадре,
когда фотография показывается через `object-fit: cover`.

Модификатор можно поставить на отдельную ссылку `<a>`, если нужно изменить
кадрирование одной фотографии, или на контейнер `.gallery`, если одинаковое
кадрирование требуется всей композиции.

В текущем CSS есть два исключения. Правила `.gallery.single.cropped img` и
`.gallery.single.horizontal-crop img` задают центрирование и имеют более высокий
приоритет, чем `crop-*` на ссылке или контейнере. Для этих двух вариантов
одиночного кадра смещение с помощью `crop-*` не сработает.

В этом диптихе только первая фотография кадрируется по верхнему краю.

```html
<div class="gallery diptych">
    <a class="crop-top" href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### crop-top

Показывает верхнюю часть изображения.

```html
<a class="crop-top" href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
```

### crop-bottom

Показывает нижнюю часть изображения.

```html
<a class="crop-bottom" href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
```

### crop-left

Смещает кадрирование к левому краю.

```html
<a class="crop-left" href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
```

### crop-right

Смещает кадрирование к правому краю.

```html
<a class="crop-right" href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
```

### Точное вертикальное кадрирование

Для более тонкой настройки используются промежуточные вертикальные позиции.

- `crop-y-20`
- `crop-y-30`
- `crop-y-40`
- `crop-y-60`
- `crop-y-70`
- `crop-y-80`

```html
<a class="crop-y-30" href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
```

Число обозначает вертикальную позицию изображения внутри кадра.

- Меньшее значение показывает область ближе к верхнему краю фотографии.
- Большее значение показывает область ближе к нижнему краю фотографии.
- 50% соответствует центрированию по вертикали.

Эти модификаторы используются только там, где изображение действительно
кадрируется через `object-fit: cover`.

## Мобильное поведение

На экранах шириной до 800 px включительно галереи адаптируются по-разному в зависимости от их композиционной задачи.

### diptych

Обычный `diptych` сохраняет две колонки.

```html
<div class="gallery diptych">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

### triptych

`triptych` сохраняет три колонки и на телефоне.

### hv и vh

Смешанные пары `hv` и `vh` на телефоне переходят в одну колонку.

Фиксированная высота снимается, изображения показываются с естественными
пропорциями.

### mobile-pair

Если пару необходимо сохранить рядом и на телефоне, используется модификатор `mobile-pair`.

```html
<div class="gallery diptych mobile-pair">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
</div>
```

На телефоне такая галерея остаётся двухколоночной с промежутком 8 px. В сочетании с `hv` или `vh` модификатор `mobile-pair` сохраняет пару в одном ряду.

Изображения получают вертикальную пропорцию 2:3 и кадрируются через
`object-fit: cover`.

### quartet

`quartet` на телефоне превращается из четырёх колонок в две.

### contact-sheet

`contact-sheet` сохраняет три колонки.

Высота изображения уменьшается до 120 px.

### stamp-sheet

Обычный `stamp-sheet` при ширине экрана до 800 px включительно переходит с шести колонок на три. Для обоих вариантов марочника промежуток уменьшается до 5 px, а вертикальные отступы — до 30 px.

### stamp-sheet-5

Количество колонок зависит от ширины окна браузера.

| Ширина окна | `stamp-sheet` | `stamp-sheet stamp-sheet-5` |
| --- | --- | --- |
| Больше 800 px | 6 | 5 |
| Больше 700 px и до 800 px включительно | 3 | 5 |
| До 700 px включительно | 3 | 2 |

При ширине до 700 px пять фотографий располагаются в три ряда по схеме **2 + 2 + 1**. Пятая марка занимает левую ячейку последнего ряда. Специального правила для её центрирования нет.

## Дополнительные модификаторы

### tall

Используется вместе с `quartet`, если изображения должны быть заметно выше обычной четвёрки.

```html
<div class="gallery quartet tall">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
    <a href="image-02.jpg"><img src="image-02.jpg" alt="" title=""></a>
    <a href="image-03.jpg"><img src="image-03.jpg" alt="" title=""></a>
    <a href="image-04.jpg"><img src="image-04.jpg" alt="" title=""></a>
</div>
```

На большом экране высота изображений — 220 px.

На телефоне `quartet tall` остаётся двухколоночным, а высота изображений
уменьшается до 180 px.

### separate

Используется для визуального блока, который должен быть сильнее отделён от предыдущего текста или галереи.

```html
<div class="gallery single separate">
    <a href="image-01.jpg"><img src="image-01.jpg" alt="" title=""></a>
</div>
```

Модификатор увеличивает верхний отступ до 80 px на большом экране и до 70 px на телефоне.

У `single horizontal-crop` собственные вертикальные отступы 42 px, поэтому `separate` их не меняет. При ширине экрана до 800 px у обоих вариантов `stamp-sheet` более позднее правило задаёт отступ 30 px даже с `separate`.
