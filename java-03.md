패턴
객체지향 언어의 장점들을 모아 가장 효율적으로 개발을 할 수 있게 만들어 놓은 틀

싱글턴 패턴
private 클래스명1() {
}
을 사용하여 외부에서 생성을 하지 못하도록 막고 리턴 타입이 클래스명1인 메소드를 public으로 생성하여 클래스에 접근한다

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

API (Application Programming Interface)
누군가가 만들어놓은 기능들이라고 생각하면 된다.

String 
  concat : 문자열 연결
  substring : 문자열 자르기
  length : 문자열 길이
  toUpperCase : 대문자로 만들기
  toLowerCase : 소문자로 만들기
  charAt : 특정위치의 글자 찾기
  indexOf : 특정문자열의 위치
  equals : 문자열 비교
  trim : 문자열 공백 제거
  replace : 특정문자 변경
  replaceAll : 특정문자열 변경

  예시
    String str1 = "abcd";
    String str2 = "EFGH";
    String str3 = " a bc d ";

    str1.concat(str2);                   >> abcdEFGH
    str1.substring(3);                   >> d
    str1.length();                       >> 4
    str1.toUpperCase();                  >> ABCD
    str2.toLowerCase();                  >> efgh
    str1.charAt(3);                      >> d
    str1.indexOf('c');                   >> 2
    str1.equals(str2);                   >> false
    str3.trim();                         >> a bc d
    str1.replace('a', 'Z');              >> Zbcd
    str1.replaceAll("abc", "ZZZZ")       >> ZZZZd

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

날짜 (Calendar) API
Calendar calendar = Calendar.getInstance();
int year = calendar.get(Calendar.YEAR);
int month = calendar.get(Calendar.MONTH);
int month = calendar.get(Calendar.MONTH);
int month = calendar.get(Calendar.MONTH);
    day                          DAY_OF_MONTH;
    hour                         HOUR_OF_DAY;
    minute                       MINUTE;
    second                       SECOND;

