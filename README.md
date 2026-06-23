<!DOCTYPE html>

<html>

<head>

<title>E-Commerce Catalog</title>

<link rel="stylesheet" href="style.css">

</head>

<body>

<header>

<h1>ShopEase</h1>

<nav>

<a href="#">Home</a>

<a href="#">Products</a>

<a href="#">Contact</a>

</nav>

</header>

<h2>Products</h2>

<div id="products"></div>

<script src="script.js"></script>
[
{
"id":1,
"name":"Laptop",
"price":65000,
"image":"https://picsum.photos/200?1"
},

{
"id":2,
"name":"Phone",
"price":30000,
"image":"https://picsum.photos/200?2"
},

{
"id":3,
"name":"Headphones",
"price":2500,
"image":"https://picsum.photos/200?3"
},

{
"id":4,
"name":"Watch",
"price":5000,
"image":"https://picsum.photos/200?4"
}
]
fetch("./products.json")
  .then((response) => {
    if (!response.ok) {
      throw new Error("products.json not found");
    }

    return response.json();
  })

  .then((data) => {
    let output = "";

    data.forEach((product) => {
      output += `
        <div class="card">
          <img src="${product.image}" alt="${product.name}">
          <h3>${product.name}</h3>
          <p>₹${product.price}</p>
          <button>Buy Now</button>
        </div>
      `;
    });

    document.getElementById("products").innerHTML = output;
  })

  .catch((error) => {
    console.log(error);

    document.getElementById("products").innerHTML =
      "<h2>Error loading products</h2>";
  });
  body{

font-family:Arial;

margin:0;

}

header{

background:black;

color:white;

padding:20px;

display:flex;

justify-content:space-between;

}

nav a{

color:white;

margin:10px;

text-decoration:none;

}

#products{

display:grid;

grid-template-columns:

repeat(auto-fit,minmax(250px,1fr));

gap:20px;

padding:20px;

}

.card{

border:1px solid lightgray;

padding:20px;

text-align:center;

}

img{

width:200px;

height:200px;

object-fit:cover;

}

</body>

</html>
