Отчет практика 8 Тучин В.П 
Фото бд
<img width="2437" height="1475" alt="bd" src="https://github.com/user-attachments/assets/0eb85564-b10d-420f-ba30-76dd57028f9a" />
Фото бд главная страница
<img width="2427" height="1515" alt="bdgl" src="https://github.com/user-attachments/assets/a1a848d6-d2d4-4199-9bfa-26f1c0e85047" />
Приложение
<img width="372" height="834" alt="главнаяприложения" src="https://github.com/user-attachments/assets/fa87c9a7-2031-4ff8-86f3-ac6754cc4a5d" />
Тестовая заметка через бд 
<img width="2268" height="1440" alt="zametka" src="https://github.com/user-attachments/assets/9e87becd-c722-4711-877d-40efef0db690" />
Замтека в самом приложении
<img width="376" height="838" alt="заметкавприл" src="https://github.com/user-attachments/assets/7d1410b6-7168-44ce-b934-c7288bbcb4a9" />
Как оно отображается в бд
<img width="1296" height="439" alt="заметканасайте" src="https://github.com/user-attachments/assets/3f290405-756b-4394-b165-45c4e94b6461" />
Изменение в заметку в приложении 
<img width="374" height="836" alt="обновилвприложении" src="https://github.com/user-attachments/assets/1b90c725-6b22-4e97-84a0-1a4457f7cb4d" />
Изменения в бд
<img width="1772" height="596" alt="обновилнасайте" src="https://github.com/user-attachments/assets/b4a69fd1-3edd-4ca2-a35c-318d14048e2a" />
Удаление заметки 
<img width="1106" height="558" alt="послеудаления" src="https://github.com/user-attachments/assets/baeed56c-2961-4228-a778-debcf1a57af1" />
Краткий отчет по настройке Firebase:

**Процесс настройки проекта:**
- Установлен FlutterFire CLI через команду: dart pub global activate flutterfire_cli
- Выполнена авторизация в Google: flutterfire configure
- Создан новый проект: mu-flutter-app-notes
- Подключены платформы: Android, iOS, Web, Windows
- Автоматически сгенерирован файл конфигурации lib/firebase_options.dart

**Используемые пакеты:**
- firebase_core: ^3.15.2
- cloud_firestore: ^5.4.4  
- firebase_auth: ^5.3.0
- Инициализация Firebase выполнена в main.dart

**Структура данных:**
- Основная коллекция: notes
- Структура документов:
  - title (строка)
  - content (строка) 
  - createdAt (метка времени)
  - updatedAt (метка времени)

**Проблемы с правилами безопасности:**
Текущие правила не подходят для продакшена по следующим причинам:
- Отсутствует проверка аутентификации пользователей
- Любой пользователь (в том числе неавторизованный) имеет полный доступ к данным
- Нет ограничений на чтение и запись всех документов
- Отсутствует привязка документов к конкретным пользователям
- Любой может изменять и удалять чужие данные

Требуется реализация правил с проверкой авторизации и разграничением прав доступа между пользователями.
