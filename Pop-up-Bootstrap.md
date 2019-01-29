Инструкция:
Допустим, у нас есть страница:
[Ссылка на фото](http://prntscr.com/mdle89)

Хотим сделать чтобы по клику на фото, оно открывалось в полном размере.

Смотрим доку Бутстрапа:
http://bootstrap-4.ru/docs/4.1/components/modal/#live-demo

````html
<!-- Button trigger modal -->
<button type="button" class="btn btn-primary" data-toggle="modal" data-target="#exampleModal">
  Запустить модальное окно
</button>

<!-- Modal -->
<div class="modal fade" id="exampleModal" tabindex="-1" role="dialog" aria-labelledby="exampleModalLabel" aria-hidden="true">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title" id="exampleModalLabel">Modal title</h5>
        <button type="button" class="close" data-dismiss="modal" aria-label="Close">
          <span aria-hidden="true">&times;</span>
        </button>
      </div>
      <div class="modal-body">
        ...
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary" data-dismiss="modal">Close</button>
        <button type="button" class="btn btn-primary">Save changes</button>
      </div>
    </div>
  </div>
</div>
````
Т.е. судя по доке, нужна кнопка, корая имеет атрибуты:
````html
data-toggle="modal" data-target="#exampleModal"
````
и само модальное окно, которое можно подредактировать и убрать всякие ненужные кнопки.

Решение:
1) Копируем с доки код модалки и переносим себе. Кнопку копировать не нужно. Кнопкой сделаем нашу аватарку. 
2) Добавляем атрибуты к нашей аватарки, в erb это будет выглядеть так:
````ruby
data: {toggle:"modal", target:"#exampleModal"}
````
т.е. такая запись эквивалентна этой:
````html
data-toggle="modal" data-target="#exampleModal"
````
В итоге мы должны получить такую конструкцию:
````ruby
<% if @teacher.picture.attached? %>
    <%= image_tag @teacher.picture, size: 100, data: {toggle:"modal", target:"#exampleModal"} %>
<% end %>
````
После чего наша аватарка становится кнопкой, по нажатию на которую открывается модальное окно.

3) добавляем уже фото оригинальных размеров в тело модалки, к примеру так:
````html
<div class="modal-body">
    <%= image_tag @teacher.picture %>
</div>
````
4) Гордимся собой!
В итоге, при нажатии на аватарку получаем такой результат:
[Результат](http://prntscr.com/mdlhjr)


Тут возникают небольшие проблемки с тем, что у нас поле картинок multiple. Соответственно, картинок будет несколько, там, вернее всего, необходимо будет прописать id картинок.