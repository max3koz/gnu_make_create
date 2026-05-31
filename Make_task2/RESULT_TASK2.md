## Result of Task 2:
```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task2$ make -f Makefile2
rm -f *.o
gcc -c main.c -o main.o
cc    -c -o src1.o src1.c
cc    -c -o src2.o src2.c
cc    -c -o src3.o src3.c
gcc main.o src1.o src2.o src3.o -o app_task_2
```

```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task2$ ll
total 44
drwxrwxr-x 2 mtrykoz mtrykoz 4096 maj 31 22:33 ./
drwxrwxr-x 5 mtrykoz mtrykoz 4096 maj 30 22:01 ../
-rw-rw-r-- 1 mtrykoz mtrykoz    0 maj 31 22:12 clean
-rw-rw-r-- 1 mtrykoz mtrykoz  134 maj 31 21:31 main.c
-rw-r--r-- 1 mtrykoz mtrykoz  390 maj 31 22:23 Makefile2
-rw-rw-r-- 1 mtrykoz mtrykoz  290 maj 31 22:33 RESULT_TASK2.md
-rw-rw-r-- 1 mtrykoz mtrykoz   65 maj 31 20:28 src1.c
-rw-rw-r-- 1 mtrykoz mtrykoz   40 maj 31 21:30 src1mk.mk
-rw-rw-r-- 1 mtrykoz mtrykoz   65 maj 31 20:28 src2.c
-rw-rw-r-- 1 mtrykoz mtrykoz   40 maj 31 21:30 src2mk.mk
-rw-rw-r-- 1 mtrykoz mtrykoz   65 maj 31 21:05 src3.c
-rw-rw-r-- 1 mtrykoz mtrykoz   40 maj 31 21:30 src3mk.mk
```