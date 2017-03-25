Здесь я собрал полезные для меня, и может для других людей алиасы ```bash```.

# Компиляция

```gfast="g++ -Ofast -mtune=sandybridge -march=sandybridge -Wall" ```

```gcont="g++ -O2 -fno-stack-limit -x c++ -std=c++11 "``` - настройка компилятора C++11 в Яндекс.Контест

# Утилита _time_

Оказывается, нельзя просто так дописать флаги к ```time``` в консоли (например, -f СТРОКА_ФОРМАТА_ВЫВОДА). На эту тему, напр. см. [link_to_problem](https://superuser.com/questions/112353/how-can-i-give-arguments-to-time-command-ubuntu). Решение:

```time="/usr/bin/time"```

Чтобы не вводить полюбившийся формат для вывода статистики, можно прописать алиас и для этого:

```timef="/usr/bin/time -f \"\n===Stats:=== \nTotal %E \nUser %U c \nSys %S c\nUse max: %M kb \nReads %I \nWrites %O\" "```