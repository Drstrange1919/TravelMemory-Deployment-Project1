# Travel Memory Deployment Project

## Project Overview

This project demonstrates the deployment of the Travel Memory MERN Stack application on AWS Cloud infrastructure using multiple EC2 instances, AWS Application Load Balancer, NGINX, MongoDB Atlas, PM2, and GoDaddy DNS.

The application has been deployed using a scalable architecture consisting of a dedicated frontend server and multiple backend servers behind a load balancer.

---

# Student Information

**Name:** Satyendra Dhotre

**GitHub Repository:**

https://github.com/Drstrange1919/TravelMemory-Deployment-Project1

**Live URL:**

https://univone3.me

---

# Original Project Repository

The original Travel Memory application source code was obtained from:

https://github.com/UnpredictablePrashant/TravelMemory

---

# Technology Stack

## Frontend

- React.js
- HTML5
- CSS3
- JavaScript

## Backend

- Node.js
- Express.js

## Database

- MongoDB Atlas

## DevOps & Infrastructure

- AWS EC2
- AWS Application Load Balancer
- NGINX
- PM2
- GitHub
- GoDaddy DNS
- SSL/TLS

---

# Infrastructure Architecture

```text
                        Internet Users
                               |
                               |
                        GoDaddy DNS
                         univone3.me
                               |
                               |
                  AWS Application Load Balancer
                               |
                --------------------------------
                |                              |
                |                              |
              TMB1                           TMB2
        Backend Instance 1             Backend Instance 2
          54.224.248.52                 13.220.251.208
             Port 3000                    Port 3000
                |                             |
                |                             |
                ------------+-----------------
                            |
                            |
                      MongoDB Atlas
                            |
                            |
                       TM Database


                     TMF Frontend Server
                       44.203.86.108
                   React + NGINX Hosting
