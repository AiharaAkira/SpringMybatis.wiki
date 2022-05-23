흐름: input.jsp >> HomeController.java >> M.java >> Bean.java >> output.jsp

​

​

# 1.input.jsp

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

	<form action="calc.do">
		값1:<input name="x">
		값2:<input name="y">
		<button>계산</button>
	</form>

</body>
</html>

```

# 2.HomeController.java 

calc.do (계산해서 attribute 보내는)모델로 이동

​

private M m은 Autowired 어노테이션!

form에 있는 name이랑 bean에 있는 이름이랑 같아야함


```

package com.cmw.springmvc;

import javax.servlet.http.HttpServletRequest;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;

@Controller
public class HomeController {
	@Autowired
	private M m;
	// 11_SpringMvc

	// v=x,y
	// calc.do
	// 모델 거쳐서 결과페이지에 +,- 결과 값 출력

	@RequestMapping(value = "/", method = RequestMethod.GET)
	public String home() {

		return "input";
	}

	@RequestMapping(value = "/calc.do", method = RequestMethod.GET)
	public String home(Bean b, HttpServletRequest request) {
		m.calc(b, request);

		return "output";
	}

}

```

# 3.M.java, Bean.java

클래스위에 Service 어노테이션


```

package com.cmw.springmvc;

import javax.servlet.http.HttpServletRequest;

import org.springframework.stereotype.Service;


//xml 에 빈등록
@Service
public class M {
	public void calc(Bean b, HttpServletRequest request) {
		
		int x = b.getX();
		int y = b.getY();
		
		request.setAttribute("r", (x+y));
		
	}
}
package com.cmw.springmvc;

public class Bean {
	private int x;
	private int y;
	
	public Bean() {
		// TODO Auto-generated constructor stub
	}
	
	public int getX() {
		return x;
	}
	public void setX(int x) {
		this.x = x;
	}
	public int getY() {
		return y;
	}
	public void setY(int y) {
		this.y = y;
	}
	public Bean(int x, int y) {
		super();
		this.x = x;
		this.y = y;
	}
	
	
	
}

```


# 4.output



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

	합은 ${r}

</body>
</html>


```

