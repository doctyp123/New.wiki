
<!DOCTYPE html>
<html>

<head>

<title> MY WEBSITE NAME WEBSITE</title>

<style>

body {
    margin: 0;
	padding: 0;
}

ul {
    list-style-type: none;
    margin: 0;
    padding: 0;
    width: 15%;
    background-color: green;
    position: fixed;
    height: 160px;
    overflow: auto;
    
}

li a {
    display: block;
    color:yellow;
 
    text-decoration: none;
    border : 1px solid white ;
    line-width: 15px;
    text-align : center ;
}

li a.active {
    background-color: red;
    
}

li a:hover:not(.active) {
    background-color: turquoise;
    color: yellow ;
}

ul ul{
    list-style-type: none;
    margin: 0;
    padding: 0;
    width: 15%;
    background-color: white;
    position: fixed;
    height: 300px;
    overflow: auto;

li li{
    display: block;
    color: #007d07;
    padding: 8px 0 8px 16px;
    text-decoration: none;
    }
    
li li a.active {
    background-color: #0b8bff;
    color: #ff0635 ;
	}
    
li li a.hover:not(active){
    background-color: #cdff17;
    color: white ;
    }
	
	
</style>

</head>

<body>

<ul>
<li><a class="active" href="#home">Home</a>
<li><a href="#gmail">Gmail</a>
<li><a href="#news">contarck</a>
<li><a href="#prophail">address</a>
</li>

<li><a href="#news">News</a>
<li><a href="#prophail">Prophail</a>
<li><a href="#news">contarck2</a>
<li><a href="#prophail">address2</a>
</li>
<li><a href="#contact">Contact</a>
<li><a href="#photo">Photo</a>
</li>
<li><a href="#about">About</a>
<li><a href="#addresh">Addresh</a>
</li>
</ul>

<div style="margin-left:20%;
padding:2px 16px;height:1000px;">

<h2>Fixed Side Nav Bar</h2>

<h3>Try to scroll this area, and 
see how the sidenav sticks 
to the page</h3>

<p>Notice that this div element 
has a left margin of 20%. This 
is because the side navigation 
is set to 20% width. If you 
remove the margin, the sidenav 
will overlay/sit on top of 
this div.</p>

  
<p>Also notice that we have set 
overflow:auto to sidenav. This 
will add a scrollbar when the 
sidenav is too long (for 
example if it has over 50 links
inside of it).</p>

  <p>Text 1</p>
  <p>Text 2</p>
  <p>Text 3</p>
  <p>Text 4</p>
  <p>Text 5</p>
  <p>Text 6</p>
  <p>Text 7</p>
  <p>Text 8</p>
  <p>Text 9</p>

</div>

</body>
</html>
