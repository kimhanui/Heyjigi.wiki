## Spring + Lombok + Gradle
나의 경우 아래 포스팅을 보고 해결했다.

> 참고링크: https://blogdeveloperspot.blogspot.com/2019/03/springboot2-lombok-gradle-bootjar.html

### build.gradle의 annotationProcessor

build.gradle에서 annotationProcessor로 spring-boot-configuration-processor가 설정돼있었다.  
프로젝트 초기 설정시 자동 생성된 설정이었던 것 같은데 롬복을 무시하면서 생긴 에러같다.    
아래 설정 지워주고 해결함!  
`annotationProcessor 'org.springframework.boot:spring-boot-configuration-processor'`