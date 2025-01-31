# Цели

### Главное

Объявляются как:

```Makefile
target_name: [requirements1 requirements2 ...]
    [build commands1]
    [build commands2]
    [...]
```

Их можно запустить на выполнение как `make target_name`.

`target_name` может быть:

* Именем файла. В таком случае при получении целью управления будет проверяться наличие файла и если он отсутствует, то выполняться команды сборки этого файла. Блок `requirements1 requirements2 ...` в таком случае обязателен. Это основной вариант использования. Собственно, make и нужен затем, чтобы не пересобирать вообще все файлы, а только те, что требуют пересборки, иначе можно было бы обойтись просто bash-скриптом.
* Фейковой целью, не собирающей файл. Для этого нужно указать имя этой команды в .PHONY (см. ниже). Блок `requirements1 requirements2 ...` у таких целей может отсутствовать.
* `clean` также не требует блока `requirements1 requirements2 ...`.
* `all`, эта цель получает управление при запуске `make` без параметров.
* Выражением (значением переменной в частности), которое будем вычислено, подставлено и сведено к одному из вариантов выше.

Элемент requirements может быть:
* Физическим файлом, для которого цель описана. В таком случае каждой из таких целей будет последовательно передано управление перед сборкой данной цели и они также будут пересобраны, если их файлы отсутствуют.
* Физическим файлом, для которого цель отсутствует. `cuda_lib.cu` ниже, например. В таком случае проверяется его наличие.
* Командой языка, например присваиванием переменной. `build commands` в таком случае необязательны.
* Выражением (значением переменной в частности), которое будем вычислено, подставлено и сведено к одному из вариантов выше.

Простейший пример с [habr](https://habr.com/ru/articles/155201/):

```Makefile
# Эта цель будет выполнена при `make` (без параметров). Она просто передаёт управление на hello.
all: hello

# Сборка hello. Требует main.o factorial.o hello.o и собирает из них hello командой ниже.
hello: main.o factorial.o hello.o
	g++ main.o factorial.o hello.o -o hello

# Сборка main.o. Требует main.cpp и собирает из него main.o командой ниже.
main.o: main.cpp
	g++ -c main.cpp

# И так далее.
factorial.o: factorial.cpp
	g++ -c factorial.cpp

hello.o: hello.cpp
	g++ -c hello.cpp

# Не собирает цели clean, это фейковая цель для очистки.
clean:
	rm -rf *.o hello
```

### Множественное объявление цели

Можно `target_name` упоминать много раз, что полезно для команд:

```Makefile
target_name: requirements1
target_name: requirements2
...
```

Например:

```Makefile
all: COMPILER_FLAGS += $(COMPILER_FLAGS_RELEASE)
all: cuda_test

debug: COMPILER_FLAGS += $(COMPILER_FLAGS_DEBUG)
debug: cuda_test

cuda_test: cuda_lib.cu
	$(COMPILER) $(COMPILER_FLAGS) -o $(OUTPUT_FILE) $(SOURCES)
```

### .PHONY для фейковых команд

Если команда не генерит файла, то чтобы не указывать `requirements` можно указать эту цель в `.PHONY`:

```Makefile
.PHONY: target_name1 target_name2 ...
```

Эта команда должна идти до остальных целей.

### Переменные

```Makefile
# Присвоить значение:
COMPILER_FLAGS_RELEASE=-something            # Значение
COMPILER_FLAGS_DEBUG=--debug --device-debug  # Список
COMPILER_FLAGS=                              # Пустая
...
# Подставить значение:
$(COMPILER) $(COMPILER_FLAGS) -o $(OUTPUT_FILE) $(SOURCES)
```

### Списки

```Makefile
# Добавить элементы одного списка в другой:
COMPILER_FLAGS += $(COMPILER_FLAGS_RELEASE)

# Получить новый список с заменой .cu на .o для всех элементов:
# (получим "test1.o test2.o" из "test1.cu test2.cu")
# (получим "test1.cpp test2.cpp" из "test1.cpp test2.cpp", т.е. если паттерн не совпал, то это будет просто копия исходного списка)
OBJECTS=$(SOURCES:.cu=.o)
```