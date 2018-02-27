# Welcome to the Morpheus Labs Application Library wiki!

Morpheus Labs will share the functions of the Application Library, Screenshot and source codes snippet with the public here as the source codes are in another Morpheus Labs own private repository and not open for public access.

The contents in the wiki will be updated periodically when more info needs to be shared with public.

## The basic functions of the Application Library:

* Publish Application
* Download Application
* Rating for Application, Publisher and Subscriber
* List Applications
* Search Applications
* View Application Details
* Token Payment
* Token Exchange
* Application Trial Management

## Application Library Use case scenarios

### Use case scenario 1 - Explore and Download an Application

A platform user wants to explore and search for a basic Ethereum wallet application from the Application Library and further customize it to meet its company's specific and unique need.

Assumes that the company that the platform users belongs to has subscribed a standard service from Morpheus Labs BPaaS. The company has been given a number of platform users to be able to use the platform for Blockchain application development and testing. 

1. A platform user logins to the Platform Dashboard
1. Navigate to Application Library
1. Display the Application Library Dashboard (Applications are categorized by different types of blockchain, such as Ethereum, HyperLedger Fabric, NEM, Multichain, etc.)
1. Explore applications and click an application to view the details about the application, rating of the publishers.
1. Download for Trial. The Application Library will record the user has downloaded the application for trial and start counting based on the trial duration set by the publisher for the application.
1. The application will be downloaded to the user's repository or imported into user's workspace (that provides the blockchain application development tools and runtime environment)
1. The platform user will start trying the application in the platform's CDE (Cloud Development Environment)

### Use case scenario 2 - xxx

### Use case scenario 3 - xxx

## Design Explained

### Considerations of using Smart Contract in Application Library

* The smart contract will record the following info in the blockchain: publisher info including proof of expertise of publishers; published applications including metadata and price info; subscriber info;  application publish and subscribe transactions including token transactions;
* The benefit of using the smart contract here: recorded data and smart contract conditions are immutable and transparent
* The smart contract will be implemented on Ethereum

### Considerations of interfacing with Membership Management module



