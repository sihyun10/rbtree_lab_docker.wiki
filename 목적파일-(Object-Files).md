### 7.3 목적파일 (Object Files)  

프로그램의 각 조각들을 담고 있는 **바이너리 파일**이다.  
컴파일러와 어셈블러가 만들어내고, 링커가 이 파일들을 사용해서 실행 파일을 만든다.  

#### 목적파일의 3가지 형태  
1. **재배치 가능 목적 파일** (Relocatable object file)   
 - 확장자: `.o`
 - 여러 오브젝트 파일과 합쳐져서 실행 파일을 만들 수 있다  
 - ex) `main.o`, `sum.o`  

2. **실행 가능 목적 파일** (Executable object file)   
 - 메모리에 바로 적재해서 실행할 수 있는 상태
 - ex) `prog`  

3. **공유 목적 파일** (Shared object file)  
 - 동적 링킹을 위해 사용되는 오브젝트 파일  
 - 확장자 : `.so`
 - ex) `libc.so`, `libm.so`  

#### 목적 파일은 어떤 형식으로 되어있나요?  

운영체제마다 오브젝트 파일의 포맷이 조금씩 다르다.  
- 초기 UNIX : `a.out`
- Windows : `PE` (Portable Executable)  
- macOS : `Mach-O`
- 현대 리눅스 (x-86-64) : `ELF` (Executable and Linkable Format)  

이 책에선 `ELF` 포맷을 기준으로 설명하고 있다.  
하지만 기본 개념은 운영체제나 포맷이 달라도 거의 같다. (섹션, 심볼, 재배치 등)

---

### 7.4 재배치 가능 목적파일 (Relocatable Object Files)  

ELF(Executable and Linkable Format) 형식의 `.o` 파일이 내부적으로 어떻게 구성되어있는지 살펴볼거다.  
아래는 전형적인 ELF 오브젝트 파일 구조 그림이다.  

![Relocatable_Object_Files](https://github.com/user-attachments/assets/012b5cee-d55d-49f7-981c-c342a8428c6e)  

<br>  

#### ELF 헤더  

ELF 파일은 항상 ELF 헤더로 시작한다.  
ELF 헤더는 이 파일을 생성한 워드 크기와 시스템의 바이트 순서를 나타내는 16바이트 배열로 시작한다.  

#### 주요 섹션들  
ELF 목적 파일 안에는 여러 **섹션(section)** 이 있다.  

|섹션 이름|설명|
|:---|:---:|
|.text|기계어 명령어 (코드)|
|.rodata|읽기 전용 데이터 (ex: printf 포맷 문자열)|
|.data|초기화된 전역/정적 변수|
|.bss|초기화되지 않은 전역/정적 변수 (디스크 공간 차지 안함)|
|.symtab|심볼 테이블 : 함수, 변수의 정보 포함|
|.rel.text|.text 안의 재배치 정보|
|.rel.data|.data 안의 재배치 정보|
|.debug|디버깅 정보 (로컬 변수 등) : `-g` 옵션으로 생성됨|
|.strtab|심볼 이름들이 저장된 스트링 테이블|  


#### 🧐 `.bss` 섹션은 왜 공간을 차지하지 않을까?  
`.bss`는 디스크 파일에 실제 내용이 저장되지 않는다.  
왜냐면 어차피 실행 시 0으로 초기화되기 때문이다.  

**기억법**:  
> `.bss` = "Better Save Space!"   

#### 예시  

```c
int x = 5; // ➔ .data에 저장됨
int y; // ➔ .bss에 저장됨
const char* msg = "Hello"; // ➔ .rodata에 저장됨
```

Q. 왜 `const char* msg = "Hello";` 얘는 .rodata에 저장될까?  

"Hello"는 문자열 상수다.  
C언어에서 문자열 리터럴("...")은 **읽기 전용 데이터**로 처리된다.  
그래서 `.rodata`(read-only data) 섹션에 들어가게된다.  

🔎 구체적으로 본다면 ..  

```c
const char* msg = "Hello";
```

1. "Hello"라는 문자열 자체 ➔ 실제 문자 배열 ('H', 'e', 'l', 'l', 'o', '\0')  
  - ➔ .rodata에 저장됨 (읽기 전용)
2. `msg` 포인터 변수 - "Hello" 문자열의 시작 주소를 가리킴
  - ➔ .data에 저장됨 (변수 자체는 초기화됨)  

즉, 메모리에선 아래와 같이 분리되어있다.  

|메모리 위치|내용|섹션|
|:---|:---:|---:|
|0x600010|"Hello\0"|.rodata|
|0x600010|포인터 값 (0x600010)|.data|