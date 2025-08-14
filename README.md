<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <main class="container">
        <h1>Formulario</h1>
        <div class="input-box"><input placeholder="USUARIO" type="text"></div>
        <div class="input-box"><input placeholder="EMAIL" type="email"></div>
        <div class="input-box"><input placeholder="CPF" type="number"></div>
        <button type="submit"class="login">ENTRAR</button>

    </main>
</body>
</html>

CSS:
body{
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: url(https://static.vecteezy.com/ti/gratis-vektor/p2/2835664-dunkelroterhintergrund-mit-gebogenen-linien-nagelneue-bunte-illustration-mit-verbogenen-linien-schablone-fur-handys-vektor.jpg);
}
.container{
    width: 420px;
    background-color: rgb(0, 0, 0);
    border: 2px solid white;
    border-radius: 10px;
    color: white;
    padding: 30px 40px;
}
.container h1{
    font-size: 40px;
    text-align: center;
}
.input-box{
    width: 100%;
    height: 50px;
    margin: 30px 0;

}
.input-box input{
    color:rgb(255, 255, 255);
    width: 350px;
    height: 5px;
    outline: none;
    font-size: 15px;
    border: 2px solid white;
    background-color: black;
    border-radius: 40px;
    padding: 20px 45px 20px 20px;
}
.input-box input::placeholder{
    color: rgb(128, 124, 124);
}
.login{
    width: 100%;
    height: 50px;
    background-color: white;
    border: none;
    border-radius: 40px;
    cursor: pointer;
    font-size: 15px;
    color: black;
}
.login:hover{
    background-color: rgb(116, 112, 112);
}
