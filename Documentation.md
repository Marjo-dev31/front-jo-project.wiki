This application use Angular 19 (for know prerequisites go to README.md)

In this section, you can find important informations.

# Architectural

## The route of an HTTP request:

![image](https://github.com/user-attachments/assets/42b6767f-c45b-4241-9f4d-c73eb3139147)

## Interceptors and guards

There are 2 interceptors to manage the HTTP request.
The 'auth.interceptor' to add the token (if exists) to the header of the request and the 'error.interceptor' to redirect to error page if there is an error in the request with a switch case.

There are 2 guards exist to allows you to access personal account and back-office: the 'auth.guard' to check if a token exists (if not, redirect to login page) and the 'role.guard' to check if the user have the right to access the section 'Dashboard' (if not, redirect to login page').

# Security

* All input in forms are sanitize (with angular) to avoid XSS vulnerabilities,
* All input in form have Validators (type, length, pattern, require...),
* Password use a pattern with the CNIL recommendation
* Implementation of separation of duties and rights with guards and interceptors.

# Deployment

* I use Amazon Web Service and S3 (Simple Storage Service) bucket. Before to create a bucket, you need to build your Angular application (ng build). Then I create a bucket and upload dist folder. I enable static web site hosting and add a bucket policy.
* I create a Cloud Front connected with the S3 bucket to make secure connection with HTTPS protocol. (https://d12az1cp0piu7r.cloudfront.net/index.html) => in expectation to deploy an https connection to API

![Capture d’écran 2025-05-23 à 16 33 33](https://github.com/user-attachments/assets/04fa0443-4aa2-4a8f-8636-1c7bba08a448)

* See official documentation to create a S3 bucket: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html

# Futur developments

* Implementation of lazyloading,
* Implementation of contact page with form,
* Implementation of functionality password forgotten,
* Implementation of Angular Universal for improve SEO.

