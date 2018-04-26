

# main.c 동작 테스트

## main.c

![main](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/main.PNG)

main함수는 위와 같이 각각의 함수를 호출하는 형태로 구성되어 있으며 각각의 함수들이 제대로 동작하는지를 확인해 보았다.



## 파일이 없을 경우

![no text1,2](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/no%20test1%2Ctest2.PNG)

![no text2](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/notext1.PNG)

![no text1](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/notext2.PNG)

위의 세 경우는 각각 현재 디렉토리의 text1, text2파일 둘다 없는경우, text2파일이 없는경우, text1파일이 없는 경우로, errorcheck()함수를 통해 각각의 경우에 맞는 에러 메시지가 출력됨을 확인 할 수 있었다.



## 함수 동작 확인

![tes1](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/1.PNG)

text1과 text2의 빈파일을 생성해 주고 ls -al를 통해 정보를 확인해 보면 파일 크기가 0으로 같고, 생성 날짜와 시간이 같음을 확인할 수있다.

이에 대해 ./main을 통해 main.c를 실행해 보면 ls -al결과와 마찬가지로 file size와 block size, file 수정 날짜와 시간이 같다고 출력해 줌을 확인할 수 있다. (구현한 프로그램은 분 단위의 시간 비교가 이루어짐)

![test2](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/2.PNG)

vi편집기를 통해 text1파일에 1234를 작성한 뒤 ls -al을 실행 해 보면 tex1의 크기가 5로 바뀌고 수정시간 또한 바뀌어 main.c의 실행결과가 바뀐 내용을 토대로 text1의 file size, block size가 더 크고, 수정 시간도 text2가 더 빠름을 출력해 줌을 확인할 수 있다.



![test3](https://github.com/gunooknam/Assignment2/blob/master/info/test_result/3.PNG)

마지막으로 touch명령어를 통해 text1의 수정시간을 2016년 1월 1일 00시00분으로 바꿔 준 후 main.c를 실행시켜 본 결과 위와 같이 text1의 수정 시간과 날짜가 더 빠른것을 출력해줌을 확인할 수 있었다.



## 결론

여러 경우에 대해 test를 진행한 결과 main함수안에 모든 함수들이 정상적으로 동작함을 확인할 수 있었다.