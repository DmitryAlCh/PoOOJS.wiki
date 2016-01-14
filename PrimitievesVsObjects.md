####Primitieves:
`var color1="red";`<br>
`var color2=color1;`<br>
`color1="blue"`<br>
`console.log(color1,color2);`<br>
`blue red` //takes value only when created;

####Objects:
`var obj1={name:"luke"};`<br>
`undefined`<br>
`var obj2=obj1;`<br>
`undefined`<br>
`obj2;`<br>
`Object {name: "luke"}`<br>
`obj1.name="skywalker";`<br>
`"skywalker"`<br>
`obj1;`<br>
`Object {name: "skywalker"}`<br>
`obj2;`<br>
`Object {name: "skywalker"}` // **keeps track always from creation<br>Also true for new object methods, all objects will share**