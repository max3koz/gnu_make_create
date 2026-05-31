## Result of the make for 3 subtasks: 
### Task1.1:
```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task1$ make -f Makefile1
gcc main.c src1.c src2.c -o app_task_11
```
### Task1.2:
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task1$ make -f Makefile2
```
gcc -c main.c -o main.o
gcc -c src1.c -o src1.o
gcc -c src2.c -o src2.o
gcc main.o src1.o src2.o -o app_task_12
```
### Task1.3:
```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task1$ make -f Makefile3
gcc -c main.c -o main.o
gcc -c src1.c -o src1.o
gcc -c src2.c -o src2.o
gcc main.o src1.o src2.o -o app_task_13
```
## Results of applications running:
### Task1.1:
```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task1$ ./app_task_11
Main
Function 1
Function 2
```
### Task1.2:
```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task1$ ./app_task_12
Main
Function 1
Function 2
```
### Task1.3:
```
mtrykoz@mtrykoz-VirtualBox:~/Projects/PLVision_course/gnu_make_homework/Make_task1$ ./app_task_13
Main
Function 1
Function 2
```