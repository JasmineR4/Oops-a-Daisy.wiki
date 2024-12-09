# Welcome to the Oops-a-Daisy wiki!

## Overview

The Flower Management System is a Kotlin-based application that allows users to manage flower and variant records for the Oops a Daisy Flower Shop. The project includes various functionalities such as adding, updating, deleting, and searching for flowers and their variants, as well as tracking available variants. This wiki provides a detailed guide on setting up, using, and contributing to the project.

## Prerequisites
Kotlin
JDK
Gradle
IntelliJ (Community Edition)

## Installation Steps
Clone or download the repository
Navigate to the project directory
Run the applications main.kt page

## Features
CRUD Operations for Flower objects and their Variant details. 
Listing of all flowers and available variants. Searching for flowers by name. 
Searching for variants by name. 
Counting and showing the available variants. 
Counting and showing the flowers currently in season. 
Update and Delete operations for individual flower and variant objects.

## Project Structure
controllers/: Contains the FlowerAPI class which handles CRUD operations and other services related to flowers and variants.
models/: Includes Flower and Variant data classes that represent the main data structures.
utils/: Utility functions like readNextInt, readNextLine, and formatListString.
main.kt: The main entry point of the application.

## Available Commands
### Add Flower: Add a new flower and its initial attributes.
### Add Variant: 
Create and associate a variant to an existing flower.
### Update Flower/Variant: 
Modify existing data.
### Delete Flower/Variant: 
Remove data based on IDs.
### List All:
Display a list of all flowers and their variants.
### Search: 
Find flowers and variants by name.
### Mark Variant Status: 
Change the availability status of a variant.
### Exit: 
Close the application.
