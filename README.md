# T-y-T-B-o-Cocoon
Caffe 
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cocoon Cà Phê Đắk Lắk</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  background: #f6f1eb;
}

header {
  background: #5c3d2e;
  color: white;
  text-align: center;
  padding: 25px;
}

.hero img {
  width: 100%;
}

.container {
  max-width: 1000px;
  margin: auto;
  padding: 20px;
}

h2 {
  color: #5c3d2e;
}

.product {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.product img {
  width: 100%;
  border-radius: 10px;
}

.price {
  color: #d32f2f;
  font-size: 22px;
  font-weight: bold;
}

.old-price {
  text-decoration: line-through;
  color: gray;
}

.button {
  display: block;
  background: #8b5e3c;
  color: white;
  padding: 15px;
  text-align: center;
  border-radius: 10px;
  margin-top: 15px;
  text-decoration: none;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 15px;
}

.box {
  background: white;
  padding: 15px;
  border-radius: 10px;
  text-align: center;
}

.gallery img {
  width: 100%;
  border-radius: 10px;
}

.review {
  background: white;
  padding: 15px;
  border-radius: 10px;
  margin-top: 10px;
}

footer {
  text-align: center;
  padding: 20px;
  color: gray;
}

@media(max-width:700px){
  .product {
    grid-template-columns: 1fr;
  }
  .grid {
    grid-template-columns: 1fr;
  }
}
</style>

</head>

<body>

<header>
  <h1>Tẩy tế bào chết Cocoon</h1>
  <p>Cà phê Đắk Lắk & bơ cacao</p>
</header>

<div class="hero">
  <img src="https://images.unsplash.com/photo-1596464716127-f2a82984de30">
</div>

<div class="container">

  <!-- PRODUCT -->
  <div class="product">
    <div>
      <img src="https://product.hstatic.net/1000406063/product/cocoon-ca-phe-dak-lak_2f6e5e5d9b9a4b8f8d8c1b4bfc2f7f55.jpg">
    </div>

    <div>
      <h2>Cocoon Cà Phê Đắk Lắk</h2>
      <p>
        Tẩy tế bào chết toàn thân từ cà phê nguyên chất, giúp da sạch sâu và mịn màng hơn.
      </p>

      <p class="price">99.000đ <span class="old-price">150.000đ</span></p>

      <a class="button" href="https://shopee.vn">Mua ngay</a>
    </div>
  </div>

  <!-- BENEFITS -->
  <h2>✨ Công dụng</h2>
  <div class="grid">
    <div class="box">Làm sạch da chết</div>
    <div class="box">Giúp da mịn hơn</div>
    <div class="box">Dưỡng ẩm</div>
    <div class="box">Mùi cà phê dễ chịu</div>
    <div class="box">Không gây kích ứng</div>
    <div class="box">Dùng cho body</div>
  </div>

  <!-- INGREDIENT -->
  <h2>🌿 Thành phần</h2>
  <div class="grid">
    <div class="box">☕ Cà phê Đắk Lắk</div>
    <div class="box">🥑 Bơ cacao</div>
    <div class="box">🌱 Thành phần thiên nhiên</div>
  </div>

  <!-- GALLERY -->
  <h2>📸 Hình ảnh sản phẩm</h2>
  <div class="grid gallery">
    <img src="https://images.unsplash.com/photo-1600180758890-6b94519a8ba6">
    <img src="https://images.unsplash.com/photo-1585386959984-a4155224a1ad">
    <img src="https://images.unsplash.com/photo-1598514982476-2d9d3e45e1c4">
  </div>

  <!-- REVIEW -->
  <h2>⭐ Đánh giá</h2>

  <div class="review">
    <b>Ngọc Anh:</b> Dùng xong da mịn hẳn luôn, mùi cà phê thích cực 😍
  </div>

  <div class="review">
    <b>Minh Khánh:</b> Giá ổn, dùng ok, không bị rát như mấy loại khác.
  </div>

  <div class="review">
    <b>Lan:</b> Không phải thần thánh nhưng dùng đều thấy cải thiện.
  </div>

</div>

<footer>
  © 2026 Cocoon Demo Website
</footer>

</body>
</html>
