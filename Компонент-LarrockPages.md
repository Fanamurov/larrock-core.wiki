Компонент для создания на сайте статичных страниц имеющих заголовок и текст. Поставляется вместе с ядром (larrock-core)

Подключенные плагины в админке: загрузка фото, загрузка файлов, SEO

Подключенные плагины на фронте: вывод фотографий в формате галерей, вывод списка загруженных файлов, SEO-данные

Ссылка на репозиторий: [https://github.com/Fanamurov/larrock-pages](https://github.com/Fanamurov/larrock-pages)

## Установка
**Внимание: компонент поставляется вместе с ядром (larrock-core), дополнительная установка не требуется.**

#### Depends
- fanamurov/larrock-core

## INSTALL

1. Install larrock-core
2. Install larrock-pages
  ```sh
  composer require fanamurov/larrock-pages
  ```

3. Add the ServiceProvider to the providers array in app/config/app.php
  ```
  //LARROCK COMPONENT Pages DEPENDS
  \Larrock\ComponentPages\LarrockComponentPagesServiceProvider::class
  ```

4. Publish views, migrations etc.
  ```sh
  $ php artisan vendor:publish
  ```
  Or
  ```sh
  $ php artisan vendor:publish --provider="Larrock\ComponentPages\LarrockComponentPagesServiceProvider"
  ```
  
5. Run migrations
  ```sh
  $ php artisan migrate
  ```

## START
http://yousite/admin/pages