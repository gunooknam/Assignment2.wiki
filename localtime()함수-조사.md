# localtime

```
#include <time.h> 
struct tm * localtime ( const time_t * timer );
```

[time_t](http://itguru.tistory.com/113) 값을 이용하여 지역 시간을 기준으로[ tm 구조체](http://itguru.tistory.com/109)를 초기화한다. 
timer 가 가리키는 [time_t](http://itguru.tistory.com/113) 형 변수의 값을 이용하여 [tm 구조체](http://itguru.tistory.com/109)의 멤버들을 초기화 한 뒤 이를 가리키는 포인터를 리턴한다. 

## 인자

timer : time_t 형 변수를 가리키는 포인터

## 리턴값

멤버들이 초기화된 tm 구조체를 가리키는 포인터가 리턴된다.

이 때 이 tm 구조체는 정적으로 할당된 메모리에 자리하고 있는데, gmtime 함수와 localtime 함수가 공유하고 있는 공간이다. 따라서 이들 함수들을 호출하게 되면 이 구조체에 쓰여져 있던 내용이 덮어 씌워지게 된다. 만일 이 함수가 리턴한 tm 구조체를 사용할 일이 있으면 다른 구조체에 복사해 놓는 것이 좋다. 