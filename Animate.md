// You can play around css except the background . You need to instal the plugins.jquery.com/tag/animation if you want to apply a color background. Downlad the library.  Download the jQuery Color and jQuery mobile. And always call it in the head of the download file e.g <script src="jquery-color.js"></script>

$('.div1').click(function(){
$(this).animate({
height:'150px', 
width: '150px', 
opacity: '.4', 
left: '-120px'
backgroundColor: 'blue'
},3000).animate({
height:'250px', 
width: '450px', 
opacity: '.4', 
left: '-120px'
backgroundColor: 'pink'
}, 2000); 

$('button').click(function(){
$(this).stop(); // the animation is stop when the button is click. 
}); // it apply delay.

$('div2').click(function(){
$(this).slideUp(5000); // it slide in 5 seconds 
});


//* get the text
$('#div1').click(function(){
var var1 = $(this).text();
});
});
<div class="div1"> This is me</div>
//*-------Get the html----------------
$('#div1').click(function(){
var var1 = $(this).html();
});
//*----<div class="div1"> This is me</div>----
//*--------------------------------
$('#div1').click(function(){
var var1 = $(this).html();
$(#div2).text('This is new Text');
});
//*----The text will appear inside the div2------------

//---------

});





