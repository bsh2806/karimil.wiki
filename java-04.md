Random 클래스

기존 난수 생성
  Math.random()
    double d = Math.random();

Random API를 사용한 난수 생성
  Random random = new Random();
  random.nextInt(100);   // 100 이하의 정수로 난수 생성

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Scanner
무엇인가를 얻어올 때 사용

Scanner scanner = new Scanner(System.in);   
int i = scanner.nextInt();   // 정수를 입력 받음.   
String str0 = scanner.next();   // 문자열을 입력 받음.   
String str1 = scanner.nextLine();   // 대행문자 (\n)를 만나면 그 뒤의 문자열을 저장하지 않음.   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Wrapper 클래스
기초 데이터를 객체 데이터로 변환한다.

객체 데이터 (오브젝트)
  Integer integer = new Integer(10);   
  int i = integer.intValue();   

기초 데이터
  int i = 10;   

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Timer 클래스, TimerTask 추상 클래스

Timer timer = new Timer(true);    // true는 프로그램이 종료되면 Timer를 종료하게 만들기 위하여 넣어준다.
TimerTask t1 = new ExTimerTask1();   
TimerTask t2 = new ExTimerTask2();   

timer.schedule(t1, 2000);  // 2초 후 실행   
timer.schedule(t2, 10000);    // 10초 후 실행

Thread.sleep(11000);    // 11초간 대기

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

StringTokenizer 클래스

String str1 = "오늘 날씨는 춥고, 눈이 많이 오고 있습니다.";   
String str2 = "2014/12/25";   

StringTokenizer tokenizer1 = new StringTokenizer(str1); // 띄어쓰기를 기준으로 문자열을 나눔.   
StringTokenizer tokenizer2 = new StringTokenizer(str2, "/"); // "/"를 기준으로 문자열을 나눔.   

while (tokenizer1.hasMoreTokens()) {   
  System.out.println(tokenizer1.nextToken());   
}   

while (tokenizer2.hasMoreTokens()) {   
  System.out.println(tokenizer2.nextToken());   
}  

실행문
  오늘
  날씨는
  춥고,
  눈이
  많이
  오고
  있습니다.
  2014
  12
  25

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

예외처리   
프로그램에서 문제가 발생될만한 곳을 예상하여 사전에 '문제가 발생 시 실행할 처리문을 만드는 것'을 말한다.   
    
예외처리 문법 (try ~ catch)   
try {   
  // 실행문   
} catch (Exception e) {   
  // 예외처리문   
} finally {   
  // 예외가 발생하든 발생하지 않든 실행되는 실행문   
}   
   
예외처리 문법 (throws)   
private void actionA() throws Exception {  // 오류가 발생 시 호출한 장소로 다시 돌아감   
  int[] iArr = {1, 2, 3, 4};   
  System.out.println(iArr[4]);  // 에러 문장   
}   
   
private void actionB() {   
  try {   
    actionA();  // 실행문A   
  } catch (Exception e) {  
    System.out.println(e.getMessage());  // 실행문A에서 오류가 발생 시 오류 발생 원인을 메시지로 띄움.  
  }   
}   