#  스레드란? 한 프로세스에서 여러 일을 하게 하는 것 

* 특징 : start()메소드는 run()메소드를 시행하게 하도록 스레드 내부에 정의됨, 여러개를 사용함
* 만드는 법 : extends Thread, implements Runable(run()메소드를 정의하라고 정의해놓아서)
* 스레드 실행 순서 : 기본적으로 랜덤이나 우선순위설정가능,멀티스레드에선 syncronized사용

##  스레드의 6상태 : 스레드의 다양한 상태
* 1) Thread A=new Thread();로 생성됨
* 2) Runable(); (대기상태)
* 3) waiting 
* 4) timed waiting 
* 5) block 
* 6) Terminated



### DeamonThread - 다른 스레드를 도움, 다른 거 종료 되면 나도 종료됨 
* A.setdeamon(true);로 설정가능
> ex)main, 가비지 컬렉터

# 멀티스레드란?: 다수의 스레드를 사용 하는것
* 특징: 공유자원 사용 유의
* Thread safe : 
> 지역변수 : {} 안에 선언되서 다른 스레드에 공유안되므로 Thread safe
***

>  지역객체 : new=> heap메모리에 저장되므로 공유자원임. 
* 자기가 생성된 메소드안에만 있으면 Thread safe

## 스레드 컨트롤 이스케이프룰? 한 자원의 생성과 사용, 소멸이 동일한 스레드에서 이루어지고 이 스레드에서 절대 벗어나지않기 

#* 리턴 x, 다른 객체에 값주기 x, 각각의 참조 객체 O => 그러지않으면 경합이 발생되서 공유자원 사용에 문제가 생김

* ex)(1)new로 힙메모리에 지역객체 A 발생=>
* (2) A참조 스레드 2개 만듬=>
* (3)시행시 경합
> 이경우, 스레드 만들때 인자로 받는 A 앞에 new를 써서 힙에 각자저장하면 Thread safe =>객체 자체를 사용하는 건지, 그저 참조하는 건지 구분해야함.



## 3-1)의 부가설명:스레드 경합 문제를 해결하는 방법
### syncronized(동기화)
* 사용법 : 공유자원 쓰는 메소드 앞에 syncronized 작성해서 지정해줌
* 특징: 공유자원 safe하지 못해서 갱신이 바로바로 안되는데 syncronized 걸어주면 동기화 할 수있게 순서 부여해주므로 바로바로 업뎃됨
## wait()의 사용: 싱크로나이즈블록에서 실행되어짐 syncronized로 다른 블록 실행 될 때 잠자는 중
* notify(),notifyAll(): wait() 기상시키게 가능, notify()는 한개, notifyAll()은 동시에 모두 깨움. 
* 특징:notify()는 제어가 어려워서 notifyAll()로 모두 기상 한 뒤 다시 락 우선순위 결정 후 에야 wait()에 값반환해서 깨워짐


## 3-2)의 부가설명: timedwait() sleep(1밀리초)로 자는 상태

## 3-3) block()의 부가설명: I/O(스레드로 input,output하기)추가공부요망

## 3-4) terminated의 부가설명: 스레드 종료에 stop()메서드는 deprecated(비추천) 됨: 이유) 자원종료에 안전하지 못해서
* interrupt의 사용: try-catch 발생시켜서 스레드 종료 시키는게 안전함
* 특징: 스레드가 일시정지 상태에 있을때 Interrupt Exception예외 발생시켜서 안전하게 run()메소드를 정상종료시킴
* 일시종료되야지 시행=> 시행되도 일시정지상태를 기다렸다가 시행 (일시정지안되면 평생 기다림)=>boolean A=Thread.interrupted()메소드를 통해 호출여부 알려주는것도 방법
