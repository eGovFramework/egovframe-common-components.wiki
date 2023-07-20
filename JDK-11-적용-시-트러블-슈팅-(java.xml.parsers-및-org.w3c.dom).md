# JDK 11 적용

* 본 문서에서는 공통 컴포넌트에 JDK 11을 적용할 시 발생할 수 있는 오류 기재 및 대응 방법을 기술합니다.

## 1. JDK 11 설정 절차

* '프로젝트 우클릭 > Properties' 에서 'Java Build Path > Library 설정' 진행
![doc1](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/c1b846ea-6b3a-4cf5-b851-9fed8d7ba2d9)

* Java Compiler 설정 진행
![doc2](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/e41d473d-755b-42eb-b759-f58d2118074b)

* Project facets 설정
![doc3](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/55ea1953-7655-455b-8256-5e10a9da0860)

## 2. 오류 사항 확인

* 상기 설정을 진행 시 java.xml.parsers 및 org.w3c.dom의 package import에서 오류가 발생하는 것을 확인 가능하다.
* /src/main/java/egovframework/com/utl/sim/service/EgovXMLDoc.java 에서 확인
![doc4](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/d9052ee9-4300-46a2-8c68-facfc0984a84)

* 오류 메시지는 다음과 같다.
* The package java.xml.parsers is accessible from more than one module: <unnamed> java.xml
![doc5](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/dee892bf-519d-4fab-9417-a8a00a8ab159)

## 3. 트러블 슈팅

* JDK 11에 이미 존재하는 라이브러리 의존성을 Pom.xml에서 제거한다.
* 중복되는 라이브러리는 batik-ext , xercesImpl 의 2종이므로 Pom.xml에서 확인하여 주석 처리 또는 제거한다.
![doc6](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/d844177b-3fb5-4880-8eae-15c5bba43ed4)
![doc7](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/179c217c-5715-4acc-b8cb-b9730790295a)

## 4. 정상 구동 확인

* 정상적으로 빌드 후, 실행되는 것을 확인한다.
![doc7](https://github.com/eGovFramework/egovframe-common-components/assets/3771788/f78a63c7-7aa5-478d-be77-98c92385657f)





