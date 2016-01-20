####Primitieves:
    var color1="red";
    var color2=color1;
    color1="blue"
    console.log(color1,color2);
    blue red 
**//takes value only when created;**

####Objects:
    var obj1={name:"luke"};
    undefined
    var obj2=obj1;
    undefined
    obj2;
    Object {name: "luke"}
    obj1.name="skywalker";
    "skywalker"
    obj1;
    Object {name: "skywalker"}
    obj2;
    Object {name: "skywalker"}` //
**keeps track always from creation<br>Also true for new object methods, all objects will share**