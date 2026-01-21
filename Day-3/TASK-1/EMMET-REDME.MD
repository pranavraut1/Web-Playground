# Emmet Practice (20 Examples)

## Example 1
**Before:** `!`  
**After:** Generates basic HTML5 boilerplate
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
<body>
</body>
</html>

---

## Example 2
**Before:** `div.container`  
**After:** Creates a div with class `container`
<div class="container"></div>


---

## Example 3
**Before:** `#header`  
**After:** Creates a div with id `header`
<div id="header"></div>

---

## Example 4
**Before:** `ul>li*3`  
**After:** Unordered list with 3 list items
<ul>
  <li></li>
  <li></li>
  <li></li>
</ul>

---

## Example 5
**Before:** `ol>li.item*4`  
**After:** Ordered list with 4 items having class `item`
<ol>
  <li class="item"></li>
  <li class="item"></li>
  <li class="item"></li>
  <li class="item"></li>
</ol>


---

## Example 6
**Before:** `nav>ul>li*3>a{Link $}`  
**After:** Navigation menu with numbered links
<nav>
  <ul>
    <li><a href="">Link 1</a></li>
    <li><a href="">Link 2</a></li>
    <li><a href="">Link 3</a></li>
  </ul>
</nav>

---

## Example 7
**Before:** `section>h1{Title}+p{Description}`  
**After:** Section with heading and paragraph
<section>
  <h1>Title</h1>
  <p>Description</p>
</section>

---

## Example 8
**Before:** `div.card>h2{Card Title}+p{Card content}`  
**After:** Card layout structure
<div class="card">
  <h2>Card Title</h2>
  <p>Card content</p>
</div>

---

## Example 9
**Before:** `form>input:text+input:email+button{Submit}`  
**After:** Simple form with inputs and button
<form>
  <input type="text">
  <input type="email">
  <button>Submit</button>
</form>

---

## Example 10
**Before:** `form>label{Username}+input:text^label{Password}+input:password`  
**After:** Form with labels and inputs using parent jump (^)
<form>
  <label>Username</label>
  <input type="text">
  <label>Password</label>
  <input type="password">
</form>

---

## Example 11
**Before:** `table>tr*2>td*3`  
**After:** Table with 2 rows and 3 columns
<table>
  <tr>
    <td></td><td></td><td></td>
  </tr>
  <tr>
    <td></td><td></td><td></td>
  </tr>
</table>

---

## Example 12
**Before:** `img[src=profile.jpg alt=Profile]`  
**After:** Image with attributes
<img src="profile.jpg" alt="Profile">

---

## Example 13
**Before:** `div>span{Item $}*3`  
**After:** Span elements with auto-numbered text
<div>
  <span>Item 1</span>
  <span>Item 2</span>
  <span>Item 3</span>
</div>

---

## Example 14
**Before:** `ul>li.item$*5`  
**After:** List items with numbered class names
<ul>
  <li class="item1"></li>
  <li class="item2"></li>
  <li class="item3"></li>
  <li class="item4"></li>
  <li class="item5"></li>
</ul>

---

## Example 15
**Before:** `main>section*2>h2{Section $}+p{Content $}`  
**After:** Main layout with multiple sections
<main>
  <section>
    <h2>Section 1</h2>
    <p>Content 1</p>
  </section>
  <section>
    <h2>Section 2</h2>
    <p>Content 2</p>
  </section>
</main>

---

## Example 16
**Before:** `header>h1{My Website}+nav>ul>li*3>a{Menu $}`  
**After:** Website header layout
<header>
  <h1>My Website</h1>
  <nav>
    <ul>
      <li><a href="">Menu 1</a></li>
      <li><a href="">Menu 2</a></li>
      <li><a href="">Menu 3</a></li>
    </ul>
  </nav>
</header>

---

## Example 17
**Before:** `div.row>div.col*3`  
**After:** Grid-style layout with columns
<div class="row">
  <div class="col"></div>
  <div class="col"></div>
  <div class="col"></div>
</div>

---

## Example 18
**Before:** `form#loginForm>.field>label{Email}+input:email^.field>label{Password}+input:password+button.btn{Login}`  
**After:** Login form with classes and ID
<form id="loginForm">
  <div class="field">
    <label>Email</label>
    <input type="email">
  </div>
  <div class="field">
    <label>Password</label>
    <input type="password">
    <button class="btn">Login</button>
  </div>
</form>

---

## Example 19
**Before:** `footer>p{© 2026 My Company}`  
**After:** Footer with copyright text
<footer>
  <p>© 2026 My Company</p>
</footer>

---

## Example 20
**Before:** `div.wrapper>header+main+footer`  
**After:** Complete page structure
<div class="wrapper">
  <header></header>
  <main></main>
  <footer></footer>
</div>

---


