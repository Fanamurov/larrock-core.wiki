**Внимание: компонент поставляется вместе с ядром (larrock-core), дополнительная установка не требуется.**

#### Depends
- fanamurov/larrock-core
- albertcht/invisible-recaptcha

## INSTALL

1. Install larrock-core
2. Install larrock-contact
  ```sh
  composer require fanamurov/larrock-contact
  ```

4. Publish views, migrations etc.
  ```sh
  $ php artisan vendor:publish
  ```
  Or
  ```sh
  $ php artisan vendor:publish --provider="Larrock\ComponentContact\LarrockComponentContactServiceProvider"
  ```
## Настройка invisible-recaptcha
[See documentation](https://github.com/albertcht/invisible-recaptcha)