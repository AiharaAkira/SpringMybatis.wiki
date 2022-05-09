# <view>

☆☆☆bean의 속성이 폼의 name과 같아야함!☆☆☆

흐름 : view >> controller >> model >> bean >> view

```

<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>


	<h1>입력페이지</h1>
	<form action="calc.do">
		<input name="a">
		<input name="b">
		<button>계산</button>
		
	</form>
	
	<h1>Test</h1>
	<form action="item.purchase">
		상품가격:<input name="price">
		수량:<input name="cnt">
		<button>계산</button>
		
	</form>
	
	
</body>
</html>

```

# <controller>


```

package com.cmw.springmvc2;

import javax.servlet.http.HttpServletRequest;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;

@Controller
public class HomeController {

	@RequestMapping(value = "/", method = RequestMethod.GET)
	public String home() {

		return "input";
	}

	@RequestMapping(value = "/calc.do1", method = RequestMethod.GET)
	public String aaa(HttpServletRequest request) {

		int a = Integer.parseInt(request.getParameter("a"));
		int b = Integer.parseInt(request.getParameter("b"));

		System.out.println("a+b=" + (a + b));

		return "input";
	}

	// 2)Sptring

/*	@RequestMapping(value = "/calc.do", method = RequestMethod.GET)
	public String bbb(@RequestParam(value = "a") int aaa, @RequestParam(value = "b") int bbb) {


		System.out.println("a+b=" + (aaa + bbb));

		return "input";
	}*/
	
	//3)스프링 스타일(객체 형태)- 최종형태
	
	@RequestMapping(value = "/calc.do", method = RequestMethod.GET)
	public String bbb(Data d) {


		System.out.println("a+b=" + (d.getA() + d.getB()));

		return "input";
	}
	
	@RequestMapping(value = "/item.purchase", method = RequestMethod.GET)
	public String itemPurchase(Bean b, HttpServletRequest request) {


		Calc.calc(b, request);
		

		return "output";
	}
	
	

}
```

# <Calc>

```
package com.cmw.springmvc2;

import javax.servlet.http.HttpServletRequest;

public class Calc {

	public static void calc(Bean b, HttpServletRequest request) {
		
		System.out.println("상품가격:" + (b.getPrice()));
		System.out.println("상품갯수:" + (b.getCnt()));
		System.out.println("총상품가격:" + (b.getPrice() * b.getCnt()));
		
		request.setAttribute("r", b.getPrice() * b.getCnt());
		
		
	}

}
```

# <Bean>

```
package com.cmw.springmvc2;
	
public class Bean {
	private int price;
	private int cnt;
	
	public Bean() {
		// TODO Auto-generated constructor stub
	}
	
	public int getPrice() {
		return price;
	}
	
	public void setPrice(int price) {
		this.price = price;
	}
	
	public int getCnt() {
		return cnt;
	}
	
	public void setCnt(int cnt) {
		this.cnt = cnt;
	}
	
	public Bean(int price, int cnt) {
		super();
		this.price = price;
		this.cnt = cnt;
	}
	
	
}
```

# <view>
```

<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

<h1>총구매비용: ${r}</h1>

</body>
</html>

```