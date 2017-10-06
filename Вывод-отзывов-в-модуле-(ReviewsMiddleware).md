
## Вывод модуля новых опубликованных отзывов

### Подключение Middleware
Добавьте подключение через routes/**web.php**, либо подключите в секцию web в app/Http/**Kernel.php**
```
Larrock\ComponentReviews\Middleware\ReviewsMiddleware::class
```

Все данные для модуля отзывов в шаблоне доступны из ReviewsMiddleware Middleware через переменную **$reviews**

*Вывод в шаблоне:*
```
@if(isset($reviews))
	@include('larrock::front.modules.reviews.list-comments')
@endif
```
или в виде слайдера:
```
@if(isset($reviews))
	@include('larrock::front.modules.reviews.list-comments-slider')
@endif
```

### Изменение количества выводимых отзывов
Создайте в config/**larrock.php** и измените значение **take**
```php
'reviews' => [
        'module' => [
            'take' => 10
        ]
    ]
```