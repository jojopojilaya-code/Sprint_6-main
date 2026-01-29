UI-тесты для сайта https://qa-scooter.praktikum-services.ru



Описание:

Набор автотестов на Python с использованием Selenium, Pytest, POM, Allure для проверки ключевых сценариев UI сайта 

https://qa-scooter.praktikum-services.ru





Покрытие



* Выпадающий список в разделе «Вопросы о важном»
* Заказ самоката.
* Нажать кнопку «Заказать». На странице две кнопки заказа.
* Заполнение формы заказа.
* Проверить, что появилось всплывающее окно с сообщением об успешном создании заказа.
* Проверить: если нажать на логотип «Самоката», попадёшь на главную страницу «Самоката».
* Проверить: если нажать на логотип Яндекса, в новом окне через редирект откроется главная страница Дзена.





= Структура проекта =



├── tests/       

│   ├── test\_redirect.py  

│   ├── test\_questions\_and\_answers.py    

│   ├── test\_order\_scooter.py     

│   ├── test\_profile.py 

│   └── test\_constructor\_tabs.py

├── pages/

│   ├── base\_page.py       

│   ├── main\_page.py

│   ├── new\_page.py  

│   └── order\_page.py  

├── locators/ 

│   ├── base\_page\_locators.py

│   ├── main\_page\_locators.py

│   └── order\_page\_locators.py       

├── data.py                  

├── conftest.py             

└── README.md

