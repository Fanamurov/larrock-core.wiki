Метод addRows() используется для определение состава и логики полей компонента в админке и на фронте.

### Создание поля:

В конструкторе компонента:
    
    $this->addRows()

Определяем метод:

    protected function addRows()
    {
        $row = new FormInput('title', 'Название товара');
        $this->rows['title'] = $row->setValid('max:255|required')->setTypo();

        //other rows
        return $this;
    }