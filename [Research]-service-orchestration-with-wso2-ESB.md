[service orchestration with wso2 ESB](http://wso2.com/library/articles/2014/02/service-orchestration-with-wso2-esb/)

### Introduction
 SOA에서 서비스란 특정한 기능을 가진 독립적인 단위를 말합니다. 
실제의 비즈니스 use case들을 구현하기 위해서는 하나 이상의 서비스들을 통합한 형태가 필요한 경우가 있죠. 
서비스 Orcrchestration 이란 여러개의 서비스들을 비즈니스 로직에 의해서 통합해서 하나의 조합된 서비스로 외부에 공개하는 과정을 뜻합니다. 
서비스 orchestration 과 조합된 형태의 서비스를 외부에 공개하는 것은 ESB를 통해서 손쉽게 완성할수 있습니다.
ESB는 비즈니스 로직에 의해서 서로다른 서비스간에 통신과정에서 필요한 메시지들을 가공하고 살을 덧붙일 수 있게 하는 거죠. 
 WSO2 ESB는 빠르고 가볍고 쓰기 쉽고, 게다가 개발자들에게 서비스 orchestration 시나리오를 구현하기 쉽게 하는 풍부한 기능들을 제공하고 있습니다. 

### Scenario - Vehicle license renewal service
 온라인 자동차 등록증 갱신 시스템에 관한 시나리오 입니다. 
차 주인은 등록증을 매년 갱신해야 하는거죠. 
갱신하려면 유효한 보험을 가지고 있어야하고, 배기가스 테스트 통과증서가 있어야 하고 비용지불을 위해 신용카드를 가지고 있어야 하지요.
![](http://wso2.com/files/service_orchestration_1.png)
#1. (Car Owner) request to License Renewal Service
(License Renewal Service) 
#2. request to Insurance Service
#3. response from Insurance Service
#4. request to Emission Test Service
#5. response from Emission Test Service
#6. request to License Service
#7. response from License Service
#8. request to Payment Service
#9. response from Payment Service
#10. (Car Owner) response from License Renewal Service

시스템은 몇개의 서비스들을 orchestration 해야 만들어집니다. 
License Service는 앞서 언급한 모든 값들이 파라미터로 필요하지만 차주인은 차번호와 신용카드 번호만 입력하면 됩니다.
나머지 필요한 데이터들은 몇개의 서비스를 거치면서 결과로 반환받고 중간에 입력값으로 사용됩니다. 
서비스들은 다음의 흐름을따라 orchestration 됩니다.

 * InsuranceService
  Insurance 서비스는 자동차 번호를 입력받아 보험증권 번호를 반환합니다. 
	- input : vehiclenumber:SPKP-6531
	- output : getpolicyid:869864462
 * EmissionTestService
  Emisstion Test 서비스는 자동차 번호를 입력받아서 시험결과증서번호를 반환합니다.
	- input : vehiclenumber:SPKP-6531
	- output : getcertificateid:1250719063  
 * LicenseService
  시스템의 제일 중요한 서비스 입니다. 자동차 번호, 보험증권 번호, 배기가스 시험결과증서번호를 입력받아서 납입금액과 요청번호를 반환합니다. 
  입력값인 보험증권번호와 배기가스시험결과증서번호는 Insurance 서비스와 Emission 서비스의 결과값에 의존하고 있으니 반드시 앞선 서비스에서 결과값을 받아와야 합니다.
	- input : vehiclenumber:SPKP-6531
			: policyid:869864462
			: certificateid:1250719063 
	- output : fee>30
			 : referenceno>f0a6c76d-87dc-4d8e-8168-b99a46a9ee50
			 : timestamp>Sun Feb 09 23:38:58 IST 2014
 * PaymentService
  이 서비스는 비용 지불하는 서비스 입니다. 신용카드번호와, License서비스의 응답값인 금액, 요청번호 를 입력값으로 받습니다.
	- input : cardno>xxxx-xxxx-xxxx-xxxx
			: referenceno>f0a6c76d-87dc-4d8e-8168-b99a46a9ee50
			: fee>30
	- output : return>Transaction Completed


### Fundamental concepts
 이제 우리가 구현해야할 시나리오에 대해 모두 이해 했습니다. 
 WSO2 ESB를 이용해서 실제 구현하기 앞서 구현에 필요한 근본적인 컴포넌트의 기본적인 이해를 먼저 하고 진행해봅시다.
 * Mediator
  메시지를 중개하는 가장 기본적인 단위이다. 모든 메시지 흐름은 Mediator 들에 의해 생성된다. input 메시지, output메시지 그리고 환경설정을 가지고 있는거다. 
 설정에 따라 Mediator는 input을 output로 수정, 변형, 조절 하게 된다.
 * Sequence
  Sequence는 mediator들이 순서대로 정렬된 상태를 가지고 있습니다. 메시지가 Sequence로 보내지면 순차적인 방식으로 모든 mediator를 거치게 되고 Sequence 상에 존재하는 모든 mediator를 지날때마다 각각 메시지는 변형이 이루어지게 됩니다.
 * Endpoint
  Endpoint는 논리적인 구분으로 실제 뒷단의 서비스 혹은 뒷단 서비스들의 그룹을 나타냅니다. 모든 뒷단의 서비스들은 ESB에 의해 수행되도록 미리 endpoint로 정의해 놓아야 합니다.
 * Proxy Service
  프록시 서비스는 ESB에 의해 제공되는 가상의 서비스입니다. 시나리오에서 외부의 클라이언트에게 공개되는 하는건 단 하나의 서비스만이고 이서비스가 내부적으로는 필요한 서비스들을 orchestration 해야 합니다.
이러한 ESB를 통해서 제공되는 새로운 서비스를 프록시 서비스라고 합니다.

WSO2 ESB를 이용한 어떠한 통합 시나리오를 구현하더라고 그이전에 프록시 서비스의 메시지 흐름을 이해하는것이 정말 중요합니다. 
![](https://wso2.com/files/service_orchestration_2-2.png)

 프록시 서비스는 InSequence, OutSequencem FaultSequence 이렇게 3개의 시퀀스를 가지고 있습니다.
클라이언트가 메시지를 프록시 서비스에 전송하면 메시지는 In시퀀스에 보내집니다. 진입시퀀스에서는 요청정보를 가져와서 가공이 가능하고 Send mediator를 통해서 백엔드 서버에 요청을 보낼수 있습니다.

백엔드서버로부터 응답을 받게되면 default로 out시퀀스에 보내집니다. in시퀀스와 유사하게 응답 메시지에 보낼 값들을 가공하고 클라이언트에게 응답값을 보냅니다.

처리 과정중에 에러가 발생하면 메시지는 실패시퀀스로 보냅니다. 예외처리에 관련한 로직을 이 시퀀스에 보낼수 있게 되는거죠.