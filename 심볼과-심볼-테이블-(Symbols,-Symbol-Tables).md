### 7.5 심볼과 심볼 테이블 (Symbols, Symbol Tables)  

### 심볼이란?  
프로그램 안의 이름 붙은 무언가다.  
- 함수 이름 : `main`, `printf`, `swap`
- 전역 변수 : `int buf[2]`
- `static` 변수
- 정적 함수

이와같은 것들이 **컴파일러**에 의해 심볼로 등록되고, 어셈블러에 의해 심볼 테이블에 들어간다.  

### 링커 입장에서의 3가지 심볼 유형  
1. 정의된 global(전역) 심볼 - **Global symbols**  
 - 이 모듈 안에서 정의된다 -> 외부에서도 사용 가능
 - int main(), int buf[2]

2. 외부 global(전역) 심볼 - **Externals**    
 - 다른 모듈에서 정의됨 -> 여기서는 참조만 함
 - extern int buf[];, extern void swap();

3. local(지역) 심볼 - **Local symbols**  
 - static으로 선언된 함수 또는 변수
 - 다른 모듈에서는 접근 불가능하다
 - static int counter = 0;

#### 심볼 테이블엔 로컬 변수 포함 X  

함수 안의 `int x` 같은 건 심볼 테이블에 없다.  
그건 런타임에 스택에 저장이 되고, 링커랑은 관계없다.  

cf) C의 `static` 타입 선언으로 정의된 지역 프로시져 변수들은 스택에서 관리되지 않는다.    

#### static 지역 변수  

🧐 같은 모듈의 두 개의 함수가 정적 지역변수 x를 정의한다고 하면?  

```c
int f() {
    static int x = 0;
    return x;
}

int g() {
    static int x = 1;
    return x;
}
```

이럴 땐 x가 두 번 정의되는데, 서로 다른 심볼로 만들어야 한다.  
컴파일러는 보통 이름을 다르게 붙여서 x.1, x.2 이런식으로 저장해준다.  


### ELF 심볼 테이블의 구성  
각 심볼은 다음 정보를 포함한다.  

- 이름 : 문자열 테이블 (.strtab)에 저장된 오프셋  
- 값 : 정의된 주소 (섹션 내부 오프셋 또는 절대 주소)  
- 크기 : 바이트 단위
- 타입 : 함수? 데이터?인지
- 바인딩 : local or global
- 섹션 인덱스 : 해당 심볼이 위치한 섹션 (.text, .data, .bss 등)  




