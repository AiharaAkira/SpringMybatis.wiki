sts3.9로 진행하였음

​

유지보수

​

그 외부 파일이 어떤 형식이 있으면 좋을 것 : xml

​

xml : 각종 설정파일에서 사용

json : 네트워크 상에서 데이터 주고 받을때 사용

​

db 

​

서버정보 sql

jdbc DBManager.java DAO.java

ConnectionPool .xml DAO.java

myBatis .xml .xml

​

MyBatis(3.x)

iBatis(2.x)(이전버전)

Db ORM(Object Relation Mapping) Framework 자바 객체랑 자동으로 매핑

​

mybatis.jar

​

***

​

먼저 Dynamic Webproject 생성

​

MavenProject로 컨버트

​

porm.xml파일 들어가서 dependencies 작성(필요에따라서 mvn repository에서 찾아야함, 자주쓰는 dependencies는 따로 보관하는 습관도 필요)

​

project우클릭 xml파일 만들기(config.xml)

​

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="oracle.jdbc.diriver.OracleDriver"/>
        <property name="url" value="jdbc:oracle:thin:@localhost:1521:xe"/>
        <property name="username" value="데이터베이스id"/>
        <property name="password" value="데이터베이스pw"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="mapper.xml"/><!--package 안에 안 넣어놔서 그냥 파일명 패키지 안에 있으면 com/cmw/mb/  -->
  </mappers>
</configuration>

```

Mybatis Mapper 생성 이때, 아래처럼 namespace를 본인이 쓸 namespace로 바꾸자 ~~~qqq가 약속

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="cmwqqq"></mapper>

```


Connection.java를 만들어서 라이브러리화 하자

​

```
public class Connection {

	public static void main(String[] args) {
		try {

			String resource = "config.xml";
			
			//cinfig.xml 에서 읽어낼 수 있는 도구 inputStream
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			//공장빌더 ssfb
			SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
			//					.build(inputStream);
			//공장(이공장은  빌더가 설계도를 가지고 만드는 것) ssf
			SqlSessionFactory sqlSessionFactory = sqlSessionFactoryBuilder.build(inputStream);
			//공장 문 연 것 ss
			SqlSession sqlSession = sqlSessionFactory.openSession();
			
			System.out.println("성공");
			
			String resource1 = "config.xml";
			InputStream inputStream1 = Resources.getResourceAsStream(resource1);
			SqlSessionFactory sqlSessionFactory1 = new SqlSessionFactoryBuilder().build(inputStream1);
			SqlSession ss = sqlSessionFactory1.openSession();
			
			System.out.println("성공2");
			
			

		} catch (IOException e) {
			e.printStackTrace();
		}
	}

}

```
