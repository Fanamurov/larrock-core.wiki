Составная часть компонента LarrockCatalog

Позволяет реализовать вывод случайных товаров каталога в виде модуля.

## Подключение модуля случайных товаров
1. Подключите middleware RandomCatalogItems для нужных роутов, либо добавьте в app/Http/Kernel.php в секцию 'web': 

	```php
	Larrock\ComponentCatalog\Middleware\RandomCatalogItems::class
	```

2. Вывод шаблона модуля:
	```php
	@if(isset($RandomCatalogItems))
		@include('larrock::front.modules.list.random_catalog_items', $RandomCatalogItems)
	@endif
	```