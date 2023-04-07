# Introduction

Welcome to the GitHub Wiki page that will guide you through the step-by-step process of setting up Google Drive API credentials and configuring a Spring service. Here, you will find comprehensive instructions and explanations to ensure a smooth setup experience. You will learn how to create a project in the Google Developer Console, enable the Google Drive API, generate API credentials, and configure them in your Spring service. The wiki will cover all the necessary details, including setting up OAuth 2.0 authorization, obtaining client ID and client secret, handling authentication, and making API calls using the Spring framework. By following the instructions provided on this page, you will be well on your way to integrating Google Drive API into your Spring service with confidence and ease.


# Step-by-Step Guide

## 1. Google Drive API Credentials setup

![step1](https://user-images.githubusercontent.com/77991435/230670446-154b1381-1d7d-4157-8f15-cd6823be63f2.png)

![step2](https://user-images.githubusercontent.com/77991435/230670633-41318582-6b53-4b26-85ad-37c9de8b4d1e.png)

![step3](https://user-images.githubusercontent.com/77991435/230670672-27af7bf8-6b3b-49fe-84a3-8107668bd735.png)

![step4](https://user-images.githubusercontent.com/77991435/230670780-11fd8467-1f6f-4cfb-b384-195e96e10e06.png)

![step5](https://user-images.githubusercontent.com/77991435/230670819-9ee769aa-c515-40ae-9aff-c6b1321dde44.png)

![step6](https://user-images.githubusercontent.com/77991435/230670937-ed32205e-4825-42aa-afaa-01acd3e04a7f.png)

## 2. Service setup

Configuring the Spring service is a straightforward process that can be accomplished in a few simple steps:

1. Clone the project from GitHub, and navigate to the project folder.
2. Add the downloaded client-secret.json file to the project folder.
3. Run the application.
4. Call the configuration endpoint specified in the FileConversionController using Postman.
5. You will receive a URL that will take you to sign up with the Gmail account that you used in the Google Drive API setup.
6. Your credentials will be stored in the driveCredentials folder.
7. Congratulations! You are all set and ready to use the service.