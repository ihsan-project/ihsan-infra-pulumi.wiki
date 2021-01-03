# Infrastructure as Code (IaC)

There are a lot of good reasons to use code to manage infrastructure:
- Document the nuances through the code that sets up the services you're using
- Automate spinning up and down hundreds of services with a single command
- Version control updates

Yet one of the biggest value we get out of IaC is that it allows us to document and open-source our infrastructure so that you can learn from it. The Ihsan Project is a learning platform, and it's easier to explain through code how to get the applications you build onto production-ready servers with all the basic securities in place. The other option is to use videos and tutorials, most of which will quickly become obsolete as UI/UX of the services constantly changes.

# Pulumi

The founder of Pulumi, explains the value of Pulumi better than we can in his blog post, [Why Pulumi?](http://joeduffyblog.com/2018/06/18/hello-pulumi/).
> TL;DR, with Pulumi, 38 pages of manual instructions become 38 lines of code. 25,000 lines of YAML configuration becomes 500 lines in a real programming language. - Joe Duffy

And he's not joking around, we have experienced it first hand how Pulumi condenses not just lines of code, but also years of experience in modern, secure, and high-availability systems on a cloud service like AWS.

It's also critical for Ihsan that Pulumi supports modern languages and systems like Node.js. This reduces how many languages and frameworks Ihsan developers will need to be familiar with. One of the biggest deterrents for beginners in this field is how many different things they will need to learn before they can do even the most basic of things.

## Pulumi Crosswalk

You'll notice that there is the use of `@pulumi/awsx` module along with `@pulumi/aws`. The `x` is a set of higher-order libraries called Pulumi Crosswalk.

Again they do a better job [explaining Crosswalk](https://www.pulumi.com/docs/guides/crosswalk/aws/),
> Pulumi Crosswalk for AWS supports “day one” tasks, such as creating your initial container-based workloads using Amazon Elastic Container Service (ECS)... Pulumi Crosswalk for AWS also supports “day two and beyond” tasks, such as scaling your workload, securing and integrating it with your existing infrastructure, or going to production in multiple complex environments. This includes Amazon Virtual Private Cloud (VPC) for network isolation, AWS Auto Scaling for dynamic scaling, Amazon CloudWatch for monitoring, alarms, and dashboards, and AWS Identity and Access Management (IAM) for securing your infrastructure.

# Ihsan Infrastructure

## Amazon Web Services (AWS)

AWS is both familiar to us, as well as the biggest player in the game. AWS might be more daunting to beginners because it is older and has a lot more widgets that don't come with all the right defaults. 

But IaC helps alleviate these challenges, leaving behind only the benefits of the most widely used cloud platform on the planet. There are [best practices](https://cloudacademy.com/aws-best-practices/) to keep in mind, and Ihsan's IaC framework attempts to address many of these.

## Cloudflare

We toyed with the idea of sticking to only AWS services, like Route 53 to provide DNS and Cloudfront for CDN. [Cloudflare provides](https://www.youtube.com/watch?v=vZmRTykmxiw) those two, but they also offer managed security out of the box that we just don't want to re-create and maintain. 

We advise people to do the same, the level of security that Cloudflare provides is not going to be easily reproduced. And even if you did reproduce it for a moment, you'll have trouble keeping up with the speed at which the industry changes around security.

# Ihsan Paretto
![](https://res.cloudinary.com/khatm/image/upload/v1598809378/Khatm_Infrastructure_Full_p9gebn.png)

The above diagram is what the Ihsan Paretto branch will provide out of the box.

There are dozens of AWS services that are brought together to provide Ihsan's architecture, and we ourselves don't know most of them because Pulumi and AWS abstract them away. Below are some of the ones that we use and configured to get things working in the Ihsan way.

## Elastic Container Service (ECS)

![](https://res.cloudinary.com/khatm/image/upload/v1598809378/Khatm_Infrastructure_ECS_a8qqmw.png)

Containerization is the modern way to provide infrastructure. In the past, the DevOps (or infrastructure engineer)  needed to work closely with the Application Engineer to correctly provision the server.

If the AppDev wanted to use Spring Boot, the DevOps would have to know what version of Java and JVM the application needs, and then provision the right server with the right OS and software installed. This strong link between an AppDev and the DevOps slows down development and causes issues due to miscommunication.

Containerization moves the responsibility of configuring the OS and the software to the AppDev. The DevOps doesn't need to know those things anymore, what they need to do is manage the containers and wiring the communications to the containers properly. Then what happens within the container is the AppDev's problem, the DevOps might never have to talk to a pesky AppDev ever again.

AWS ECS is a [container orchestration service](https://www.youtube.com/watch?v=zBqjh61QcB4). An ECS Service manages "tasks," which are the containers, and makes sure they are provided the right configurations, environment keys, and are scaled up and down according to scaling rules.

## Amazon Secrets Manager (ASM)

![](https://res.cloudinary.com/khatm/image/upload/v1598809378/Khatm_Infrastructure_ASM_gifkz1.png)

Hackers aren't just pinging your servers and testing your connections, they're also trying to learn about you and find out how you tick, especially where you've stored your secrets. The biggest security risk is you and your behavior. Do you write down your secrets and passwords on a piece of paper somewhere? Do you store it on a file on your computer? Or do you put it on a Google Document or some other online service?

The biggest vulnerability isn't technical, it's the fact that you have your secrets on an internet service that doesn't have MFA enabled, with a login that hasn't been changed in 2 years.

ASM helps you store your secrets on an AWS service that only a few have access to. It provides automatic rotation of your passwords so that even you don't know what the secrets are. ECS pulls those secrets during deployment, and provide them to your containers as environment keys. The AppDev develops the application assuming those keys will be provided with the right values once deployed, they won't be able to see the secrets either.

### Task Execution Role

Access to resources is controlled through policies and roles. Resources and users adopt a role, and policies are attached to the role to specify which and how much of the resource the role can use. 

Pulumi Crosswalk and AWS use default policies and roles to manage the access required for the basic functioning of the resource. ECS creates two roles by default, a task role that is given to each of the containers, and a task execution role given to the ECS control plane.

For the ECS control plane to inject the secrets into the task containers, it must have access to ASM. The Ihsan infrastructure creates a custom role for ECS task execution that includes the policies it needs to accomplish it's ECS task execution role, along with the policies required for access to ASM.

## Continuous Deployment

![](https://res.cloudinary.com/khatm/image/upload/v1598809378/Khatm_Infrastructure_Continous_Deployment_htzgfw.png)

Continuous deployment isn't just for convenience, although that is very important in product development. Often there's a single point of failure where some individual's computer is the only one set up to build and deploy the code. If that person, or their computer, were to fail your business will be in jeopardy.

But let's say that you're not a business yet. You're an individual and this is a side project that you hope will one day become a business. Eventually, most ventures fail because there is a key person who becomes distracted or bored and walks away for a few days or a few weeks. And they won't come back because of all the overhead that they've lost and will have to regain before they can continue on the project from where they left off. Build and deploy are a HUGE part of that overhead, and most projects fail or fizzle out because of this mundane reason.

Using Pulumi to build up and tear down the system as you need allows you to focus on development. When life happens you can tear it all down, saving you the cost of maintaining the fragile system you've built. When you're ready to pick it back up, Pulumi and IaC will help you continue from where you left off.

## VPC

AWS provides a default VPC that services will be created within unless you specify one of your own. Here's [a good primer](https://www.stratoscale.com/blog/cloud/vpc-for-dummies/) on VPCs, and the different components that play a part in the intranet within the VPC.

The default VPC has security holes, so it's suggested that you create your own and build up the control list meticulously. Only setting the minimum privileges, policies, and roles that are required for each service or user to do their task.

When using Pulumi AWS Crosswalk to create a VPC, they give you four subnets in two zones out of the box. The subnets will be paired public with private into a zone each.

![](https://res.cloudinary.com/khatm/image/upload/v1598809378/Khatm_Infrastructure_VPC_whbtti.png)

The two zones give you higher availability in case the servers in one zone (these are literal physical locations) go down. The idea is that you duplicate your servers and other resources and spread your traffic around. If one zone goes down, these AWS resources are designed to redirect flow to the resources in your remaining subnets.

Pulumi by default sets up two NAT gateways, one to serve internet egress traffic for services from each of the private subnets. Ingress traffic (traffic from the internet into your VPC) is controlled through a Load Balancer. Resources in the public subnet have interfaces with the Internet Gateway and can create TCP connections to resources outside the VPC.

Even though it's good practice to have two web servers, not just to manage load (which might not be an issue when you're starting off), but to maintain high availability in case one of your instances goes out. But, you don't need two NAT gateways right from the start. NAT gateways cost money, and so our VPC configuration has `numberOfNatGateways: 1`. The single NAT Gateway will round-robin serve egress connections for resources in each of the two private subnets.

## Security Groups

An important part of controlling access to resources is through network firewall settings. AWS uses [security groups](https://cloudacademy.com/blog/aws-security-groups-instance-level-security/) to manage egress and ingress flow for resources within that group.

Pulumi makes our life easy with their `Input` and `Output` classes for each of the `Resource` arguments and sets up resources intelligently based on Input arguments. For example, the following will have Pulumi create an ECS Service with a security group with the egress and ingress ports specified by the `Listener` on the Load Balancer. 
```
new awsx.ecs.EC2Service("api-service", { 
  taskDefinitionArgs: {
    ...
    containers: {
      ...
      portMappings: [loadBalancerInstance] 
    }
  }
})
```
But we want a little more control over the ingress and egress of our most vulnerable resource, the [Load Balancer](https://www.ibm.com/cloud/learn/load-balancing).

The Load Balancer is the outside world's gateway into our VPC, it has a public IP address that, by necessity, has to be published and connected to your www.website.com through a DNS. To make sure that connections to our servers are secure, we only want HTTPS on port 443 (SSL) to be allowed to ingress into the Load Balancer. Ihsan uses a custom security group just for the Load Balancer to control that ingress.

Ihsan uses ACM to manage certificates to [create SSL connections](https://www.cloudflare.com/learning/ssl/how-does-ssl-work/) from a registered domain. Once a certificate is registered with ACM, Pulumi can find that certificate, using the certificate's domain property, and attach it to the Load Balancer's Listener.

![](https://res.cloudinary.com/khatm/image/upload/v1598809364/Khatm_Infrastructure_Security_Groups_rnbhjc.png)

The Ihsan Paretto branch doesn't practice end-to-end SSL, so the Load Balancer's Listener will end the HTTPS connection there, and direct normal HTTP traffic over port 80 to the rest of the resources within the VPC. To protect these resources, they are placed with a Security Group whose only ingress is from the Load Balancer.

## Cloudwatch

Metrics and logs are essential for development, debugging, and controlling costs. Pulumi offers libraries to create dashboards in AWS Cloudwatch. Each Resource has `metrics` that can be extracted for an instance of a Pulumi Resource.