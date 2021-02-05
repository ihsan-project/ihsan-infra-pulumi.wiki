# Ihsan Pulumi Infrastructure
Using the Pulumi IaC framework, the Ihsan Infrastructure offers:
- Infrastructure as Code
  - Version controlled
  - Documented
  - DRY (Don't Repeat Yourself)
- Node.js application environment
- ES6 to maintain the same core language
- AWS, Cloudflare, and Github integration
  - CD of API code on merge to Github branches
  - Secure network traffic through a domain managed by Cloudflare to your AWS services
  - VPCs, Security Groups, NATs, Internet Gateways, and other security features
  - Load Balanced ECS EC2 Containers

# Ihsan  Infrastructure Developer Documentation
This is an open-source project to support the Ihsan Software System

The Ihsan Project aims to be a learning platform for Technical Entrepreneurs who wish to gain the necessary skills to bring their team's vision to life. We use Infrastructure as Code (IaC) to manage the services required for secure production deployment on a cloud platform provider, like AWS.

We rely on [Pulumi](https://www.pulumi.com/) to be the framework for Ihsan's IaC system. Pulumi embodies a lot of the same values that Ihsan embodies, being open-source, and helping people bootstrap their enterprise with default best practices, but the ability to customize to the most granular levels. We feel safe relying on them for such an integral part of our system.

## How to learn, and build your own

We understand how difficult it is when beginning something, there are few clear entry points in the world of IT. This platform and these documentations are our way of helping deal with the complex network of knowledge you will need to stand up a successful product.

This is not the one-stop-shop for people brand new to development. We suggest that you know how to read and write Javascript ES6 code before you begin. One of the reasons we chose Javascript is because of the massive amount of free guides and information that is available. Once you've gained some familiarity with programming in Javascript, you can use the resources here to jump-start your business idea. 

As a developer, you get used to learning in a haphazard fashion. Every new component or idea requires having to learn about the five components that it's made up of. Pretty quickly it will seem like you have to know everything to do anything, but that's not necessarily true. You can go very far if you know the necessary bits, and rely on the community for everything else. 

We've tried to collect the important topics you need to know and organize them into our [Architecture](https://github.com/ihsan-project/ihsan-infra-pulumi/wiki/Architecture) document. It may seem short, but the links branch off into the necessary topics you will need to become a successful platform developer. Pay special attention to the `Recommended Reading` sections, the guides there do a good job as entry points.

Don't take these documents lightly, invest some time in reading, even if you may not understand half of it. Later, when you are building out features, you will remember how you've read something that sounds like it can help you. There's a strong chance the problem you're trying to solve has already been solved.

### Bootstrap your project

We have provided the following releases that you can use to jumpstart your venture at each scale of development. The full list can be found in our [Release Log](https://khatm.org/engineering/release-log/).

1. [Pareto Beta 0.1](https://github.com/ihsan-project/ihsan-infra-pulumi/releases/tag/0.1) - Starting point if you want 80% of what you need for a production-ready infrastructure.

**Note:** Attached in each release is a Git SHA to the complementing version of this wiki. You can clone this wiki and navigate to that commit to view this wiki at the time of this release.

## How to contribute

We hope that you use our bootstraps, or fork our entire codebase and get value out of them. And, if there is anything missing or incorrect, we would love it if you would let us know by [creating an issue](https://github.com/ihsan-project/ihsan-infra-pulumi/issues). We encourage white-hat hacker input on security, and industry professional guidance wherever possible.

If you would like to be a part of the current Ihsan project by becoming a contributor, please
1. Jump into our [project board](https://github.com/ihsan-project/ihsan-infra-pulumi/projects/1)
1. [Create a fork](https://guides.github.com/activities/forking/) of our code into your repository.
1. Assign yourself to an issue from the `Backlog`
1. Follow the `Readme.md` to create your development environment on your computer
1. Push your changes through a [Github Pull Request](https://help.github.com/en/articles/about-pull-requests).

We will review the code, offer suggestions, and gladly merge your contribution into the codebase. Seeing you at the top of Ihsan's [list of contributors](https://github.com/ihsan-project/ihsan-infra-pulumi/graphs/contributors) would bring us joy and humble us. 