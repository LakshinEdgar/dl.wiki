# Создаем статичный веб-сайт на Amazon S3

## Введение
В этой лабораторной работе мы с вами создадим простой статичный веб-сайт и зададим простые настройки его конфигурации. Этот пример продемонстрирует,  как легко можно создать хостинг для веб-сайта, который будет содержать файлы: HTML, CSS, JavaScript, шрифты и изображения.

## Решение
Авторизуйтесь на сайте https://aws.amazon.com/free/.
> Код нашего веб-сайта находится [здесь](https://github.com/LakshinEdgar/dl).

### Создаем S3 Bucket 
1. Находим сервис S3 в главном меню и открываем его.
![](https://github.com/LakshinEdgar/dl/blob/main/images/1.png)
![](https://github.com/LakshinEdgar/dl/blob/main/images/2.png)
2. Кликаем на кнопку Create bucket.
![](https://github.com/LakshinEdgar/dl/blob/main/images/3.png)
3. Устанавливаем значения:

_Bucket name_: **mywebsitebuckey**<ID вашего аккаунта>  
_Region_: **EU (Stockholm) eu-north-1**

Значение Bucket name должно быть уникальное, поэтому можно сделать составным из произвольного названия и ID вашего аккаунта <ID вашего аккаунта>.  
Значение Region для данной лабораторной работы не имеет значения, поэтому можно оставить значение по умолчанию.

![](https://github.com/LakshinEdgar/dl/blob/main/images/5.png)
4. В настрйоках _Bucket settings for Block Public Access_ снимаем галочку _Block all public access_
Необходимо убедиться, что со всех 4-х ограничений разрешений под ним также сняты галочки.

5. Убеждаем, что стоит галочка в Turning off all public access might result in the bucketand its objects becoming public.
![](https://github.com/LakshinEdgar/dl/blob/main/images/6.png)

6. Остальные настройки оставляем по умолчанию.

7. Кликаем Create buck
![](https://github.com/LakshinEdgar/dl/blob/main/images/7.png)

8. Кликаем на созданный нами Bucket.
![](https://github.com/LakshinEdgar/dl/blob/main/images/8.png)

9. Кликаем на кнопку Upload.
![](https://github.com/LakshinEdgar/dl/blob/main/images/9.png)

10. Кликаем на кнопку Add file и загружаем 2 html файла из локального компьютера error.html и index.html.
Скачать их можно на локальный компьютер можно [отсюда](https://github.com/LakshinEdgar/dl)
![](https://github.com/LakshinEdgar/dl/blob/main/images/10.png)
![](https://github.com/LakshinEdgar/dl/blob/main/images/11.png)

11. Остальные настройки оставляем по умолчанию.
12. Кликаем на кнопку Upload.
![](https://github.com/LakshinEdgar/dl/blob/main/images/12.png)

13. Кликаем на кнопку Close.
![](https://github.com/LakshinEdgar/dl/blob/main/images/14.png)


### Включаем Static Website Hosting
1. Переходим на вкладку Properties
![](https://github.com/LakshinEdgar/dl/blob/main/images/16.png)

2. Проскоблим до самой нижней части страницы и находим блок Static website hosting.
![](https://github.com/LakshinEdgar/dl/blob/main/images/17.png)

3. Кликаем ан копку Edit

4. Устанавливаем следующие значения:
_Static website hosting_: **Enable**
_Hosting type_: **Host a static website**
_Index document_:**index.html**
_Error document_:**error.html**
![](https://github.com/LakshinEdgar/dl/blob/main/images/18.png)

5. Кликаем на кнопку Save changes
6. Скроллим до блока Static website hosting
section. Переходим по ссылке.
![](https://github.com/LakshinEdgar/dl/blob/main/images/19.png)

7. Должна открыться на новой вкладке браузера страница с 403 ошибкой (ошибка доступа).
![](https://github.com/LakshinEdgar/dl/blob/main/images/20.png)

### Настраиваем политику доступа к нашему Bucket
1. Вернитесь в сервис S3 и перейлите на вкладку Permissions
![](https://github.com/LakshinEdgar/dl/blob/main/images/21.png)

2. В блоке Bucket policy нажмите на кнопку Edit.
![](https://github.com/LakshinEdgar/dl/blob/main/images/22.png)

3. В блоке Policy вставляем кусок JSON-файла ниже. <BUCKET_ARN> необходимо заменить на ваш ARN. Он указан выше поля для ввода.
Убедитесь, что символы /* присутствуют в коде, который вы только что вставили, т.к. именно эти символы открывают доступ ко всем объектам в Bucket
```json
{
 "Version":"2012-10-17",
 "Statement":[{ 
     "Sid":"PublicReadGetObject", 
     "Effect":"Allow", 
     "Principal": "*", 
     "Action":["s3:GetObject"], 
     "Resource":["<BUCKET_ARN>/*"] 
     }] 
}
```
![](https://github.com/LakshinEdgar/dl/blob/main/images/23.png)

4. Кликните на кнопку Save changes.
5. Обновите страницу браузера, на которой была ошибка 403. После перезагрузки страницы должно все работать корректно
![](https://github.com/LakshinEdgar/dl/blob/main/images/24.png)
6. Попробуйте добавить / и любой символ после него к адресу нашей страницы и нажать кнопку Enter. В результате должна загрузиться наша страница error.html.
![](https://github.com/LakshinEdgar/dl/blob/main/images/25.png)
![](https://github.com/LakshinEdgar/dl/blob/main/images/26.png)

