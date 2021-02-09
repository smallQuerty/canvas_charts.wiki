![](https://i.stack.imgur.com/5XzX8.png)  
   
<link rel="stylesheet" href="style.css">  
  
<head>  
    <button onClick="zacit()">Zasednout ke stolu</button>  
    <button onClick="odejit()">Odejít</button>  
    <br>  
    <input placeholder="Položka" id = "polozka">  
    <button onClick = "zaplatit_vybrane()">Zaplatit vybrané</button>  
    <button onClick = "zaplatit_vse()">Zaplatit všechno</button>  
    <p id = "ucet"></p>
</head>
  
![](https://tipsmake.com/data/images/how-to-code-an-alert-with-a-variable-using-javascript-picture-1-0zcMMgUpq.png)  
  
var seznam = [];  
function vypis()  
{  
    var text = "";  
    document.getElementById("ucet").innerHTML = "";  
    for (var i = 0; i < seznam.length; i++)  
    {  
        text = (i+1) + ". " + seznam[i] + "<br>";  
        document.getElementById("ucet").innerHTML += text;  
    }  
}  
function zacit()  
{  
    var objednavka = true;  
    var cosida;  
  
    cosida = prompt("co si date?");  
    if (cosida == "")  
    {  
        while (cosida == "")  
        {  
            cosida = prompt("tomuhle nerozumím!?");  
        }  
    }  
    seznam.push(cosida);  
    vypis();  
  
    while (objednavka == true)  
    {  
        if (cosida != null)  
        {  
            cosida = prompt("Dáš si ještě něco?");  
            if (cosida == "")  
            {  
                alert("tomuhle nerozumím!?");  
            }  
            else  
            {  
                seznam.push(cosida);  
                vypis();  
            }  
        }  
        else  
        {  
            objednavka = false;  
        }  
    }  
    seznam.pop();  
    vypis();  
  
}  
  
function odejit()  
{  
    if (seznam.length != 0)  
    {  
        alert("Ještě, si nezaplatil...");  
    }  
    else  
    {  
        alert("Díky za zaplacení!.");  
    }  
}  
  
function zaplatit_vse()  
{  
    seznam = [];  
    alert("Díky za to, že platíš vše!");  
    vypis();  
}  
  
function zaplatit_vybrane()  
{  
    var cozaplatit = document.getElementById("polozka").value;  
  
    if (isNaN(cozaplatit) || (cozaplatit == ""))  
    {  
        alert("Tohle sis neobjednával, nemůžeš to zaplatit");  
    }  
    else if (cozaplatit > seznam.length)  
    {  
        alert("Chceš platit nějak moc...");  
    }  
    else if (cozaplatit <= 0)  
    {  
        alert("Tohle tu není!");  
    }  
    else  
    {  
        alert("Díky za zaplacení!!!" + seznam[cozaplatit-1] + ".");  
        seznam.splice((cozaplatit-1),1);  
        vypis();  
  
    }  
    document.getElementById("polozka").value = "";  
}  