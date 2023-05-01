@import url('https://fonts.googleapis.com/css2?family=Instrument+Serif&family=Roboto+Laje:wght@300;500&display=swap');

:root {
   --corprincipal: #ffc7f9;
   --corsegundaria: #caf
   --cortitulo: #7c0160;
}




body {
  background-image: var(--corsegundaria);
}

*{
	margin:0;
	padding: 0;
	font-family: 'rubik' sans-serif;
}

.cabecalho{
	display: flex;
	justify-content: space-between;
	padding: 2%;
}

.cabecalho h1{
	color:var(--cortitulo);
}
.cabecalho img{
	max-width: 70px;
	max-height: 70px;
	width: auto;
	height: auto;
}
.container-input{
	display: flex;
	justify-content: space-between;
	padding: 2% 0 0 4%;
}

.container-input.input{
	width: 400px;
	height: 330px;
}
#input-texto{
	width: 345px;
	height: 330px;
	font-size: 20px;
	color: var(--cortitulo);
	background: transparent;
	box-shadow: none;
	border: none;
	outline: 0;
	padding: 10px;
	text-transform: uppercase;
}
#output{
	display: flex;
	flex-direction: column;
	border: 3px solid var(--cortitulo);
	border-radius: 20px;
	width: 350px;
	height: 400px;
	margin-right: 3%;
}

#output h2{
	text-align: center;
	font-size: 25px;
	color: var(--cortitulo)
}
#output span {
	font-size: 16px;
	text-align: center;
}
#output img{
	max-width: 300px;
	max-width: 300px;
	width: auto;
	height: auto;
	margin-top: 4%;
}

.container-bnt{
	display: flex;
	border: 2px solid var(--cortitulo);
	border-radius: 10px;
	color: #7c0160;
	width: 150px;
	height: 50px;
	margin-left: 4%;
	cursor: pointer;
	text-decoration: none;
}
.container-bnt button:houver{
	border: 2px solid var(--corsegundaria);
	transition: 0.5s all;
}
.rodape{
	display: flex;
	flex-direction: column;
	align-items: center;
	padding: 2%;
	margin-top: 15px;
	background: var(--corprincipal);
	color: var(--cortitulo);
}
.rodape h3{
	font-size: 16px;
}
.btn-criptografar,
.btn-descriptografar {
   display: inline-block;
   padding: 10px 20px;
   margin: 10px;
   font-size: 16px;
   font-weight: bold;
   text-align: center;
   text-decoration: none;
   border-radius: 20px;
   background-color: #3498db;
   color: #fff;
   cursor: pointer;
   border: none;
   outline: none;
}

.btn-criptografar:hover,
.btn-descriptografar:hover {
   background-color: #2980b9;
}



.icons ion-icon{
	width: 25px;
	height: 25px;
	color:var(--cortitulo);
}
.icons ion-icon:hover{
color: var(--corsegundaria);
}
</style>