####Functions behave as objects
    function sayHallo(){
	console.log("Hallo!");
    }
    var sayHallo2=sayHallo;
    sayHallo();`// Hallo! 
    sayHallo2();`// Hallo!

####Now we change first function body:
    function sayHallo(){
	console.log("Good bye");
    }
    sayHallo();// Good bye 
    sayHallo2();// Good bye
**functions are references to something, reference is updated at change.**<br>
**so both functions give same result**