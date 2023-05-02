## Bookmarklet (favelet, favlet) для Google Chrome

Чтобы создать букмарклет, создайте новую закладку и вставьте *Имя* в поле *Имя* и *URL* в поле назначения *URL*.

### Наверх страницы

Имя: `▲`

URL:

```javascript
javascript:window.scrollTo(0,0);
```

### Вниз страницы

Имя: `▼`

URL:

```javascript
javascript:dh=document.documentElement.scrollHeight;ch=document.documentElement.clientHeight;if(dh>ch){moveme=dh-ch;window.scrollTo(0,moveme);}
```

### Google перевод (на русский)

Имя: `2Ru`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=location.href/*prompt("Sie haben nichts ausgewählt. Geben Sie bitte einen Suchbegriff ein:","")*/;if(qq!=null)(qq.substr(0,4)=="http"?window.open("https://translate.google.de/translate?sl=auto&tl=ru&js=y&prev=_t&hl=ru&ie=UTF-8&u="+encodeURIComponent(qq),""):window.open("https://translate.google.de/?sl=auto&tl=ru&op=translate&hl=ru&text="+encodeURIComponent(qq),""));void 0;
```

Как использовать:



### Deepl перевод (на русский)

Имя: `dRu`

URL:

```javascript
javascript:qq=""+(window.getSelection?window.getSelection():document.getSelection?document.getSelection():document.selection.createRange().text);if(!qq)qq=prompt("Sie haben nichts ausgewählt. Geben Sie bitte einen Suchbegriff ein:","");window.open("https://www.deepl.com/translator#a/ru/"+encodeURIComponent(qq),"");void 0;
```

### Send to Whatsapp

Имя: `Send to Whatsapp`

URL:

```javascript
javascript:qq=prompt("Geben Sie Handynummer in Internationalen Format ohne + Symbol. Zum Beispiel 4917612345678:","");if(qq!=null)(window.open(encodeURI("https://web.whatsapp.com/send?phone="+qq),""));void 0;
```

