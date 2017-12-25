##변수 생성과 초기화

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