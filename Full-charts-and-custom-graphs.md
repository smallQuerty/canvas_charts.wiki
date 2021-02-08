### Delete value from chart

![](https://www.wikihow.com/images/thumb/b/ba/Create-a-Reset-Button-in-HTML-Step-3-Version-2.jpg/v4-460px-Create-a-Reset-Button-in-HTML-Step-3-Version-2.jpg.webp)  

function deleteit()  
{  
var item=document.getElementById("item").value;  
numberpool.splice((item-1),1);  
drawchart();  



### Average for values in chart
![](https://getcalc.com/formula/math/natural-number-series-sum-average.png)  
var numberpool=[];  
function average()  
{  
    let average=0;  
    for(let i=0;i<numberpool.length;i++)  
    {  
        average=average+Number(numberpool[i]);  
    }  
    average=average/numberpool.length;  
    document.getElementById("average").innerHTML="average value: " +average;  
}  


### Delete all values from chart
![](https://user-images.githubusercontent.com/38032506/74154457-5c06d100-4c1b-11ea-8259-fb07089d081b.png)  

function deleteall()  
{  
    let content=document.getElementById("canvas").getContext("2d");  
  
    content.clearRect(0,0,1000,400);  
    numberpool=[];  
    document.getElementById("input_number").value="input number";  
    document.getElementById("item").value="delete number";  
    document.getElementById("list").innerHTML="";  
    document.getElementById("max").innerHTML="";  
    document.getElementById("min").innerHTML="";  
    document.getElementById("average").innerHTML="";  
  
}  



### Sending value
![](https://www.programmersought.com/images/80/6b1193e3da0b8a8e5b09ff87e3b94408.png)  
function send()  
{  
    var yournumber=Number(document.getElementById("input_number").value);  
    if(yournumber>400 || yournumber<0 || document.getElementById("input_number").value === "")  
    {  
        alert("type number between 0 - 400");  
    }  
    else  
    {  
        numberpool.push(yournumber);  
        drawchart();  
    }  
  
}  
  
### Rendering chart
![](https://ourcodeworld.com/public-media/articles/articleocw-56c5fbdf07221.png)  

function drawchart()  
{  
    let x;  
    let max, min;  
  
    let content=document.getElementById("canvas").getContext("2d");  
  
    content.clearRect(0,0,1000,400)  
    content.beginPath();  
    content.moveTo(0,400);  
    content.closePath();  
  
    max=Math.max(...numberpool);  
    min=Math.min(...numberpool);  
  
    for(let i=0;i<numberpool.length;i++)  
    {  
        if (i==0)  
        {  
            x=50;  
        }  
  
        content.lineTo(x,400-numberpool[i]);  
        content.stroke();  
        content.beginPath();  
        content.arc(x,400-numberpool[i],4,0,2*Math.PI);  
        content.stroke();  
        content.fillStyle="black";  
        content.fill();  
        content.moveTo(x,400-numberpool[i]);  
  
        if (numberpool[i] == min)  
        {  
            content.beginPath();  
            content.arc(x,400-numberpool[i],4,0,2*Math.PI);  
            content.stroke();  
            content.fillStyle="red";  
            content.fill();  
            content.moveTo(x,400-numberpool[i]);  
            document.getElementById("min").innerHTML="Minimal: "+min;  
        }  
        if (numberpool[i] == max)  
        {  
            content.beginPath();  
            content.arc(x,400-numberpool[i],4,0,2*Math.PI);  
            content.stroke();  
            content.fillStyle="green";  
            content.fill();  
            content.moveTo(x,400-numberpool[i]);  
            document.getElementById("max").innerHTML="Maximal: "+max;  
        }  
  
        x+=50;  
  
    }  
  
    document.getElementById("list").innerHTML="Numbers from input: "+numberpool.join(" * ");  
    average();  
}  
   

### Tags
`<!DOCTYPE html>`
`<html lang="en">`
`<meta charset="UTF-8">`
`<script src="script.js"></script>`
`<link rel="stylesheet" href="style.css">`
`<head>  `
`<h1>Chart</h1>  `
`</head>  `
`<body>  `
`<button onClick="send()">Send</button>  `
`<input type="number" id="input_number" placeholder="input number">  `
`<br>  `
`<button onClick="deleteit()">Delete item</button>  `
`<input type="number" id="item" placeholder="delete number">  `
`<br>  `
`<div>  `
    `<canvas id="canvas" width="1000" height="400"></canvas>  `
`</div>  `
`<button onClick="deleteall()">Delete data</button>  `
`<br>  `
`<p id="list"> </p> <br>  `
`<p id="max"> </p> <br>  `
`<p id="min"> </p> <br>  `
`<p id="average"> </p>  `
`</body>  `
`</html>  `

