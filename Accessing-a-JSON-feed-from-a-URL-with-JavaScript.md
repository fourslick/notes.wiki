> data.json
```
[
  {
    "firstname":"valentino",
    "lastname":"rossi",
    "email":"rossi@vr46.com",
    "location":"italia",
    "number":"46",
  },
  {
    "firstname":"marc",
    "lastname":"marquez",
    "email":"marquez@mm93.com",
    "location":"spain",
    "number":"93",
  },
  {
    "firstname":"jorge",
    "lastname":"lorenzo",
    "email":"lorenzo@jl99.com",
    "location":"spain",
    "number":"99"
  }
]
```

***

> html
```
<div id="json">
</div>
<script>
var request = new XMLHttpRequest();

request.open('GET', 'data.json', true);

request.onload = function() { 
	var data = JSON.parse(request.response);
	var string = "";
	for(var i = 0; i < data.length; i++){
		string +='<div>'+data[i].lastname+' - '+data[i].location+' - '+data[i].number+'</div>';
	};
	document.getElementById("json").innerHTML = string;
}
request.send();
</script>
```