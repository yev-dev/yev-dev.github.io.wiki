# Web Development Tutorials

## React

[React admin page](https://marmelab.com/react-admin/Tutorial.html)

## Flask

[Flask Builder](https://flask-appbuilder.readthedocs.io/en/latest/intro.html)

[Python query boolean processing](https://stackoverflow.com/questions/46977923/python-query-processing-and-boolean-search)
```python


$('#myTable').on('click', '.myClass', function (e) {
  var tr = $(this).closest('tr');
  var data = table.row( tr ).data();


  <table class="table table-striped" id="users">
 <thead>
  {%- for column in columns %}
     <th>{{ column }}</th>
  {%- endfor %}
 </thead>

 <tbody>
 {%- for row in items %}
    <tr>
    {%- for column in columns %}
        {% if row[column]['link'] %}
            <td><a href="{{ row[column]['link'] }}">{{ row[column]['text'] }}</a></td>
        {% else %}
            <td>{{ row[column] }}</td>
        {% endif %}
    {%- endfor %}
    </tr>
 {%- endfor %}
 </tbody>
 </table>


 $("td.column2").html(function() {
    var self = $(this);
    return $('<a>',{
        href: self.text(),
        text: 'link'
    });
});

$('td.column2').html(function(i,h){
    var text = $(this).text();
    return '<a href="' + text + '">' + text + '</a>';
});


$(function() {

    $("td.column2").wrapInner(function() {
    return "<a href='" + $(this).html() + "'></a>";
    });
    
});

```