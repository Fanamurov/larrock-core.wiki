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