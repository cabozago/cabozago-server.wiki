## RESTful API Naming

- URI(Uniform Resource Identifier)
  - Uniform: 리소스 식별하는 통일된 방식
  - Resource: 자원, URI로 식별할 수 있는 모든 것(제한 없음)
  - Identifier: 다른 항목과 구분하는데 필요한 정보
- URI는 Resource(or Representation)만 식별함
- ex) 미네랄을 캐라 -> 미네랄이 리소스, 회원을 등록하고 수정하는 기능 -> 회원이라는 개념 자체가 리소스
- 최근에는 Resource 대신 Representation 라는 표현을 사용하기 시작함
- 하지만 아직 Resource라는 표현을 쓰는 비중이 많으니 이 글에서는 Resource와 Representation를 함께 표기하겠다.

### 1. 리소스를 표현하기 위해 명사를 사용하라

RESTful URI이 가르키는 resource(or representation)는 수행되는 행위가 아니라 객체다.
이 resource (or representation)를 네 가지 범주로 나누어보겠다.
항상 리소스가 어느 범주에 해당하는 지 확인하고, 그 범주에 맞는 네이밍 컨벤션을 일관되게 사용하라.

#### **문서(Document)**

- 단일 개념(파일 하나, 객체 인스턴스, 데이터베이스 row)

- 단수 사용 (/device-management, /user-management)

  ```
  http://api.example.com/device-management/managed-devices/{device-id}
  http://api.example.com/user-management/users/{id}
  http://api.example.com/user-management/users/admin
  ```

#### **컬렉션(Collection)**

- 서버가 관리하는 리소스 디렉터리

- 서버가 리소스의 URI를 생성하고 관리

- 복수를 사용하라

- POST 기반 등록

- 예) 회원 관리 API

- 복수 사용 (/users)

- ```
    http://api.example.com/user-management/users
    http://api.example.com/user-management/users/{id}
  ```

#### **스토어(Store)**

- 클라이언트가 관리하는 자원 저장소

- 클라이언트가 리소스의 URI를 알고 관리

- PUT 기반 등록

- 예) 정적 컨텐츠 관리, 원격 파일 관리

- 복수 사용 (/files)

  ```
    http://api.example.com/files
    http://api.example.com/files/new_file.txt
  ```

#### **컨트롤 URI 혹은 컨트롤러(Controller)**

- 문서, 컬렉션, 스토어로 해결하기 어려운 추가 프로세스 실행

- 동사를 직접 사용

- 예) GET, POST만 사용할 수 있는 HTTP FORM의 경우 컨트롤 URI(동사로 된 리소스 경로)를 사용 ex) /members/delete, /members/new 등

- 동사 사용 (/checkout, /play 등)

  ```
    http://api.example.com/cart-management/users/{id}/cart/checkout
    http://api.example.com/song-management/users/{id}/playlist/play
  ```

### 2. 일관성이 핵심이다

일관된 resource (or representation) naming conventions과 URI 형식을 사용하면 모호함이 최소화되고 가독성과 지속성이 극대화된다. 일관성을 위해 다음과 같은 디자인 힌트를 구현할 수 있다.


**- 계층 관계 표현을 위해 `/`를 사용하라**

```
http://api.example.com/device-management
http://api.example.com/device-management/managed-devices
http://api.example.com/device-management/managed-devices/{id}
http://api.example.com/device-management/managed-devices/{id}/scripts
http://api.example.com/device-management/managed-devices/{id}/scripts/{id}
```


**- 마지막 문자로 `/` 를 사용하지 마라**

```
http://api.example.com/device-management/managed-devices/ /* X */
http://api.example.com/device-management/managed-devices /* O */
```

 

**- 가독성을 위해 `-`(하이픈)을 사용하라**

```
//More readable
http://api.example.com/inventory-management/managed-entities/{id}/install-script-location
 
//Less readable
http://api.example.com/inventory-management/managedEntities/{id}/installScriptLocation
```


 

**- `_` (언더스코어)는 사용하지 마라**
일부 브라우저나 화면에서는 `_` (언더스코어)는 가려질 수 있기 때문에 혼란을 피하기 위해 `-` (하이픈)를 사용한다

```
//More readable
http://api.example.com/inventory-management/managed-entities/{id}/install-script-location
 
//More error prone
http://api.example.com/inventory_management/managed_entities/{id}/install_script_location
```


**- 소문자를 사용하라**
Schem과 HOST에만 대소문자 구별이 없고, 이 외에는 대소문자가 구별된다.
아래 3개의 URL는 대소문자 구별이 없다면 모두 동일한 URL지만, 1번과 2번은 동일하고 3번은 같지 않다.

```
http://api.example.org/my-folder/my-doc //1
HTTP://API.EXAMPLE.ORG/my-folder/my-doc //2
http://api.example.org/My-Folder/my-doc //3
```


**- 파일 확장자를 사용하지 마라**
가독성에 좋지 않고 어떤 장점도 있지 않다.

```
// X
http://api.example.com/device-management/managed-devices.xml
 
// O
http://api.example.com/device-management/managed-devices
```

###  

### 3. CRUD 함수명을 사용하지 마라

URI는 어떤 동작이 수행되는 지 가르키는 게 아니라, 리소스를 가르키는 것이다.
리소스에 대한 작업은 HTTP Method를 이용하도록 한다.

```
HTTP GET http://api.example.com/device-management/managed-devices  //Get all devices
HTTP POST http://api.example.com/device-management/managed-devices  //Create new Device
 
HTTP GET http://api.example.com/device-management/managed-devices/{id}  //Get device for given Id
HTTP PUT http://api.example.com/device-management/managed-devices/{id}  //Update device for given Id
HTTP DELETE http://api.example.com/device-management/managed-devices/{id}  //Delete device for given Id
```

###  

### 4. 필터를 위해 쿼리 파라미터를 사용해라

Resource(or Reperesentation)에 대한 정렬, 필터링, 페이징은 신규 API를 생성하지 않고 쿼리 파라미터를 활용해라.

```
http://api.example.com/device-management/managed-devices
http://api.example.com/device-management/managed-devices?region=USA
http://api.example.com/device-management/managed-devices?region=USA&brand=XYZ
http://api.example.com/device-management/managed-devices?region=USA&brand=XYZ&sort=installation-date
```

> 참고문서 : [REST Resource Naming Guide](https://restfulapi.net/resource-naming/)



출처: https://prohannah.tistory.com/156 [Hello, Hannah!]