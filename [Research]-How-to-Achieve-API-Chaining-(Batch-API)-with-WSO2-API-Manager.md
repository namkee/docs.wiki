[How to Achieve API Chaining (Batch API) with WSO2 API Manager](http://wso2.com/library/articles/2014/03/batch-api-api-chaining-scenario/)
by Sanjeewa Malalgoda

### Introduction
 신용카드 서비스를 예로 들어보자. Credit 서비스에 요청을 보내려고 하면 신용카드와 관련된 모든 기반정보들이 필요하다.
하지만 그 상세한 정보들을 알지 못하는 경우가 있다. 
예를들어 클라이언트의 이름과 ID 만을 가지고 요청을 완성하려고 하는 경우, 개인정보 서비스와 특정 사용자의 부가정보를 가져올 수 있는 서비스들과 통신이 필요하다. 
ID를 가지고 사용자 정보를 제공하는 서비스/API를 활용할 수 있는 환경이라고 하자. 
개인정보 서비스/API 에 ID를 입력값으로 호출하게되면 주소나 이름, 나이등과 같은 필요한 개인정보와 필요한 정보를 가져올 수 있다.
그 후에, 신용카드 서비스에 모든 요구 정보를 완성해서 요청을 날릴수 있다. 이러한 요구사항이 API 로 구현되려면 같은 패턴을 따라야한다. 
추가로 신용카드 서비스는 모든 사용자 정보에 대해 한도 정보를 제공받을 수 있다. 더욱이 사용자에게 ID와 금액만 입력하면 되는 간단한신용카드 서비스를 제공할 필요가 있는것이다.

### Required Service
 예로든것에서 두개의 백엔드 서비스가 필요하다. 
 
 * Credit API
   사용자에게 공개되는 API다. ID와 금액만 입력받는다. 이요청은 두개의 백엔드 서비스들이 필요하다.
 * PersonalInfoService
  ID를 입력받아 이름과 주소를 제공한다. 그래서 첫번째로 호출되어야 하는 서비스
 * Personal Information API
   PersonalInfoService 서버를 바라보고 있는 API. 외부의 사용자는 백엔드 서비스를 직접 접근하지 못하게 할것이다. 
  대신에 API나 프록시 서비스를 생성해서 외부에 공개할수 있다. 이렇게 하나의 레이어를 추가로 두어 QoS 가 가능하고 제공된다. 또한 authentication, 통계, 모니터링, 정책적용, throttling 이 가능하게 할 수 있다.
 * CreditService
   신용카드 처리를 위한 서비스. PersonalInfoService의 결과 정보를 가져온 이후 호출 하게 될것이다. 이서비스의 입력값은 금액과 개인 상세 정보들이다. 
 * Credit Service API
   CreditService를 바라보기 위해 생성된 API

### Setting up environment
The attached zip file contains all necessary configurations for the scenario. The scenario needs WSO2 API Manager and WSO2 Application Server. The files in the zipped folder should be copied or deployed into these servers. Now, let's look at the contents of the zip file and how to use them to create deployment with them. You could use this [1] link to download all resources for this example.

Now, let's look at the contents of the zip file and how to use them to create deployment with them.

Please use this[1] link to download all resources for this example.

Back-End services

Deploy the esb-samples-1.0-SNAPSHOT.jar as a jar service into the WSO2 Application Server. This jar has two POJO services. If you need to try this with your backend services, you can do that as well. The required classes that need to be exposed as web services are

org.wso2.esb.samples.CreditService

org.wso2.esb.samples.PersonInfoService

API Manager Configuration

1. Copy the contents of following folders in the sample zip to the repository/deployment/server/synapse-configs/default/ of WSO2 API manager prod. We can create these configurations using WSO2 ESB management console or developer studio. But to make it simple lets copy them directly and deploy to synapse environment. Following files need to deploy in API Manager.

/local­entries/xslt.xml

/proxy­services/CreditProxy.xml

/endpoints/CreditEpr.xml

/endpoints/PersonInfoEpr.xml

/sequences/creditSeq.xml

/sequences/personInfoSeq.xml

Here I have attached API configs as well. However, I recommend you to create two APIs for services using API publisher UI. Both of them should be pointed to actual services hosted in WSO2 Application Server. Follow these instructions to create APIs for this example.

2. Copy the personToCredit.xslt in the sample zip to wso2am-1.6.0/resources/ directory of WSO2 API Manager

3. Copy the CreditProxy.wsdl in the sample zip to the wso2am-1.6.0/resources/ directory of the WSO2 API Manager.

4. If you are running the WSO2 API Manager in the sample machine as the WSO2 Application Server, change the ports of the WSO2 API Manager in respository/conf/transport-mgt.xml. Otherwise there will be port conflicts.

### Understand and test scenario
 이제 시나리오를 위한 완전한 설정을 했다; API Manager 설정을 한단계한단계 보면서 어떻게 동작하는지 살펴보자.
여기 한가지 중요한 점이 있다(credit 프록시 혹은 credit API) ID와 금액만 입력 받는다.

 PersonalInfoService에 ID를 보내고 주소와 이름을 반환받는다. 금액과 ID 주소아 이름을 이용해서 CreditService에 호출할 요청 파라미터를 생성한다. 
 프록시 서비스에 넘기는 요청은 이럴것이다.
`<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"xmlns:sam="http://samples.esb.wso2.org">
    <soapenv:Body>
        <sam:credit>
            <sam:id>99990000</sam:id>
            <sam:amount>1000</sam:amount>
        </sam:credit>
    </soapenv:Body>
</soapenv:Envelope>`