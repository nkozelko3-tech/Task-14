### Задания для закрепления

1. **Квадратный контейнер с градиентом:** Создайте контейнер 120x120 с линейным градиентом от синего к фиолетовому и скруглением 24px.

**Ответ:** ```dart
Container(width: 120, height: 120, decoration: BoxDecoration(gradient: const LinearGradient(colors: [Colors.blue, Colors.purple]), borderRadius: BorderRadius.circular(24)),)
```
2. **Оптимизация отступа:** Замените `Container(margin: EdgeInsets.all(8))` на связку `Padding` и объясните разницу инспектору виджетов.

**Ответ:** ```dart
Padding(padding: const EdgeInsets.all(8), child: child)
```
`margin` задаёт внешний отступ самого контейнера; `Padding` создаёт отдельный виджет, который отодвигает своего потомка.
3. **Прижатие бейджика в угол:** С помощью виджета `Align` прижмите круглый индикатор уведомления в правый верхний угол контейнера (`Alignment.topRight`).

**Ответ:** ```dart
Align(alignment: Alignment.topRight, child: Container(width: 12, height: 12, decoration: const BoxDecoration(color: Colors.red, shape: BoxShape.circle)))
```
4. **Фиксированный разделитель:** Создайте пустую распорку `const SizedBox(height: 24)` между двумя текстовыми полями.

**Ответ:** ```dart
Column(children: [field1, const SizedBox(height: 24), field2])
```
5. **Круглый контейнер через BoxShape:** Настройте контейнер с `shape: BoxShape.circle` для оформления аватара пользователя.

**Ответ:** ```dart
Container(width: 64, height: 64, decoration: const BoxDecoration(color: Colors.deepPurple, shape: BoxShape.circle), child: const Icon(Icons.person, color: Colors.white))
```

---

## Тема 2. Многоэлементная компоновка: Row, Column, Stack, Wrap

### Задания для закрепления

1. **Строка с выталкиванием в края:** Создайте `Row` с логотипом слева и иконкой профиля справа, использовав между ними `const Spacer()`.

**Ответ:** ```dart
Row(children: [const Icon(Icons.logo_dev), const Spacer(), const Icon(Icons.account_circle)])
```
2. **Пропорциональное разделение 1 к 3:** Разделите ширину экрана на две колонки в соотношении 25% на 75% с помощью параметров `Expanded(flex: 1)` и `Expanded(flex: 3)`.

**Ответ:** ```dart
Row(children: [Expanded(flex: 1, child: left), Expanded(flex: 3, child: right)])
```
Первая область получает 25% свободной ширины, вторая — 75%.
3. **Устранение RenderFlex Overflow:** Возьмите строку с длинным текстом, вызывающую переполнение экрана, и исправьте её, обернув текст в `Expanded`.

**Ответ:** ```dart
Row(children: [const Icon(Icons.info), Expanded(child: Text(longText, overflow: TextOverflow.ellipsis))])
```
4. **Баннер со слоями:** С помощью `Stack` и `Positioned.fill` наложите полупрозрачный градиент поверх фонового изображения карточки.

**Ответ:** ```dart
Stack(children: [Image.network(url, fit: BoxFit.cover), Positioned.fill(child: DecoratedBox(decoration: BoxDecoration(gradient: LinearGradient(colors: [Colors.black54, Colors.transparent]))))])
```
5. **Облако тегов категорий:** Сверстайте список из 12 тегов разной длины через `Wrap`, проверив их корректный перенос на экранах разной ширины.

**Ответ:** ```dart
Wrap(spacing: 8, runSpacing: 8, children: tags.map((t) => Chip(label: Text(t))).toList())
```
`Wrap` автоматически переносит чипы на следующую строку.

---

## Тема 3. Списки и прокручиваемые области: ListView, GridView, ScrollView

### Задания для закрепления

1. **Форма в SingleChildScrollView:** Оберните колонку из 10 текстовых полей в `SingleChildScrollView` с параметром `keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag`.

**Ответ:** ```dart
SingleChildScrollView(keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag, child: Column(children: List.generate(10, (_) => const TextField())))
```
2. **Виртуализированный каталог на 10 000 элементов:** Создайте `ListView.builder` на 10 000 строк и убедитесь в плавной прокрутке без лагов памяти.

**Ответ:** ```dart
ListView.builder(itemCount: 10000, itemBuilder: (context, index) => ListTile(title: Text('Элемент ${index + 1}')))
```
Строятся только элементы, необходимые для текущей области прокрутки.
3. **Сетка фотогалереи 3х3:** Настройте `GridView.count` с параметром `crossAxisCount: 3` и квадратными пропорциями ячеек.

**Ответ:** ```dart
GridView.count(crossAxisCount: 3, childAspectRatio: 1, children: List.generate(9, (i) => Card(child: Center(child: Text('${i + 1}')))))
```
4. **Горизонтальный список историй (Stories):** Создайте горизонтальный `ListView.builder` со свойством `scrollDirection: Axis.horizontal`.

**Ответ:** ```dart
SizedBox(height: 100, child: ListView.builder(scrollDirection: Axis.horizontal, itemCount: stories.length, itemBuilder: (context, i) => Padding(padding: const EdgeInsets.all(8), child: CircleAvatar(child: Text(stories[i])))))
```
5. **Бесконечный скролл с пагинацией:** Добавьте слушатель `ScrollController` к списку и сымитируйте подгрузку новых данных при достижении 90% прокрутки.

**Ответ:** ```dart
final controller = ScrollController();
controller.addListener(() { if (controller.position.pixels >= controller.position.maxScrollExtent * .9) loadMore(); });
// Передайте controller в ListView и удалите listener/controller в dispose.
```

---

## Тема 4. Интерактивные элементы, кнопки и обработка жестов

### Задания для закрепления

1. **Группа действий из трех кнопок:** Разместите внизу экрана кнопки `FilledButton` («Купить»), `OutlinedButton` («В корзину») и `TextButton` («Подробнее»).

**Ответ:** ```dart
Row(mainAxisAlignment: MainAxisAlignment.spaceEvenly, children: [FilledButton(onPressed: buy, child: const Text('Купить')), OutlinedButton(onPressed: add, child: const Text('В корзину')), TextButton(onPressed: details, child: const Text('Подробнее'))])
```
2. **Кликабельная карточка с чернильным эффектом:** Оберните сложный контейнер карточки в `Material` и `InkWell` со скруглением волны.

**Ответ:** ```dart
Material(borderRadius: BorderRadius.circular(12), child: InkWell(borderRadius: BorderRadius.circular(12), onTap: onTap, child: const Padding(padding: EdgeInsets.all(16), child: Text('Карточка'))))
```
3. **Детектор двойного тапа (Double Tap):** Реализуйте увеличение счетчика лайков только при двойном клике по изображению через `GestureDetector`.

**Ответ:** ```dart
GestureDetector(onDoubleTap: () => setState(() => likes++), child: Image.network(photoUrl))
```
`likes` — поле состояния `StatefulWidget`.
4. **Плавающая кнопка с расширением (FAB Extended):** Настройте `FloatingActionButton.extended` с иконкой и текстом «Написать сообщение».

**Ответ:** ```dart
FloatingActionButton.extended(onPressed: openChat, icon: const Icon(Icons.message), label: const Text('Написать сообщение'))
```
5. **Интерактивный перетаскиваемый маркер:** Реализуйте смещение контейнера по экрану на основе дельты координат из колбэка `onPanUpdate`.

**Ответ:** ```dart
GestureDetector(onPanUpdate: (details) => setState(() => position += details.delta), child: Transform.translate(offset: position, child: const Icon(Icons.location_on, size: 40)))
```
`position` — переменная типа `Offset`, изначально `Offset.zero`.

---

## Тема 5. Формы ввода и валидация данных: TextFormField, Switch, Checkbox

### Задания для закрепления

1. **Валидация надежности пароля:** Добавьте в форму поле пароля с проверкой минимальной длины в 8 знаков и наличия хотя бы одной цифры.

**Ответ:** ```dart
validator: (v) { final s = v ?? ''; if (s.length < 8) return 'Минимум 8 символов'; if (!RegExp(r'\d').hasMatch(s)) return 'Добавьте цифру'; return null; }
```
2. **Стилизованный InputDecoration:** Настройте поле ввода со скругленной рамкой, иконкой очистки текста в конце (`suffixIcon`) и подсказкой (`hintText`).

**Ответ:** ```dart
TextField(decoration: InputDecoration(hintText: 'Введите текст', border: OutlineInputBorder(borderRadius: BorderRadius.circular(12)), suffixIcon: IconButton(icon: const Icon(Icons.clear), onPressed: controller.clear)))
```
3. **Тумблер настроек (SwitchListTile):** Сверстайте пункт настроек «Push-уведомления» с переключателем `SwitchListTile`.

**Ответ:** ```dart
SwitchListTile(title: const Text('Push-уведомления'), value: enabled, onChanged: (v) => setState(() => enabled = v))
```
4. **Выпадающий список (DropdownMenu):** Реализуйте выбор города доставки из выпадающего списка с сохранением выбранного значения.

**Ответ:** ```dart
DropdownMenu<String>(dropdownMenuEntries: cities.map((c) => DropdownMenuEntry(value: c, label: c)).toList(), onSelected: (v) => setState(() => city = v))
```
`cities` — список городов, `city` — выбранное значение.
5. **Маскированный ввод суммы:** Сделайте поле ввода суммы платежа с фильтрацией символов через `FilteringTextInputFormatter.digitsOnly`.

**Ответ:** ```dart
TextField(keyboardType: TextInputType.number, inputFormatters: [FilteringTextInputFormatter.digitsOnly], decoration: const InputDecoration(labelText: 'Сумма'))
```
Импортируйте `package:flutter/services.dart`.

---

## 50 Смешанных заданий по стандартным виджетам

## 50 Смешанных заданий по стандартным виджетам

Задания охватывают реальные сценарии верстки интерфейсов мобильных приложений (FinTech, Delivery, Social, Media, E-Commerce).

### Блок 1: Контейнеры, геометрия и отступы (1–10)

1. **Карточка баланса с неоновым свечением:** Сверстайте контейнер с градиентным фоном и размытой цветной тенью `BoxShadow(spreadRadius: 4, blurRadius: 16)`.

**Ответ:** ```dart
Container(padding: const EdgeInsets.all(20), decoration: BoxDecoration(gradient: const LinearGradient(colors: [Colors.indigo, Colors.purple]), borderRadius: BorderRadius.circular(18), boxShadow: [BoxShadow(color: Colors.purple.withOpacity(.45), blurRadius: 16, spreadRadius: 4)]), child: const Text('Баланс: 12 500 ₽', style: TextStyle(color: Colors.white)))
```
2. **Аватар с рамкой-вырезом:** Наложите фото пользователя в круглом контейнере поверх фоновой обложки профиля с отрицательным сдвигом.

**Ответ:** ```dart
Stack(clipBehavior: Clip.none, children: [Image.network(cover, height: 150, width: double.infinity, fit: BoxFit.cover), const Positioned(left: 20, bottom: -32, child: CircleAvatar(radius: 38, child: Icon(Icons.person)))])
```
3. **Кнопка с фиксированным соотношением сторон:** Сделайте квадратную плитку действия с помощью виджета `AspectRatio(aspectRatio: 1.0)`.

**Ответ:** ```dart
AspectRatio(aspectRatio: 1, child: FilledButton(onPressed: action, child: const Icon(Icons.qr_code)))
```
4. **Контейнер с пунктирной границей:** Сверстайте область для загрузки файлов с рамкой из штрихов через кастомную отрисовку или `DottedBorder`.

**Ответ:** Для пунктирной рамки используйте пакет `dotted_border`: `DottedBorder(child: SizedBox(width: double.infinity, height: 140, child: Center(child: Text('Загрузить файл'))))`. Добавьте пакет в `pubspec.yaml`.
5. **Адаптивный отступ под нижнюю панель:** Настройте отступ контента снизу через `MediaQuery.paddingOf(context).bottom` для телефонов без физических кнопок.

**Ответ:** ```dart
Padding(padding: EdgeInsets.only(bottom: MediaQuery.paddingOf(context).bottom), child: content)
```
6. **Ограничитель максимальной ширины:** Ограничьте ширину карточки на планшете до 400px с помощью виджета `ConstrainedBox(constraints: BoxConstraints(maxWidth: 400))`.

**Ответ:** ```dart
ConstrainedBox(constraints: const BoxConstraints(maxWidth: 400), child: Card(child: content))
```
Обычно дополнительно центрируют: `Center(child: ...)`.
7. **Индикатор онлайн-статуса в Stack:** Разместите зеленый кружок строго в правом нижнем углу аватара 64x64.

**Ответ:** ```dart
Stack(children: [const CircleAvatar(radius: 32), Positioned(right: 0, bottom: 0, child: Container(width: 14, height: 14, decoration: BoxDecoration(color: Colors.green, shape: BoxShape.circle, border: Border.all(color: Colors.white, width: 2))))])
```
8. **Центрирование с выталкиванием:** Разместите заголовок строго по центру экрана, а версию приложения прижмите к нижнему краю через `Column` и `Spacer`.

**Ответ:** ```dart
Column(children: [const Spacer(), const Text('Главная', style: TextStyle(fontSize: 24)), const Spacer(), const Text('Версия 1.0')])
```
Для центрирования заголовка независимо от нижней подписи можно использовать `Stack` и `Center`.
9. **Карточка тарифа с ярлыком "Хит":** Разместите ярлык акции, повернутый под углом 45 градусов, в углу карточки через `Transform.rotate` и `Positioned`.

**Ответ:** ```dart
Stack(clipBehavior: Clip.hardEdge, children: [Container(height: 150, decoration: BoxDecoration(color: Colors.deepPurple, borderRadius: BorderRadius.circular(16))), Positioned(top: 12, right: -28, child: Transform.rotate(angle: .785, child: Container(color: Colors.orange, padding: const EdgeInsets.symmetric(horizontal: 32, vertical: 5), child: const Text('ХИТ'))))])
```
10. **Контейнер с фильтром размытия стекла (Glassmorphism):** Создайте эффект матового стекла с помощью `BackdropFilter(filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10))`.

**Ответ:** ```dart
ClipRRect(borderRadius: BorderRadius.circular(20), child: Stack(children: [Image.network(url), Positioned.fill(child: BackdropFilter(filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10), child: Container(color: Colors.white.withOpacity(.2))))]))
```
Импорт: `dart:ui` с префиксом `ui` либо `dart:ui` для `ImageFilter`.

### Блок 2: Сложные строки, колонки и автоперенос (11–20)

11. **Чат-сообщение переменной ширины:** Облачко сообщения мессенджера расширяется под длину текста, но не превышает 75% ширины экрана (`ConstrainedBox`).

**Ответ:** ```dart
ConstrainedBox(constraints: BoxConstraints(maxWidth: MediaQuery.sizeOf(context).width * .75), child: DecoratedBox(decoration: const BoxDecoration(color: Colors.deepPurple), child: Padding(padding: const EdgeInsets.all(12), child: Text(message))))
```
12. **Строка статуса рейса:** Горизонтальная строка: время вылета, линия с иконкой самолета посередине (`Expanded` с `Divider`) и время прилета.

**Ответ:** ```dart
Row(children: [Text(departure), const Expanded(child: Row(children: [Expanded(child: Divider()), Icon(Icons.flight), Expanded(child: Divider())])), Text(arrival)])
```
13. **Сетка выбора времени доставки:** Сверстайте временные слоты («10:00-12:00», «12:00-14:00», ...) в виде кликабельных чипсов через `Wrap`.

**Ответ:** ```dart
Wrap(spacing: 8, runSpacing: 8, children: slots.map((s) => ChoiceChip(label: Text(s), selected: selected == s, onSelected: (_) => setState(() => selected = s))).toList())
```
14. **Информационная строка с обрезкой текста:** Название товара слева с длинным текстом (`TextOverflow.ellipsis`) и цена справа с фиксированной шириной.

**Ответ:** ```dart
Row(children: [Expanded(child: Text(productName, maxLines: 1, overflow: TextOverflow.ellipsis)), const SizedBox(width: 12), const Text('1 990 ₽')])
```
15. **Карточка отзыва со звездами и датой:** В первой строке имя и дата по краям, во второй строке рейтинг звездами, в третьей — текст комментария.

**Ответ:** ```dart
Column(crossAxisAlignment: CrossAxisAlignment.start, children: [Row(mainAxisAlignment: MainAxisAlignment.spaceBetween, children: [Text(author), Text(date)]), const Row(children: [Icon(Icons.star, color: Colors.amber), Icon(Icons.star, color: Colors.amber), Icon(Icons.star, color: Colors.amber), Icon(Icons.star, color: Colors.amber), Icon(Icons.star_border)]), Text(comment)])
```
16. **Равномерное распределение 4 кнопок:** Разместите 4 круглые иконки действий с одинаковыми промежутками через `MainAxisAlignment.spaceEvenly`.

**Ответ:** ```dart
Row(mainAxisAlignment: MainAxisAlignment.spaceEvenly, children: [Icons.call, Icons.message, Icons.share, Icons.more_horiz].map((i) => IconButton(onPressed: action, icon: Icon(i))).toList())
```
17. **Колонка с прижатием содержимого по левому краю:** Настройте `CrossAxisAlignment.start` для всех дочерних элементов колонки профиля.

**Ответ:** ```dart
Column(crossAxisAlignment: CrossAxisAlignment.start, children: [Text(name), Text(email), Text(phone)])
```
18. **Индикатор этапов заказа (Stepper):** Сверстайте горизонтальную цепочку из трех шагов с кружками номеров и соединительными линиями между ними.

**Ответ:** ```dart
Row(children: [step(1), const Expanded(child: Divider()), step(2), const Expanded(child: Divider()), step(3)])
```
`step(n)` возвращает `CircleAvatar(child: Text('$n'))`.
19. **Сложный бейдж скидки:** Контейнер с зачеркнутой старой ценой мелким шрифтом и новой ценой крупным жирным шрифтом в один ряд.

**Ответ:** ```dart
Row(children: [Text(oldPrice, style: const TextStyle(decoration: TextDecoration.lineThrough)), const SizedBox(width: 8), Text(newPrice, style: const TextStyle(fontSize: 20, fontWeight: FontWeight.bold))])
```
20. **Список характеристик автомобиля:** Сверстайте ряд параметров (пробег, год, мотор), разделенных вертикальными черточками `VerticalDivider`.

**Ответ:** ```dart
Row(children: [Text('120 000 км'), const VerticalDivider(width: 24), Text('2022 г.'), const VerticalDivider(width: 24), Text('2.0 л')])
```
Поместите строку в `SizedBox(height: 40)` или задайте высоту родителю `VerticalDivider`.

### Блок 3: Высокопроизводительные списки и сетки (21–30)

21. **Каталог интернет-магазина 2х2:** Сверстайте сетку товаров через `GridView.builder` с `SliverGridDelegateWithFixedCrossAxisCount`.

**Ответ:** ```dart
GridView.builder(gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2, crossAxisSpacing: 12, mainAxisSpacing: 12), itemCount: products.length, itemBuilder: (context, i) => ProductCard(product: products[i]))
```
22. **Список контактов с алфавитными заголовками:** Реализуйте список диалогов с тонкими разделителями между именами через `ListView.separated`.

**Ответ:** ```dart
ListView.separated(itemCount: contacts.length, itemBuilder: (context, i) => ListTile(title: Text(contacts[i])), separatorBuilder: (_, __) => const Divider(height: 1))
```
23. **Горизонтальная карусель карточек:** Сделайте список акций с горизонтальной прокруткой и жесткой фиксацией высоты контейнера.

**Ответ:** ```dart
SizedBox(height: 180, child: ListView.builder(scrollDirection: Axis.horizontal, itemCount: offers.length, itemBuilder: (context, i) => SizedBox(width: 260, child: OfferCard(offer: offers[i]))))
```
24. **Список с удалением свайпом (Dismissible):** Сделайте удаление позиции из списка покупок с красным фоном и иконкой корзины при свайпе.

**Ответ:** ```dart
Dismissible(key: ValueKey(item.id), direction: DismissDirection.endToStart, background: Container(color: Colors.red, alignment: Alignment.centerRight, padding: const EdgeInsets.all(16), child: const Icon(Icons.delete, color: Colors.white)), onDismissed: (_) => setState(() => items.remove(item)), child: ListTile(title: Text(item.title)))
```
25. **Автоматическая прокрутка к началу (ScrollToTop):** Добавьте плавающую кнопку со стрелкой вверх, плавно возвращающую список в начало через `controller.animateTo(0, ...)`.

**Ответ:** ```dart
FloatingActionButton(onPressed: () => controller.animateTo(0, duration: const Duration(milliseconds: 400), curve: Curves.easeOut), child: const Icon(Icons.arrow_upward))
```
Создайте `ScrollController`, передайте его в `ListView` и вызовите `dispose()`.
26. **Список с индикатором обновления (RefreshIndicator):** Оберните `ListView` в виджет обновления свайпом сверху вниз с вызовом асинхронного обновления.

**Ответ:** ```dart
RefreshIndicator(onRefresh: () async { await fetchItems(); }, child: ListView.builder(itemCount: items.length, itemBuilder: (_, i) => ListTile(title: Text(items[i]))))
```
27. **Сетка адаптивной ширины (MaxCrossAxisExtent):** Настройте сетку, которая сама увеличивает число колонок с 2 до 4 при повороте смартфона в альбомную ориентацию.

**Ответ:** ```dart
GridView.builder(gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(maxCrossAxisExtent: 220, crossAxisSpacing: 12, mainAxisSpacing: 12), itemCount: items.length, itemBuilder: (_, i) => ItemCard(item: items[i]))
```
На широкой стороне экрана поместится больше колонок автоматически.
28. **Плитка настройки с раскрытием (ExpansionTile):** Сделайте раскрывающийся список ответов на частые вопросы (FAQ).

**Ответ:** ```dart
ExpansionTile(title: const Text('Как оформить заказ?'), children: [const Padding(padding: EdgeInsets.all(16), child: Text('Добавьте товары в корзину и перейдите к оформлению.'))])
```
29. **Список чатов со значком непрочитанных сообщений:** Сверстайте элемент `ListTile` с аватаром, жирным текстом последнего сообщения и зеленым бейджем справа.

**Ответ:** ```dart
ListTile(leading: const CircleAvatar(child: Icon(Icons.person)), title: const Text('Алексей', style: TextStyle(fontWeight: FontWeight.bold)), subtitle: const Text('Новое сообщение'), trailing: const CircleAvatar(radius: 10, backgroundColor: Colors.green, child: Text('2', style: TextStyle(color: Colors.white, fontSize: 11))))
```
30. **Шапка со сжатием при скролле (SliverAppBar):** Создайте экран с фото профиля, плавно уменьшающимся при прокрутке ленты.

**Ответ:** ```dart
CustomScrollView(slivers: [SliverAppBar(expandedHeight: 220, pinned: true, flexibleSpace: FlexibleSpaceBar(title: const Text('Профиль'), background: Image.network(photo, fit: BoxFit.cover))), SliverList(delegate: SliverChildBuilderDelegate((_, i) => ListTile(title: Text('Публикация $i')), childCount: 30))])
```

### Блок 4: Интерактивность, жесты и кнопки (31–40)

31. **Анимированная кнопка с индикатором прогресса:** Сделайте кнопку оплаты, которая при клике блокируется и показывает внутри круговой `CircularProgressIndicator`.

**Ответ:** ```dart
bool loading = false;
FilledButton(onPressed: loading ? null : () async { setState(() => loading = true); try { await pay(); } finally { if (mounted) setState(() => loading = false); } }, child: loading ? const SizedBox(width: 18, height: 18, child: CircularProgressIndicator(strokeWidth: 2)) : const Text('Оплатить'))
```
32. **Интерактивный масштаб изображения (Pinch-to-Zoom):** Реализуйте просмотр фотографии с возможностью масштабирования двумя пальцами через `InteractiveViewer`.

**Ответ:** ```dart
InteractiveViewer(minScale: .5, maxScale: 4, child: Image.network(photoUrl))
```
33. **Кнопка-переключатель режимов (SegmentedButton):** Сверстайте выбор тарифа («День», «Месяц», «Год») через виджет `SegmentedButton`.

**Ответ:** ```dart
SegmentedButton<String>(segments: const [ButtonSegment(value: 'День', label: Text('День')), ButtonSegment(value: 'Месяц', label: Text('Месяц')), ButtonSegment(value: 'Год', label: Text('Год'))], selected: {period}, onSelectionChanged: (v) => setState(() => period = v.first))
```
34. **Перетаскивание элемента в корзину (Draggable):** Реализуйте перетаскивание карточки товара в нижнюю панель с помощью `Draggable` и `DragTarget`.

**Ответ:** ```dart
Draggable<String>(data: productId, feedback: Material(child: ProductCard(product: product)), childWhenDragging: Opacity(opacity: .3, child: ProductCard(product: product)), child: ProductCard(product: product))
DragTarget<String>(onAcceptWithDetails: (d) => setState(() => cart.add(d.data)), builder: (_, candidates, rejected) => const Icon(Icons.shopping_cart))
```
35. **Карточка со звуковым откликом при клике:** Добавьте вибрационный отклик смартфона (`HapticFeedback.lightImpact()`) при нажатии на карточку через `InkWell`.

**Ответ:** ```dart
InkWell(onTap: () { HapticFeedback.lightImpact(); openDetails(); }, child: const Padding(padding: EdgeInsets.all(16), child: Text('Карточка')))
```
Импортируйте `package:flutter/services.dart`.
36. **Счетчик лайков с длительным удержанием:** По тапу прибавляется 1 лайк, по длительному удержанию (`onLongPress`) — сразу 10 лайков.

**Ответ:** ```dart
GestureDetector(onTap: () => setState(() => likes += 1), onLongPress: () => setState(() => likes += 10), child: Text('♥ $likes'))
```
37. **Кнопка подтверждения свайпом (Slide to Pay):** Сделайте слайдер разблокировки платежа с перетаскиванием ползунка слева направо.

**Ответ:** ```dart
Slider(value: progress, onChanged: (v) => setState(() => progress = v), onChangeEnd: (v) { if (v >= .95) confirmPayment(); })
```
Покажите подпись «Сдвиньте для подтверждения» и запускайте действие только после достижения порога.
38. **Перехватчик кликов на фоне модального окна:** Создайте полупрозрачный слой `ModalBarrier`, блокирующий нажатия на контент под диалогом.

**Ответ:** ```dart
Stack(children: [content, const Positioned.fill(child: ModalBarrier(dismissible: false, color: Colors.black45))])
```
Для диалогов предпочтительнее `showDialog`, который сам управляет модальным барьером.
39. **Кнопка с таймером блокировки повторных нажатий:** Реализуйте отключение кнопки на 2 секунды после каждого клика для защиты от спама.

**Ответ:** ```dart
bool locked = false;
FilledButton(onPressed: locked ? null : () async { setState(() => locked = true); await action(); await Future.delayed(const Duration(seconds: 2)); if (mounted) setState(() => locked = false); }, child: const Text('Отправить'))
```
В реальном приложении также обработайте исключения в `try/finally`.
40. **Жест смахивания экрана назад:** Настройте обработку горизонтального свайпа от левого края экрана для закрытия текущей страницы.

**Ответ:** ```dart
GestureDetector(onHorizontalDragEnd: (d) { if ((d.primaryVelocity ?? 0) > 500 && Navigator.of(context).canPop()) Navigator.of(context).pop(); }, child: page)
```
Ограничьте распознавание областью у левого края, чтобы не мешать горизонтальным спискам.

### Блок 5: Формы, валидация и комплексные экраны (41–50)

41. **Экран регистрации с комплексной валидацией:** Сверстайте форму: ФИО, телефон, пароль, подтверждение пароля и галочка согласия с офертой.

**Ответ:** Создайте `Form` с `GlobalKey<FormState>` и пятью полями. В `validator` проверяйте ФИО на пустоту, телефон регулярным выражением, пароль — длину не менее 8 символов, подтверждение — равенство паролю; `CheckboxListTile` хранит согласие. Кнопка вызывает `formKey.currentState!.validate()` и проверяет `accepted == true`.
42. **Кастомный радио-баттон выбора способа оплаты:** Сверстайте список плиток с выбором карты, СБП или наличных через `RadioListTile`.

**Ответ:** ```dart
RadioGroup<String>(groupValue: payment, onChanged: (v) => setState(() => payment = v!), child: Column(children: ['Карта', 'СБП', 'Наличные'].map((v) => RadioListTile<String>(value: v, title: Text(v))).toList()))
```
В версиях Flutter без `RadioGroup` используйте `RadioListTile` с `groupValue` и `onChanged` непосредственно.
43. **Поле ввода пин-кода из 4 квадратов:** Сверстайте 4 раздельных поля `TextFormField` с автоматической сменой фокуса через `FocusNode.requestFocus()`.

**Ответ:** Создайте четыре `TextEditingController` и четыре `FocusNode`. Каждому полю задайте `maxLength: 1`, `keyboardType: TextInputType.number`; в `onChanged`, если введён символ, вызовите `nextFocus.requestFocus()`. У последнего поля уберите переход. Освободите контроллеры и фокусы в `dispose()`.
44. **Форма отзыва с динамическим рейтингом:** Поле многострочного текста `maxLines: 5`, селектор из 5 звезд и кнопка прикрепления фото.

**Ответ:** ```dart
Column(children: [TextFormField(maxLines: 5, decoration: const InputDecoration(labelText: 'Ваш отзыв')), Row(children: List.generate(5, (i) => IconButton(onPressed: () => setState(() => rating = i + 1), icon: Icon(i < rating ? Icons.star : Icons.star_border)))), OutlinedButton.icon(onPressed: attachPhoto, icon: const Icon(Icons.photo), label: const Text('Добавить фото'))])
```
45. **Поле поиска с кнопкой очистки:** Настройте `TextField` с иконкой крестика в конце, которая появляется только при наличии введенного текста и очищает поле по клику.

**Ответ:** ```dart
TextField(controller: controller, onChanged: (_) => setState(() {}), decoration: InputDecoration(prefixIcon: const Icon(Icons.search), suffixIcon: controller.text.isEmpty ? null : IconButton(icon: const Icon(Icons.clear), onPressed: () { controller.clear(); setState(() {}); })))
```
Не забудьте `controller.dispose()`.
46. **Калькулятор кредита с ползунком:** Сверстайте ползунок выбора суммы кредита `Slider` с шагом в 10 000 руб. и текстовое поле срока выплат.

**Ответ:** ```dart
Column(children: [Text('Сумма: ${amount.round()} ₽'), Slider(min: 10000, max: 500000, divisions: 49, value: amount, onChanged: (v) => setState(() => amount = (v / 10000).round() * 10000)), TextField(keyboardType: TextInputType.number, decoration: const InputDecoration(labelText: 'Срок, месяцев'))])
```
`amount` — `double`, начальное значение должно попадать в диапазон слайдера.
47. **Выбор даты через ShowDatePicker:** Сделайте нередактируемое поле ввода, при клике на которое открывается системный календарь выбора даты рождения.

**Ответ:** ```dart
InkWell(onTap: () async { final date = await showDatePicker(context: context, initialDate: DateTime(2005), firstDate: DateTime(1920), lastDate: DateTime.now()); if (date != null) setState(() => birthday = date); }, child: InputDecorator(decoration: const InputDecoration(labelText: 'Дата рождения', suffixIcon: Icon(Icons.calendar_today)), child: Text(birthday == null ? 'Выберите дату' : DateFormat('dd.MM.yyyy').format(birthday!))))
```
Для `DateFormat` добавьте пакет `intl`.
48. **Экран оформления заказа с проверкой:** Блокируйте кнопку «Оформить заказ» до тех пор, пока не заполнены адрес, время доставки и способ оплаты.

**Ответ:** ```dart
final canSubmit = addressController.text.isNotEmpty && deliveryTime != null && paymentMethod != null;
FilledButton(onPressed: canSubmit ? submitOrder : null, child: const Text('Оформить заказ'))
```
Обновляйте состояние через `setState` при изменении каждого поля.
49. **Форма обратной связи с выпадающим списком:** Сверстайте форму с селектором категории проблемы, полем email и переключателем «Срочный вопрос».

**Ответ:** ```dart
Column(children: [DropdownButtonFormField<String>(items: categories.map((c) => DropdownMenuItem(value: c, child: Text(c))).toList(), onChanged: (v) => setState(() => category = v)), const TextField(decoration: InputDecoration(labelText: 'Email')), SwitchListTile(title: const Text('Срочный вопрос'), value: urgent, onChanged: (v) => setState(() => urgent = v))])
```
50. **Итоговый комплексный экран корзины маркетплейса (Production Screen):**

**Ответ:** ```dart
Scaffold(body: Column(children: [Expanded(child: ListView.builder(itemCount: cart.length, itemBuilder: (_, i) => Dismissible(key: ValueKey(cart[i].id), onDismissed: (_) => setState(() => cart.removeAt(i)), child: ListTile(leading: Image.network(cart[i].image), title: Text(cart[i].name), trailing: QuantityControl(item: cart[i]))))), PromoCodeRow(onApply: applyPromo), OrderTotals(items: cart, discount: discount, delivery: delivery)]), bottomNavigationBar: SafeArea(child: Padding(padding: const EdgeInsets.all(16), child: SizedBox(width: double.infinity, child: FilledButton(onPressed: checkout, child: const Text('Перейти к оплате'))))))
```
Разбейте экран на небольшие виджеты `QuantityControl`, `PromoCodeRow` и `OrderTotals`; так код проще тестировать и поддерживать.
    - `ListView.builder` с товарами: мини-фотография, название, счетчик количества `[-] 1 [+]`, кнопка удаления свайпом.
    - Блок промокода: поле ввода и кнопка «Применить» в один ряд (`Row` с `Expanded`).
    - Карточка детализации счета: сумма товаров, скидка, доставка, итоговая сумма.
    - Фиксированный нижний бар с кнопкой «Перейти к оплате» на всю ширину.

---






















