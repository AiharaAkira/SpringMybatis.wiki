경로 복잡해질수있어서 config.xml과 mapper.xml은 src하위에 두자

​

기본적으로 

​

1)연결

2)mapper.xml사용준비

3)mapper.xml작성

​

# 0.bean

​

```

package com.cmw.mb;

public class Coffee {
	private String c_name;
	private int c_price;
	
	public Coffee() {
		// TODO Auto-generated constructor stub
	}

	public String getC_name() {
		return c_name;
	}

	public void setC_name(String c_name) {
		this.c_name = c_name;
	}

	public int getC_price() {
		return c_price;
	}

	public void setC_price(int c_price) {
		this.c_price = c_price;
	}

	public Coffee(String c_name, int c_price) {
		super();
		this.c_name = c_name;
		this.c_price = c_price;
	}
	
	
}

package com.cmw.mb;

public class Price {
	private int price1;
	private int price2;
	
	public Price() {
		// TODO Auto-generated constructor stub
	}

	public int getPrice1() {
		return price1;
	}

	public void setPrice1(int price1) {
		this.price1 = price1;
	}

	public int getPrice2() {
		return price2;
	}

	public void setPrice2(int price2) {
		this.price2 = price2;
	}

	public Price(int price1, int price2) {
		super();
		this.price1 = price1;
		this.price2 = price2;
	}
	
	
}


```


# 0.mapper.xml

1)조회일때는 resultType 설정 

2)사용하는 파라미터가 있을 때는 parameterType설정

3)파라미터로 2개이상의 값 사용 + Map(HashMap)사용시 parameterType="Map"

​



```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="cmwqqq">

	<select id="getAllCoffee" resultType="com.cmw.mb.Coffee">
		select * from coffee2
	</select>
	<select id="getAllCoffee_name" resultType="com.cmw.mb.Coffee" parameterType="com.cmw.mb.Coffee">
		select * from coffee2 where c_name like '%'||#{c_name}||'%' 
	</select>
	
	<select id="selectOverPrice" resultType="com.cmw.mb.Coffee" parameterType="com.cmw.mb.Coffee">
		select * from coffee2 where c_price >= #{c_price}
	</select>
	
	<select id="LowerPriceSelect" resultType="com.cmw.mb.Coffee" parameterType="Map">
		select * from coffee2 where c_price &lt;= #{price1}
	</select>
	
	<select id="selectPrice" resultType="com.cmw.mb.Coffee" parameterType="Map">
		select * from coffee2 where c_price &lt; = #{price2} and c_price &gt; = #{price1}
	</select>

	<insert id="regCoffee" parameterType="com.cmw.mb.Coffee">
		insert into coffee2 values
		(#{c_name}, #{c_price})
	</insert>

	<update id="updatePrice" parameterType="com.cmw.mb.Coffee">
		update coffee2
		set c_price
		= #{c_price}
		where c_name = #{c_name}
	</update>
	
	<update id="updateCoffee_OverPrice"  parameterType="com.cmw.mb.Price">
		update coffee2
		set c_price
		= #{price2}
		where c_price >= #{price1}
		
	</update>
	
	<update id="updateCoffee_OverPrice2"  parameterType="map">
		update coffee2
		set c_price
		= #{price2}
		where c_price >= #{price1}
		
	</update>

	<delete id="deleteCoffee" parameterType="com.cmw.mb.Coffee">
		DELETE FROM coffee2
		WHERE c_name = #{c_name}
	</delete>

</mapper>

```
​

# 1.전체조회

​

```

package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.List;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;


public class SelectMain {

	public static void main(String[] args) {
try {
			
			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();
			
			System.out.println("mb연결성공");
			
			//mybatis로 셀렉트 하면
			//jsp에서 했던 execute 실행해서 rs에 담아서 빈, 객체, arrayList에 추가 등등
			//그걸 자동으로 다 해줌
			//규칙을 따라야함
			//자바빈 멤버변수명 = db필드명
			
			//mapper.xml
			//자바 객체로 만들어서 주는데 뭘로 만들어서 줄까?
			
			//namespace.태그에 부여한 id
			
			
			
			List<Coffee> coffees =  ss.selectList("cmwqqq.getAllCoffee");
			
			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("---------------");
			}
			
		} catch (IOException e) {
			
			e.printStackTrace();
			System.out.println("mb조회실패");
			
		}

	

	}

}

```


# 2.이름으로 검색

```
package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.List;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class SelectMain2 {

	public static void main(String[] args) {
		// 이름으로 검색
		try {

			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();

			System.out.println("mb연결성공");

			Scanner sc = new Scanner(System.in);

			System.out.println("검색할 커피이름:");
			
			String name = sc.next();

			Coffee c2 = new Coffee(name, 0);

			List<Coffee> coffees = ss.selectList("cmwqqq.getAllCoffee_name",c2);

			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("---------------");
			}

		} catch (IOException e) {

			e.printStackTrace();
			System.out.println("mb연결실패");

		}

	}

}

```

# 3.입력한 가격이하의 커피 검색


```
package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class SelectMain3 {

	public static void main(String[] args) {

try {
			//입력한 가격 이하의 커피 검색
			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();
			
			System.out.println("mb연결성공");
			
			Scanner sc = new Scanner(System.in);
			System.out.println("최소가격 검색:");
			int price1 = sc.nextInt();
			
			Map<String, Integer> price = new HashMap<String, Integer>();
			price.put("price1", price1);
			
			List<Coffee> coffees = ss.selectList("cmwqqq.LowerPriceSelect",price);
			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("----------------");
			}
			sc.close();
		} catch (IOException e) {
			
			e.printStackTrace();
			System.out.println("mb연결실패");
			
		}
		
	}

}

```
# 4.~~이상~~이하 가격인 커피 검색

​

```
package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class SelectMain4 {

	public static void main(String[] args) {

		//~이상~이하 검색
		//1000~5000원인 커피들
		
try {
			
			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();
			
			System.out.println("mb연결성공");
			
			Scanner sc = new Scanner(System.in);
			System.out.println("최소가격:");
			int price1 = sc.nextInt();
			System.out.println("최대가격:");
			int price2 = sc.nextInt();
			
			Map<String, Integer> price = new HashMap<String, Integer>();
			price.put("price1", price1);
			price.put("price2", price2);
			
			List<Coffee> coffees = ss.selectList("cmwqqq.selectPrice",price);
			
			for (Coffee coffee : coffees) {
				System.out.println(coffee.getC_name());
				System.out.println(coffee.getC_price());
				System.out.println("------------");
			}
			
		} catch (IOException e) {
			
			e.printStackTrace();
			System.out.println("mb연결실패");
			
		}
		
		
	}

}

```

# 5.커피가격 수정

​

```
package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class UpdateMain {
	public static void main(String[] args) {

try {
			
			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();
			
			System.out.println("mb연결성공");
			
			//커피 가격 수정
			//입력한 그 커피만 가격 수정
			
			Scanner sc = new Scanner(System.in);
			
			System.out.println("가격 수정할 커피:");
			String name = sc.next();
			System.out.println("얼마로 수정?");
			int price = sc.nextInt();
			
			Coffee c = new Coffee(name, price);
			
			
			
			if(ss.update("cmwqqq.updatePrice", c)==1) {
				System.out.println("수정성공!");
				ss.commit();
			}else {
				System.out.println("수정실패!");
				
			}
			
		} catch (IOException e) {
			
			e.printStackTrace();
			System.out.println("mb연결실패");
			
		}
		
	}
}

```


# 6.~~원 이상의 가격인 커피들 가격 수정

```
package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class UpdateMain3 {

	public static void main(String[] args) {
		// 입력 받은 값이상의 커피들 가격을 xxx으로

		try {

			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();

			System.out.println("mb연결성공");

			Scanner sc = new Scanner(System.in);

			System.out.println("얼마 이상짜리?:");
			int price1 = sc.nextInt();
			System.out.println("얼마로 수정?");
			int price2 = sc.nextInt();

			Map<String, Integer> p = new HashMap<String,Integer>();
			p.put("price1", price1);
			p.put("price2", price2);

			if (ss.update("cmwqqq.updateCoffee_OverPrice2",p) >= 1 ) {
				System.out.println("수정성공!");
				ss.commit();
				sc.close();
			} else {
				System.out.println("수정실패!");

			}

		} catch (IOException e) {

			e.printStackTrace();
			System.out.println("mb연결실패");

		}

	}

}

```

# 7.커피등록

```
package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class InsertMain {

	public static void main(String[] args) {
try {
			
			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();
			
			System.out.println("mb연결성공");
			
			Scanner sc = new Scanner(System.in);
			System.out.println("====커피등록===");
			System.out.println("====커피명:===");
			String name = sc.next();
			System.out.println("====가격:===");
			int price = sc.nextInt();
			
			Coffee c = new Coffee(name, price);
			
			if(ss.insert("cmwqqq.regCoffee", c)==1) {
				System.out.println("커피등록성공!");
				ss.commit();
			}else {
				System.out.println("커피등록실패!");
				
			}
			
			
			
		} catch (IOException e) {
			
			e.printStackTrace();
			System.out.println("mb연결실패");
			
		}

	}

}

```

# 8.커피삭제

```

package com.cmw.mb;

import java.io.IOException;
import java.io.InputStream;
import java.util.Scanner;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

public class DeleteMain {

	public static void main(String[] args) {

try {
			
			String resource = "config.xml";
			InputStream inputStream;
			inputStream = Resources.getResourceAsStream(resource);
			SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
			SqlSession ss = sqlSessionFactory.openSession();
			
			System.out.println("mb연결성공");
			
			Scanner sc = new Scanner(System.in);
			
			System.out.println("삭제할 커피 이름:");
			String name = sc.next(); 
			int price = 0;
			
			Coffee c = new Coffee(name, price);
			
			if(ss.delete("cmwqqq.deleteCoffee",c)==1) {
				System.out.println("삭제성공");
				ss.commit();
			}else {
				System.out.println("삭제실패");
				
			}
			
			
		} catch (IOException e) {
			
			e.printStackTrace();
			System.out.println("mb연결실패");
			
		}
		
	}

}

```
​