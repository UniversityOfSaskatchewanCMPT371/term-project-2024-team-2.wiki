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

- Try to avoid unnecessary comments and name variables/methods what they are. 
- Use comments to provide context when unable to be expressed through code (e.g. config files). 
- Explain why in comments, NOT how and what. 

### Single-line Comments: 
``// in-line comment for a specific segment in code``

### Multi-line Comments:
- used for method documentation 

``/* Describe the function behaviour.``
<br/>
`` * Param:`` 
<br/>
`` * Precond:`` 
<br/>
`` * Postcond:`` 
<br/>
`` * Return:`` 
<br/>
`` */``

## Prop Usage

## Reference
https://google.github.io/styleguide/tsguide.html