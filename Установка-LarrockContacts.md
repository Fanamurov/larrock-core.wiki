**Внимание: компонент поставляется вместе с ядром (larrock-core), дополнительная установка не требуется.**

#### Depends
- fanamurov/larrock-core
- albertcht/invisible-recaptcha

## INSTALL

1. Install larrock-core
2. Install larrock-contacts
  ```sh
  composer require fanamurov/larrock-contacts
  ```

4. Publish views, migrations etc.
  ```sh
  $ php artisan vendor:publish
  ```
  Or
  ```sh
  $ php artisan vendor:publish --provider="Larrock\ComponentContacts\LarrockComponentContactsServiceProvider"
  ```
## Настройка invisible-recaptcha
[See documentation](https://github.com/albertcht/invisible-recaptcha)