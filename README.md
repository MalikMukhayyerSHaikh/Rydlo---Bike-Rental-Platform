# Rydlo - Bike Rental Platform 🚴‍♂️

Welcome to Rydlo! This is a project I've been building to help connect bike owners with people looking for a ride. The idea is pretty simple: make renting a bike as easy as booking a cab.

## What is this? 🤔
Rydlo is a full-stack web application for bike rentals. It handles everything from browsing available bikes to booking them and processing payments. I wanted to build something that feels solid and handles real-world scenarios like different user roles (Admins, Owners, Customers) and secure transactions.

## How it works 🛠️
I've split the project into a few key parts:

*   **Frontend**: Built with **React** and **Tailwind CSS**. I focused on making it look good and feel responsive. It uses Vite for fast builds.
*   **Backend**: The core logic runs on **Spring Boot**. It manages the users, bikes, and bookings.
*   **Microservices**: I've started extracting some logic into microservices, like the `rydlo-payment-service` to handle transactions separately and keep things clean.

## Key Features ✨
*   **User Dashboards**: Separate views for Customers to manage their rides, Owners to track their bikes, and Admins to oversee everything.
*   **Booking System**: Real-time availability checks and booking management.
*   **Payments**: Integrated payment processing (work in progress with the new microservice!).
*   **Security**: Role-based access control to keep things safe.

## Getting Started 🚀
If you want to run this locally:

1.  Clone the repo.
2.  Make sure you have Java and Node.js installed.
3.  Fire up the backend services (Standard Spring Boot setup).
4.  Run `npm install` and `npm run dev` in the `rydlo-frontend` folder.

Feel free to poke around the code and let me know what you think!
