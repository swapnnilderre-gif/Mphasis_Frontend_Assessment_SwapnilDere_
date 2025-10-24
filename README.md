# Mphasis_Frontend_Assessment_SwapnilDere_
Answers of my technizal based coding round 

Create a simple HTML registration form with fields for Name, Email, Password, and Submit button.

Answer:

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Registration Form</title>
</head>
<body>
  <h2>Registration Form</h2>
  <form>
    <label>Name:</label>
    <input type="text" name="name" required><br><br>

    <label>Email:</label>
    <input type="email" name="email" required><br><br>

    <label>Password:</label>
    <input type="password" name="password" required><br><br>

    <button type="submit">Submit</button>
  </form>
</body>
</html>

2️⃣ Question:

Design a basic table that displays employee details (Name, ID, Department, Salary).

Answer:

<table border="1">
  <tr>
    <th>Name</th>
    <th>ID</th>
    <th>Department</th>
    <th>Salary</th>
  </tr>
  <tr>
    <td>John Doe</td>
    <td>101</td>
    <td>IT</td>
    <td>$5000</td>
  </tr>
  <tr>
    <td>Jane Smith</td>
    <td>102</td>
    <td>HR</td>
    <td>$4500</td>
  </tr>
</table>


Build a navigation menu with links to “Home”, “About”, “Services”, and “Contact Us”.

Answer:

<nav>
  <ul style="list-style:none; display:flex; gap:20px;">
    <li><a href="#">Home</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Services</a></li>
    <li><a href="#">Contact Us</a></li>
  </ul>
</nav>


Create an HTML page with 5 images displayed in a single row and make each image clickable (opens a new tab).

Answer:

<div style="display:flex; gap:10px;">
  <a href="https://example.com" target="_blank"><img src="img1.jpg" width="100"></a>
  <a href="https://example.com" target="_blank"><img src="img2.jpg" width="100"></a>
  <a href="https://example.com" target="_blank"><img src="img3.jpg" width="100"></a>
  <a href="https://example.com" target="_blank"><img src="img4.jpg" width="100"></a>
  <a href="https://example.com" target="_blank"><img src="img5.jpg" width="100"></a>
</div>


Design a simple portfolio page layout with sections: Header, About, Projects, and Contact.

Answer:

<header><h1>My Portfolio</h1></header>

<section id="about">
  <h2>About</h2>
  <p>Frontend Developer passionate about web design.</p>
</section>

<section id="projects">
  <h2>Projects</h2>
  <p>Project 1, Project 2...</p>
</section>

<section id="contact">
  <h2>Contact</h2>
  <p>Email: example@mail.com</p>
</section>


Write CSS to center a div both vertically and horizontally using Flexbox.

Answer:

.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}


Create a responsive grid layout with 3 columns on desktop and 1 column on mobile.

Answer:

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

@media (max-width: 600px) {
  .grid {
    grid-template-columns: 1fr;
  }
}


Style a button with hover effects (color change and shadow).

Answer:

<button class="btn">Hover Me</button>

<style>
.btn {
  background-color: #3498db;
  color: white;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  transition: 0.3s;
}
.btn:hover {
  background-color: #2980b9;
  box-shadow: 0 4px 8px rgba(0,0,0,0.3);
}
</style>


Create a CSS animation that makes a box move from left to right continuously.

Answer:

<div class="box"></div>

<style>
.box {
  width: 50px;
  height: 50px;
  background: red;
  position: relative;
  animation: move 3s linear infinite;
}
@keyframes move {
  0% { left: 0; }
  100% { left: 100%; }
}
</style>


Design a card component with an image, title, description, and “Read More” button using only HTML & CSS.

Answer:

<div class="card">
  <img src="image.jpg" alt="Card Image">
  <h3>Card Title</h3>
  <p>This is a description of the card.</p>
  <button>Read More</button>
</div>

<style>
.card {
  width: 250px;
  border: 1px solid #ccc;
  border-radius: 10px;
  padding: 15px;
  text-align: center;
}
.card img {
  width: 100%;
  border-radius: 10px;
}
.card button {
  background: #3498db;
  color: white;
  border: none;
  padding: 8px 15px;
  margin-top: 10px;
}
</style>


Write a function to find the largest number in an array.

Answer:

function findLargest(arr) {
  return Math.max(...arr);
}
console.log(findLargest([2, 45, 12, 67, 34]));


Create a click counter that increases the count every time a button is clicked.

Answer:

<button onclick="countClicks()">Click Me</button>
<p id="display">0</p>

<script>
let count = 0;
function countClicks() {
  count++;
  document.getElementById('display').innerText = count;
}
</script>


Write a script to change the background color of a page every time a button is clicked.

Answer:

<button onclick="changeColor()">Change Color</button>

<script>
function changeColor() {
  document.body.style.backgroundColor =
    '#' + Math.floor(Math.random() * 16777215).toString(16);
}
</script>


Make a form validation script that ensures all fields are filled before submission.

Answer:

<form onsubmit="return validateForm()">
  <input type="text" id="name" placeholder="Name">
  <input type="email" id="email" placeholder="Email">
  <input type="password" id="password" placeholder="Password">
  <button type="submit">Submit</button>
</form>

<script>
function validateForm() {
  let name = document.getElementById("name").value;
  let email = document.getElementById("email").value;
  let pass = document.getElementById("password").value;
  if (!name || !email || !pass) {
    alert("All fields must be filled!");
    return false;
  }
  return true;
}
</script>


Write a function that takes a string and counts the number of vowels in it.

Answer:

function countVowels(str) {
  return (str.match(/[aeiou]/gi) || []).length;
}
console.log(countVowels("Frontend Developer"));


Create a simple React component that displays “Hello, [Your Name]!”.

Answer:

import React from 'react';

function Greeting() {
  const name = "John";
  return <h1>Hello, {name}!</h1>;
}

export default Greeting;


Build a React counter component with “+” and “–” buttons.

Answer:

import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h2>{count}</h2>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(count - 1)}>-</button>
    </div>
  );
}

export default Counter;


Create a React form component with Name and Email fields, and display the input values below when submitted.

Answer:

import React, { useState } from 'react';

function UserForm() {
  const [form, setForm] = useState({ name: '', email: '' });

  const handleChange = e => setForm({ ...form, [e.target.name]: e.target.value });

  const handleSubmit = e => {
    e.preventDefault();
    alert(`Name: ${form.name}\nEmail: ${form.email}`);
  };

  return (
    <div>
      <form onSubmit={handleSubmit}>
        <input name="name" placeholder="Name" onChange={handleChange} />
        <input name="email" placeholder="Email" onChange={handleChange} />
        <button type="submit">Submit</button>
      </form>
      <p>Name: {form.name}</p>
      <p>Email: {form.email}</p>
    </div>
  );
}

export default UserForm;
