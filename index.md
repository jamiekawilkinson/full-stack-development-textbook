---
layout: default
title: Foundations of Full-Stack Development
---

<header markdown="1">


# Foundations of Full-Stack Development


A beginner’s guide to how applications work. Have you ever clicked “Place order” on a website and wondered what happens next? Several parts of the application work together to make that simple action possible.

</header>

<section id="what" markdown="1">


## What is full-stack development?


It means building both sides of an application, and connecting them so they work as one. The front end is the part users interact with. The back end handles the processing behind the scenes.


A full-stack developer understands how these layers communicate, and how a change in one can affect the other. The goal is a complete application that is efficient, secure and easy to use.

</section>

<section id="ends" markdown="1">


## The layers

<div class="grid">
<div class="box f"><h3>Front end</h3><p>The user-facing side, usually running in the user’s browser or on their device. On a checkout page:</p>
<dl><dt>HTML: structure and content</dt><dd>The heading, product name and price.</dd><dt>CSS: styling and layout</dt><dd>The colors, spacing and button design.</dd><dt>JavaScript: behavior and interactivity</dt><dd>What happens when you click.</dd></dl></div>
<div class="box b"><h3>Back end</h3><p>The server receives requests and applies the application’s business rules. It can check inventory, update a database and talk to other systems.</p>
<p>APIs allow systems to exchange requests and responses.</p><p>Common languages include C#, Python and Ruby.</p></div>
<div class="box d"><h3>Database</h3><p>Stores data and returns it when the server asks, such as the record of an order.</p></div>
</div>
</section>

<section id="order" markdown="1">


## Follow an order


You’re buying a wireless mouse for $24.00 and you select “Place order.”

<ol class="flow">
<li class="f"><strong>Step 1: The front end sends a request</strong>The browser takes the relevant information and asks the server to create an order. The database hasn’t been contacted yet.</li>
<li class="b"><strong>Step 2: The server processes the request</strong>It checks that the order is valid, confirms the item is available and verifies the price. Then it accesses the database to retrieve or update records.</li>
<li class="d"><strong>Step 3: The database returns a result</strong>It saves the order and sends the order ID and confirmation back to the server.</li>
<li class="f"><strong>Step 4: You see the result</strong>The server sends a response, and the screen shows “Order confirmed, Order #1042.”</li>
</ol>

One click becomes a complete request and response cycle.

</section>

<section id="cycle" markdown="1">


## The request-response cycle in action


Here is a second example: a student views their grades on an online learning platform.

<ol class="flow">
<li class="f"><strong>1. Front end: the student clicks the button</strong>On the student portal, Alex sees “Welcome, Alex” and selects “View My Grades.”</li>
<li class="f"><strong>2. Front end to back end: request grades</strong>The portal asks the application server for Alex’s grades.</li>
<li class="b"><strong>3. Back end to database: query the database</strong>The server processes the request by verifying identity and checking permissions. Then it queries the database.</li>
<li class="d"><strong>4. Database to back end: return records</strong>The grades table finds the matching records for Alex and returns them.</li>
<li class="b"><strong>5. Back end to front end: send the response</strong>The server prepares the response by formatting the grade records and sending them to the portal.</li>
<li class="f"><strong>6. Front end: grades displayed</strong>The portal shows Web Development at 92% and Python Basics at 88%.</li>
</ol>

One click triggers a conversation between every layer of the application.

</section>

<section id="pillars" markdown="1">


## The three pillars


A full-stack application needs more than a working front end and back end.

<div class="grid">
<div class="box f"><h3>Technical foundation</h3><p>How do we build and connect the application?</p>
<dl><dt>Technical competency</dt><dd>Do I understand how each layer of the application works?</dd><dt>System integration</dt><dd>Do all layers work together seamlessly?</dd></dl></div>
<div class="box d"><h3>System quality</h3><p>How do we ensure efficient, secure operation?</p>
<dl><dt>Performance</dt><dd>Does the application operate quickly and efficiently?</dd><dt>Security</dt><dd>Is it protected from threats and unauthorized access?</dd></dl></div>
<div class="box b"><h3>User experience</h3><p>How do we meet diverse user needs?</p>
<dl><dt>Accessibility</dt><dd>Can everyone use the application, regardless of their abilities?</dd><dt>Responsiveness</dt><dd>Can it adapt to different devices and screen sizes?</dd></dl></div>
</div>

Together, these support complete, reliable, user-centered applications. In our checkout, the order must be processed accurately and securely, and work on a phone or a desktop.

</section>

<section id="check" markdown="1">


## Quick knowledge checks


Think like a full-stack developer. Choose your answer first, then reveal it.


### 1. Apply: the order


A customer clicks “Place order.” Which layer should verify the price before saving the order?

<ol type="A"><li>Front end: displays the order and collects user input</li><li>Back end: processes and validates the request</li><li>Database: stores and returns order data</li></ol>
<details><summary>Show the answer</summary><p><b>B, the back end.</b> Front-end checks improve the experience, but server-side validation is essential. The server must verify the price independently before saving it.</p></details>


### 2. Remember: a core technology


Which front-end technology defines the structure and content of a web page?

<ol type="A"><li>CSS (example: styles.css)</li><li>JavaScript (example: script.js)</li><li>HTML (example: index.html)</li></ol>
<details><summary>Show the answer</summary><p><b>C, HTML.</b> HTML provides structure and content, CSS handles styling and layout, and JavaScript adds behavior and interactivity.</p></details>


### 3. Understand: a design principle


Why should a checkout page adapt its layout to different screen sizes?

<ol type="A"><li>Usable layouts: customers can navigate on phones and desktops.</li><li>Faster processing: the database saves orders more quickly.</li><li>Data protection: payment data is protected from unauthorized access.</li></ol>
<details><summary>Show the answer</summary><p><b>A, usable layouts.</b> Adapting to different devices and screen sizes is responsiveness, part of the user experience pillar.</p></details>


### 4. Analyze: diagnose the flow


The browser receives a successful order response, but the page does not update. What should you inspect?

<ol type="A"><li>Request handling: how the server receives the order request.</li><li>Database storage: how the database saves the order.</li><li>Response rendering: how the front end displays the server’s response.</li></ol>
<details><summary>Show the answer</summary><p><b>C, response rendering.</b> The response arrived successfully, so the problem is in how the front end displays it.</p></details>


### 5. Create: design a model


A cashier scans an item’s UPC at the register to look up its name and price. Sketch a model that shows how this lookup works:

<ol><li><b>Identify the layers:</b> show the cashier, front end, back end and database.</li><li><b>Map the flow:</b> use labeled arrows to show the request and response.</li><li><b>Show the result:</b> include the data sent, the data returned and the display.</li></ol>
<details><summary>Show an example answer: item lookup by UPC</summary>
<p>One possible request-response cycle for a point-of-sale (POS) system.</p>
<ol class="flow">
<li class="f"><strong>1. POS terminal: the cashier scans the UPC</strong>The terminal reads UPC 012345678905.</li>
<li class="f"><strong>2. Request to the application server</strong>The terminal sends the UPC.</li>
<li class="b"><strong>3. Query the product catalog</strong>The server processes the request: it validates the UPC, then looks up the product by UPC.</li>
<li class="d"><strong>4. Return the item record</strong>The catalog finds the matching record, for a Notebook at $3.49, and returns it.</li>
<li class="b"><strong>5. Send the response</strong>The server formats the item details and returns the result to the POS.</li>
<li class="f"><strong>6. Display item details</strong>The register shows the item name and price returned by the server.</li>
</ol></details>
</section>

<footer markdown="1">


## How the stack fits together


The front end captures input and presents information. The back end processes and validates. The database stores and returns data.


**Next lesson:** Create a Full-Stack Project Plan Repository on GitHub. Then we’ll explore full-stack development best practices.

</footer>
