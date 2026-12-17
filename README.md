# Encrypt-Data-with-AWS-KMS

### October 2026

## Project Overview

A project based off a project template from Nextwork.ai 

In this project, I will demonstrate how to encrypt data using keys created by AWS KMS, manage those keys, and share a key to the target User

### ✍️ What are we doing in this step?

In this step, I will create an encryption key from AWS KMS to perform encryption on data within the DynamoDB

### Tools and concepts

Key concepts and services I learned are key creation, Dynamo Database table creation, key management and deletion.

### Project reflection

This project took me approximately 2-3 hours.

I chose to do this project today because it teaches me how to use AWS's services and how to incorporate encryption and encryption key management into production.

## Encryption and KMS

Encryption is the process of taking a plain text and applying an algorithm to turn that text into cipher text depending on the encryption key given to the algorithm. Companies and developers do this to protect data from unauthorized parties. Encryption keys are essential for this to happen

AWS KMS is a way to create, store, and manage encryption keys. Key management systems are important because they protect encryption keys and store them in a place that the company can easily access them but not the unauthorized parties.

Encryption keys are broadly categorized as either symmetric or assymmetric. I set up a symmetric key because it is easier and faster to setup while also being efficient to encrypt/decrypt large amounts of data.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/f079ad39-684f-427f-bfca-399ba53437bf" />

### ✍️ What are we doing in this step?

In this step, I will create and Dynamo table with DynamoDb and encrypt its contents because it will demonstrate how encryption on to data-at-rest works.

## Encrypting Data

My encryption key will safeguard data in DynamoDB, which is a database used within AWS that is a fast and reliable way to store data for usage

The different encryption options in DynamoDB include a DynamoDB-owned key, an AWS-managed key, and a customer-managed key. Their differences are based on whether AWS provides visibility into and access to the key.

### ✍️ What are we doing in this step?

In this step, I will add content to our table within the database and also see if we can encrypt the contents.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/5f64b413-346a-4be5-8d60-2e1576633d87" />

## Data Visibility

Rather than controlling who has access to the key, KMS manages user permissions by creating and applying key policies/ policy groups to each of the users.

Despite encrypting my DynamoDB table, I could still see the table's items because I am using an authorized account and DynamoDB automatically decrypts an encrypt DB towards the correct user. (Transparent Data Encryption)

### ✍️ What are we doing in this step?

In this step, I will create a rest IAM user to test out the encryption of our table to see if it has worked.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/06112729-5e4c-4746-bf34-d77ff8e22f07" />

## Denying Access

I configured a new IAM user to test the encryption of the database. I did it by going into the IAM management console creating an IAM user then choosing a pre built policy to allow the user full access to the Database.

### ✍️ What are we doing in this step?

In this step, I will going into the test IAM users account and see if the encryption applied to the database has worked.

After accessing the DynamoDB table as the test user, I encountered an error screen saying that the current user is not able to decrypt the contents of the DB.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/2c2c218c-4f71-47d8-b32f-7c59b4c80833" />

## EXTRA: Granting Access

To let my test user use the encryption key, I added the IAM user as a key user to the specific key and they were added via key policy automatically.

Using the test user, I retried decrypting the the DB's contents by accessing the DB management console which is how I was able to verify their access.

Encryption secures data instead of simply preventing access to it. I could combine encryption with security groups and permission management to secure access to a company's resources.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/38737df1-6a69-47d4-868d-4e71d8bf65e2" />

## Overall Keywords and Concepts Learned:

- **AWS KMS (Key Management Service)** is a way to create encryption keys, store, and manage them.

- A **partition key** is how Dynamo DB organizes and distributes data across partitions. **Dynamo DB's partitions** are SSD-backed storage allocations that are replicated across many availability zones within an AWS region that also scales.

- **Symmetric encryption** uses the same key for both parties while Asymmetric encryption uses two different encryption keys for both parties

- **Transparent encryption** means that decryption happens automatically for authorized users.

- **A MAC (Message Authentication Code)** is a way to use a single key to share data with another party. A MAC is a small piece of data create from a message and a secret key. When a message is sent with a MAC, the receiver uses the same secret key to generate a MAC for the received message. If the two MAC messages are identical, it confirms the message was not changed.
