####Object properties can be crated at once:<br>
    var person1={
    	name:"Nichola"
    };
//[object Object] {name:"Nichola"}<br>

####Or on the fly:<br>
    person1.age=11;
    person1["weight"]=30; we can use a variable in [] brackets<br>
//[object Object] {age:11, name:"Nichola", weight: 30}<br>

####Properties can also be changed anytime:<br>
`person1.age=30;`<br>
//[object Object] {age:**30**, name:"Nichola", weight: 30}

####we can check if property or method exists in object, like so:<br>
    console.log("age" in person1);
    console.log("sex" in person1);
//true<br>
//false<br>
use **in** operator
####Can check if property is *Own* some properties are common for all objects
    console.log("age" in person1);
    console.log(person1.hasOwnProperty("age"));
    console.log("toString" in person1);
    console.log(person1.hasOwnProperty("toString"));
####To delete a property or method from object, use `delete`:
    person1["education"]="bachelor";
    console.log("education" in person1); //true
    delete person1.education; //can use alse delete person["education"];
    console.log("education" in person1); //false
