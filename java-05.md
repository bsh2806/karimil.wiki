입출력 I/O
InputStream / OutputStream   // 1byte 단위
Reader / Writer                   // 2byte 단위
\n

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

