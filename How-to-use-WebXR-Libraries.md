**Technical Manual: Three.js, drei, react-three-fiber, react-xr**

***

# 1. Introduction

This technical manual provides a quick reference guide for utilizing key components from the Three.js library along with drei, react-three-fiber, and react-xr extensions. There will be updates and everyone is free to update it as they learn. 

***

# 2. Libraries Overview

- **Three.js**: Three.js is a popular JavaScript library used for creating and displaying 3D computer graphics in a web browser. It provides a wide range of features for creating and manipulating 3D scenes, including geometry, materials, lighting, cameras, and more.

- **drei**: Drei is a collection of useful helpers and abstractions built on top of Three.js, designed to simplify common tasks and enhance the development workflow in Three.js applications.

- **react-three-fiber**: React Three Fiber is a React renderer for Three.js, allowing developers to use declarative React components to create and manage Three.js scenes within a React application.

- **react-xr**: React XR is an extension for react-three-fiber that enables the creation of immersive XR experiences (Virtual Reality, Augmented Reality, Mixed Reality) using Three.js and React.

***

# 3. Key Components

- **<Interactive>**: The `<Interactive>` component from drei provides interactivity to objects in a Three.js scene. It allows for mouse or touch-based interactions such as hovering, clicking, dragging, and more. This is used to get the oculus controllers to be used to interact 
with objects. 

- **<BoxGeometry>**: The `<BoxGeometry>` component from Three.js represents a cuboid geometry. It is commonly used to create box-shaped objects within a Three.js scene. The same can be said for `<SphereGeometry>`. 

- **<PointLight>**: The `<PointLight>` component from Three.js represents a point light source that emits light in all directions from a single point in space. It is used to simulate lights in a Three.js scene. Have not tested without it but it provides a nice amount of light 
while inside the VR experience so thought to mention/keep it. 

- **<Canvas>**: The `<Canvas>` component from react-three-fiber is the main entry point for creating Three.js scenes within a React application. It sets up the Three.js renderer, scene, camera, and other necessary components. 

- **<XR>**: The `<XR>` component from react-xr enables XR capabilities within a react-three-fiber scene. It provides the necessary setup and controls for creating immersive XR experiences using Three.js and React. VR will not work without this I believe, at least not with these 
Libraries

- **<Controllers>** component from react-three-xr gives the user the ability to interact with the environment through two virtual controllers that appear on the display. For the oculus quest, the trigger button is what is used for interaction on objects. Looking at possibilities of changing it if thats something we may need.

---

There will be updates to this document.