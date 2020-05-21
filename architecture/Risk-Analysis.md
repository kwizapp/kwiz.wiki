> **Initial Assessment**
>
> The overall context of our application architecture, namely developing everything using web technologies, has been chosen such that all project members have some prior experience that they can apply to the project. Everyone on the team possesses significant knowledge on React development, and we all know how to work with TypeScript and popular Node.js frameworks. We also possess know-how on working with GraphQL, even though not everyone has worked with it before.
>
> Out of personal interest to learn something new, we introduce two new frameworks into our application stack: Ionic and Nest.js. The introduction of Ionic allows us to develop mobile applications while applying our foundational knowledge of web technologies and React, while using Nest.js allows us to learn more about how a NodeJS API can be structured in a maintainable way.
>
> Using these technologies incurs a level of risk in that we cannot definitively assess how much time will be spent on learning them and what features can or cannot be implemented using them. However, preliminary evaluation has shown that Ionic is very similar to normal React applications (besides its different build process)., and that Nest.js is structurally similar to well-known MVC frameworks like Java Spring. Therefore, our assessment is that it is well worth learning these new technologies to broaden our knowledge, even though there is a risk of additional time investment.
>
> _Team Kwiz, March 2020_

Given that we chose to use a few new technologies, our initial assessment (as seen in the quote above) was quite optimistic. Now that we are about to conclude our project, we can say that we have mostly made good choices regarding technologies and processes. We would probably replace our frontend framework with `React Native` if we were to start over, as the `Ionic framework`, even though it is just web technologies, caused us a lot of frustration. While none of us has much experience with `React Native`, using it would probably result in a much more interesting and enjoyable development experience (but not necessarily in a "better" product).

For the remainder of our initial technical decisions, we have found that we would still approach them in the same way: our backend has been quite interesting to develop and the MVC approach gave the code a structure that is often missing in `Node.js` projects. Furthermore, the microservices have been very easy to develop and have caused almost no overhead due to the simplicity of the `micro` framework. We were able to get the microservices working very early on, which we attribute at least partly to our choice of technologies.

What we did not explicitly state in our initial assessment were the many procedural decisions that we had to make while working on the project (as described in depth in the remainder of this wiki). When looking at our working process and the continuous progress we were able to make, we identified a few key points that helped us:

- Creating mockups on whiteboards and using tools allowed us to very quickly generate ideas and prototype without being held up by technicalities or needing to learn new technologies first
- Creating user stories allowed us to imagine the potential use cases for _Kwiz_ and enabled us to know when something was "done", as well as ensuring that we were working on a common "vision" of our project (in conjunction with mockups)
- Implementing continuous integration with linting and testing early on greatly reduced the manual workload over the long run