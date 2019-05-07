
DOM 레벨 2와 레벨3 코어의 목적은 XML 요건에 맞도록  DOM API를 확장하고 에러 처리와 기능 탐지를 개선하는 것이다.
이는 대개 XMl의 네임스페이스 개념에 대한 지원으로 이뤄진다. DOM 레벨 2 코어는 새 타입을 전혀 도입하지 않고 단순히 DOM 레벨 1에
정의된 타입을 확장하여 새 메서드와 프로퍼티를 추가하기만 했다.

반면, DOM 레벨 3 코어는 기존의 타입을 더 확장, 새 타입을 추가했다.


## XML 네임스페이스

XML 네임 스페이스는 서로 다른 XML 기반 언어에서 유래한 요소들을 형식에 맞는 문서에 섞어 사용하면서도 요소 이름 사이에 충돌이 
일어나지 않게 한다. 기술적으로 XML 네임스페이스는 HTML 에선 지원되지 않고, XHTMl에서만 지원 가능하다.

`<html xmlns="http://www.w3.org/1999/xhtml>`
위와 같이 xmlns 속성으로 네임스페이스를 표현, 명시해야한다.

문서에서 언어를 하나만 사용한다면 꼭 네임스페이스로 구분할 필요가 없지만, 두 언어를 섞어서 사용할 때는 매우 유용하다.
XHTML과 SVG를 모두 사용한 예시를 살펴보면,

```
<html xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <title> Example XHTML page</title>
  </head>
  <body>
    <svg xmlns="http://www.w3.org/2000/svg" version="1.1"
     viewBox="0 0 100 100" style="width:100%; height:100%;">
    <rect x="0" y="0" width="100" height="100" style="fill:red"/>
    </svg>
  </body>
</html>
```

svg 요소에 고유한 네임스페이스를 설정하여 포함하는 문서와는 다르다. 위 예제는 기술적으로는 XHTML 문서지만 
네임스페이스를 통해 SVG 코드도 역시 유효한것으로 간주된다.


## 노드의 변경점

DOM 레벨 2 에서는 Node 타입에 다음과 같은 네임스페이스별 프로퍼티를 추가했다.

* localName - 네임스페이스 접두사를 제외한 노드 이름
* namespaceURI - 노드의 네임스페이스 URI 이며 지정하지 않았을 땐 Null
* prefix - 네임스페이스 접두사이며, 지정하지않았을땐 Null

