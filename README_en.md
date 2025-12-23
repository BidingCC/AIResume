<p align="center">
  <br />
  <br />
  <img src="./images/1.png" width="90%" />
</p>

<h1 align="center">📄 AI Resume App</h1>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.2-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-BuildingAI-green.svg" alt="License">
  <img src="https://img.shields.io/badge/Nuxt-3-00DC82.svg?logo=nuxt.js&logoColor=white" alt="Nuxt 3">
  <img src="https://img.shields.io/badge/NestJS-E0234E.svg?logo=nestjs&logoColor=white" alt="NestJS">
  <img src="https://img.shields.io/badge/AI-Large%20Model-FF6B35.svg" alt="AI Model">
</p>

<p align="center">
  <a href="https://www.buildingai.cc/plugin" target="_blank"><strong>👉 Experience App Store Now</strong></a>
</p>

<p align="center">
  <strong>🚀 An intelligent resume assistant integrated into the BuildingAI platform that quickly generates professional resumes through AI Q&A interaction, provides resume analysis and optimization suggestions, enabling everyone to easily create outstanding personal resumes.</strong>
</p>

<p align="center">
  <em>Answer a few simple questions and AI automatically generates professional resumes, supports multiple template styles, one-click PDF export.</em>
</p>

<p align="center">
  <img src="./images/2.png" width="19%" />
  <img src="./images/3.png" width="19%" />
  <img src="./images/5.png" width="19%" />
</p>

---

## 📖 Table of Contents
- [Interface Preview](#-interface-preview)
- [Product Introduction](#-product-introduction)
  - [What is AI Resume Application?](#what-is-ai-resume-application)
  - [Core Values](#core-values)
  - [Use Cases](#use-cases)
- [Features](#-features)
- [Technical Architecture](#-technical-architecture)
  - [Tech Stack](#tech-stack)
  - [Core Process](#core-process)
- [User Manual](#-user-manual)
  - [User Guide](#user-guide)
  - [Admin Console Configuration](#admin-console-configuration)
- [Credit System](#-credit-system)
- [FAQ](#-faq)

---

## 🖼️ Interface Preview

### Resume Generation Interface

Quickly collect personal information and generate professional resumes through AI Q&A interaction.

<p align="center">
  <img src="./images/7.png" width="90%" />
</p>

### Resume Editing & Preview

Supports real-time resume content editing, multiple template style choices, and WYSIWYG preview effects.

<p align="center">
  <img src="./images/6.png" width="90%" />
</p>

### Resume Analysis Function

AI intelligently analyzes resume content and provides professional optimization suggestions and improvement directions.

<p align="center">
  <img src="./images/8.png" width="90%" />
</p>

---

## 🎯 Product Introduction

### What is AI Resume Application?

**BuildingAI Resume** is an intelligent resume assistant integrated into the BuildingAI platform. It collects user information through AI Q&A interaction, automatically generates professional resume content, and provides multiple exquisite template choices. Users can quickly create personal resumes that meet industry standards without design skills.

The plugin also provides resume analysis functionality, where AI evaluates resumes from multiple dimensions including content completeness, expression accuracy, and format standardization, providing specific optimization suggestions.

### Core Values

| Value | Description |
|-------|-------------|
| 🤖 **AI Q&A Generation** | Collects information through intelligent Q&A, AI automatically organizes and optimizes resume content |
| 🎨 **Diverse Templates** | Provides multiple professional resume templates suitable for different industries and job requirements |
| 📊 **Intelligent Analysis** | AI deeply analyzes resume quality and provides professional optimization suggestions |
| 📱 **Real-time Preview** | WYSIWYG editing experience with real-time resume effect viewing |
| 📄 **One-click Export** | Supports PDF format export ensuring format compatibility |

### Use Cases

- 🎓 **Fresh Graduates** - Create first resume with AI guidance for content structure improvement
- 💼 **Job Seekers** - Quickly update resume content and optimize expression for different positions
- 🔄 **Resume Optimization** - Analyze existing resume shortcomings and get professional improvement suggestions
- 👔 **Career Planning** - Organize personal experience and clarify career development direction
- 🌟 **Personal Branding** - Build professional image and enhance job competitiveness

---

## ✨ Features

### Core Functions

| Function | Description | Notes |
|----------|-------------|-------|
| **AI Q&A Generation** | Collects personal information through intelligent dialogue, AI automatically generates resume content | Supports different question templates for students and professionals |
| **Template Selection** | Provides multiple professional resume templates with real-time switching preview | Covers traditional, modern, creative, and other styles |
| **Real-time Editing** | WYSIWYG resume editor supporting real-time content modification | Supports rich text editing and format adjustment |
| **Resume Analysis** | AI intelligently analyzes resume quality and provides optimization suggestions | Evaluates from multiple dimensions and provides specific improvement plans |
| **PDF Export** | One-click export of high-quality PDF format resumes | Uses Playwright to ensure format accuracy |
| **Record Management** | Automatically saves resume generation and analysis records | Convenient for historical review and version management |

### Backend Operations Capabilities

| Function | Description |
|----------|-------------|
| 🎯 **Question Configuration** | Manage Q&A templates and question lists for different identity types |
| 🤖 **Model Binding** | Bind large language models for unified AI generation capability management |
| 💰 **Billing Configuration** | Configure billing methods and fees for resume generation and analysis functions |
| 📊 **Record Management** | View all users' resume generation and analysis records |
| 🎨 **Template Management** | Manage resume template library with support for custom template styles |

---

## 🛠 Technical Architecture

### Tech Stack

- **Frontend Framework**: Nuxt 3 + Vue 3 + TypeScript
- **UI Components**: BuildingAI UI Component Library
- **Backend Framework**: NestJS
- **Database**: PostgreSQL + TypeORM (Extension Entities)
- **Template Engine**: Handlebars (for resume template rendering)
- **PDF Generation**: Playwright (ensures high-quality PDF output)
- **AI Engine**: Through BuildingAI Model Binding System
- **Storage Service**: BuildingAI FileStorage (for avatar and file storage)

### Core Process

#### Resume Generation Flow Chart

```mermaid
sequenceDiagram
    participant User as User
    participant Frontend as Frontend
    participant Backend as Backend
    participant AIModel as AI Model
    participant Template as Template Engine
    participant PDF as PDF Generator

    User->>Frontend: 1.Select identity type (Student/Professional)
    Frontend->>Backend: 2.Get corresponding question template
    Backend-->>Frontend: 3.Return question list
    Frontend->>User: 4.Display Q&A interface
    User->>Frontend: 5.Answer questions and submit
    Frontend->>Backend: 6.Submit user answer data
    Backend->>Backend: 7.Validate credit balance
    Backend->>AIModel: 8.Call AI to generate resume content
    AIModel-->>Backend: 9.Return structured resume data
    Backend->>Template: 10.Render resume using template
    Template-->>Backend: 11.Return rendering result
    Backend->>PDF: 12.Generate PDF file (optional)
    Backend-->>Frontend: 13.Return resume data and preview
    Frontend-->>User: 14.Display resume preview and editing interface
```

---

## 📱 User Manual

### User Guide

#### Step 1: Select Identity Type

After entering the AI Resume Application, first select your identity type:

- **Student Identity**: Suitable for current students and fresh graduates
- **Professional Identity**: Suitable for job seekers with work experience

Different identity types have targeted question designs to ensure generated resumes better match your actual situation.

#### Step 2: AI Q&A Interaction

The system will gradually ask relevant information based on your selected identity type:

- Basic personal information (name, contact details, etc.)
- Educational background or work experience
- Skills and project experience
- Job intentions and self-evaluation

**Tip**: The more detailed your answers, the richer and more accurate the AI-generated resume content.

#### Step 3: View Generation Results

After AI completes resume generation, you can:

- **Preview Resume**: View complete resume content and format
- **Choose Templates**: Select from multiple professional templates
- **Real-time Editing**: Modify and adjust any content
- **Export PDF**: Generate high-quality PDF files with one click

#### Step 4: Resume Analysis Optimization

For further resume quality optimization:

- **Upload Existing Resume**: Upload existing resume files
- **AI Intelligent Analysis**: System analyzes resume from multiple dimensions
- **Get Suggestions**: View specific optimization suggestions and improvement directions
- **Apply Optimization**: Adjust resume content based on suggestions

#### Step 5: Manage Resume Records

On the "My Resumes" page, you can:

- View all generated resume records
- Re-edit or update resume content
- Switch between different template styles
- Delete unnecessary records

### Admin Console Configuration

Administrators can operate and configure the plugin in the console:

#### 1. Model Binding (Required)

Path: Console → AI Resume → Configuration Management

- **Select Model**: Choose appropriate large language model
- **Ensure Model Availability**: Ensure selected model runs normally with sufficient quota

#### 2. Billing Configuration

Path: Console → AI Resume → Configuration Management

You can set billing methods for different functions:

- **Resume Generation**: Choose per-use billing or free usage
- **Resume Analysis**: Separately set billing method for analysis function
- **Suggestion**: Flexibly adjust billing strategy based on actual usage

#### 3. Question Configuration

Path: Console → AI Resume → Question Management

Supports:

- Manage question templates for different identity types
- Set question quantity and specific question content
- Optimize Q&A process and user experience

#### 4. Resume Record Management

Path: Console → AI Resume → Generation Records

Supports:

- View all users' resume generation records
- Filter records by user, time, and other conditions
- Manage and delete records

#### 5. Analysis Record Management

Path: Console → AI Resume → Analysis Records

Supports:

- View all resume analysis records
- Understand user usage and feedback
- Optimize analysis algorithms and suggestion quality

---

## 💰 Credit System

The plugin uses BuildingAI platform's credit system for billing, supporting flexible billing configuration:

| Operation Type | Billing Method | Description |
|----------------|----------------|-------------|
| Resume Generation | Per-use/Free | Specific fees can be configured in backend |
| Resume Analysis | Per-use/Free | Analysis function fees can be set separately |

---

## ❓ FAQ

### Q1: What to do if resume generation fails?

- ✅ Check if user has sufficient credit balance
- ✅ Check if correct AI model is bound in backend
- ✅ Confirm selected model runs normally with sufficient quota
- ✅ Try re-answering questions or simplifying answer content

### Q2: What resume templates are supported?

Currently provides multiple professional resume templates including traditional business style, modern minimalist style, creative design style, etc., suitable for different industries and job requirements.

### Q3: How to get better resume analysis suggestions?

- Ensure resume content is complete and detailed
- Provide accurate personal information and experience
- Clarify job goals and target positions
- Gradually optimize resume content based on suggestions

### Q4: What are the requirements for PDF export?

The system uses Playwright technology to ensure PDF format accuracy, supports high-quality output, and is compatible with various devices and printing needs.

### Q5: How to configure question templates for different identities?

Administrators can configure different question lists for students and professionals in backend question management, ensuring targeted and effective Q&A content.

---

## 📄 License

This project is released under the BuildingAI License.

---

## 🤝 Contact Us

- **App Store Official Website**: [https://www.buildingai.cc/plugin](https://www.buildingai.cc/plugin)
- **Author**: buildingaiTeam

---

<p align="center">
  <strong>📄 Let AI help you create the perfect resume!</strong>
</p>
