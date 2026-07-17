# Part 3 – Software Architecture, Low-Level Design & Cloud Deployment Strategy

# 1. High-Level Design (HLD)

## Overview

CampusConnect's Notification Service alerts students whenever a new assignment is posted or their enrollment status changes. The feature follows a layered architecture to separate the user interface, business logic, data access, and database operations.

## Modules / Components

### 1. Notification Generation Module
- Detects events such as new assignments, enrollment approval, or enrollment rejection.
- Creates notification messages with the appropriate title and content.
- Sends notification requests to the delivery module.

### 2. Notification Delivery Module
- Delivers notifications through email, SMS, or in-app notifications.
- Tracks whether delivery was successful.
- Retries failed deliveries when necessary.

### 3. User Preferences Module
- Stores each user's preferred notification method.
- Allows users to enable or disable email, SMS, or in-app notifications.
- Retrieves preferences before sending notifications.

### 4. Notification Database
- Stores notification history.
- Maintains delivery status and timestamps.
- Saves user notification preferences.

---

## Layered Architecture

### Presentation Layer
**Responsibilities**
- Displays notifications to students and instructors.
- Allows users to update notification preferences.
- Sends user requests to the Business Layer.

### Business Layer
**Responsibilities**
- Detects notification events.
- Validates business rules.
- Creates notification content.
- Determines which users should receive notifications.
- Passes requests to the Data Access Layer.

### Data Access Layer
**Responsibilities**
- Reads user information and notification preferences.
- Stores notification records.
- Retrieves notification history.
- Communicates with the database.

### Database Layer
**Responsibilities**
- Stores user accounts.
- Stores notification messages.
- Stores notification preferences.
- Stores delivery logs and timestamps.

---

## Notification Flow

1. An instructor uploads a new assignment.
2. The Presentation Layer sends the request to the Business Layer.
3. The Business Layer detects the assignment event and generates a notification.
4. The Business Layer checks each student's notification preferences.
5. The Data Access Layer stores the notification in the Notification Database.
6. The Notification Delivery Module sends the notification using the preferred channel (Email, SMS, or In-App).
7. The delivery status is updated in the database.
8. The student receives the notification.





# 2. Architectural Style Choice

## Chosen Architectural Style: Microservices

The notification service will use a **Microservices Architecture**. In this architecture, the notification service is developed and deployed independently from the existing CampusConnect course and enrollment system. The notification service communicates with other services through APIs or events whenever a new assignment is posted or an enrollment status changes.

### Advantages

1. **Independent Deployment**
   - The notification service can be updated or fixed without affecting the course or enrollment modules.

2. **Better Scalability**
   - During peak times, only the notification service needs additional resources instead of scaling the entire application.

3. **Improved Reliability**
   - If the notification service experiences a failure, the course management and enrollment modules continue to function normally.

### Challenges

1. **Inter-Service Communication**
   - Communication between multiple services requires reliable APIs or messaging, increasing system complexity.

2. **Monitoring and Debugging**
   - Identifying and troubleshooting issues across multiple services is more difficult than in a single monolithic application.




# 3. Low-Level Design (LLD)

## Class 1: Notification

### Attributes
- notificationId : int
- title : String
- message : String
- recipientId : int
- timestamp : DateTime
- status : String

### Methods
- createNotification(title: String, message: String, recipientId: int) : Notification
- markAsSent() : void
- markAsFailed() : void
- getNotificationDetails() : String

### SOLID Principle
**Single Responsibility Principle (SRP):**
The Notification class is responsible only for storing and managing notification data and its status.

---

## Class 2: NotificationDispatcher

### Attributes
- channel : NotificationChannel
- retryCount : int
- deliveryStatus : boolean

### Methods
- send(notification: Notification) : boolean
- retry(notification: Notification) : boolean
- setChannel(channel: NotificationChannel) : void

### SOLID Principle
**Dependency Inversion Principle (DIP):**
The NotificationDispatcher depends on the NotificationChannel interface rather than concrete implementations, making it easy to switch between Email, SMS, or In-App notification services.

---

## Interface: NotificationChannel

### Method Signatures
- send(notification: Notification) : boolean
- validateRecipient(recipientId: int) : boolean

(No implementation code is required.)

### Flexibility Provided

The NotificationDispatcher communicates with the NotificationChannel interface instead of a specific notification service. This allows new delivery channels, such as Push Notifications or WhatsApp, to be added by implementing the interface without modifying the dispatcher, making the system easier to extend and maintain.






# 5. Cloud Deployment Recommendation

## Deployment Model

**Public Cloud**

The notification service should be deployed on a **Public Cloud** because it provides cost-effective infrastructure, easy scalability, and high availability for educational applications like CampusConnect.

## Cloud Service Model

**Platform as a Service (PaaS)**

PaaS is recommended because developers can deploy and manage the notification application without maintaining the underlying servers, operating systems, or networking infrastructure.

## NIST Characteristics

### 1. On-Demand Self-Service

CampusConnect administrators can quickly provision computing resources whenever notification traffic increases without requiring manual intervention from the cloud provider.

### 2. Rapid Elasticity

Cloud resources can automatically scale up during peak enrollment or assignment periods and scale down during normal usage, ensuring efficient resource utilization.

## Cloud Challenge

**Vendor Lock-in**

Using services that are specific to a single cloud provider can make it difficult and expensive to migrate the application to another provider in the future.

## Mitigation

The application should use standard technologies such as Docker containers, REST APIs, and open-source databases wherever possible. This reduces dependence on a single cloud provider and makes migration easier if required.