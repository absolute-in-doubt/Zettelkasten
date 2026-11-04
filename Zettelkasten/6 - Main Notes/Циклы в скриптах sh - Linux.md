
19-10-2026 15:36

Status:

Tags: [[Linux]] [[Java+]]

---
# Циклы в скриптах sh - Linux


#### For

```bash
#!bin/bash
echo Starting ...

for i in {1..20}
 do
  echo i is now $i
  sleep 1
done
```


##### While

```bash
#!/bin/bash
i=100
while [ $i -ge 0 ];
do 
 echo counting down, form 100 to 0, now at $i;
let i--;
done
```


##### If - then - else

```bash
#!/bin/bash
if [ -f isit.txt ]
then echo "file isit.txt exists!"
else
 echo "file isit.txt not found!"
fi
```


```bash
!/bin/bash 
count=42 
if [ $count -eq 42 ] 
then 
 echo "42 is correct." 
elif [ $count -gt 42 ] 
then 
 echo "Too much." 
else 
 echo "Not enough"
fi
```

----
#### [[Циклы в скриптах sh - Linux - Flashcards|Link to flashcards]]



---
### References:

