## Page overview

This page provides overall information about handling the textual translations using Spring Locale Context.

## Implementation Insights (self-explanatory)
Translation works on the basis of "Accept-Language" header passed in the HTTP request.

Core logic sits in,

1. AcceptHeaderResolver.java
2. LocaleConfiguration.java
3. messages*.properties
4. processTranslation method in SpringBootTranslationServiceImpl.java

## Running this code in Development Environment
Code is runnable on a standalone PC having Java 1.8, STS IDE, Postman Client
1.	Checkout the repository
2.	Import the projects into STS workspace
3.	Do Maven -> Update project
4.	Do Maven build of the micro-services module
5.	Run micro-service module
6.	Use curlrequest.txt, import the curl into Postman client. Add 'Accept-Language' header with possible values (en, de, zh, ja)

## Out of Scope
Part of test coverage, JUnit test cases will be added to this repository later in sometime