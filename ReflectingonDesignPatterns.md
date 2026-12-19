---
layout: essay
title: "The Structure of Modern Websites"
date: 2026-12-03
labels: [Model-View Architecture, Composite Pattern, Design Patterns, Litt-Nebula]
type: essay
draft: false
---
Kevin Lee



ICS 314

# Design Patterns

<img src="/img/composite.png" alt="TypeScript Logo" width="400" />

## Introduction

The intricacies of website development are fascinating. Everything from navigating menus to clicking buttons involves layers of functionality that users never get to see. Model-View Architecture is a part of design patterns that is seen and used everywhere. Design patterns are standardized ways of development. They provide developers with proven ways to organize code, making applications easier to build, understand, and maintain. Most modern websites rely on this design pattern to create an intuitive experience for both the users and developers. So what exactly is Model-View Architecture? It is the organization of how data receives, updates, and adds, being separated from the displayed information and user interaction. In other words, users interact and use the website and that data is sent to the database systems. Understanding these patterns is important for software engineers because they influence how applications are structured behind the scenes. In my ICS 314 course at UH Manoa, learning about these concepts has helped me better understand the reasoning behind how modern applications are developed.

## Model-View Architecture in LittNebula

<img src="/img/mv.png" alt="TypeScript Logo" width="240" />

A current project I am working on for my ICS 314 course is a perfect example of how this can be useful in development. It is called Litt-Nebula and is a word cloud application that allows users to analyze and visualize text. Every button, page, and part of our application’s user interface is built using React and the Next.JS framework. Whenever a user creates a word cloud, Prisma, which is our database interface, sends that information to PostgreSQL to be stored. This separation of tasks allows developers to be flexible when developing. Being able to work on how our word cloud pulls data to display it properly separately is an invaluable aspect of Model-View Architecture. This also makes it easier to update certain parts of the application without having to rewrite or modify unrelated sections. Through developing LittNebula, I have learned how separating these responsibilities can make an application more organized and easier to maintain.

## Composite Pattern in LittNebula

<img src="/img/analyzer.png" alt="TypeScript Logo" width="240" />

Zooming out, our project is developed using a composite pattern design. Smaller components are used together to create larger structures. Using React, we organized our application into several pages, each with its own set of features. Our word cloud analyzer page displays the word clouds, a merged word cloud, a chart further analyzing the merged word cloud, and descriptions. These individual components allow for a complete and function analyzer page. An essential part of our application are word clouds. They provide a visualization of their imported text for further analysis and research. To display several word clouds on one page, we decided to compartmentalize them into a single card component. These cards allow users to see quick important information about the word cloud and they are able to click on them to view the full page. Since we display these cards on our landing page, dashboard, profile pages, and search page, it was vital to create a single component that can be imported. 

## Conclusion

Ultimately, design patterns play an important role in making software development more organized and manageable. Model-View Architecture helps separate how information is stored and processed from how it is displayed, while the Composite Pattern allows smaller components to work together to create larger features. Both approaches make it easier for developers to maintain, modify, and expand an application as it grows. In a project like LittNebula, where many different features must work together, having an organized structure is essential. Components like our ward cloud card were extremely beneficial in development. Utilizing design patterns to develop software can enhance both the user and developer experience. Although users may only see the finished website, the design patterns behind it help make everything function smoothly.

## Brief on AI Usage

To create this essay, I used generative AI to help me formulate ideas and topics. AI was helpful in explaining concepts in further detail as well. I did not find it helpful to write out the essay itself as my writing usually conflicts with generative AI.
