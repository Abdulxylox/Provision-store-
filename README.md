Responsive landing page using HTML, CSS no javascript 

#HTML CONTENT 

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Features and Footer</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<section class="features">
    <h2>Key Features</h2>
    <div class="features-container">
        <div class="feature">
            <img src="e0f2909b968c413bb896865a33b51d3d.jpg" alt="Feature 1 Icon">
            <h3>Feature One</h3>
            <p>This is a short description of feature one.</p>
        </div>
        <div class="feature">
            <img src="images.png" alt="Feature 2 Icon">
            <h3>Feature Two</h3>
            <p>This is a short description of feature two.</p>
        </div>
        <div class="feature">
            <img src="Img.jpg" alt="Feature 3 Icon">
            <h3>Feature Three</h3>
            <p>This is a short description of feature three.</p>
        </div>
    </div>
</section>

<footer>
    <div class="contact-details">
     <p>Email: abdulazizlawal401@gmail.com</p>
        <p>Phone: +234 7014l3250074</p>
        <p><a href="                       
    </div>
    <div class="copyright">
        <p>&copy; 2025 All rights reserved.</p>
    </div>
</footer>

</body>
</html>

#CSS STYLING 

/* Features Section */
.features {
    padding: 2rem;
    text-align: center;
}

.features-container {
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
}

.feature {
    flex: 1 1 calc(33.333% - 1rem);
    margin: 0.5rem;
    padding: 1rem;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

.feature img {
    width: 50px;
    height: 50px;
}

@media (max-width: 768px) {
    .feature {
        flex: 1 1 100%;
    }
}

/* Footer Section */
footer {
    background-color: #333;
    color: #fff;
    padding: 2rem;
    text-align: center;
}

footer a {
    color: #fff;
    text-decoration: none;
}

footer a:hover {
    text-decoration: underline;
}

.copyright {
    margin-top: 1rem;
    font-size: 00.8rem;
}
