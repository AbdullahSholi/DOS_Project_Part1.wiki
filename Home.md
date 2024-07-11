# Bazar.com: A Multi-tier Online Book Store

## Overview
Bazar.com is a small online bookstore that carries four books:
1. How to get a good grade in DOS in 40 minutes a day.
2. RPCs for Noobs.
3. Xen and the Art of Surviving Undergraduate School.
4. Cooking for the Impatient Undergrad.

The store uses a two-tier web design consisting of a front-end and a back-end, with microservices implemented at each tier. The front-end tier handles user requests and initial processing, while the back-end consists of two components: a catalog server and an order server.

## Key Features

### 1. Front-End Server Operations
* **Search(topic)**: Allows users to specify a topic and returns all matching entries (title and item number).
* **Info(item_number)**: Allows users to specify an item number and returns details such as the number of items in stock and cost.
* **Purchase(item_number)**: Allows users to specify an item number for purchase.

### 2. Catalog Server Operations
* **Query by Subject**: Returns all entries matching a specified topic.
* **Query by Item**: Returns all relevant details for a specified item.
* **Update**: Allows the cost of an item to be updated or the number of items in stock to be increased or decreased.

### 3. Order Server Operations
* **Purchase(item_number)**: Verifies if the item is in stock by querying the catalog server, then decrements the number of items in stock by one. The purchase request fails if the item is out of stock.

## Problem Statement

You have been tasked to design Bazar.com, the world's smallest bookstore, using a two-tier web design with microservices. The front-end tier will handle user requests and initial processing, while the back-end tier will consist of a catalog server and an order server.

### Components

**Front-End Server**
* Handles user requests.
* Performs initial processing.

**Catalog Server**
* Maintains the catalog with entries for four books.
* Tracks the number of items in stock, cost of the book, and the topic of the book.
* Supports two topics: distributed systems and undergraduate school.
* Supports query and update operations.

**Order Server**
* Maintains a list of all orders received for the books.
* Verifies item stock with the catalog server before processing purchase requests.
* Supports the purchase operation.

## Mandatory Features

### 1. **CRUD Operations**
* Implement basic CRUD operations to enable the creation, retrieval, update, and deletion of catalog data.

### 2. **CLI Frontend**
* A CLI frontend to handle the operations of the bookstore.

### 3. **API Documentation**
* Fully document the API using tools like Postman to help developers understand how to use the API.

## Additional Resources
- [GitHub Repository](https://github.com/AbdullahSholi/DOS_Project_Part1): View and contribute to the source code of the Bazar.com project.

Feel free to contribute to the project and help improve it for everyone!
