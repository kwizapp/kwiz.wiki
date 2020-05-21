TODO: add basic repo structure overview in REPO

![Ionic App](architecture/Ionic-App.png)

The **Ionic App** is responsible for providing the user with the interface for our application. The Frontend is built using modern web technologies such as the [**ReactJS**](https://reactjs.org/) library and [**Typescript**](https://www.typescriptlang.org/). Furthermore, we leverage the [**Ionic Framework**](https://ionicframework.com/), which is an

> open source UI toolkit for building performant, high-quality mobile and desktop apps using web technologies. Ionic is the only mobile app stack that enables web developers to build apps for all major app stores and the mobile web from a single codebase.

The main idea behind the Ionic Framework is providing a reliable way to distribute software onto all major platforms by only writing code once, which is by itself aleady a major selling points. Moreover, the Ionic Framework already provides a lot of UI React Components which look and feel great. This allows for fast prototyping and provides great DX.

The current codebase is designed to target mobile views, meaning small screens or mobile phones.

The **Ionic App** is a Single Page Application (SPA) and built at runtime once the client receives the needed Javascript, we are not particularly concerned with load distribution. Bottlenecks can occur when many clients request the same resources. In that case, we could think about distributing the application onto various CDN nodes that are closer to the client.