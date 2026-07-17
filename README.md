index.html<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Fresh Sourdough Loaves</title>

<link rel="stylesheet" href="style.css">

</head>


<body>


<header>

<div class="logo-area">

<div class="logo-text">
Fresh Sourdough Loaves
</div>

<div class="wheat">
🌾 🌾
</div>

<img 
src="images/classic-loaf.jpg" 
alt="Fresh sourdough loaf"
class="logo-loaf">

</div>


<nav>

<a href="#products">Loaves</a>
<a href="#about">About</a>
<a href="#contact">Contact</a>

<button onclick="openCart()">
🛒 Cart
</button>

</nav>

</header>





<section class="hero">

<h1>
Fresh Sourdough Loaves
</h1>

<p>
Small-batch sourdough baked with patience and care.
</p>

<a href="#products">

<button>
Shop Our Loaves
</button>

</a>


</section>





<section id="products" class="products">


<h2>
Our Loaves
</h2>




<div class="product-grid">



<div class="card">

<img src="images/classic-loaf.jpg">

<h3>
Mini Mini Classic Sourdough
</h3>

<p>
Our smallest sourdough loaf, perfect for trying fresh homemade sourdough.
</p>

<h4>
$3.00
</h4>

<button onclick="addToCart('Mini Mini Classic Sourdough',3)">
Add To Cart
</button>

</div>





<div class="card">

<img src="images/classic-loaf.jpg">

<h3>
Mini Classic Sourdough
</h3>

<p>
A slightly larger loaf with a golden crust and soft flavorful center.
</p>

<h4>
$5.00
</h4>

<button onclick="addToCart('Mini Classic Sourdough',5)">
Add To Cart
</button>

</div>





<div class="card">

<img src="images/classic-loaf.jpg">

<h3>
Classic Sourdough Loaf
</h3>

<p>
Our full-size sourdough loaf, naturally fermented and baked fresh.
</p>

<h4>
$9.00
</h4>

<button onclick="addToCart('Classic Sourdough Loaf',9)">
Add To Cart
</button>

</div>





<div class="card">

<img src="images/blueberry-lemon.jpg">

<h3>
Blueberry Lemon Mini Mini Sourdough
</h3>

<p>
A bright sourdough loaf made with blueberries and lemon.
</p>

<h4>
$5.00
</h4>

<button onclick="addToCart('Blueberry Lemon Mini Mini Sourdough',5)">
Add To Cart
</button>

</div>





<div class="card coming">

<h3>
🎁 Sample Box
</h3>

<p>
Launching soon! Four Mini Mini loaves with different flavors.
</p>

<h4>
Coming Soon
</h4>

<button disabled>
Launching Soon
</button>

</div>





<div class="card coming">

<h3>
✨ Custom Sourdough Loaves
</h3>

<p>
Custom Mini Mini, Mini, and Classic loaf options coming soon.
</p>

<h4>
Coming Soon
</h4>

<button disabled>
Launching Soon
</button>

</div>



</div>


</section>






<section id="about" class="about">

<h2>
Made With Patience. Baked With Care.
</h2>


<p>
Every loaf is handmade in small batches using a carefully maintained sourdough starter.
</p>


</section>






<section id="contact" class="contact">

<h2>
Contact
</h2>


<p>
Questions or special requests?
</p>


<p>
Email: your@email.com
</p>


</section>







<div id="cartstyle.css*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}


body{

    font-family:'Georgia', serif;

    background:#faf4e8;

    color:#4b3423;

}


/* Header */

header{

    display:flex;

    justify-content:space-between;

    align-items:center;

    padding:25px 50px;

    background:#fffaf1;

}



.logo-area{

    text-align:center;

}



.logo-text{

    font-family:'Georgia',serif;

    font-size:38px;

    font-weight:bold;

    letter-spacing:1px;

    transform:rotate(-2deg);

}



.wheat{

    font-size:25px;

}



.logo-loaf{

    width:90px;

    border-radius:50%;

    margin-top:5px;

}



nav{

    display:flex;

    align-items:center;

    gap:20px;

}



nav a{

    text-decoration:none;

    color:#4b3423;

    font-weight:bold;

}



button{

    background:#9b6337;

    color:white;

    border:none;

    padding:12px 25px;

    border-radius:30px;

    cursor:pointer;

    font-size:16px;

}



button:hover{

    background:#754624;

}





/* Hero */

.hero{

    min-height:450px;

    display:flex;

    flex-direction:column;

    justify-content:center;

    align-items:center;

    text-align:center;


    background:

    linear-gradient(
    rgba(250,244,232,.65),
    rgba(250,244,232,.65)
    ),

    url("images/classic-loaf.jpg");


    background-size:cover;

    background-position:center;

}



.hero h1{

    font-size:60px;

    margin-bottom:20px;

}



.hero p{

    font-size:22px;

    margin-bottom:30px;

}





/* Products */

.products{

    padding:60px 40px;

    text-align:center;

}



.products h2{

    font-size:45px;

    margin-bottom:40px;

}



.product-grid{

    display:flex;

    flex-wrap:wrap;

    justify-content:center;

    gap:30px;

}



.card{

    background:white;

    width:300px;

    padding:25px;

    border-radius:25px;

    box-shadow:0 8px 20px rgba(0,0,0,.12);

}



.card img{

    width:100%;

    height:220px;

    object-fit:cover;

    border-radius:20px;

}



.card h3{

    margin:15px 0;

    font-size:24px;

}



.card p{

    line-height:1.5;

}



.card h4{

    font-size:24px;

    margin:15px;

}



.coming{

    opacity:.75;

}





/* About */

.about,
.contact{

    padding:60px 30px;

    text-align:center;

}



.about h2,
.contact h2{

    font-size:40px;

    margin-bottom:20px;

}





/* Cart */

.cart-box{

    position:fixed;

    right:20px;

    top:100px;

    width:350px;

    background:white;

    padding:25px;

    border-radius:25px;

    box-shadow:0 10px 30px rgba(0,0script.jslet cart = [];


function addToCart(name, price){


    cart.push({

        name:name,

        price:price

    });


    updateCart();


    alert(name + " added to cart!");

}





function updateCart(){


    let cartItems = document.getElementById("cart-items");


    let subtotal = 0;


    if(cart.length === 0){

        cartItems.innerHTML = "Your cart is empty.";

    } else {


        cartItems.innerHTML = "";


        cart.forEach((item)=>{


            subtotal += item.price;


            cartItems.innerHTML +=

            `
            <p>
            ${item.name} - $${item.price.toFixed(2)}
            </p>
            `;


        });


    }



    let tax = subtotal * 0.06;


    let total = subtotal + tax;



    document.getElementById("subtotal").innerHTML =
    subtotal.toFixed(2);



    document.getElementById("tax").innerHTML =
    tax.toFixed(2);



    document.getElementById("total").innerHTML =
    total.toFixed(2);



}






function openCart(){


    document.getElementById("cart").style.display="block";


}






function closeCart(){


    document.getElementById("cart").style.display="none";


}

