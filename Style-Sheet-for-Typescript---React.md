## Naming Variables

### 1. Use const and let to declare variables 

Example:<br/>
``const foo = value;	// use if “foo” never changes``
<br/>
``let bar = otherValue; 	// use if “bar” reassigned in same block in which defined``

### 2. Use const by default, unless reassigning a variable 

### 3. Refrain from using var<br/> 
- function scoped in JavaScript, complex<br/> 
- may lead to difficulty in understanding bugs 

### 4. Ensure 1 variable per declaration<br/> 
Good Example:<br/> 
``let a = 1; let b = 2;``
<br/> 
<br/> 
Bad Example:<br/> 
``let a = 1, b = 2;``

## Commenting

## Prop Usage