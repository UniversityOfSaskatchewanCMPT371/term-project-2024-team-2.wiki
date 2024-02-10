# Naming Variables

### 1. Use const and let to declare variables 

Example:<br/>
``const foo = value;	// use if “foo” never changes``
<br/>
``let bar = otherValue; 	// use if “bar” reassigned in same block in which defined``

### 2. Use const by default, unless reassigning a variable 

### 3. Refrain from using var<br/> 
- function scoped in JavaScript, complex<br/> 
- may lead to difficulty in understanding bugs 

### 4. Ensure one variable per declaration
<br/> 
Bad Example:
<br/> 
``let a = 1, b = 2;``
<br/>
<br/>
Good Example:
<br/> 
``let a = 1; let b = 2;``
<br/> 

# Commenting

- Try to avoid unnecessary comments and name variables/methods what they are
- Use comments to provide context when unable to express through code (e.g. config files, hooks, event handling)
- Explain why in comments, NOT how and what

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

# Prop Usage
### 1. Practice passing in the component types with the props
- use specific types instead of 'any'
 
Bad Example: 
<br/>
``const userComponent = (props: any) => …``
<br/>

Good Example: 
<br/>
``const userComponent = (props: ``
<br/>
``   { name: string, age: integer }``
<br/>
``) => …`` 

### 2. Use ? symbol to specify optional properties in the component 

Example:
<br/> 
``const userComponent = (props: ``
<br/>
``   { name: string, age?: integer }``
<br/> 
``) => …``

### 3. Use arrow function syntax for functional components

### 4. Use attributes directly from prop object to avoid prefixing

Example:
<br/> 
``const <componentName>: React.FC<componentProps> (props: <componetProps>) => {``
<br/> 
``   const { atrb1, atrb2, … } = props``
<br/> 
``…``
<br/> 
``}``
<br/> 

- can access atrb1, atrb2, … directly instead of props.atrb1, props.atrb1, …

### 5. Use keyword ``export`` for components

# Reference
https://google.github.io/styleguide/tsguide.html