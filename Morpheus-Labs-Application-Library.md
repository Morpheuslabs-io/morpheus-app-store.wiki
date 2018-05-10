# Welcome to the Morpheus Labs App Store wiki!

Morpheus Labs will share the functions of the App Store, screenshot and source codes snippet with the public here as the source codes are in another Morpheus Labs own private repository and not open for public access.

The contents in the wiki will be updated periodically when more info needs to be shared with public.

## The basic functions of the Application Library:

* Publish Application
* Download Application
* Rating for Application, Publisher and Subscriber
* List Applications
* Search Applications
* View Application Details
* Token Payment
* Billing
* Application Trial Management

## Additional Functions

Token Exchange - we will evaluate the usage of using other tokens in our Application Library, we will implement token exchanges in App Store if this feature is required.

## Application Library Use Case Scenarios

A platform user wants to explore and search for a basic Ethereum wallet application from the Application Library and further customize it to meet its company's specific and unique need.

Assumes that the company that the platform users belongs to has subscribed a standard service from Morpheus Labs BPaaS. The company has been given a number of platform users to be able to use the platform for Blockchain application development and testing. 

### Use case scenario 1 - Explore and Download an Application (for Trial)

1. A platform user logins to the Platform Dashboard
1. Navigate to Application Library
1. Display the Application Library Dashboard (Applications are categorized by different types of blockchain, such as Ethereum, HyperLedger Fabric, NEM, Multichain, etc.)
1. Explore applications and click an application to view the details about the application, rating of the publishers.
1. Download for Trial. The Application Library will record the user has downloaded the application for trial and start counting based on the trial duration set by the publisher for the application.
1. The application will be downloaded to the user's repository or imported into user's workspace (that provides the blockchain application development tools and runtime environment)
1. The platform user will start trying the application in the platform's CDE (Cloud Development Environment)

### Use case scenario 2 - Search an application

1. A platform user logins to the Platform Dashboard
1. Navigate to Application Library
1. Display the Application Library Dashboard (Applications are categorized by different types of blockchain, such as Ethereum, HyperLedger Fabric, NEM, Multichain, etc.)
1. Search application
1. From the search result, select and click an application to view the details about the application, rating of the publishers.

### Use case scenario 3 - Publish an Application

1. A platform user logins to the Platform Dashboard
1. Navigate to Application Library and select Publish button
1. It will show the list of My Repositories available for publish (from My Repository)
1. Select an application to pulish
1. In the popup window, fill in the application metadata, payment and promotion info, and submit publish request
Morpheus Labs will receive and review the request based on predefined and published platform Application standards, once the Application publish request has been approved, the application will be listed in the Application Library.

### Use case scenario 4 - Explore and Download an Application (for subcription)

1. A platform user logins to the Platform Dashboard
1. Navigate to Application Library
1. Display the Application Library Dashboard (Applications are categorized by different types of blockchain, such as Ethereum, HyperLedger Fabric, NEM, Multichain, etc.)
1. Explore applications and click an application to view the details about the application, rating of the publishers.
1. Download for Subscription. Popup UI to show the payment info and ask for confirmation. The user confirms the subscription and download. Based on the application subscription price, MITx tokens will be transferred from user's wallet address to the publisher's wallet address.
1. The application will be downloaded to the user's repository or imported into user's workspace (that provides the blockchain application development tools and runtime environment)
1. The platform user will start trying the application in the platform's CDE (Cloud Development Environment)

### Use case scenario 5 - Convert from Trial to Subscription

1. A platform user logins to the Platform Dashboard
1. Navigate to Application Library
1. The trial application(s) will be displayed in Application Library.
1. Select the application that to subscribe and click on the application to confirm the subscription (with the subscription fee, term and condition info).
1. Once the subscription has been confirmed. The subscription fee (in MITx tokens) will be transferred to the publisher's wallet address from the user wallet address, and the commission fee (in MITx tokens) will be transferred from publisher's wallet address to Morpheus Labs wallet address.
1. Once the payment has been completed successfully, the application will be downloaded to the user's repository or imported into user's workspace (that provides the blockchain application development tools and runtime environment)
1. The platform user will start using the application in the platform's CDE (Cloud Development Environment)


## Design Explained

### Considerations of using Smart Contract in Application Library

* The smart contract will record the following info in the blockchain: publisher info including proof of expertise of publishers; published applications including metadata and price info; subscriber info;  application publish and subscribe transactions including token transactions;
* The benefit of using the smart contract here: recorded data and smart contract conditions are immutable and transparent; secured payments using tokens
* The smart contract will be implemented on Ethereum in the current design.
* ML sidechains will be implemented for better performance and scalability and also able to meet ML BPaaS specific needs.
