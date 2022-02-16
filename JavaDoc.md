## 클래스,인터페이스,메서드 JavaDoc 주석 작성 하기

참고 : IDE Tool에서 /** Enter 치면 JavaDoc 작성 가능



### 클래스, 인터페이스
```java
/** 
* 이 클래스는 Javadoc 설명용 클래스이다.   (설명)
* 여러 줄로 작성할 수 있다. 
* @version 2.0                          (패키지 등 구현체 버전)
* @author kjs                           (코드작성자)
*/
public class Sample01 {

}
```

### 메서드
```java
public class Sample01{
  
  /** 
  * 이 메소드는 Javadoc 설명용 클래스이다. (설명)
  * 여러 줄로 작성할 수 있다. 
  * @version 1.0                        (패키지 등 구현체 버전)
  * @author kjs                         (코드작성자)
  * @param string 이름                   (메서드,생성자 인자값 설명)
  * @param int 생년월일 
  * @return string 전화번호              (반환값 설명)
  * @throws Exception 사용자 없음        (예외정의)
  */
  public String getUserNum(String name, int brith){
  
    }
}
```




### 태그
|이름|설명
|--|-----|
|@version|패키지 등 구현제 버전|
|@author|코드 작성자|
|@deprecated|해당 구현체의 삭제, 지원 중단을 예고함|
|@since|해당 구현체가 추가된 버전|
|@see|문서가 참조할 다른 클래스 / 메서드 / 외부 링크|
|@link|	@see 와 동일|
|@exception|[ExceptionClass Description] throw 할 수 있는 예외 정의. ExceptionClass 알파벳 순으로 작성.|
|@throws|@exception 과 동일|
|@param|[ParamName Description] 메서드, 생성자 인자값 설명|
|@return|반환값 설명|
|@serial|Serializeable 인터페이스에 사용|
|@serialData|writeObject writeExternal 메소드로 작성된 추가적 데이터를 설명|
|@serialField|serialPersistnetFields 배열의 모든 필드에 사용|

