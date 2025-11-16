# Sports Results Notifier 🏀

A .NET 8.0 console application that automatically scrapes NBA game results and conference standings from Basketball Reference, formats them using Handlebars templates, and sends beautifully formatted email notifications.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Future Enhancements](#future-enhancements)

## 🎯 Overview

This application is designed for NBA fans who want to stay updated with the latest game results and conference standings without manually checking websites. The application:

- **Scrapes** today's NBA game results from Basketball Reference
- **Retrieves** current Eastern and Western Conference standings
- **Formats** the data into a professional HTML email using Handlebars templates
- **Sends** the formatted email to your specified address

The application runs as a console application and can be executed manually or scheduled to run automatically using Windows Task Scheduler or cron jobs.

## ✨ Features

### Data Scraping
- **Efficient Web Scraping**: Uses HtmlAgilityPack to extract NBA game data and standings from Basketball Reference
- **Automatic Date Handling**: Automatically fetches data for the current date
- **Robust Error Handling**: Gracefully handles missing data or network issues

### Data Processing
- **Handlebars Templating**: Leverages Handlebars.Net for flexible and maintainable email template formatting
- **Structured Data Models**: Clean separation of concerns with dedicated models for Games, Teams, and Standings
- **HTML Email Generation**: Creates professional, well-formatted HTML emails

### Email Notification
- **SMTP Integration**: Uses System.Net.Mail for reliable email delivery
- **SSL/TLS Support**: Secure email transmission with SSL/TLS encryption
- **Error Logging**: Console output for debugging and monitoring

## 🔧 Prerequisites

Before you begin, ensure you have the following installed:

- **.NET 8.0 SDK** or later ([Download here](https://dotnet.microsoft.com/download))
- **Visual Studio 2022** or later (recommended) OR **Visual Studio Code** with C# extension
- **An email account** with SMTP access (Gmail, Outlook, Yahoo, or any SMTP server)
- **Internet connection** (required for web scraping and sending emails)

## 📦 Installation

### Step 1: Clone or Download the Repository

```bash
git clone <repository-url>
cd Sports-Results-Notifier-main
```

Or download and extract the ZIP file to your desired location.

### Step 2: Open the Solution

**Using Visual Studio:**
1. Open Visual Studio
2. Go to `File` → `Open` → `Project/Solution`
3. Navigate to the project folder and select `SportsResultsNotifier.sln`

**Using Visual Studio Code:**
1. Open VS Code
2. Go to `File` → `Open Folder`
3. Select the project folder

### Step 3: Restore NuGet Packages

The project uses several NuGet packages that need to be restored:

**In Visual Studio:**
- Right-click the solution → `Restore NuGet Packages`
- Or build the solution (packages will restore automatically)

**Using .NET CLI:**
```bash
dotnet restore
```

### Step 4: Build the Project

**In Visual Studio:**
- Press `Ctrl+Shift+B` or go to `Build` → `Build Solution`

**Using .NET CLI:**
```bash
dotnet build
```

## ⚙️ Configuration

### SMTP Configuration

Before running the application, you must configure your SMTP settings in `appsettings.json`.

#### Gmail Configuration (Recommended)

1. **Enable 2-Step Verification:**
   - Go to [Google Account Security](https://myaccount.google.com/security)
   - Click on **2-Step Verification** and follow the prompts

2. **Generate an App Password:**
   - Go to [Google Account Security](https://myaccount.google.com/security)
   - Click on **App passwords**
   - Select **Mail** as the app and **Other (Custom name)** as the device
   - Enter a name (e.g., "Sports Results Notifier")
   - Click **Generate** and copy the 16-character password

3. **Update appsettings.json:**
   ```json
   {
     "BaseUrl": "https://www.basketball-reference.com/boxscores/",
     "SmtpConfiguration": {
       "Server": "smtp.gmail.com",
       "Port": "587",
       "SenderUsername": "your-email@gmail.com",
       "SenderPassword": "your-16-char-app-password",
       "ReceiverEmail": "recipient@example.com"
     }
   }
   ```

#### Other Email Providers

**Outlook/Hotmail:**
```json
"SmtpConfiguration": {
  "Server": "smtp-mail.outlook.com",
  "Port": "587",
  "SenderUsername": "your-email@outlook.com",
  "SenderPassword": "your-password",
  "ReceiverEmail": "recipient@example.com"
}
```

**Yahoo:**
```json
"SmtpConfiguration": {
  "Server": "smtp.mail.yahoo.com",
  "Port": "587",
  "SenderUsername": "your-email@yahoo.com",
  "SenderPassword": "your-app-password",
  "ReceiverEmail": "recipient@example.com"
}
```

**Custom SMTP Server:**
```json
"SmtpConfiguration": {
  "Server": "smtp.yourdomain.com",
  "Port": "587",
  "SenderUsername": "your-email@yourdomain.com",
  "SenderPassword": "your-password",
  "ReceiverEmail": "recipient@example.com"
}
```

### Configuration Fields Explained

- **Server**: The SMTP server hostname (e.g., `smtp.gmail.com`)
- **Port**: SMTP port number, typically `587` for TLS or `465` for SSL
- **SenderUsername**: Your email address used for authentication and as the "From" address
- **SenderPassword**: Your email password or app-specific password (for Gmail/Yahoo, use App Password)
- **ReceiverEmail**: The email address where you want to receive NBA updates

## 🚀 Running the Application

### Option 1: Visual Studio

1. Ensure `appsettings.json` is properly configured
2. Press `F5` to run with debugging, or `Ctrl+F5` to run without debugging
3. Check the console output for execution status
4. Check your email inbox for the NBA updates

### Option 2: .NET CLI

```bash
# Navigate to the project directory
cd D:\RCAL\workspace\Upwork\Sports-Results-Notifier-main

# Run the application
dotnet run
```

### Option 3: Direct Executable

After building the project, you can run the executable directly:

```bash
.\bin\Debug\net8.0\SportsResultsNotifier.exe
```

### Scheduling the Application

To run the application automatically:

**Windows Task Scheduler:**
1. Open Task Scheduler
2. Create a new task
3. Set the trigger (e.g., daily at a specific time)
4. Set the action to run: `D:\RCAL\workspace\Upwork\Sports-Results-Notifier-main\bin\Debug\net8.0\SportsResultsNotifier.exe`
5. Save and enable the task

**Linux/Mac (Cron):**
```bash
# Edit crontab
crontab -e

# Add entry (runs daily at 9 AM)
0 9 * * * /path/to/dotnet /path/to/SportsResultsNotifier.dll
```

## 📁 Project Structure

```
Sports-Results-Notifier-main/
│
├── Models/                          # Data models
│   ├── Game.cs                      # Represents a single NBA game
│   ├── Team.cs                      # Represents a team
│   └── TeamStanding.cs              # Represents team standings
│
├── Services/                        # Business logic services
│   ├── INbaDataScraperService.cs    # Interface for web scraping
│   ├── NbaDataScraperService.cs     # Implementation of web scraping
│   ├── INbaDataProcessorService.cs  # Interface for data processing
│   ├── NbaDataProcessorService.cs   # Handlebars template processing
│   ├── IEmailNotificationService.cs # Interface for email service
│   └── EmailNotificationService.cs  # SMTP email sending
│
├── Properties/
│   └── launchSettings.json          # Visual Studio launch configuration
│
├── Program.cs                       # Application entry point
├── appsettings.json                 # Configuration file
├── SportsResultsNotifier.csproj     # Project file
└── README.md                        # This file
```

## 🛠 Technologies Used

- **.NET 8.0**: Modern C# runtime and framework
- **HtmlAgilityPack 1.11.60**: HTML parsing and web scraping library
- **Handlebars.Net 2.1.6**: Templating engine for email formatting
- **Microsoft.Extensions.Configuration 8.0.0**: Configuration management
- **Microsoft.Extensions.DependencyInjection 8.0.0**: Dependency injection container
- **System.Net.Mail**: Built-in .NET library for SMTP email sending

## 🔄 How It Works

1. **Initialization**: The application loads configuration from `appsettings.json` and sets up dependency injection
2. **Web Scraping**: 
   - Connects to Basketball Reference website
   - Scrapes today's game results
   - Retrieves Eastern and Western Conference standings
3. **Data Processing**:
   - Processes the scraped data using Handlebars templates
   - Formats the data into a professional HTML email body
4. **Email Sending**:
   - Connects to the configured SMTP server
   - Sends the formatted email to the specified recipient
   - Displays success or error messages in the console

## 🐛 Troubleshooting

### Common Issues

**"Debug profile doesn't exist" error:**
- Update `Properties/launchSettings.json` and remove or fix the `workingDirectory` path
- Clean and rebuild the solution

**"Failed to send email" error:**
- Verify SMTP settings in `appsettings.json`
- For Gmail, ensure you're using an App Password, not your regular password
- Check that 2-Step Verification is enabled (for Gmail)
- Verify your internet connection
- Ensure the SMTP port is not blocked by firewall

**"No games found" or empty results:**
- Check your internet connection
- Verify the Basketball Reference website is accessible
- The website might not have data for today's date (off-season, no games scheduled)

**DLL errors:**
- Clean the solution: `Build` → `Clean Solution`
- Rebuild: `Build` → `Rebuild Solution`
- Restore NuGet packages: Right-click solution → `Restore NuGet Packages`

**Port parsing errors:**
- Ensure the Port value in `appsettings.json` is a valid number (e.g., `"587"` not `587` or empty)

### Getting Help

If you encounter issues not listed here:
1. Check the console output for detailed error messages
2. Verify all configuration values are correct
3. Ensure all prerequisites are installed
4. Check that the Basketball Reference website is accessible

## 🔮 Future Enhancements

Potential improvements for future versions:

- [ ] Support for multiple sports (NFL, MLB, NHL)
- [ ] Configurable date range for historical data
- [ ] Multiple email recipients
- [ ] Email templates customization
- [ ] Scheduled execution built into the application
- [ ] Database storage for historical data
- [ ] Web dashboard for viewing results
- [ ] Support for different notification channels (SMS, Slack, etc.)
- [ ] Error logging to file
- [ ] Configuration validation on startup

## 📄 License

See the [LICENSE](LICENSE) file for details.

## 👤 Author

Created for NBA fans who want automated updates on game results and standings.

---

**Note**: This application is for personal use. Please respect the terms of service of Basketball Reference and your email provider when using this tool.
