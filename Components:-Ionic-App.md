[Go to Repository](https://github.com/kwizapp/ionic-app)

The `ionic-app` is the frontend of the kwizapp and is built with [ReactJS](https://reactjs.org/) on top of the [Ionic Framework](https://ionicframework.com/docs/). 

### General Structure

The source code is divided into **Pages** and **Components**, this was a design choice made by the team as it helps to separate top-level components such as `Home.tsx` from more granular and reusable components such as the `KwizButton.tsx`.

This figure shows the top-level components and the user flow through the application.

![user-flow](https://user-images.githubusercontent.com/22471485/82348402-1f582c00-99f9-11ea-8863-227ad2b9e74e.png)

### Documentation

We create documentation for all the react component right from the source code. For this, we use [styleguidist](https://github.com/styleguidist/react-styleguidist) to generate a static documentation page. E.g., for the `AnswerCard.tsx` component:

![image](https://user-images.githubusercontent.com/22471485/82348228-dacc9080-99f8-11ea-8895-102b64930db7.png)

The documentation is published here: https://kwizapp.github.io/ionic-app/