Welcome to the eStore_1391042 wiki!

products페이지에 product내용을 불러오듯이 product의 id값을 가지고 불러오는 형식을 사용했습니다.

생산품아이디를 경로로 들어가기때문에 @RequestMapping의 값이 "/viewProduct/{productId}"가되고 이렇게 경로로 들어가게되면
그값들이 불려집니다.

이 클래스내부의 함수는 admincontroller의 updateproduct와 같이 선택경로의 제품id를 참조하여 제품 내용들을 가져오기때문에

viewProduct의 컨트롤함수는 아래와 같이나올 수 있습니다.

        @RequestMapping("/viewProduct/{productId}")
	public String viewProduct(@PathVariable int productId, Model model) {
		
		Product product = productService.getProductById(productId);
		model.addAttribute("product", product); 
                return "viewProduct";     
	}

getProductById는 updateProduct컨트롤러에 사용된 getProductById를 그대로 사용합니다.

제품 서비스 함수는 DAO를 호출하기위해 필요한 경로로 단지 아래와 같은 DAO함수를 호출하는 용도로 사용됩니다.
	public Product getProductById(int id) {
	
		return productDao.getProductById(id);
	}




제품DAO 즉 DB에서 내용을 꺼내오기위해 불려진 getProductById함수의 경우 링크상에주었던 id값을 토대로 가져옵니다.
	public Product getProductById(int id) {

		String sqlStatement = "select * from product where id = ?"; // id value search
                //위와같이 sql문을 만들어 뽑아오고자하는 제품을 id(기본키)와 일치하는 값을 찾습니다.
		return jdbcTemplate.queryForObject(sqlStatement, new Object[] { id }, new RowMapper<Product>() {
                //위와같이 찾은값을 하나의 Object로 생성하고 아래와같이 제품의 내용을 하나하나 전부 가져옵니다.
			@Override
			public Product mapRow(ResultSet rs, int rowNum) throws SQLException {

				Product product = new Product();

				product.setId(rs.getInt("id"));
				product.setName(rs.getString("name"));
				product.setCategory(rs.getString("category"));
				product.setPrice(rs.getInt("price"));
				product.setManufacturer(rs.getString("manufacturer"));
				product.setUnitInStock(rs.getInt("unitInStock"));
				product.setDescription(rs.getString("description"));

				return product;
			}
		});
	}

이러한 getProductById함수를통해 가져온값들을 viewProduct를 통해 불러옵니다.


아래와같은코드로 불러온 제품의 내용들을 출력하고 제품이름과 같은 이름으로 이미지파일을 참조하여 제품의 그림을 참조합니다.
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%@ taglib uri="http://www.springframework.org/tags/form" prefix="sf"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>

<div class="container-fluid">

	<h1>Product Detail</h1>
	<p>Here is the detail information of the product!!.</p>

	<div class="row">

		<div class="col-md-6">
			<c:set var="imageFilename"
				value="/resources/images/${product.name}.PNG" />
			<img src="<c:url value="${imageFilename}" />" alt="image"
				style="width: 80%" />
		</div>

		<div class="col-md-5">
			<h3>${product.name}</h3>
			<h4>${product.description}</h4>
			<div class="row">
			<div class="col-md-3" style="font-weight: bold; font-size: 2.0em;">Manufacturer: ${product.manufacturer}</div>
			</div>
			<div class="row">
			<div class="col-md-3" style="font-weight: bold; font-size: 2.0em;">Category: ${product.category}</div>
			</div>
			<div class="row">
			<div class="col-md-3" style="font-weight: bold; font-size: 2.0em;">${product.price}</div>
			<div class="col-md-4" style="font-weight: bold; font-size: 2.0em;">원</div>
			</div>
		</div>

	</div>

</div>