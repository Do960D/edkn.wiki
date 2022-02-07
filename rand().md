srand(time(NULL));
____________________________
#include < cstdlib > 
const size_t SIZE = 10;
int arr[SIZE] = {1,0,2,3,0,5,6,0,8,0};
size_t i, num = 0;
srand(time(0)); 
i = rand () % SIZE // масштабируем рандом в предел Arr
do{i = rand() % SIZE}
while (arr[i] != 0);
cout << "ZERO FOUND!  " << i << num << " Tries"; 
____________________________
Значение максимального значения рандома хранится в RAND_MAX 
Чтобы узнать cout << RAND_MAX;
___________________________
Задаём деиапозон для рандомных чисел:
min + (rand() % ((max - min) + 1))