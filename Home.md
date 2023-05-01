Welcome to the Decodificador-de-Texto wiki!

<!DOCTYPE html>
<html lang="pt-BR">
   <head>
      <meta charset="UTF-8">
      <meta http-equiv="X-UA-Compatible" content="IE=edge">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Decodificador de Texto</title>
      <link rel="stylesheet" href="style.css">
      <link rel="shortcut icon" href="https://th.bing.com/th/id/OIP.e5pfYH_wRNHPRpJIRba7QAHaHa?pid=ImgDet&rs=1" type="image/x-icon">
   </head>
   <body>
      <main class="container main">
         <header class="cabecalho">
            <img src="https://th.bing.com/th/id/OIP.e5pfYH_wRNHPRpJIRba7QAHaHa?pid=ImgDet&rs=1" alt="Logo">
            <h1>Mensagens codificadas</h1>
         </header>
         <div class="container-input">
            <div class="input">
               <textarea id="input-texto" placeholder="Digite seu texto aqui..."></textarea>
               <p>ATENÇÃO: Apenas letras maiúsculas e sem acento</p>
            </div>
            <div id="output">
               <img src="https://th.bing.com/th/id/OIP.e5pfYH_wRNHPRpJIRba7QAHaHa?pid=ImgDet&rs=1" alt="Logo">
               <h2>Sua mensagem aparecerá aqui!</h2>
               <span>Digite um texto que deseja criptografar ou descriptografar.</span>
            </div>
         </div>
         <div class="buttons">
            <div class="container-bnt">
               <button onclick="criptografar()" class="btn-criptografar">Criptografar</button>
               <button onclick="descriptografar()" class="btn-descriptografar">Descriptografar</button>
            </div>
         </div>
      </main>
      <footer class="rodape">
         <div class="icons">
            <a href="mailto:nunessilva347@gmail.com"><ion-icon name="at-outline"></ion-icon></a>
            <a href="https://www.linkedin.com/in/eliana-almeida-nunes-da-silva-7a7195227"><ion-icon name="logo-linkedin"></ion-icon></a>
            <a href="https://github.com/Eliana100"><ion-icon name="logo-github"></ion-icon></a>
            <h3>Desenvolvido por Eliana Almeida</h3>
         </div>
      </footer>
      <script type="module" src="https://unpkg.com/ionicons@7.1.0/dist/ionicons/ionicons.esm.js"></script>
      <script nomodule src="https://unpkg.com/ionicons@7.1.0/dist/ionicons/ionicons.js"></script>
      <script src="script.js"></script>
   </body>
</html>

