$(document).ready(function()
$('.div1').draggable({'scroll':true,scrollSensivitiy:100,scrollSpeed:100});
$('.div1').draggable({axis:'x'});
$('.div1').draggable({axis:'y'});
});
<div class="div1">This is me</div>
<div class="div2">This is me2</div>
<div class="div2">This is me3</div>
//-------------------------------
Dropable
$('.div1').droppable({});
$('.div2').droppable({
accept:'divi2'
drop: function(event,ui){
$(this).addClass('dropped').text('got');
}
});

<div class="div1">Drop me</div>
<div class="div2">TDrop me</div>

