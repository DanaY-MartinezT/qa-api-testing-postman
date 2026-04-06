# API Testing with Postman – JSONPlaceholder

## 📌 Description

This project showcases API testing using Postman on a public REST API (JSONPlaceholder). It includes structured test scenarios to validate response behavior, data integrity, and error handling.

## 🎯 Objectives

* Validate API responses under different conditions
* Ensure correct status codes and data structure
* Identify expected vs unexpected behavior in endpoints

## 🔍 Scope

The following endpoints were tested:

* `GET /posts` → Retrieve all posts
* `GET /posts/1` → Retrieve a specific post
* `GET /posts/9999` → Validate behavior for non-existing resources

## ✅ Test Scenarios Covered

* Positive testing (valid requests)
* Negative testing (non-existing resources)
* Data validation
* Response structure validation

## 🧪 Validations Performed

* Status code validation (200 OK, 404 Not Found)
* JSON response structure validation
* Field presence validation (`userId`, `id`, `title`, `body`)
* Data integrity checks

## 🛠 Tools Used

* Postman
* Manual API Testing

## 📂 Project Structure

* `Postman-Collection/` → Exported Postman collection
* `Test-Cases/` → Documented API test cases

## 📘 Key Learnings

* Understanding of REST API architecture
* Writing and executing API test cases
* Validating API responses using Postman scripts
* Differentiating positive and negative testing scenarios

## 🚀 Notes

This project is part of my QA portfolio, focused on building practical skills in software testing and quality assurance.
