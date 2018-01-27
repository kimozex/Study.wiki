## 변수 생성과 초기화

```
#include<iostream>

using namespace std;

int main(int argc, char* argv[])
{
 unsigned int width = 5, lenght = 10;
 
 unsigned int area = width*lenght;
 
 cout << area << endl;

 unsigned int other_width(5), other_lenght(10);
 unsigned int other_area(other_width * other_lenght);

 unsigned int other2_width{5}, other2_lenght{10};
 unsigned int other_area2(other2_width* other_lenght);
 
 cout << other_area << endl;
 system("PAUSE");

 return 0;
}
```
- 변수 생성 시점을 최대한 필요한 시점에 생성을 해주어야합니다.
- 같은 범위안에서 scope 중복 생성을 할수없다.
- 변수 생성 초기화는  =,(),{} 가 가능합니다.
- 변수에 다른 값으로 = 로 설정이 가능합니다.
- 변수는 생성시 초기화를 해주는 것이 가장 좋습니다.

## 변수의 크기

```
#include<iostream>

int main()
{
	std::cout << "============== Variable Size =============" << std::endl;
	std::cout << "Char Size: "<< sizeof(char) << "bytes" << std::endl;
	std::cout << "Short Size: " << sizeof(short) << "bytes" << std::endl;
	std::cout << "Int Size: " << sizeof(int) << "bytes" << std::endl;
	std::cout << "Float Size: " << sizeof(long) << "bytes" << std::endl;
	std::cout << "Long Size: " << sizeof(float) << "bytes" << std::endl;
	std::cout << "Double Size: " << sizeof(double) << "bytes" << std::endl;

	std::cout << "============== Pointer Size(32bit / 64bit) =============" << std::endl; 
	std::cout << "Char* Size: " << sizeof(char*) << "bytes" << std::endl; //result 4byte(32bit)/8byte(64bit)
	std::cout << "Short* Size: " << sizeof(short*) << "bytes" << std::endl;//result 4byte(32bit)/8byte(64bit)
	std::cout << "Int* Size: " << sizeof(int*) << "bytes" << std::endl;   //result 4byte(32bit)/8byte(64bit)
	std::cout << "Float* Size: " << sizeof(long*) << "bytes" << std::endl;//result 4byte(32bit)/8byte(64bit)
	std::cout << "Long* Size: " << sizeof(float*) << "bytes" << std::endl;//result 4byte(32bit)/8byte(64bit)
	std::cout << "Double* Size: " << sizeof(double*) << "bytes" << std::endl;//result 4byte(32bit)/8byte(64bit)

	return 0;
}

```

- 변수가 되기 위해 필요한 조건은 메모리를 확보할 명확한 크기를 가져야합니다.
- sizeof 연산자로 변수가 차지하는 메모리 크기를 바이트 단위로 언어낼 수 있습니다.
- 포인터의 메모리 주소는 32비트 컴퓨터에서는 4바이트 64비트 컴퓨터에서는 8바이트로 출력됩니다.

## 상수의 종류

변수는 중간에 필요하면 언제든지 새로운 값으로 변경할 수 있습니다. 그러나 
상수는 그 값이 변하지 않는 불변량으로, 변수의 반대말로서 생성과 동시에 초기값이 필히
전달되어야 그 이후에는 새로운 값으로 변경이 불가능합니다.

### 문자상수(Literal Constants)
```
#include<iostream>

using namespace std;

int main(int argc, char * argv)
{
	cout << "This is Literal Constants."<<endl;
	cout << 3.14 <<endl;
	system("PAUSE");

	return 0;
}
```
문자 상수는 문자열로 상수를 표현하는 방식입니다. 예를들어 큰따옴표(Double quotes)에 있는 내용
 "This is Literal Constants." 혹은 숫자  3.14 는 문자 상수(Literal constants)입니다.
위와 같이 코드를 작성했을 경우 코드 변경시 수만 줄의 소스 코드를 모두 찾아서 수정해야 하므로
버전관리가 힘들어집니다.

### 기호 상수 (Symbolic Constants)
기호상수는 상수를 특정한 기호(Symbol)로 표현하는 방식입니다. 특정한 기호(Symbol)는 #define구문
(macro 구문)을 활용하는 방법과 const 구문을 롸용하는 방법이 존재합니다. 
``` 
#include<iostream>

#define OUTPUT_STRING "This is Literal Constants.\n"
#define OUTPUT_INT 3.14

int main(int argc,char* argv[])
{
    std::cout<<OUTPUT_STRING;    
    std::cout<<OUTPUT_INT<<std::endl;
    system("PAUSE");
    return 0;
}
```


## Study Link
[define과 const 차이점](http://mafa.tistory.com/entry/define)

## Study Book
