# CST8915 Lab 3: Full-stack Cloud-native Development: Deploying the Algonquin Pet Store on Azure

**Student Name**: Joshua Chen

**Student ID**: 041280453

**Course**: CST8915 Full-stack Cloud-native Development

**Semester**: Winter 2026

---

## Demo Video

https://youtu.be/xFIE573PVjI

---

## Repositories
Store Front : https://github.com/JChen-AC/CST8915lab3_store_front

Order Service : https://github.com/JChen-AC/CST8915lab3_order_service

Product Service : https://github.com/JChen-AC/product-service-L3P

I attempted my own refactoring of the product service, but was unable to get it to work, so I used the one that was provided instead
Here is my attempted refactoring of the product service : https://github.com/JChen-AC/CST8915lab3_product_service 

---

## Technical Explanations

### What challenges did you encounter when configuring environment variables in the GitHub Actions workflow?

There were no big challenges when configuring the environment variables in the GitHub Action workflow. As the lab instructions and the video were very clear on how to do it. Although it would have been a challenge without them. Since the Static Web App Service had an environment variable setting like the other services, I would have attempted to use it as I did before. I would then have gotten stuck and frustrated trying to debug the issue, since I would have assumed that I did everything right. Also, without the clear instructions, it would have been hard to determine where in the YAML script I would have had to place the environment variables, as again, there is no clear location or reference to use when looking. So, while I did not experience any major challenges when adding the environment variables, I would have without following the instructions. 

### How does deploying microservices on Azure Web App Service differ from running them locally?

While deploying microservices to Azure App Service and deploying them locally are similar, there are still several differences between them. The first difference is how they handle downloading the dependencies. Both deployments will use the dependency files that are there (e.g., requirements.txt), but the difference is in the isolation. App Services will automatically isolate each service and its dependencies from one another since they will be running on different instances. While deploying locally will require the developer to manually isolate each service through virtual environments. Another difference is setting up the environment variables. In App Services, you just go to the environment variables setting, add them. While for deploying them locally, you must create a .env file and add them to it. The next difference is deploying and running the service. With App Service, you must link your GitHub account and the repository, where it will then create a workflow and go through different stages to deploy the code. This takes a bit longer than deploying it locally, which mainly just requires you to run the code. The fourth difference is debugging. With Apps Services, unless you know where you are looking, debugging can be a bit difficult, as there are multiple logs, each containing its own information; there are the deployment logs, the log stream, etc. Meanwhile, with local deployment, there is only really one location for information, which is the terminal. So, while there are similarities when deploying microservices to Azure App Service and locally, there are still some small differences between them that make App Service easier. 

### Why is it important to use environment variables for configurations in a cloud environment?

The reason it is important to use environment variables in a cloud environment is due to the fast-paced nature of cloud computing. In cloud computing, especially when testing, you might be creating and destroying a lot of instances of cloud services. Which would make it hard if you had to go into the code every time you create a new service to replace the dependency variables. This is why you would use environment variables, as it makes it easier and faster to change these dependency variables to fit with the new instance you are working with. 

---