# Welcome to the Javascript-getPrototypeOf-__proto__-and-prototype-hierarchy wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-operator-in-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-new-agnostic/wiki)
***

## getPrototypeOf vs \_\_proto\_\_

[_**getPrototypeOf**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/getPrototypeOf) vs [_**\_\_proto\_\_**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/proto) methods should have the same functionality.
They should get the prototype of an instance.
The use within a code could look like as follows:

```javascript
//Class
var Human = function()
{}

//Instance of class "Human"
var Alex = new Human(); 

//Outputs the directory: Object
console.dir(Object.getPrototypeOf(Alex));
console.dir(Alex.__proto__);

```
The output of both cases is the _**Object**_ directory which can be analyzed by pressing F12 ([google chrome](https://www.google.com/chrome/)).
[_**Object**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype) should be the global inheritable class in this and most cases. 

📕  The main difference of _**getPrototypeOf**_ and _**\_\_proto\_\_**_ is that _**\_\_proto\_\_**_ seems not to be supported in every Javascript environments. Because of this, the use of _**\_\_proto\_\_**_ is not recommended.

📕 Also it would be not recommended to modify _**\_\_proto\_\_**_ for the following reasons:

1. It seems it is not always portable
2. Performance issues - changing it could change the systems inheritance structure itself
3. Its functionality could not be foreseeable any more 


## Prototype Hierarchy

To realize a subclass realtionship, [_**prototype**_](https://github.com/Incrementis/Javascript-prototype-and-instance-/wiki) could be an option.

The visualized hierarchy in the following picture should serve as an example for further explanation. 


![ERROR: No Image found](https://github.com/Incrementis/Javascript-getPrototypeOf-__proto__-and-prototype-hierarchy/blob/master/wiki_images/Figure2.png "Figure2")

* _**MyMainClass**_ = Parent class
* _**MySubClass**_ = Child class which inherits from parent class
* _**MySubClassInstance**_ = An instance from the child class



### Connecting Classes


_**Table Structure Explanation:**_

* The first column describes the identification number of an example.

* The second column describes an example code.

* The third column describes with the help of images how the code behaves within the [_**debugger tool`s**_](https://developers.google.com/web/tools/chrome-devtools/?utm_source=dcc&utm_medium=redirect&utm_campaign=2018Q2) console (Press F12 in [chrome](https://www.google.com/chrome/) to open it).


<table>
         <tr>
                <th>Nr</th>
                <th>Code</th>
                <th>Console</th>
        </tr>
        <tr>
                <td><b>01</b></td>
                <td><pre lang="javascript">
function MyMainClass()
{
    this.fromParentClass = "Parent Class";
}
<br>
function MySubClass()
{
    //Connection for inhertiance
    MyMainClass.call(this);
    <br>
    this.fromChildClass = "Child Class";
}
<br>
//Instance
var MySubClassInstance = new MySubClass();
<br>
console.log(MySubClassInstance);
                    </pre>  
                <td>
<img src="https://github.com/Incrementis/Javascript-getPrototypeOf-__proto__-and-prototype-hierarchy/blob/master/wiki_images/Figure3.png">
<br>
                </td>
        </tr>
</table>

**Nr.1**:
* _**MyMainClass.call(this)**_ should establish an inheritance connection to _**MyMainClass**_.
* The successful inheritance from _**MyMainClass**_ should be seen by accessing the properties _**fromChildClass**_ and _**fromParentClass**_ of _**MySubClassInstance**_ (see the column _Console_). 
* The area **A** within the column _Console_ should show the inherited attributes of _**MySubClassInstance**_ 

<br>
<h3>Connecting Prototypes</h3>

<table>
         <tr>
                <th>Nr</th>
                <th>Code</th>
        </tr>
        <tr>
                <td><b>02</b></td>
                <td><pre lang="javascript">
function MyMainClass()
{
    this.fromParentClass = "Parent Class";
}
<br>
function MySubClass()
{
    //Connection for inhertiance
    MyMainClass.call(this);
    this.fromChildClass = "Child Class";

}
<br>
//Connection to prototype defined methods 
//and member-variables of MyMainClass
MySubClass.prototype = Object.create(MyMainClass.prototype);
<br>

//This line is not always needed
MySubClass.prototype.constructor = MySubClass;

<br>
<br>
//Main class Method
MyMainClass.prototype.myMethod = function()
{
    return "Main class method";
}
<br>
//Sub class method
MySubClass.prototype.myMethod = function()
{
    return "Sub class method";
}
<br>
<br>
//Instance
var MySubClassInstance = new MySubClass();
<br>
console.log(MySubClassInstance);
<br>
//Outputs: Sub class method
console.log(MySubClassInstance.myMethod());
<br>
<br>
delete MySubClass.prototype.myMethod
<br>
//Outputs: Main class method
console.log(MySubClassInstance.myMethod());
                   </pre>  

       
<tr>
                <td><b>Console</b></td>
<td>
<img src="https://github.com/Incrementis/Javascript-getPrototypeOf-__proto__-and-prototype-hierarchy/blob/master/wiki_images/Figure4.png">
<br>
                </td>
</tr>
</table>

**Nr.2**:
* The line _**MySubClass.prototype = Object.create(MyMainClass.prototype)**_ should have the purpose to establish a prototype chain
* Now _**MySubClassInstance**_ should have access to the prototype properties of _**MyMainClass**_ and _**MySubClass**_
* By implementing and afterwards deleting _**MySubClass.prototype.myMethod**_ the prototype chain should be visible within the console. By calling the method _**myMethod**_, the system will first look up within the context of the instance then within _**MySubClass.prototype**_ and finally within _**MyMainClass.prototype**_. 
* **A** should show the prototype attribute _**MyMethod**_ of _**MySubClass**_ and **B** the prototype attribute of _**MyMainClass**_
* The line _**MySubClass.prototype.constructor = MySubClass;**_ adds a constructor of _**MySubClass**_ to _**MySubClass**_ prototype. This should not always be needed, unless e.g. a copy instance is done. An example from a such copy method could be found within the file **vs.js** (_**God.prototype.createsClone = function()**_).  


## Content

The user interaction part could look like the content as seen below by starting "**index.html**" in a web browser and interacting with its features.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-getPrototypeOf-__proto__-and-prototype-hierarchy/blob/master/wiki_images/Figure1.gif)


* In _Diagram_ the classes _God_, _Angel_, _Devil_, _GoodHuman_ and _BadHuman_ can should be clickable
* After clicking these classes their color should change and also by that the colors of related ties and classes should change.
* The green area should contain various information about the clicked class instance.
* By pressing the 🅱️utton _<---BUFFER--->_ the information within the green area should be buffered within the brown area.
* By pressing the 🅱️utton _<---COPY--->_ the instance will be copied and all the information should be stored within the brown area.
* Detailed information about the instances, e.g. for comparing, could also be found within the debuggers console (by pressing F12)

To use the project just download the files and execute "**index.html**". Note that all files(folders "**wiki_images**" and "**PaintNET**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.

The "**PaintNet**" folder contains **.pdn** files which can be opened and altered with [PaintNET](https://paint-net.en.softonic.com/) for simple picture editing.