As you've probably already seen in the screenshots, the application has a sidebar. This sidebar is the RootLayout. I.e., every page in the application is wrapped around the RootLayout. The RootLayout consists of the following components:

1. Sidebar
2. Navbar
3. Styling of the Child components
4. Token validation

The `Sidebar` and `Navbar` are static components, which are defined in separate files. In the `RootLayout.js` file, the Sidebar and Navbar are imported and rendered. Let's look how the RootLayout is structured.

*Simplified version of the RootLayout:

```html
// RootLayout.js

<div>
   <div styling...>
      <Sidebar />
   </div>
   <div styling...>
      <Navbar />
   </div>
   <div styling...>
      {children}
   </div>
</div>
```

And before explaining the code, first look how the RootLayout is used:

```html
<RootLayout>
   <h1 className="text-5xl">Quintor hardware catalogus</h1>
   <p>More components...</p>
</RootLayout>
```

As you can see, the `RootLayout` is used as a wrapper around the components. All components placed inside the RootLayout are called the `children` of the RootLayout.

Two big advantages of using the RootLayout:

1. If we now change one line in the Sidebar component, the changes will be applied to all pages in the application.
2. When navigating through the application, the Navbar and Sidebar will always be visible. They don't have to re-render every time a new page is loaded, only the children will be re-rendered. Which is more efficient and feels much faster.

> For future reference, if you want to change the Sidebar or Navbar, you only have to change the Sidebar or Navbar component. The changes will be applied to all pages in the application.

Additionally, the RootLayout has a token validation. This means that the RootLayout checks if a token is present and if the token is valid. If conditions are not met, the user will be redirected to the login page.

```javascript
// RootLayout.js

useEffect(() => {
   if (!localStorage.getItem("token")) {
      router.push("/login").then();
   } else {
      fetch("http://localhost:8080/auth/validate", {
            method: "POST",
            headers: {
               "Content-Type": "application/json",
               Authorization: `Bearer ${localStorage.getItem("token")}`,
            },
      }).then((response) => {
            if (!response.ok) {
               router.push("/login").then();
            }
      });
   }
}, []);
```

The code is pretty straightforward. If there is no token, the user will be redirected to the login page. If there is a token, the token will be validated. If the token is not valid, the user will be redirected to the login page.