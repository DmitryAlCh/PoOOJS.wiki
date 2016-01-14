####This is how we hide variable `_name`, we have access only to `name`
    var myObject={
    _name:"Volodja",
    get name(){                       //here is the right place to add logic
       console.log("Reading name");   //for displaying variable
       return this._name;
      },
    set name(value){                             //here is the place for logic
      console.log("Setting name to %s", value);  //while changing, or setting variables value
      this._name=value;
      }
    };
    console.log(myObject.name);// Reading name Volodja;
    myObject.name="Eduard";//Setting name to Eduard;
    
**Also some additional logic can be applied, when user accesses `myObject.name`, some checking etc.**