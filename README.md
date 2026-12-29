
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f7f8ef;
    color: #405b46;
    text-align: center;
}

header {
    background: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav a {
    text-decoration: none;
    color: #405b46;
    margin: 0 12px;
    font-weight: bold;
}

nav a:hover {
    color: #91b88b;
}

.hero {
    padding: 100px 20px;
    background: #dcebd5;
}

.hero h1 {
    font-size: 40px;
}

.btn, button {
    display: inline-block;
    background: #668c6b;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 20px;
    text-decoration: none;
    cursor: pointer;
}

.content {
    padding: 50px 8%;
}

.images, .products, .reviews {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 25px;
    margin-top: 30px;
}

.images img {
    width: 300px;
    height: 220px;
    object-fit: cover;
    border-radius: 20px;
}

.card {
    background: white;
    width: 250px;
    padding: 20px;
    border-radius: 18px;
    box-shadow: 0 4px 12px #00000010;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}

.stars {
    color: #e8b54c;
}

form {
    max-width: 450px;
    margin: 25px auto;
}

input, textarea {
    width: 100%;
    padding: 13px;
    margin: 8px 0;
    border: 1px solid #ccc;
    border-radius: 10px;
}

footer {
    background: #527b59;
    color: white;
    padding: 20px;
    margin-top: 40px;
}

@media (max-width: 600px) {
    header {
        flex-direction: column;
    }

    nav {
        margin-top: 15px;
    }
}
