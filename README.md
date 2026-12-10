# Django Polls - SUTT Task 1.5

A polls app built by following the official Django tutorial ("Writing your first Django app", Parts 1–8). People can view poll questions, vote on them and see the results. Admins can manage questions and choices through the Django admin.

## How to run

```
python -m venv venv
venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then open http://127.0.0.1:8000/polls/

---

## How the Web Works

### 1. What actually happens, step by step, when you type a URL into your browser and hit Enter?

- The browser reads the URL (protocol `https`). The browser asks a DNS server to turn the domain name into an IP address. It opens a TCP connection to that IP. Since it's `https`, it also does a TLS handshake so the connection is encrypted. The browser sends an HTTP request. The server's code (Django) processes it and sends back an HTTP response. The browser reads the HTML and sends more requests for CSS, images and JS, and draws the page.

### 2. What are the client and the server, and how do they talk to each other?

- The client is whatever sends the request. Usually that's the browser, but it can also be an app or a tool like `curl`. It sends a request to the server. The server is the computer or program which listens for requests and sends responses. They talk to each other using HTTP, over the internet. The client always starts. It sends a request, and the server replies with a response.

### 3. What is HTTP? What's inside a request and a response?

- HTTP is HyperText Transfer Protocol. It is a set of rules (a protocol) for how clients and servers format their messages to each other.
- A request contains a method (GET/POST), the path, headers (extra info like cookies) and an optional body.
- A response contains a status code (200, 404, etc.), headers and a body. The body is often HTML, but it can also be JSON, an image, CSS and so on.

### 4. What's the difference between GET and POST, and when would you use each?

- **GET** is for asking for / reading data. Visiting a page or clicking a link is a GET. It shouldn't change anything on the server.
- **POST** is for sending data that changes something, like submitting a form, voting or signing up. The data goes in the request body.
- Voting must not be GET because links are pre-loaded, shared or crawled. This can cause accidental votes.

### 5. What do status codes like 200, 302, 404 and 500 mean?

These codes represent errors, issues or success.

- **200 – OK:** it worked. For example, the results page loading normally.
- **302 – Found:** the server is saying "go to this other URL instead." After I vote, the vote view sends back a 302 pointing to the results page, and the browser follows it with a new GET.
- **404 – Not Found:** the page doesn't exist. For example, `/polls/99/` when there's no question with id 99.
- **500 – Internal Server Error:** the server's code crashes.
- In general: **2xx** – success, **3xx** – redirect, **4xx** – client's mistake, **5xx** – server's mistake.

### 6. What jobs do HTML, CSS and JavaScript each do on a page?

- **CSS** works upon the appearance of the website. The green links and background image of my website came from the CSS file.
- **HTML** is for the content, structure and headings of the webpage.
- **JavaScript** is for the pop-ups and live updates on the webpages. It is for the interactivity of the web page. My polls app doesn't use it yet.

### 7. How does a website remember who you are between pages?

- HTTP is stateless. Each request is separate, and the server doesn't remember the last one by itself. Cookies and sessions fix this.
- **Cookie:** a small piece of data the server asks the browser to store. The browser then sends it back automatically with every request to that site.
- **Session:** the server keeps your info (like "logged in as jinit") on its own side. Django stores it in the database by default. The browser only gets a cookie with a random session ID. On each request, the server reads the ID and looks up your session.
- **Example:** when I logged into the Django admin, Django set a `sessionid` cookie. I can see it in F12 → Application → Cookies. That's why I stayed logged in across admin pages. The `sessions` app in `INSTALLED_APPS` handles this.

### 8. In Django, how does a request travel through URLs, views, models and templates before a response comes back?

I am explaining it through an example. Let's take `/polls/1/`.

- Django first checks `mysite/urls.py`. The `polls/` part matches `include("polls.urls")`, so the rest of the path (`1/`) is handed to `polls/urls.py`.
- In `polls/urls.py`, `1/` matches the pattern `<int:pk>/`, so Django calls `DetailView` with `pk=1`.
- The view asks the `Question` model for the question with `pk=1`. Django turns that into an SQL query, gets the row from the database and gives it back as a `Question` object. If it doesn't exist, the view raises a 404.
- The view passes that object to the template `polls/detail.html`, which fills in the question text and choices and produces the final HTML.
- The view wraps the HTML in an `HttpResponse`, and Django sends it back to the browser.

### 9. Why did the tutorial add `{% csrf_token %}` to the voting form?

- CSRF stands for Cross-Site Request Forgery. Say I'm logged into my site and then visit some other website. That site could have a hidden form that POSTs to `/polls/1/vote/`. My browser would send my cookies along with it, so my server would think I really voted.
- `{% csrf_token %}` puts a hidden input with a random secret token inside the form. Django also keeps a matching value in a cookie.
- When the form is submitted, Django's CSRF middleware checks that the token is there and matches. Another website can't read or guess my token, so a forged request fails with **403 Forbidden**.
- That's why every POST form that sends data to my own site needs the token.
