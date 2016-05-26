Introduction
============

본 문서는 Oracle E-Business Suite의 Workflow 관련 설정에 관련된 사항을 기술한다.

본 문서에 포함되는 내용은 Workflow Container, Service Component, Mailer에 대한 사항이다.

 

참고로 본 작업은 신규 설치한 환경에서만 수행하며 Cloning한 환경에서는 기존 설정이 유지된다. (단, Workflow Mailer 설정의 SMTP Server는 Context 값에 따라 변경하니 미리 Context 값을 정의해 두면 된다)

 

Workflow Dashboard

아래의 Navigation Path로 들어가면 Workflow의 Dashboard화면으로 들어갈 수 있다.

System Administration > Oracle Application Manager > Workflow



현재는 아무런 설정이 되어 있지 않기 때문에 관련 서비스들이 Unavailable한 상태임을 알 수 있다.

 

Agent Listener 설정

Container Startup

Component Startup Mode 설정 변경 후 Container를 구동한다.

구동을 위해서는 아래와 같이 Workflow Agent Listener Service를 선택한다.



Workflow Agent Service Listener Service를 선택하고 Start를 수행한다.



 

Container가 구동되면 Automatic Startup Mode로 설정된 Component는 자동으로 구동된다.

 

Notification Mailer 설정

Workflow Notification Mailer를 사용하기 위해서는 SMTP 서버가 필요하다. 본 작업에서는 기존에 운영중인 SMTP 서버(erp.dosco.com)를 사용하는 것을 전제로 작업한다.

 

Notification Mailer Setup

Workflow Dashboard 화면에서 Notification mailer를 선택한다.


Workflow Notification Mailer를 선택하고 Edit 버튼을 누른다.


다음과 같이 서버 정보를 입력한다.
Outbound Email Account (SMTP)

Server Name: mailrelay.erp.dosco.com

Username/Password: 공란 (SMTP 서버가 계정이 필요한 경우에만 입력)

Inbound Email Account (IMAP)

Inbound Processing: Uncheck (IMAP을 이용한 Inbound 서비스를 이용하는 경우에만 Check)



Apply
 

Startup

Workflow Mailer Component화면에서 Workflow Mailer Service Container를 선택한다.



Workflow Mailer Service를 선택 후 Start를 수행한다.
