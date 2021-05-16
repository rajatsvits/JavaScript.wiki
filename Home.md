Welcome to the JavaScript wiki!
1. JavaScript is a superset of Typescript
2. It can be used :
	a. Web pages
	b. Business Apps
	c. Utility/Security or data Apps
	d. Games: Unity
3. Native apps: Mobile->table: Cordova
4. Full-fledged application: Electron
5. Create web server, web API: Node.js
6. JavaScript is case sensitive language 
7. Comments are used to provide details of complex logic, some algorithm, and source code license or copyright information.
8. Variable: let VARIABLE_NAME = VALUE. variables can start with _, $, letter but not numbers.
9. _ denote that the variable will be private in some way. i.e, _rajat [will be private] .
10. $ denote automatically generated code.
11. Having underscores at both beginning and end is usually reserved for non-standard features.
12. const: Another way to define the variable. It should be initialized and It can't be hanged later. Best practice to declare it a variable as a const if we don't know whether it going to change later or not.
13. var: We shouldn't declare the variable with var because the below code will not give an error and you would be confused about what causing it.
showMessage(name);
var name;
14. Operator: "typeOf" it tells the data type of a variable.
15.let name=rajat
let message=`hello ${name}` : back tick allow to use variable inside another variable.
16. JavaScript is using undefined and developers are using null.
17. We use === [3 equal sign] to compare the variable/values
18. == in JavaScript is used for comparing two variables, but it ignores the datatype of variable. === is used for comparing two variables, but this operator also checks datatype and compares two values. 
19. False: false, 0, NaN, null, "" or "[empty string], undefined. 
20. (1.1+1.3).toFixed(2): to fixed returns string to convert is put a + sign
+(1.1+1.3).toFixed(2)
21. The variable defined using var can be leaked outside the block.
var a = 10;
{
    var a = -10;
}
let b = a;
{
    let b = -20;
}
console.log("a=" + a)
console.log("b=" + b)
Output:a=-10
b=-10
22. Variable defined using let keyword won't leak outside the box.
23. Make sure the loops come to end. Otherwise will have to close the browser also the application to fix it.

