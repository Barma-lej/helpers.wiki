# Перемещение Wiederherstellungspartition и настройка WinRE в Windows 11

> **Важно:** Перед началом лучще отключить Bitlocker $\rightarrow$ [[Bitlocker:-Disable|Windows-Bitlocker:-Disable]]

Перенос раздела восстановления (**Recovery / Wiederherstellungspartition**) в самый конец GPT-диска, сохранению файла образа среды восстановления (`winre.wim`) и контролю шифрования BitLocker.

> **Важно:** все утилиты запускаются в командной строке или PowerShell **от имени администратора**. Перед любыми операциями с разметкой диска убедитесь, что у вас сохранён 48-значный ключ восстановления BitLocker и сделана резервная копия важных данных.

***

## 1. Проверка шифрования BitLocker

Перед изменением структуры томов обязательно проверьте статус шифрования:

```cmd
manage-bde -status
```

* **Зачем:** встроенный инструмент показывает состояние шифрования для каждого найденного тома.
* **На что обратить внимание:** 
  * Если для раздела указано `Protection Status: Protection On` или `Verschlüsselung wird durchgeführt`, том защищён или прямо сейчас шифруется. 
  * Windows 11 на некоторых OEM-устройствах (Acer, Dell, HP) может автоматически начинать шифрование «Device Encryption» на любых вновь создаваемых NTFS-разделах.
  * Если вам потребуется временно приостановить проверку защиты перед манипуляциями с загрузчиком: `manage-bde -protectors -disable C:`.

***

## 2. Монтирование старого раздела восстановления

Чтобы достать рабочий образ среды восстановления, назначьте скрытому разделу временную букву:

```cmd
diskpart
list disk
select disk 0
list partition
select partition N
assign letter=R
exit
```

* `list disk` / `select disk 0` — вывод списка накопителей и выбор целевого накопителя с Windows.
* `list partition` — вывод всех существующих разделов. Найдите строку с типом *Wiederherstellung* (или *Recovery*) и запомните её номер вместо `N`.
* `select partition N` — выбор исходного раздела восстановления.
* `assign letter=R` — монтирование выбранного тома под буквой `R:`.
* `exit` — корректный выход из утилиты DiskPart.

***

## 3. Поиск скрытого образа `winre.wim`

Файл среды восстановления имеет системные и скрытые атрибуты (`Hidden`, `System`), поэтому стандартные команды могут его не видеть.

### Вариант 1 (поиск по имени):
```powershell
Get-ChildItem R:\ -Force -Recurse -File -ErrorAction SilentlyContinue | Where-Object Name -ieq "winre.wim"
```

### Вариант 2 (с экранированием путей LiteralPath):
```powershell
Get-ChildItem -LiteralPath 'R:\' -Force -Recurse -File -ErrorAction SilentlyContinue | Where-Object { $_.Name -ieq 'winre.wim' }
```

* `-Force` — обязательный параметр для PowerShell, заставляющий выводить скрытые и системные файлы.
* `-Recurse` — рекурсивный обход всех вложенных папок.
* `-ErrorAction SilentlyContinue` — подавление ошибок доступа к защищённым служебным каталогам (например, `System Volume Information`).
* **Результат:** обычно файл обнаруживается по пути `R:\Recovery\WindowsRE\winre.wim` (размер около 500–850 МБ).

***

## 4. Резервное копирование и снятие атрибутов

Скопируйте найденный образ на системный диск перед удалением старого раздела:

```cmd
cmd
mkdir C:\Temp
robocopy "R:\Recovery\WindowsRE" "C:\Windows\System32\Recovery" winre.wim /B /R:0 /W:0 /COPY:DAT /DCOPY:T
attrib -h -s "C:\Windows\System32\Recovery\winre.wim"
powershell
```

* `mkdir C:\Temp` — создание временного каталога (при необходимости резервного дублирования на USB-накопитель).
* `robocopy ... winre.wim` — надёжное копирование файла образа в системную директорию восстановления:
  * `/B` — использование режима резервного копирования (*Backup Mode*), позволяющего игнорировать ограничения списков ACL.
  * `/R:0 /W:0` — отключение повторных попыток при зависании чтения.
  * `/COPY:DAT /DCOPY:T` — копирование данных, атрибутов и временных меток.
* `attrib -h -s ...` — снятие атрибутов «Скрытый» и «Системный», чтобы файл не блокировался службами и корректно распознавался утилитой `reagentc`.

***

## 5. Деактивация WinRE

Перед переразметкой отключите текущую регистрацию среды восстановления в системе:

```powershell
reagentc /disable
```

* **Зачем:** выгружает текущую конфигурацию из BCD и переводит службу Windows RE в неактивное состояние, исключая сбои при удалении активного тома.

***

## 6. Пересоздание раздела в конце диска

Удалите старый раздел, расширьте основной системный том `C:` и отрежьте необходимое пространство в самом конце накопителя:

```cmd
diskpart
list disk
select disk 0
list partition
select partition 4
delete partition override

select volume C
extend
shrink desired=1536

create partition primary
format quick fs=ntfs label="Recovery"
set id=de94bba4-06d1-4d40-a16a-bfd50179d6ac
gpt attributes=0x8000000000000001
exit
```

* `select partition 4` / `delete partition override` — выбор и принудительное удаление старого раздела восстановления (параметр `override` игнорирует блокировки по типу раздела).
* `select volume C` / `extend` — объединение неразмеченной области, оставшейся после удаления, с системным разделом `C:`.
* `shrink desired=1536` — сжатие тома `C:` на **1536 МБ** с правого края, освобождая место в самом конце диска под новый раздел восстановления.
* `create partition primary` — создание нового первичного раздела в полученном хвосте диска.
* `format quick fs=ntfs label="Recovery"` — быстрое форматирование в NTFS с понятной меткой.
* `set id=de94bba4-06d1-4d40-a16a-bfd50179d6ac` — установка стандартного GUID типа раздела Windows Recovery для разметки GPT.
* `gpt attributes=0x8000000000000001` — установка битовых GPT-флагов:
  * `0x8000000000000000` — запрет автоматического назначения буквы диска проводником.
  * `0x0000000000000001` — пометка раздела как обязательного системного (защита от случайного удаления пользователем).

> **Совет по заполнению файлами:** если после создания раздела служба не найдёт скопированный на шаге 4 образ автоматически, назначьте новому разделу букву (`assign letter=S`), скопируйте файл в `S:\Recovery\WindowsRE\winre.wim`, выполните `reagentc /setreimage /path S:\Recovery\WindowsRE /target C:\Windows`, после чего удалите букву (`remove letter=S`).

***

## 7. Активация и проверка состояния

Включите среду восстановления и убедитесь в её работоспособности:

```powershell
reagentc /enable
reagentc /info
```

* `reagentc /enable` — повторно регистрирует образ `winre.wim` и прописывает его загрузочный путь в хранилище BCD.
* `reagentc /info` — выводит текущее состояние конфигурации.

### Ожидаемый вывод:
```text
Windows Recovery Environment (Windows RE) and system reset configuration
Information:

    Windows RE status:         Enabled
    Windows RE location:       \\?\GLOBALROOT\device\harddisk0\partition4\Recovery\WindowsRE
    Boot Configuration Data (BCD) identifier: ...
```

Если статус равен **Enabled**, а путь указывает на новый конечный раздел (например, `harddisk0\partition4`), перенос завершён успешно.