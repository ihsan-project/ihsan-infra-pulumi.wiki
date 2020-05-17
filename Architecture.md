# Infrastructure as Code (IaC)

There are a lot of good reasons to use code to manage infrastructure:
- Document the nuances through the code that sets up the services you're using
- Automate spinning up and down hundreds of services with a single command
- Version control updates

Yet one of the biggest value we get out of IaC is that it allows us to document and open-source our infrastructure so that you can learn from it. Khatm is a learning platform, and it's easier to explain through code how to get the applications you build onto production-ready servers with all the basic securities in place. The other option is to use videos and tutorials, most of which will quickly become obsolete as UI/UX of the services constantly changes.

# Pulumi

The founder of Pulumi, explains the value of Pulumi better than we can in his blog post, [Why Pulumi?](http://joeduffyblog.com/2018/06/18/hello-pulumi/).
> TL;DR, with Pulumi, 38 pages of manual instructions become 38 lines of code. 25,000 lines of YAML configuration becomes 500 lines in a real programming language. - Joe Duffy

And he's not joking around, we have experienced it first hand how Pulumi condenses not just lines of code, but also years of experience in modern, secure, and high-availability systems on a cloud service like AWS.

It's also critical for Khatm that Pulumi supports modern languages and systems like Node.js. This reduces how many languages and frameworks Khatm developers will need to be familiar with. One of the biggest deterrents for beginners in this field is how many different things they will need to learn before they can do even the most basic of things.

With the help of Pulumi, Khatm can make those basic things available to beginners from day one.

# Khatm Infrastructure

## Amazon Web Services (AWS)

AWS is both familiar to us, as well as the biggest player in the game. AWS might be more daunting to beginners because it is older and has a lot more widgets that don't come with all the right defaults. But IaC helps alleviate these challenges, leaving behind the benefits of the most widely used cloud system on the planet.

## Cloudflare

We toyed with the idea of sticking to only AWS services, like Route 53 to provide DNS and CDN. But Cloudflare also provides security out of the box that we just don't want to re-create. We advise people to do the same, the level of security that Cloudflare provides is not going to be easily reproduced.

# Khatm Paretto
[TODO: Infrastructure Diagram]

The above diagram is what the Khatm Paretto branch will provide out of the box.

## Elastic Container Service (ECS)

Containerization is the modern way to provide infrastructure. In the past, the DevOps (or infrastructure engineer)  will need to work closely with the Application Engineer to provision the server in the right way.

If the AppDev wanted to use Spring Boot, the DevOps would have to know what version of Java and JVM the AppDev is going to be using, and then provision the right server with the right OS and software installed to be able to run the application. This strong link between an AppDev and the DevOps slows down development and causes a lot of issues due to miscommunication between the two.

Containerization moves the responsibility of configuring the OS and the software to the AppDev. The DevOps doesn't need to know those things anymore, what they need to do is manage the containers and wiring the communications to the containers properly. Then what happens within the container is the AppDev's problem, the DevOps might never have to talk to a pesky AppDev ever again.

AWS ECS is a container orchestration service. An ECS Service manages "tasks," which are the containers, and makes sure that the tasks are provided the right configurations, environment keys, and are scaled up and down according to configuration and use.

## Amazon Secrets Manager (ASM)

Hackers aren't just pinging your servers and testing your connections, they're also trying to learn about you and find out how you tick, and where you've stored your secrets. The biggest security risk is you and your behavior. Do you write down your secrets and passwords on a piece of paper somewhere? Do you store it on a file on your computer? Or do you put it on a Google Document or some other service online? 

The biggest vulnerability isn't technical, it's the fact that you have your secrets on an internet service that doesn't have MFA enabled, with a login that hasn't been changed in 2 years.

ASM helps you store your secrets on an AWS service that only a few have access to. It even provides automatic rotation of your passwords, so that even you don't know what the secrets are. ECS can pull those secrets and provide them to your containers as environment keys. The AppDev develops the application assuming those keys will be provided with the right values once deployed, they won't be able to see the secrets either.