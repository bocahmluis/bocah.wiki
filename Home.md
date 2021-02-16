<!DOCTYPE html>
<html lang="en">
   <head>
   	<!-- 
   	Pertemuan Pertama semester genap
   	Belajar HTML, CSS, dan Java script + library bootstrap -->
      <title>HTML CSS JS</title>
      <meta charset="utf-8">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
      <link href="https://fonts.googleapis.com/css?family=Montserrat" rel="stylesheet">
      <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
      <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
      <script type="text/javascript">
        // function untuk div show hide
         $(function() {
         $('.menu').click(function() {
	          $('.open').not('#div' + $(this).attr('target')).hide();
	          $('#div' + $(this).attr('target')).toggle();
	         });
         });
      </script>
      <style>
         body {
         font: 20px Montserrat, sans-serif;
         line-height: 1.8;
         color: #f5f6f7;
         }
         p {font-size: 16px;}
         .margin {margin-bottom: 45px;}
         .bg-1 { 
         background-color: #474e5d; 
         color: #ffffff;
         min-height: 720px;
         }
         .container-fluid {
         padding-top: 70px;
         padding-bottom: 70px;
         }
         .navbar {
         padding-top: 15px;
         padding-bottom: 15px;
         border: 0;
         border-radius: 0;
         margin-bottom: 0;
         font-size: 12px;
         letter-spacing: 5px;
         }
         /*style saat mouse mengarah menu*/
         .navbar-nav  li a:hover,
         li a:hover { 
         color: #fff !important;
         font-size: 20px;
         background-color: #474e5d !important;
         border-radius: 20px;
         }
         img:hover{
         background-color: #474e5d !important;
         border-radius: 20px;
         cursor: pointer;
         }
         .nopadding {
         padding: 0 !important;
         margin: 0 !important;
         }
         .menu{
         cursor: pointer;
         }
      </style>
   </head>
   <body>
      <!-- Header dan Menu -->
      <nav class="navbar navbar-default">
         <div class="container">
            <div class="navbar-header">
               <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#myNavbar">
               <span class="icon-bar"></span>
               <span class="icon-bar"></span>
               <span class="icon-bar"></span>                        
               </button>
               <li><a class="navbar-brand" href="index.html">SMKNUSA</a></li>
            </div>
            <div class="collapse navbar-collapse" id="myNavbar">
               <ul class="nav navbar-nav navbar-right">
                  <li><a class="menu" target="1">Kalkulator</a></li>
                  <li><a class="menu" target="2">Galeri</a></li>
               </ul>
            </div>
         </div>
      </nav>
      <div class="container-fluid bg-1 text-center">
         <div id="div5" class="open">
            <h3 class="margin">Hello Guys?</h3>
            <img src="22.jpg" class="img-responsive img-circle margin" style="display:inline" alt="Bird" width="350" height="350">
            <h3>let's have an adventure here</h3>
         </div>
         <div id="div1" class="open" style="display:none;" >
            <h3 class="margin">Kalkulator Sederhana</h3>
            <div class="container-fluid bg-3 text-center">
               <div class="row">
                  <div class="col-sm-4 nopadding"></div>
                  <div class="col-sm-4 nopadding">
                     <form name="calculator">
                        <input type="text" class="form-control" name="angka1" placeholder="Masukkan Angka 1"><br>
                        <input type="text" class="form-control" name="angka2" placeholder="Masukkan Angka 2">
                        <h1 class="btn btn-success" onclick="tambah()">+</h1>
                        <h1 class="btn btn-danger" onclick="kurang()">-</h1>
                        <h1 class="btn btn-warning" onclick="kali()">*</h1>
                        <h1 class="btn btn-info" onclick="bagi()">/</h1>
                        <h1 class="btn btn-default" onclick="persen()">%</h1>
                        <h1 class="btn btn-primary" onclick="mod()">mod</h1>
                        <h3><input type="text" class="form-control" name="hasil" disabled="" style="height: 150px;border-radius: 90px;font-size: 120px;text-align: center;font-family: fantasy;"></h3>
                     </form>
                  </div>
                  <div class="col-sm-4 nopadding"></div>
               </div>
            </div>
         </div>
         <div id="div2" class="open" style="display:none;">
            <div class="container-fluid bg-3 text-center">
               <div class="row">
                  <div class="col-sm-4 nopadding">
                     <img src="24.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="23.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="22.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="21.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="20.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="19.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="18.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="17.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
                  <div class="col-sm-4 nopadding"> 
                     <img src="16.jpg" class="img-responsive margin" style="width:100%" alt="Image">
                  </div>
               </div>
            </div>
         </div>
      </div>
   </body>
</html>
<script type="text/javascript">
   function tambah(){
    var angka1=parseFloat(document.calculator.angka1.value);
    var angka2=parseFloat(document.calculator.angka2.value);
    var hasil= angka1+angka2;
    document.calculator.hasil.value=hasil;
   }
   function kurang(){
    var angka1=parseFloat(document.calculator.angka1.value);
    var angka2=parseFloat(document.calculator.angka2.value);
    var hasil= angka1-angka2;
    document.calculator.hasil.value=hasil;
   }
   function kali(){
    var angka1=parseFloat(document.calculator.angka1.value);
    var angka2=parseFloat(document.calculator.angka2.value);
    var hasil= angka1*angka2;
    document.calculator.hasil.value=hasil;
   }
   function bagi(){
    var angka1=parseFloat(document.calculator.angka1.value);
    var angka2=parseFloat(document.calculator.angka2.value);
    var hasil= angka1/angka2;
    document.calculator.hasil.value=hasil;
   }
   function persen(){
    var angka1=parseFloat(document.calculator.angka1.value);
    var angka2=parseFloat(document.calculator.angka2.value);
    var hasil= (angka1/angka2)*(100);
    document.calculator.hasil.value=hasil;
   }
   function mod(){
    var angka1=parseFloat(document.calculator.angka1.value);
    var angka2=parseFloat(document.calculator.angka2.value);
    var hasil= angka1%angka2;
    document.calculator.hasil.value=hasil;
   }
</script>