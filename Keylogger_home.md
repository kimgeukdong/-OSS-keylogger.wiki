![sdfe](http://4.bp.blogspot.com/-hKgwq94Gri4/T7Edgd8Mr4I/AAAAAAAAEWY/O36gUA0RtGY/s400/keylogger.png)
# Key logger
1. [keylogger란 무엇인가](https://github.com/kimgeukdong/-OSS-keylogger/wiki/Keylogger_home#keylogger%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)
   
1. [keylogger에서 일반적으로 사용되는 기법]()                                                                                     
     2-1. 리눅스/윈도우
1. [리눅스를 이용한 keylogger]()                                                                                              
3-1. 리눅스 커널 모듈
1. [키로거에서 추가적으로 구현할 수 있는 기능]()
1. [기능 구현]()                                                                                                                                                                                                                                        
                                                                                                                                                                                   
# keylogger란 무엇인가                                                                                                                                    
 사용자가 키드로 입력하는 키보드 패턴, 입력한 키등을 탐지해 ID나 패스워드,계좌번호, 카드번호 등 공격자가 원하는 정보의 내용을 몰래 빼 가는 해킹 공격이다. 보통 공격 대상의 컴퓨터에 몰래 설치되어 공격 대상 컴퓨터에 입력되는 중요한 정보를 공격자에게 전송하여 정보를 얻어 내는 것이다.                                                                                                            
### keylogger 동작 (keylogger동작 코드를 들어가기 전에 알아두자!!)                                                                                                                   
* init_keylogger 동작                                                                                                          
   `static int init init_keylogger(void)`                                                                           
* 세마포어 사용(자원에 대한 접근제어 할 때 사용)                                                                                                                                                                                   
   `sema_init(&sem,1);` **//1로 설정하여 다른 프로세스가 자원을 사용 가능한 상태로 만듬_**                                                                                                      
* 전달인자 keylogger_nb                    
* keylogger_notify함수                                                                                                                                                                     
  **`register_keyboard_notifier(&keylogger_nb)`**                                                                                                         
  `static struct notifier_block keylogger_nb =`                                                             
`{`                                                                                                              
    `.notifier_call = keylogger_notify`                                                                   
`};`                                                                                                                                                                                                                                                                                                                      
_**//keylogger_notify함수가 nodtifier_call에 등록이 되어 키를 누르고 떼는 동작(이벤트)이 일어날 때 마다 keylogger_notify함수 호출**_                                                                                                                            
_**//구조체의 형식으로 .notifier_call에 keylogger_notify함수의 주소를 입력**_
* keyboard_notifier_param구조체                                                                           
    `struct keyboard_notifier_param {`                                                                               
         `struct vc_data *vc;`                                                                  
         `int down;` //                                                                     
         `int shift;`                                                                                      
         `int ledstate;`                                                                                     
         `unsigned int value;`                                                                               
         `extern int register_keyboard_notifier(struct notifier_block *nb);`                                           
         `extern int unregister_keyboard_notifier(struct notifier_block *nb);`                                                    
_**//키의 입력이 일어날 때마다 param구조체에 정보가 자동적으로 저장 -> 커널 로그에 전달**_                                                                             
         `struct keyboard_notifier_param *param = _param;`                                                
         `if (code == KBD_KEYCODE)`                                                                           
          `{`                                                                          
              `if(param->value==42 ㅣㅣ param->value==54)`                               
              `}`                                                    
_**//전달인자 중 코드에서 키보드와 관련된 KBD_KEYCODE코드가 있을 때만 다음 코드 수행**                                          
_**//param->value가 42와 54일 경우는 키가 Shift인 경우-->대,소문자의 차이 방지**                                           

                                                                                                                             
### 어떻게 커널에서 키보드와 관련된 정보와 이 외의 입력되는 다른 정보를 구분하여 키로그를 수행 할 수있을까??                                                                    
                                                                                                                                                      
![ewflsd](https://avatars3.githubusercontent.com/u/23416034?v=3&amp;u=976a0d81aef2538d9d57f31a41f96b2baec6e414&amp;s=400)                                                                       
                                                                                                                                             
* 인터럽트 처리함수 커널에 키보드와 관련된 정보가 들어올 경우 등록된 키로깅 할 기능에 맞는 처리할 함수를 인터럽트 등록 해두면 인터럽                                                   트가 발생하게 되면 커널이 자동적으로 등록된 인터럽트가 어떤 종류인지 인식하여 그 인터럽트 종류에 맞는 등록된 함수를 호출하는 방식                                                       
 1. 디바이스 드라이버에 처리할 함수를 설정 Request_irq(irq_handier.frag "xxx",&data); //인터럽트 처리                                                                                                  
 2. 커널에 등록                                                                                                                                           
 3. 등록된 irq_desc에서 발생된 irq인터럽트 서비스 함수 호출                                                                                                       
                                                                                                                                                                               
# Keylogger에서 일반적으로 사용되는 기법                                                                      
##  keylogger를 구현하는 과정에서 사용되는 일반적인 기법.                                                                
 _1. 리눅스 키로거_                                                                                               
 (ex)remote 기능을 가진 keylogger!!                                                                                                                                                            
 ![dfwdse](https://raw.githubusercontent.com/Oss9935/-OSS-keylogger/master/bigpicture.png)
 
### Keylogger to remote keylogger 
* proposal 1 : make -> inmod -> 칼라이언트 프로그램 실행 까지 자동화              
                                            
* 클라이언트 프로그램                                       
     1. 백그라운드 동작                                                                                          
     2. read 상태 유지하다가 서버에서 온 메세지 코드에 따라 응답 -> 실행                                                                          
     3. 서버에서 부터 메세지가 오면 키로깅 결과가 저장되는 /var/log/kern.log를 읽어 키로깅 서버에게 전달
                                 
* 서버 프로그램(콘솔 유저 인터페이스)                                                 
     1. get log 작동                                                                                                                   
     2. 클라이언에게 전달 할 메세지 입력                                                                                         
     3. q:exit(종료)                                                                                                                  
     4. 나머지 재 입력 처리                                       
                                         
* 클라이언트 데이터 수신 
     1. 데이터 수신                                                                                                 
     2. 파일 저장                
                                                                                                      
               
 
                 