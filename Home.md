# Welcome to the ice-cream-app wiki!

## Summary
The mobile app is a project to explore and learn about the SQL database. Along the way, we plan to build a fully functioning Flutter app that allows users to perform CRUD operations on reviews of a number of ice creams. The SQL Database is being run on a Google Cloud SQL instance, and the backend will be serverless. Our Flutter app will use REST queries to hit Google's API Gateway. The Gateway will route the request to the appropriate Google Cloud Run function (think AWS Lambda function), interact with the SQL instance, and return the result back to the mobile app. If time allows, we may add a Google Sign-in and Apple Sign-in feature for users to verify their profile before posting reviews.

## Structure
Check out the UI Mockup to see the UI Design made using Invision Studio. Also, the API Contract defines the API we will use to communicate between the mobile and backend.

### Project due April 30th 2021