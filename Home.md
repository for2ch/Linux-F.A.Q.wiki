# F.A.Q.

# ГОВНО, ВИКИ ОТКРЫТАЯ, ЗАПИХНИ СВОИ ПУШ РЕКВЕСТЫ СЕБЕ В АНУС, УВАЖАЕМЫЙ (Google Android: Firefox based)

#### Какой дистрибутив Linux самый лучший?

Лучшего нет. Начни с [Linux Mint](http://mintlinux.ru/), [Manjaro](https://manjaro.ru/) или [Calculate](http://www.calculate-linux.org/ru).  Когда освоишь их, можешь попробовать [Gentoo](https://gentoo.org/), [ArchLinux](https://www.archlinux.org), [NixOS](https://nixos.org/), [Slackware](http://www.slackware.com/) или [Void Linux](http://www.voidlinux.eu/) ([Пояснение](https://github.com/for2ch/Linux-F.A.Q/wiki/%D0%9A%D0%B0%D0%BA%D0%BE%D0%B9-%D0%B4%D0%B8%D1%81%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%82%D0%B8%D0%B2-%D0%B2%D1%8B%D0%B1%D1%80%D0%B0%D1%82%D1%8C)).

#### Какой дистрибутив самый быстрый?

Все примерно одинаковы. Можешь попробовать заменить DE или WM ([пояснение](https://github.com/for2ch/Linux-F.A.Q/wiki/DE-%D0%B8-WM)). Если этого недостаточно, то попробуй собрать/скомпилировать программы под свою систему и с дополнительными оптимизациями. Проще всего это делается в дистрибутиве [Gentoo](https://www.gentoo.org/) ([ман](https://github.com/for2ch/Linux-F.A.Q/wiki/Install-Gentoo)), но при желании, возможно в любом.

Для относительно слабых/старых ПК может подойти [Puppy Linux](http://puppylinux.org/main/Overview%20and%20Getting%20Started.htm) или [Void Linux](http://www.voidlinux.eu/).

#### Какой дистрибутив из часто рекомендуемых лучше НЕ ставить новичку (без веских причин)

OpenSUSE: требует значительно больше усилий, чтобы воспроизводить видео, баги интерфейса, потенциальные проблемы при обновлении.

Debian: самый забагованый установщик, потенциальные проблемы с железом, если специально не скачать nonfree образ, очень старые версии програм.

#### Что делать, если всё зависло?

Нажми `Alt+PrtScr+k`. Графическая оболочка перезапустится ([пояснение](https://github.com/for2ch/Linux-F.A.Q/wiki/%D0%95%D1%81%D0%BB%D0%B8-%D0%B2%D1%81%D1%91-%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%BB%D0%BE)).

#### Как писать по-русски?

Выполни`setxkbmap -model pc105 -layout us,ru -option grp:alt_shift_toggle,grp_led`, где `alt_shift` — клавиши переключения. 

Если не найдёшь в настройках DE, то добавь в автозагрузку.

##### В deb-based оно прописывается в ```/etc/default/keyboard```
```
XKBMODEL="pc105"
XKBLAYOUT="us,ru"
XKBVARIANT=""
XKBOPTIONS="grp:alt_shift_toggle"
```

##### В остальных создается файл ```/etc/X11/xorg.conf.d/50-keyboard.conf``` или правится готовый ```xx-evdev.conf```/```xx-libinput.conf```

```
Section "InputClass"
    Identifier "keyboard defaults"
    MatchIsKeyboard "on"
    Option "XkbModel" "pc105"
    Option "XkbLayout" "us,ru"
    Option "XkbVariant" ""
    Option "XKbOptions" "grp:alt_shift_toggle"
EndSection
```

Если у вас есть какие-то части этого конфига, то только допишите начинающееся на **Option**!

#### Могу ли я поставить Linux на EFI?

Да. Рекомендуемые дистрибутивы могут сделать это автоматически.
Но лучше воспользоваться efibootmgr и сделать efi-stub, таким образом можно будет грузить ядро прямо из uefi без сторонних загрузчиков.
https://wiki.archlinux.org/index.php/EFISTUB


Если хочешь сам, то ознакомься вот с этой [инструкцией](https://github.com/for2ch/Linux-F.A.Q/wiki/%D0%9A%D0%B0%D0%BA-%D1%81%D1%82%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BD%D0%B0-EFI).

#### Как разбить диск.

1. Автоматически;

2. Вручную. Например, так ([пояснение](https://github.com/for2ch/Linux-F.A.Q/wiki/%D0%9A%D0%B0%D0%BA-%D1%80%D0%B0%D0%B7%D0%B1%D0%B8%D1%82%D1%8C-%D0%B4%D0%B8%D1%81%D0%BA)):

| Раздел        | Размер        | ФС          |
| ------------- | ------------- | ----------- |
| `/boot/efi`  | 256Mb  | FAT32
| `/`  | 64Gb  | ext4
| `/home/`  | Оставшееся место  | ext4

#### Нужен ли swap (файл подкачки)?

Да, 4Гб ([пояснение](https://github.com/for2ch/Linux-F.A.Q/wiki/%D0%9D%D1%83%D0%B6%D0%B5%D0%BD-%D0%BB%D0%B8-swap)).
Если RAM 8Gb и больше, то ненужно. Если оконный менеджер легкий, то и 4Gb должно хватить.
Однако своп нужен для гибернации (suspend to disk), если вместо гибернации используете обычный suspend to RAM то swap не нужен.

#### Мало оперативной памяти?

Можешь использовать [zram или uksm](https://github.com/for2ch/Linux-F.A.Q/wiki/%D0%9C%D0%B0%D0%BB%D0%BE-%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D0%B9-%D0%BF%D0%B0%D0%BC%D1%8F%D1%82%D0%B8%3F).

#### Нужна программа.

Если кратко, то:

* Музыка:
  * `moc`, `cmus` для любителей терминала
  * `deadbeef` для любителей потыкать мышкой
* Фильмы, аниме:
  * `mpv` для любителей минимализма и клавиатуры
  * `smplayer` для любителей мыши

[Обширный список программ с описаниями на русском языке.](https://wiki.archlinux.org/index.php/List_of_applications_(%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9))

[Список альтернатив всяческому софту.](https://alternativeto.net/)

#### Нужна именно та программа.

Если не готов пользоваться аналогами, то попробуй запустить программу в [wine](https://ru.wikipedia.org/wiki/Wine), [proton](https://en.wikipedia.org/wiki/Proton_(software)) или [виртуальной машине](https://ru.wikipedia.org/wiki/Виртуальная_машина).

#### Нет звука, что делать?

1. Скорее всего у тебя [pulseaudio](https://ru.wikipedia.org/wiki/PulseAudio), тогда стоит открыть `pavucontrol` и посмотреть, какое устройство выводит звук;

2. Если `pavucontrol` отсутствует, вероятно, у тебя [alsa](https://ru.wikipedia.org/wiki/ALSA), выполни `alsamixer` и убедись, что выбрано правильное устройство, а так же нажми “m”, если видишь под графами “MM”.

![alsamixer](https://raw.githubusercontent.com/for2ch/Linux-F.A.Q/master/resources/pictures/alsamixer.png "alsamixer")

#### Здесь нет ответа.

Посмотрите другие странички этой вики. Или возможно пришло самое время спросить в треде!