<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Build a Chatbot with Amazon Lex

**Project Link:** [View Project](https://nextwork.ai/projects/143bcc99-ef5a-58e7-96f0-45d7c00b761a)

**Author:** Olayiwola Ahmed

---

## Introducing Today's Project!

### Project overview

In this project, I built a chatbot for an imaginary banking service called BankerBot using Amazon Lex. The chatbot is designed to interact with customers, understand their requests, respond to greetings, and handle questions it cannot recognize.\
\
I completed this project to gain practical experience with AWS conversational AI services and understand how chatbots are created, configured, and tested in the cloud.

### What is Amazon Lex?

Amazon Lex is an AWS service used to build conversational interfaces such as chatbots and voice assistants. It uses natural language understanding (NLU) to interpret what users say or type and identify their intentions.

### Key tools and concepts

The main AWS service I used was Amazon Lex, alongside AWS Identity and Access Management (IAM) for permissions and role configuration.\
\
Key concepts I learned include chatbot creation, intent classification, natural language understanding, intent confidence scores, fallback handling, response variations, and initial chatbot responses.

### Personal reflections

One thing I didn't expect in this project was how much configuration goes into making a chatbot respond properly. I initially thought creating a chatbot was mostly about writing responses, but I learned that it also involves defining intents, configuring fallback behaviour, and testing how the chatbot handles different user inputs.

### Project timeline

This project took me approximately 1 hour to complete. The most challenging part was understanding how intents and fallback responses work together, especially when the chatbot receives inputs it doesn't recognize.

It was most rewarding to see BankerBot respond to different messages and handle unrecognized inputs using the configurations I created.

I chose to do this project today because I wanted to gain more practical AWS experience and explore how cloud services can be used to build interactive applications.

## Setting up a Lex chatbot

### Approach to chatbot setup

In this step, I created a chatbot using Amazon Lex because I wanted to understand how conversational applications are built and configured on AWS.

### Chatbot creation process

I created my chatbot from scratch with Amazon Lex. Setting it up involved providing a chatbot name, selecting the appropriate language and configurations, and setting up the necessary permissions.\
\
I named the chatbot BankerBot, based on the imaginary banking service used throughout this project.

### IAM role configuration

While creating my chatbot, I also created a role with basic permissions because Amazon Lex needs the appropriate IAM permissions to perform its required operations.\
\
IAM (Identity and Access Management) allows AWS services to access other resources securely through assigned permissions rather than giving them unrestricted access.

### Intent classification confidence score

In terms of the intent classification confidence score, I kept the default value of 0.40.\
\
This means Amazon Lex uses 40% as its confidence threshold when deciding whether an incoming message matches an intent. If the confidence score is below this threshold, the chatbot can treat the input as unrecognized and trigger its fallback intent.

![Setting up a Lex chatbot](https://nextwork.ai/olayiwola-ahmed/uploads/143bcc99-ef5a-58e7-96f0-45d7c00b761a_97dc2351)

## Intents

In this step, I trained BankerBot because it needs to learn how to identify what users want when they interact with it.

### Creating my first intent

Intents are what a user is trying to get or achieve from you during a conversation

I created my first intent, WelcomeIntent, to respond to the first message of someone trying to converse

### Testing chatbot responses

I launched and tested my chatbot, which could respond successfully when I entered different greeting messages that matched the WelcomeIntent configuration.\
\
This allowed me to confirm that the chatbot could recognize basic greetings and return the responses I had configured.

## Handling unrecognized inputs

My chatbot returned the error message 'Intent FallbackIntent is fulfilled' when I entered messages that did not match any of the intents I had configured.\
\
This happened because Amazon Lex could not identify a suitable intent for those messages. Instead of leaving the conversation without a response, it triggered its default FallbackIntent.\
\
This showed me the importance of configuring a fallback response so the chatbot can still communicate with users even when it doesn't understand their requests.

![Handling unrecognized inputs](https://nextwork.ai/olayiwola-ahmed/uploads/143bcc99-ef5a-58e7-96f0-45d7c00b761a_505be5b8)

## Configuring FallbackIntent

In this step, I configured the FallbackIntent to give BankerBot a meaningful response whenever it receives an input it cannot recognize.\
\
I did this because I wanted the chatbot to handle unexpected messages properly instead of returning an unhelpful default response.

### When FallbackIntent triggers

FallbackIntent is a default intent in every chatbot that gets triggered when the chatbot cannot confidently match a user's input to any available intent.

I wanted to configure FallbackIntent because users may not always enter messages that the chatbot has been trained to recognize. A useful fallback response helps keep the conversation going and guides users on what to do next.

### My FallbackIntent configuration

To configure FallbackIntent, I opened its configuration in Amazon Lex and added a custom response message that would be displayed whenever the intent was triggered.\
\
I also added response variations. This means the chatbot can choose from multiple configured messages instead of displaying exactly the same response every time.\
\
For an end user, this creates a more natural conversation and makes the chatbot less repetitive while still communicating that it didn't understand the request.

## FallbackIntent with Variations

![FallbackIntent with Variations](https://nextwork.ai/olayiwola-ahmed/uploads/143bcc99-ef5a-58e7-96f0-45d7c00b761a_c4fc89af)

## Initial Responses

In this project extension, I'm about to configure initial responses for BankerBot. I'm doing this so that users receive a welcome message as soon as they start interacting with the chatbot.

### Setting up initial responses

Initial responses are messages that a chatbot displays at the beginning of a conversation or when a conversation is initiated.\
\
I've set up initial responses for BankerBot to introduce the chatbot to users, welcome them, and provide some guidance on how to interact with it.

### Initial response implementation

The initial response messages I set up are welcome messages that introduce BankerBot and let users know they can begin interacting with it.\
\
For the user, this means they don't have to start the conversation without any direction. They immediately receive a greeting and an introduction that makes it easier to understand how to use the chatbot.

![Initial Responses](https://nextwork.ai/olayiwola-ahmed/uploads/143bcc99-ef5a-58e7-96f0-45d7c00b761a_09bcb9701)
