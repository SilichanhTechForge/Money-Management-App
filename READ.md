# 💰 Money Management Application

A comprehensive personal finance management system built with Java Swing that enables users to track income and expenses with real-time currency conversion and persistent data storage.

---

## 📌 Project Information

| Detail | Information |
|--------|-------------|
| **Developer** | Silichanh SIPHANH |
| **Neptun Code** | GT76NC |
| **Institution** | University of Dunaujvaros |
| **Course** | Java Programming |
| **Academic Year** | 2024 |
| **Email** | garbor.orban@gmail.com |

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technical Requirements](#technical-requirements)
- [Installation Guide](#installation-guide)
- [How to Use](#how-to-use)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Screenshots](#screenshots)
- [License](#license)
- [Contact](#contact)

---

## 🎯 Overview

The Money Management Application is a desktop-based financial tracking tool designed to help individuals manage their personal finances effectively. Built as a university project, it demonstrates proficiency in GUI development, file I/O operations, network communication, and object-oriented programming principles.

### Key Highlights
- ✅ **GUI-based**: Intuitive Java Swing interface
- ✅ **Multi-module**: Structured project with 5 core classes
- ✅ **Data Persistence**: Binary file storage with automatic backup
- ✅ **Network Integration**: Real-time currency conversion via REST API
- ✅ **Data Structures**: Utilizes Java collections (List, ArrayList)

---

## ✨ Features

### 📊 Core Functionality

#### Transaction Management
- **Income Tracking**: Record income from multiple sources (Salary, Freelance, Investment, Gift, Other)
- **Expense Tracking**: Monitor spending across categories (Food, Transportation, Entertainment, Bills, Shopping, Healthcare, Other)
- **Real-time Balance**: Automatic calculation and display of current financial balance
- **Transaction History**: Comprehensive table view of all financial activities with date, type, category, description, and amount

#### Data Operations
- **CRUD Operations**: Create, Read, Update (via delete/re-add), and Delete transactions
- **Smart Validation**: Input validation ensuring data integrity (positive amounts, non-empty descriptions)
- **Confirmation Dialogs**: Safety prompts before destructive operations

### 🌟 Advanced Features

#### Currency Conversion
- **Live Exchange Rates**: Integration with ExchangeRate-API for up-to-date conversion rates
- **Multi-currency Support**: Convert balance to 10+ international currencies (EUR, GBP, JPY, CNY, INR, CAD, AUD, CHF, MXN, BRL)
- **Asynchronous Processing**: Background threads prevent UI freezing during API calls
- **Offline Handling**: Graceful error management when network is unavailable

#### Data Persistence & Export
- **Automatic Save/Load**: Data persists between sessions using binary serialization
- **Manual Save Option**: User-controlled save functionality
- **Auto-Backup System**: Creates backup files automatically on exit
- **CSV Export**: Export complete transaction history to spreadsheet format for external analysis
- **File Formats**:
    - `.dat` files for internal storage
    - `.csv` files for external use

#### User Interface
- **Color-Coded Design**: Visual distinction between income (green) and expenses (red)
- **Responsive Layout**: Organized panels with BorderLayout and FlowLayout
- **Modal Dialogs**: Context-specific windows for adding transactions and converting currency
- **Balance Indicator**: Visual warning when balance goes negative (color changes)

---

## 🔧 Technical Requirements

### System Requirements
- **Java Development Kit (JDK)**: Version 11 or higher
    - *Project developed with Java 25*
- **Operating System**: Windows, macOS, or Linux
- **Memory**: Minimum 512 MB RAM
- **Storage**: 50 MB available disk space
- **Internet Connection**: Required for currency conversion feature

### Development Environment
- **Recommended IDE**: IntelliJ IDEA, Eclipse, or NetBeans
- **Build Tool**: Standard javac compiler (no external build tools required)

---

## 🚀 Installation Guide

### Method 1: Clone from GitHub (Recommended)
![img.png](img.png)
![img_1.png](img_1.png)
![img_2.png](img_2.png)