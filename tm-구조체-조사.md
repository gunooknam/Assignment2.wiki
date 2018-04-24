# tm 구조체

tm 구조체는 시간과 관련된 구조체로써 날짜, 시간등에 관한 정보를 포함하고 있다.

구조체의 각 멤버변수들과 간단한 설명은 다음과 같다.

```
#include <time.h>
struct tm {
  int tm_sec;   /* 초 */
  int tm_min;   /* 분 */
  int tm_hour;  /* 시 (0--23) */
  int tm_mday;  /* 일 (1--31) */
  int tm_mon;   /* 월 (0--11) */
  int tm_year;  /* 년 (+ 1900) */
  int tm_wday;  /* 요일 (0--6; 일요일 = 0) */
  int tm_yday;  /* 올해 몇번째 날 (0--365) */
  int tm_isdst; /* 서머타임 여부 */
};
```



