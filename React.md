Very important to know is that the project is built using React. React is a JavaScript library for building user interfaces. The learning curve of React is quite steep. Therefore it is important to have a good understanding of React before starting, developing or already reading the project.

This project used Next.js as a React framework. React is difficult to develop and run without a framework. There is a fixed format in developing React with Next.js:

```javascript

export default function Home() {


   CreateFunctionsThatYouNeed();

   // for example, functions could update the state of a component

   const yourState = useState("initialState");

   CallYourFunctions();

   return (
      <div>
         // Render your component in the return
         <h1>{yourState}</h1>
      </div>
   );
}
```

The return of the main function is the component that will be rendered when calling the function. The component is written in JSX. JSX is a syntax extension for JavaScript. It's just like returning HTML directly in JavaScript. You don't have to pass all the props to the component, you can just write them in the JSX.

> Because of the usage of JSX, if you're a little bit familiar with HTML, you could easily start expanding this project.

A core component of React is Hooks. *"Hooks let you use different React features from your components. You can either use the built-in Hooks or combine them to build your own. This page lists all built-in Hooks in React."* - [React documentation](https://react.dev/reference/react/hooks).

*Again, it is very important to have a good understanding of React before reading further.*