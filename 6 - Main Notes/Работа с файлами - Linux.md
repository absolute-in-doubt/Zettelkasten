
19-10-2026 14:14

Status:

Tags: [[Linux]] [[Java+]]

---
# Работа с файлами - Linux

- `file` –определяет тип файла; 
- `less` –выводит содержимое файла.

- `mv` – перемещает/переименовывает файлы и каталоги; mkdir – создает каталоги; 
- `rm` – удаляет файлы и каталоги; 
- `ln` – создает жесткие и символические ссылки.


---
#### Создание файла

```bash
touch file_name.txt
```


#### Перенос файла

```bash
mv home/initial/path/file1.txt home/new/path/new_name.txt
```


#### Копирование файла

```bash
cp home/path/file1.txt home/new/path/copy_name.txt
```



#### Удаление файла

```bash
rm home/path/file1.txt
```


---
## Работа с содержимым файла


#### Добавление информации в файл

Запись одной строки:

```bash
echo "Hi, once again" >> file1.txt # Конкатенация в конец

echo "Hi, overriding" > file1.txt # Перезапишет содержимое file1.txt
```

Запись многострочной строки:

```bash
cat > file1.txt
Hello, huys
What do you want?
# В конце ввода следует нажать комбинацию ctrl-d
```


#### Вывод содержимого файла в терминал

Без возможности редактирования:

```bash
cat file1.txt
```


#### Очистка содержимого

```bash
> file1.txt
```




----
#### [[Работа с файлами - Linux - Flashcards|Link to flashcards]]



---
### References:

