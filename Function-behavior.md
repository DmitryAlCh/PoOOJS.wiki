Functions behave as objects<br>
`function sayHallo(){`<br>
`	console.log("Hallo!");`<br>
`}`<br>
`var sayHallo2=sayHallo;`<br>
`sayHallo();`// Hallo! <br>
`sayHallo2();`// Hallo!<br>

Now we change first function body:<br>
`function sayHallo(){`<br>
`	console.log("Good bye");`<br>
`}`<br>
`sayHallo();`// Good bye <br>
`sayHallo2();`// Good bye<br>