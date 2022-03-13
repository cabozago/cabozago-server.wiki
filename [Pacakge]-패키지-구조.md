## 1차 패키지 구조 (2022-03-13)
> domain과 global롤 나눈 후 도메인 중심의 패키지구조 설계
~~~
cabozago
ㄴdomain
  ㄴㄴbookmark
   ㄴㄴㄴcontroller
      ㄴㄴㄴㄴrequest
      ㄴㄴㄴㄴresponse
      ㄴㄴㄴㄴBookmarkController
    ㄴㄴㄴentity
    ㄴㄴㄴrepository
    ㄴㄴㄴservice
  ㄴㄴcafe
...
ㄴglobal
  ㄴㄴconfig
  ㄴㄴdto
  ㄴㄴexception
ㄴCabozagoApplication
~~~