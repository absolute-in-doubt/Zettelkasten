
14-02-2026 17:29

Status:

Tags: [[PostgreSQL DB]] [[Базы данных]]

---
# Карта свободного пространства (FSM)


Содержит информацию о всех свободных местах в файлах. 


![[Pasted image 20260214173013.png]]

Её обновляет AUTOVACUUM:
	*After compacting a page and calculating the newly consolidated contiguous (лежащее радом очищенное свободное место) free space, autovacuum records that byte count in the table's Free Space Map. Future `INSERT` or `UPDATE` operations check the FSM to find existing pages with enough room before allocating new pages at the end of the file.*



### Карта видимости (VM)

Индекс не знает изначально, видна ли запись, эта инфа лежит в Heap вместе с данными (`txmin`, `txmax`).

![[Pasted image 20260214173200.png]]


Каждая ячейка - страница. Зеленая ячейка - значит на странице ВСЕ данные актуальны - данные видны абсолютно всем транзакциям.

Биты значений (red, green) устанавливаются лениво - при [[Очистка { AUTOVACUUM } + очистка индексов - PostgreSQL|VACUUM]] - VACUUM пропылесосил -> поставил зелёный свет. Обновляются при INSERT, UPDATE, DELETE. Может отставать от реальности, но никогда не врёт.


----
#### [[Карта свободного пространства - PostgreSQL - Flashcards|Link to flashcards]]



---
### References:

