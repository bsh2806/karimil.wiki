입출력 I/O
InputStream / OutputStream   // 1byte 단위
Reader / Writer                   // 2byte 단위


InputStream 사용법
1. InputStream (추상) 클래스를 이용해서 객체 생성 또는 다른 클래스의 메소드에서 반환되는 타입 객체를 얻는다.
2. read() 메소드를 이용해서 데이터를 읽는다.
3. read(), read(byte[]) 두 개의 메소드를 이용할 수 있다.
read(byte[]) : 배열의 크기만큼 읽어온다. (= 속도가 빠르다.)

try {   
  InputStream is = new FileInputStream("파일 경로");   
  while (true) {   
    int i = is.read();   
    System.out.println("데이터 : " + i);   
    if (i == -1) break;   // 읽을 것이 없으면 is.read()가 -1을 반환   
  }   
} catch (Exception e) {   
  System.out.println(e.getMessage());   
}   


OutputStream 사용법
1. OutputStream 클래스를 이용해서 객체 생성 또는 다른 클래스의 메소드에서 반환되는 타입 객체를 얻는다.
2. write() 메소드를 이용해서 데이터 읽기.
3. write(), write(byte[]), write(byte[], int, int) 세 개의 메소드 이용 가능.
4. write(byte[], int, int)는 데이터를 원하는 위치에서 원하는 숫자만큼 쓸 수 있다.

OutputStream os = null;   
try {   
  os = new FileOutputStream("파일 경로");   
  String str = "오늘 날씨는 아주 좋습니다.";   
  byte[] bs = str.getBytes();   
  os.write(bs);   
} catch (Exception e) {   
    System.out.println(e.getMessage());   
}   


예외처리와 무조건 close() 실행
1. I/O를 하면서 반드시 해야하는 예외처리가 있다. IOException
2. I/O 작업 마지막은 close()로 외부 연결을 끝내야한다.

OutputStream os = null;   
try {   
  os = new FileOutputStream("파일 경로");   
  String str = "오늘 날씨는 아주 좋습니다.";   
  byte[] bs = str.getBytes();   
  os.write(bs);   
} catch (Exception e) {   
    System.out.println(e.getMessage());   
} finally {   
    try {   
      if (os != null) os.close();   
    } catch (IOException e) {   
      System.out.pritnln(e.getMessage());   
    }   
}   


DataInputStream, DataOutputStream

InputStream is = null;   
DataInputStream dis = null;   
OutputStream os = null;   
DataOutputStream dos = null;   

try {   
  is = new FileInputStream("파일 경로");   
  dis = new DataInputStream(is);   
  String str = dis.readUTF();  

  os = new FileOutputStream("파일 경로");   
  dos = new DataOutputStream(os);   
  dos.writeUTF(str);   
} catch (Exception e) {   
  // 예외처리  
} finally {   
  // dos, os, dis, is 닫아주기   
}   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------


JAVA 스레드   
멀티 프로세스란 컴퓨터가 여러가지 일을 동시에 하고 있는 것을 말한다.   
스레드란 하나의 프로세스에서 다시 여러가지 일을 하는 것을 말한다. (동일한 프로그램에서 파일 전송과 채팅을 동시에 하는 것)

스레드는 2가지 형태로 존재한다.   
1. 객체 하나를 n개의 스레드가 공유하는 방식.   
2. 객체 하나당 하나의 스레드가 존재하는 방식.   

멀티 스레드 문법    
Runnable 인터페이스 구현을 통한 Thread    
ThreadTest threadTest = new ThreadTest();     
Thread thread = new Thread(threadTest, "A");     
thread.start();   

@Override   
public void run() {   
  System.out.println(Thread.currentThread().getName());   

  for (int i = 0; i < 10; i++) {   
    System.out.println("i = " + i);   
    try {   
      Thread.sleep(500);   
    } catch (Exception e) {}   
    }   
  }   
}   
}   


Thread 클래스의 상속을 통한 Thread

ThreadTest threadTest = new ThreadTest();   
threadTest.setName("B");   
threadTest.start();   


객체 1개, 스레드 n개
ThreadTest threadTest = new ThreadTest();   
Thread thread0 = new Thread(threadTest, "A");   
Thread thread1 = new Thread(threadTest, "B");   
thread0.start();   
thread1.start();   

객체 1개, 스레드 1개
ThreadTest threadTest0 = new ThreadTest();   
ThreadTest threadTest1 = new ThreadTest();   


synchronized (객체 1개, 스레드 n개일 때 인스턴스 변수가 공유되는 문제를 해결(?)하기 위해 사용)
먼저 수행되는 스레드의 모든작업이 끝날 때까지 다른 스레드는 기다려야하는 방식.

public synchronized void run() {

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

자바 그래픽
JAVA GUI(Graphic User Interface)  <-> CUI(Chracter User Interface)

AWT 컴포넌트
JAVA에서 그래픽요소를 만들기 위한 컴포넌트 (예. 버튼, 체크박스 등)

Swing 컴포넌트
AWT보다 나중에 만들어져 복잡하고 화려한 컴포넌트(진보된 기능)를 제공

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

JAVA 네트워크
JAVA는 다른 언어에 비해 네트워크 기능이 뛰어난 언어이다.
