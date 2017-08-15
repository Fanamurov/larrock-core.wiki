Конфигурацию любого компонента можно изменить (название, имя таблицы, используемые поля, используемую модель) или дополнить своими классами.

Создайте файл **config/larrock.php** со следующим содержанием:

    <?php
    
    return [
        'components' => [
            'краткое название компонента' => Класс компонента
        ],
    
        'models' => [
		    'краткое название компонента' => Класс модели компонента
        ]
    ];


Создайте файл с новым конфигом компонента, например в папке app/Components, с наследованием от базового Components компонента:

    class НазваниеКомпонентаComponent extends \Larrock\ComponentНазваниеКомпонента\НазваниеКомпонентаComponent 


По аналогии можете создать класс Модели

Переназначьте конструктор и добавьте свои изменения:

    public function __construct()
    {
        parent::__construct();
        //Ваши классы или переназначенные атрибуты
    }


## Например (переназначение конфига компонента LarrockFeed):

Добавим в компонент Feed новое поле status

**app/Components/FeedComponent.php**

    <?php
    
    namespace App\Components;
    
    use Larrock\Core\Helpers\FormBuilder\FormSelect;
    
    class FeedComponent extends \Larrock\ComponentFeed\FeedComponent
    {
        public function __construct()
        {
            parent::__construct();
            $this->addAdditionalRows();
        }
    
        protected function addAdditionalRows()
        {
            $row = new FormSelect('status', 'Статус вакансии');
            $this->rows['status'] = $row->setOptions(['Свободна', 'Закрыта']);
    
            return $this;
        }
    }


**config/larrock.php**

    <?php
    
    use App\Components\FeedComponent;
    use App\Models\Feed;
    
    return [
        'components' => [
            'feed' => FeedComponent::class
        ],
        
        'models' => [
            'feed' => Feed::class
        ]
    ];