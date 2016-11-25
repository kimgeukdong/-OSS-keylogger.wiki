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
_**//키의 입력이 일어날 때마다 param구조체에 정보가 자동적으로 저장**_                                                                                                                           
# Keylogger에서 일반적으로 사용되는 기법                                                       
 keylogger를 구현하는 과정에서 사용되는 일반적인 기법.                                                               
 1. 리눅스 키로거                                                                                               
 (ex)
                                                                                                    
 1. 윈도우 키로거                                                                   
 (ex)                                                                                               
 윈도우에서 메시지 후킹의 기능을 이용하기 위해 API함수 이용
 
                 