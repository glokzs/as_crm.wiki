Пример тот же:
[Пример](http://prntscr.com/mdm5pi)

Порядок действий:
1) Добавляем див для отображения фотки и overlay (темный слой за фото, скрывающий контент сайта):
````html
<div id="overlay">
  <div id="content"></div>
</div>
````

2) Прописываем стили:
````css
<style type="text/css">
#overlay{
    position:fixed; 
    top:0; 
    left:0; 
    width:100%; 
    height:100%;
    background-color:rgba(0,0,0,0.8);
    text-align:center;
    display:table;/*for vert align */
}
#content{
  display:table-cell;
  height:100%;
  vertical-align:middle;
}
</style>
````
3) Пишем логику:
````javascript
<script type="text/javascript">
$(document).ready(function($) {
    $('#overlay').hide();
    $('.trigger').click(function(e) {
    e.preventDefault();
    e.stopPropagation();
      $('#content').html('<%= image_tag @teacher.picture %>');
      $('#overlay').fadeIn("slow")
  });
  
  // Жмем куда-нибудь чтобы закрыть Popup
  $('body').click( function() { 
     $('#overlay').fadeOut("slow");
  });
});
</script>
````
4) Получаем результат:
[Результат](http://prntscr.com/mdm8kn)

Итого: [весь код страницы](http://prntscr.com/mdm9xg)