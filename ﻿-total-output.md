☆DB데이터를 객체(Bean)로 출력

​

흐름:index.jsp >> HomeController.java >> ProductDAO.java+Product.java >> Mapper.java >> mapper.xml >>index.jsp(출력)

​

# 1.index.jsp 

el문으로 미리 받아올 부분을 작성(이후에 작성해도 상관x)

이미지는 제목(ㅁㅁ.jpg)만 받아옴으로 앞에 경로적어줌 

```

<table>
		<tr>
			<td>상품번호</td>
			<td>사진</td>
			<td>품명</td>
			<td>가격</td>
			<td>유통기한</td>
		</tr>

		<c:forEach var="p" items="${products }">
			<tr>
				<td>${p.p_no }</td>
				<td><img src="resources/file/${p.p_img }" width="50px"
					height="50px"></td>
				<td>${p.p_name }</td>
				<td><fmt:formatNumber value="${p.p_price }" type="currency" />
				</td>
				<td><fmt:formatDate value="${p.p_exp }" dateStyle="short" /></td>
			</tr>
		</c:forEach>

	</table>

```
​

# 2.HomeController.java

모델에서 받아오기>> 인덱스에 뿌리기

```
@Autowired
	private ProductDAO pdao;
	
	@RequestMapping(value = "/", method = RequestMethod.GET)
	public String home(HttpServletRequest request) {
		
		pdao.getAllProduct(request);
		
		return "index";
	}
```


​

​

# 3. ProductDAO.java+Product.java

메소드에서 DB데이터를 객체형태(빈)로 받아오게 만듬.

```
@Autowired
	SqlSession ss;
	
	public void getAllProduct(HttpServletRequest request) {
		
		request.setAttribute("products", ss.getMapper(Mapper.class).getAllProduct());
		
	}
package com.cmw.smb2;

import java.math.BigDecimal;
import java.util.Date;


```

```

public class Product {

	private BigDecimal p_no;
	private String p_name;
	private String p_img;
	private BigDecimal p_price;
	private Date p_exp;
	
	public Product() {
		// TODO Auto-generated constructor stub
	}

	public BigDecimal getP_no() {
		return p_no;
	}

	public void setP_no(BigDecimal p_no) {
		this.p_no = p_no;
	}

	public String getP_name() {
		return p_name;
	}

	public void setP_name(String p_name) {
		this.p_name = p_name;
	}

	public String getP_img() {
		return p_img;
	}

	public void setP_img(String p_img) {
		this.p_img = p_img;
	}

	public BigDecimal getP_price() {
		return p_price;
	}

	public void setP_price(BigDecimal p_price) {
		this.p_price = p_price;
	}

	public Date getP_exp() {
		return p_exp;
	}

	public void setP_exp(Date p_exp) {
		this.p_exp = p_exp;
	}

	public Product(BigDecimal p_no, String p_name, String p_img, BigDecimal p_price, Date p_exp) {
		super();
		this.p_no = p_no;
		this.p_name = p_name;
		this.p_img = p_img;
		this.p_price = p_price;
		this.p_exp = p_exp;
	}
	
	
	
}

```


# 4.Mapper.java

```

List<Product> getAllProduct();


```



# 5.mapper.xml

```


<select id="getAllProduct" resultType="com.cmw.smb2.Product">
		select * from product02
	</select>

```
