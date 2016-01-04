this is declaration:<br>
trick about declaration that function can be used before it's declaration<br>
`var result=add(5,10);`<br>
`function add(x,y){`<br>
`return x+y;`<br>
`}`<br> we don't use `;` because this is a declaration (not oblig.)<br>
`undefined`<br>
`result;`<br>
`15`<br>

this is expression<br>
If we use function before it's expression, we get an error.<br>
`var result=sum(5,10);`<br>
`var sum=function(x,y){`<br>
`return x+y;`<br>
`};`<br> we do use `;`, that is an expression (not obligatory)<br>
`VM2042:2 Uncaught TypeError: sum is not a function(…)`<br>
These are JS engine tricks (called function hoisting)<br>