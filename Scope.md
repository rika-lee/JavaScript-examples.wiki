### Scope
자바스크립트에서 모든 변수는 Scope라는 일종의 '범위'를 갖는다.  
어떤 Scope 안에서 선언된 변수는 그 Scope 안에서만 존재하게 된다.  

### Global Scope(전역)
특정 함수의 블록 안에 위치하지 않는 변수는 모두 Global Scope에 들어있다고 보며  
이런 변수들을 Global Variable(전역 변수)라고 한다.

### Loal Scope(지역)
반면 특정 함수 안에 종속된 범위를 Local Scope라고 한다.  
함수마다 각각의 서로 다른 (Local) Scope가 존재한다.  
Local Scope에 선언된 변수들은 Local Variable(지역 변수)라고 하며,  
이들은 함수가 호출될 때 생성되고 함수가 종효되면 사라진다.
