### 동적 메모리 할당   

컴퓨터 프로그래밍에서 실행 중(런타임)에 사용할 메모리 공간을 할당하는 것을 의미한다.  
동적 할당하면 사용자가 해제하기 전까지는 메모리 공간이 계속 유지된다.   
(동적 할당은 프로세스의 **힙**영역에서 할당하므로 프로세스가 종료되면 운영체제에 메모리 리소스가 반납되므로 해제된다)

<프로세스 메모리 구조> - 참고    
![image](https://github.com/user-attachments/assets/68109687-9914-445c-a2f3-d8a0e3aac999)  

스택 영역은 높은 주소에서 낮은 주소로 할당이 되고  
힙 영역은 낮은 주소에서 높은 주소로 할당이 된다.  

그래서 재귀함수를 통해 함수를 계속 호출하게 되면 힙 영역을 침범해 스택오버플로우가 발생하게 된다.  
그 반대의 경우는 힙오버플로우가 발생한다.  

<br>

### 🧐 동적 메모리 할당이 필요한 이유는?  

필요할때 메모리 공간을 확보하고, 다 사용했다면 `free` 시켜서 메모리 공간을 해제함으로써  
한정된 메모리 공간을 효율적으로 사용할 수 있게 된다.  

---

### 동적 할당 방법  

`malloc`, `calloc`, `realloc`, `free`가 있다.   

|함수|기능|
|:---:|:---:|
|void* malloc(size_t size);|size 바이트의 메모리를 힙에서 할당하여 반환|
|void* calloc(size_t num, size_t size);|(num * size) 바이트의 메모리를 힙에서 할당하고 포인터값을 반환|
|void* realloc(void* ptr, size_t size);|ptr이 가리키는 메모리를 size 바이트만큼 힙에서 재할당하여 반환|
|void free(void* ptr);|ptr이 가리키는 메모리를 해제|

<br>

#### `malloc` 함수    

```c
rbtree *t = (rbtree *)malloc(sizeof(rbtree));
```

input으로 할당받을 메모리의 총 크기(바이트)를 받는다.  
매개변수로입력한 크기만큼을 그대로 할당한다.  

- `#include <stdlib.h>` 파일 포함이 필요
- *t는 포인터 자료형이다 (동적 할당된 힙 영역의 주소를 저장함)
- 사용 종료 후에 `free` 함수로 해제를 해주어야함  

#### `calloc` 함수  

```c
rbtree *p = (rbtree *)calloc(1, sizeof(rbtree));
```

input으로 칸 수, 각 칸의 크기를 따로 받는다.    
마찬가지로 사용 해제 시에 `free`를 반드시 선언해주어야한다.

<br>

#### malloc vs calloc의 차이점

- malloc vs calloc의 차이점 : int형이 5칸인 경우 -> malloc(20) vs calloc(5, 4))  
 malloc은 메모리 공간만 할당하고 내용은 초기화되지 않는다.  
 calloc은 메모리를 0으로 초기화하면서 동적할당한다는 점이 차이점이다.

```c
int *arr1 = malloc(5 * sizeof(int));
int *arr2 = calloc(5, sizeof(int));
```

- arr1은 메모리만 확보하고 값은 쓰레기 값이 들어있다
- arr2는 메모리를 확보하면서도 그 안의 값을 전부 0으로 채운다 (초기화)  
  - 즉 메모리를 확보하고 동시에 초기화까지 해준다  
  - 장점) 이상한 값 때문에 생기는 초기화 버그를 막아준다  

- calloc()을 쓰면 구조체의 초기 상태를 예측 가능하게 만들어주고, 불필요한 버그를 줄인다  
- 하지만 무조건적으로 calloc()을 써라는 아니다.  
  - 성능 자체는 초기화를 시키지 않는 malloc이 더 낫다. 하지만 초기화가 필요할 경우 calloc을 쓰는것이 더 좋다  

<br>

#### realloc 함수  

할당된 메모리의 크기를 변경할 수 있다.  
`realloc(동적 할당 변수, 변경된 할당 메모리의 총 크기)` 형태이다.   

ex) int형 5칸 동적 할당된 배열을 7칸으로 변경  
```c
int *arr = (int*)calloc(5, sizeof(int));
arr = (int*)realloc(arr, sizeof(int)*7);
```

이 경우에도 사용 종료 후 `free`를 반드시 선언해줘야한다.



