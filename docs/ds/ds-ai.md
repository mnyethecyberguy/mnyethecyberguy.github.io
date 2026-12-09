---
icon: lucide/cpu-ai
tags:
  - Data Science
  - Python
---

# Data Science & AI

This section introduces the basic concepts about Artificial Intelligence, Machine Learning, and Data Mining. 

## Artificial Intelligence

Artificial Intelligence (AI) is a part of our daily lives, whether we recognize it or not. When we use navigation apps, order products online, or use our phones, we interact with AI. AI makes our day go easier, allows companies to be more efficient, accelerates new medicine development, improves the safety and security of our critical infrastructures, entertains us with video games, but also makes many of us uneasy about the future.

So, What is AI? Artificial intelligence is a field of computer science that focuses on building computer systems and algorithms that can perform tasks that typically require human intelligence, like learning, reasoning, spotting patterns, or understanding language. We can broadly classify AI algorithms into two groups: knowledge-driven (expert systems) and data-driven (machine learning).

### Knowledge-driven AI

Let’s consider a simple example- 2D shape recognition, which is a very trivial task for humans but extremely challenging for computers. We can easily distinguish a rectangle from a square, regardless of their orientation, surroundings, different colors, or textures. Without discussing the various theories on how humans recognize shapes, let’s assume we were asked to write a computer program to recognize 2D shapes. What should we do to achieve this task?

Probably, we will start asking these two groups of questions:

i) What are the shape features that we use to recognize them? How can we represent a shape on a computer?

ii) How do we decide that a square is a square? What is our reasoning processes to figure out a shape from a given set of features?

These two groups of questions correspond to the two important tenets of human intelligence: knowledge and reasoning. Earlier approaches to AI, developed in the 1960s and 1970s, aimed to emulate the decision-making process of human experts. We refer to these approaches as Knowledge-Driven AI (Figure 1).  To classify shapes, a human expert will use shape features such as the number of sides, number of corners, aspect ratio (ratio of the longer side to shorter side), symmetry, etc. A human expert will have the factual knowledge of shapes such as an oval shape has no sides and corner; a polygon is made of sides intersecting at corners etc. In order to build a knowledge-driven AI, we need to capture and represent an expert’s knowledge about the domain. Hence, the first step of creating knowledge-driven IA is Knowledge Representation, which is the process of representing information about the real world in a form that a computer can use it to solve a problem.

In addition to facts, a human expert will apply a set of rules to make decisions and generate new knowledge based on these rules. For example, if a shape is an oval and its aspect ratio is one, then the shape is a circle. A knowledge-driven AI should be able to represent such rule-based knowledge and, more importantly, make inferences from given facts. The second component of knowledge-driven AI is the inference engine, which applies logical rules to the knowledge base to derive new information.

Prolog was one of the first programming languages to build knowledge-driven AI applications. The following is a simple Prolog code for shape recognition. The first part of the code lists facts about shapes. For example, `numofsides(circle,1)` means circle has 1 sides. Prolog allows us to define our facts freely as long as we are consistent. The second part of the code has the rules. For example, `isoval(X) :- numofcorners(X, 0), numofsides(X,1)` means that if the number of corners and the number of sides of shape X is zero, then shape X is an oval. Again, `isoval()` is something that we define.

`_` is used as the anonymous variable.  It matches any value, whether Prolog needs or not. You are telling Prolog: “I don’t care what this value is, and I won’t use it later.” For example, `aspectratio(elipse, _)` means the ellipse has some ratio, but we don’t care which

```py
/*facts*/
numofsides(circle,1).
numofsides(square,4).
numofsides(rectangle,4).
numofsides(elipse,1).
numofsides(triangle,3).
numofsides(rectangle,_).

numofcorners(circle,0).
numofcorners(square,4).
numofcorners(rectangle,4).
numofcorners(elipse,0).
numofcorners(triangle,3).

aspectratio(circle,1).
aspectratio(square,1).
aspectratio(elipse, _).

/*rules */
isoval(X) :- 
    numofcorners(X,0), 
    numofsides(X,1).

iscircle(X) :- 
    isoval(X), 
    aspectratio(X,1).
```

Using the open-source tool SWISH, we can ask questions using the simple rules above

Does a circle have 0 sides? (the program will return True)

`numofsides(circle,0)`

Is a circle an oval? (the program will return True)

`isoval(circle)`

Is a square an oval? (the program will return False)

`isoval(square)`

What are the oval shapes? (the program will return X=circle, X=elipse)

`isoval(X)`

![SWISH Interface](../assets/images/swish-demo.png)

What is interesting about the question “Is a circle an oval?” and  “Is a square an oval?” is that we do not have facts about them in our knowledge base.  Prolog can deduce whether these facts are true or not from the provided facts and rules. The inference engine performs this deductive process.

The knowledge-driven AI approach has numerous applications, including diagnosing diseases from symptoms, approving loan applications, and making college acceptance decisions. In all of these applications, we extract knowledge from domain experts, transform it into a form that a computer can process, store it in a database, which we refer to as a knowledge base, and connect facts with complex rules and logic that represent the experts’ reasoning. The resulting AI is called an Expert System that emulates the decision-making ability of a human expert.

### Data-driven AI

Knowledge-driven AI has numerous applications, but also its limitations. For example, our Expert System for 2D Shape recognition still requires a human, albeit not an expert in geometry, to answer the system’s questions, such as how many sides and corners a shape has, etc. Consider that we would like to develop a system to recognize 2D shapes on a fast-moving conveyor belt, allowing a sorting device to separate them accordingly. To be efficient, such a system should work without human interference, typically based on digital camera input.

Let us consider how we can create a computer program to achieve this system. This time our input is not shape futures but a digital image. A digital image is composed of pixels, and we can encode each pixel as 1 if it has a value different from the background color and 0 otherwise. Now we can consider each pixel as a binary variable, X1, X2, X3,…, and the image type as a discrete variable Y. Then, what we need is a mathematical model to map encoded pixel values (X values) to images (Y values). In other words, we will enter a bunch of zeros and ones into the mathematical model, and the model will return us a value representing the shape. As you can imagine, this mathematical model will be quite complicated because it must account for different shapes, sizes, and orientations, resulting in almost an infinite number of possible ways, as shown in Figure 2.

AI can help us solve the problem. What can we do? We can create images of thousands of shape samples with different orientations and sizes, and accurately classify them. This will provide us with a large dataset of images and their shape classification pairs. Now, we can build a mathematical model to recognize the shape from bits of an image. For this approach to be successful, we require a large number of pictures and an algorithm to learn from them. This approach reflects the second approach of AI, which is the data-driven approach. We require human input at the beginning of the process, but once the model is built, it can quickly recognize new shapes without further human intervention. We name this process of learning from data as Machine Learning.

This image illustrates shape classification from binary grid inputs, which is a fundamental concept in pattern recognition, computer vision, and machine learning.

