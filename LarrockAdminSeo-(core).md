## Внесение seo-данных
Создание title, description и keywords страниц происходит в админке http://yoursite.local/admin/seo/ (в меню: Прочее - SEO). Либо через плагин SEO при редактировании конкретных материалов компонентов.

### Типы маркеров для данных:

 - 'default' => 'Обычный маркер', 
 - 'postfix_global' => 'Постфикс для  всего сайта',
 - 'prefix_global' => 'Префикс для всего сайта',
 - 'catalog_category_postfix' => 'Постфикс для раздела каталога',
 - 'catalog_category_prefix' => 'Префикс для раздела каталога',
 - 'catalog_item_postfix' => 'Постфикс для страницы товара каталога',
 - 'catalog_item_prefix' => 'Префикс для страницы товара каталога',
 - 'catalog' => 'Материал каталога', 
 - 'page' => 'Материал статичной страницы
 - 'feed' => 'Материал ленты', 
 - 'category' => 'Материал раздела',


## Вывод seo-данных

Все маркеры доступны из GetSeo Middleware через массив **$seo_midd[НазваниеМаркера]**

*Создание и вывод постфикса для всех title у страниц сайта:*
 - Маркер: **postfix_global (Постфикс для  всего сайта)** 
 - Заполняем title

*Вывод в шаблоне:*
```
@section('title')
    Заголовок материала {{ $seo_midd['postfix_global'] }}
@endsection
```

----------

Все маркеры **default** доступны из GetSeo Middleware через массив **$seo_midd['url'][URLМатериала]**

*Создаем seo для страницы по ее url:*

 - Маркер: **default (обычный)** 
 - URL материала: **/testdata**
 - Заполняем title

*Вывод в шаблоне:*
```
@section('title')
    {{ $seo_midd['url']['/testdata'] }}
@endsection
```