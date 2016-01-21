####We can loop object properties (like foreach in c#)
    myObject["firstProperty"]="Derek";
    myObject.secondProperty="Sievers";
    myObject.thirdProperty=22000000;

    var property;
    for (property in myObject){
      console.log("Name: "+property);
      console.log("Value: "+myObject[property]);
    }
we use **for**(any variable **in** Object){}<br>
//Name: firstProperty<br>
//Value: Derek<br>
//Name: secondProperty<br>
//Value: Sievers<br>
//Name: thirdProperty<br>
//Value: 22000000<br>

####We can configure if property is an enumerable,<br> `Object.defineProperty(objectName,property,{enumerable:false});`
    var human={name:"Ashley"};
    Object.defineProperty(human,"name",{enumerable:false});
    console.log(human.propertyIsEnumerable("name"));
    //false
    console.log(Object.keys(human)); //Object.keys() sees only enumerable properties.
    //0

####We can set property to non-configurable, we can't change it after back<br> `Object.defineProperty(onjectName,property,{conigurable:false});`


