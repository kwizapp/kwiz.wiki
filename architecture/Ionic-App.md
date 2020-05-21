![Ionic App](architecture/Ionic-App.png)

The **Ionic App** is responsible for providing the user with the interface to our application. The Frontend is built using modern web technologies such as [**ReactJS**](https://reactjs.org/) and [**Typescript**](https://www.typescriptlang.org/). Furthermore, we leverage the [**Ionic Framework**](https://ionicframework.com/), which is an

> open source UI toolkit for building performant, high-quality mobile and desktop apps using web technologies. Ionic is the only mobile app stack that enables web developers to build apps for all major app stores and the mobile web from a single codebase.

The main idea behind the Ionic Framework is providing a reliable way to distribute software onto all major platforms by only writing code once. The Ionic Framework also provides a set of UI React Components that are specifically themed for the platform they are deployed to. This allows for fast prototyping and great developer experience, while still adhering to the design guidelines of the supported platforms (e.g., Android and iOS).

The _Kwiz_ **Ionic App** is distributed as a Single Page Application (SPA). While bottlenecks could occur when many clients request the same (static) resources, we could then think about distributing the application onto various CDN nodes that are closer to the client.
