# Bookmarklets

> Bookmarklets — небольшие JavaScript-программы в виде закладок браузера.
> Совместимы с Chrome, Firefox, Edge и другими браузерами.

**Как создать:** добавьте новую закладку, вставьте текст из поля **Name** в название, а текст из поля **URL** — в адрес закладки.
<!-- Или просто перетащите ссылку не панель закладок -->

## Навигация

### На верх страницы

Имя: `▲`

URL:

```javascript
javascript:window.scrollTo(0,0);
```

### В низ страницы

Имя: `▼`

URL:

```javascript
javascript:dh=document.documentElement.scrollHeight;ch=document.documentElement.clientHeight;if(dh>ch){moveme=dh-ch;window.scrollTo(0,moveme);}
```

## Перевод

### Google перевод (на русский)

Имя: `2Ru`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=location.href/*prompt("Вы ничего не выбрали. Введите текст для перевода и нажмите OK:","")*/;if(qq!=null)(qq.substr(0,4)=="http"?window.open("https://translate.google.de/translate?sl=auto&tl=ru&js=y&prev=_t&hl=ru&ie=UTF-8&u="+encodeURIComponent(qq),""):window.open("https://translate.google.de/?sl=auto&tl=ru&op=translate&hl=ru&text="+encodeURIComponent(qq),""));void(0);
```

```
javascript:var t=((window.getSelection&&window.getSelection())||(document.getSelection&&document.getSelection())||(document.selection&&document.selection.createRange&&document.selection.createRange().text));var e=(document.charset||document.characterSet);if(t!=''){location.href='http://translate.google.com/?text=%27+t+%27&hl=de&langpair=auto%7Cde&tbb=1&ie=%27+e;%7Delse%7Blocation.href%3D%27http://translate.google.com/translate?u%3D%27+encodeURIComponent(location.href)+%27&hl=de&langpair=auto%7Cde&tbb=1&ie=%27+e;%7D;&_x_tr_sl=auto&_x_tr_tl=de&_x_tr_hl=de
```

Как использовать (Два варианта):

1. Выделить текст для перевода и нажать на Bookmarklet, откроется новая вкладка с переводом выделенного текста.
2. Нажать на Bookmarklet, откроется новая вкладка с переводом страницы.

### Deepl перевод (на русский)

Имя: `dRu`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Вы ничего не выбрали. Введите текст для перевода и нажмите OK:","");window.open("https://www.deepl.com/translator#a/ru/"+encodeURIComponent(qq),"");void(0);
```

Как использовать (Два варианта):

1. Выделить текст для перевода и нажать на Bookmarklet, откроется новая вкладка с переводом выделенного текста.
2. Нажать на Bookmarklet, откроется диалог с приглашением к вводу текста для перевода.

    2.1. При нажатии на кнопку *OK* откроется новая вкладка с переводом введённого текста.

    2.2. При нажатии на кнопку *Отмена* откроется новая вкладка Deepl.

## Поиск

### Поиск на Yandex

Имя: `Y`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Вы ничего не выбрали. Пожалуйста введите текст для поиска:","");window.open("https://yandex.ru/search/?lr=178&text="+encodeURIComponent(qq),"");void(0);
```
Как использовать (Два варианта):

1. Выделить текст для поиска и нажать на Bookmarklet, откроется новая вкладка с поиском выделенного текста.
2. Нажать на Bookmarklet, откроется диалог с приглашением к вводу текста для поиска.

    2.1. При нажатии на кнопку *OK* откроется новая вкладка с поиском введённого текста.

    2.2. При нажатии на кнопку *Отмена* откроется новая вкладка Yandex.


### Поиск на Aliexpress

Имя: `Ali`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Вы ничего не выбрали. Пожалуйста введите текст для поиска:","");window.open("https://www.aliexpress.com/af/"+encodeURIComponent(qq)+".html","");void(0);
```
Как использовать (Два варианта):

1. Выделить текст для поиска и нажать на Bookmarklet, откроется новая вкладка с поиском выделенного текста.
2. Нажать на Bookmarklet, откроется диалог с приглашением к вводу текста для поиска.

    2.1. При нажатии на кнопку *OK* откроется новая вкладка с поиском введённого текста.

    2.2. При нажатии на кнопку *Отмена* откроется новая вкладка Aliexpress.

### Поиск на Idealo.de

Имя: `Idealo`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Вы ничего не выбрали. Пожалуйста введите текст для поиска:","");window.open("https://www.idealo.de/preisvergleich/MainSearchProductCategory.html?q="+encodeURIComponent(qq),"");void(0);
```
Как использовать (Два варианта):

1. Выделить текст для поиска и нажать на Bookmarklet, откроется новая вкладка с поиском выделенного текста.
2. Нажать на Bookmarklet, откроется диалог с приглашением к вводу текста для поиска.

    2.1. При нажатии на кнопку *OK* откроется новая вкладка с поиском введённого текста.

    2.2. При нажатии на кнопку *Отмена* откроется новая вкладка Idealo.

### Поиск на Amazon.de

Имя: `Amazon`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Вы ничего не выбрали. Пожалуйста введите текст для поиска:","");window.open("https://www.amazon.de/s?field-keywords="+encodeURIComponent(qq),"");void(0);
```
Как использовать (Два варианта):

1. Выделить текст для поиска и нажать на Bookmarklet, откроется новая вкладка с поиском выделенного текста.
2. Нажать на Bookmarklet, откроется диалог с приглашением к вводу текста для поиска.

    2.1. При нажатии на кнопку *OK* откроется новая вкладка с поиском введённого текста.

    2.2. При нажатии на кнопку *Отмена* откроется новая вкладка Amazon.

### Поиск на Youtube

Имя: `You`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Вы ничего не выбрали. Пожалуйста введите текст для поиска:","");window.open("https://www.youtube.com/results?search_query="+encodeURIComponent(qq),"");void(0);
```
Как использовать (Два варианта):

1. Выделить текст для поиска и нажать на Bookmarklet, откроется новая вкладка с поиском выделенного текста.
2. Нажать на Bookmarklet, откроется диалог с приглашением к вводу текста для поиска.

    2.1. При нажатии на кнопку *OK* откроется новая вкладка с поиском введённого текста.

    2.2. При нажатии на кнопку *Отмена* откроется новая вкладка Yandex.

## Messaging

### Отправить на Telegram

Имя: `2Telegram`

URL:

```javascript
[javascript:q = prompt("Geben Sie Handynummer in Internationalen Format ohne + Symbol. Zum Beispiel 4917612345678:", "49"); if (q!=null) ( window.open(encodeURI("https://web.whatsapp.com/send?phone=" + q), "")); void 0;](javascript:q = prompt("Geben Sie Handynummer in Internationalen Format mit + Symbol. Zum Beispiel +4917612345678:", "+49"); if (q!=null) ( window.open(encodeURI("https://t.me/" + q), "")); void 0;)
```

### Отправить на Whatsapp

Имя: `2Whatsapp`

URL:

```javascript
javascript:q = prompt("Geben Sie Handynummer in Internationalen Format ohne + Symbol. Zum Beispiel 4917612345678:", "49"); if (q!=null) ( window.open(encodeURI("https://web.whatsapp.com/send?phone=" + q), "")); void 0;
```

## Media

### Скачивание 

Имя: `SaveFrom`

URL:

```javascript
javascript:window.open(encodeURI(window.location.toString().replace('yout','ssyout')));void(0);
```

javascript:(function(){var s=document.createElement('script');s.src='https://savefrom.net/js/script.php?rnd%27+(new Date()).getTime()+Math.random();document.body.appendChild(s);})()

