# 🏦 Banking Workflow Application

A comprehensive, full-stack banking workflow system that streamlines service applications and approvals through a multi-level approval process. This application enables users to apply for banking services like account opening and loans while providing administrators and approvers with powerful management tools.

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [User Roles & Workflows](#user-roles--workflows)
- [Database Schema](#database-schema)
- [Frontend Pages](#frontend-pages)
- [Backend Services](#backend-services)
- [Development Guidelines](#development-guidelines)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

## 🎯 Overview

The Banking Workflow Application is a modern, enterprise-grade solution designed to digitize and streamline banking service applications. It provides an end-to-end workflow management system with real-time status tracking, multi-level approval processes, and automated certificate generation.

### Business Value

- **Streamlined Operations**: Automate the entire application approval workflow
- **Enhanced User Experience**: Real-time status tracking and instant notifications
- **Security & Compliance**: Role-based access control and audit trails
- **Scalability**: Built with microservices architecture supporting multiple concurrent users
- **Automation**: Automatic certificate generation and email delivery

## ✨ Key Features

### For Customers
- 📝 **Easy Application Process**: Simplified forms for account opening and loan applications
- 📊 **Real-time Status Tracking**: Monitor application progress through approval stages
- 📄 **Digital Certificates**: Receive signed PDF certificates upon approval
- 📧 **Email Notifications**: Get updates and certificates via email
- 👤 **User Profile Management**: Manage personal information and application history

### For Approvers
- ✅ **Application Review Queue**: Organized list of pending applications
- 📋 **Detailed Application Review**: Comprehensive application details with supporting documents
- 🔄 **Approval Workflow**: Streamlined approve/reject process with comments
- 📊 **Analytics Dashboard**: Track approval metrics and performance

### For Administrators
- 👥 **User Management**: Create, update, and manage user accounts
- 🔐 **Role Management**: Assign and manage user roles and permissions
- 📈 **System Dashboard**: Overview of all applications and users
- 🔍 **Audit Trail**: Monitor all system activities
- ⚙️ **Configuration**: System-wide settings and policies

## 🛠️ Technology Stack

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.3.1 | UI library and component framework |
| React Router DOM | 7.1.5 | Client-side routing |
| Vite | 6.0.5 | Build tool and dev server |
| Bootstrap | 5.3.3 | CSS framework and UI components |
| Axios | 1.7.9 | HTTP client for API calls |
| React-to-Print | 3.0.5 | PDF generation and printing |
| ESLint | 9.17.0 | Code linting and quality |

### Backend
| Technology | Purpose |
|------------|---------|
| Spring Boot | Application framework |
| Spring Data JPA | ORM and database access |
| Spring Security | Authentication and authorization |
| Maven | Dependency management |
| Java 8+ | Programming language |

### Database
| Database | Purpose |
|----------|---------|
| MySQL | Primary data store |
| SQL Scripts | Database initialization |

## 🏗️ Architecture
