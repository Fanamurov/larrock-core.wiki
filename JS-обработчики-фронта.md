## Общие

### .showModalLoading
вызывать при клике на объекте с таким классом модальное окно с сообщением о загрузке

### .fancybox
включить fancybox

### input[name=date], input.date
включает плагин pickadate

### .link_block
Ищет внутри блока ссылку a href="" и присваивает ее всему блоку
*Пример:*
```
<div class="link_block"><a href="http://site.com"></a></div>
```

### .link_block_this
Ищет в элементе аттрибут data-href и делает блок ссылкой
*Пример:*
```
<div class="link_block_this" data-href="http://site.com">Text</div>
```

## LarrockCatalog

### select#searchCatalog
обеспечивает работу модуля поиска по каталогу с автоподсказчиком

### .change_option_ajax:not(.uk-active)
Изменение параметров каталога (или любых других через контроллер Ajax)
attr *data-option* - метод
attr *data-value* - передаваемое значение
attr *data-type* - другое передаваемое значение
*Пример:*
```
<span class="change_option_ajax" data-value="10" data-type="cost" data-option="sort">Сортировка по цене</span>
```

## LarrockCart

### .add_to_cart, .action_add_to_cart
Вызов модального окна для добавления товара в корзину
attr *data-id* - ID товара каталога
*Пример:*
```
<span class="add_to_cart" data-id="10">Добавить в корзину</span>
```

### .add_to_cart_fast
Добавление товара в корзину без всплывающего окна
attr *data-id* - ID товара
attr *data-qty* - количество добавляемого товара (опционально, по-умолчанию: 1)
*Пример:*
```
<span class="add_to_cart_fast" data-id="10" data-qty="1">Добавить в корзину</span>
```

### .removeCartItem
Удаление элемента корзины
attr *data-rowid* - rowID элемента корзины
*Пример:*
```
<button type="button" class="removeCartItem" data-rowid="{{ $row->rowId }}">Удалить</button>
```

### .editQty
Изменение количества товара в корзине в модальном окне
attr *data-rowid* - rowID элемента корзины
value *qty* - Нужное количество товара (input value)
*Пример:*
```
<input type="text" class="editQty" value="1" data-rowid="{{ $row->rowId }}">
```