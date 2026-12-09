# 🤖 Telegram-Based AI Task Reminder Bot Using n8n

## 📌 Project Overview

The Telegram-Based AI Task Reminder Bot is an automation project developed using n8n. It allows users to send their daily tasks and reminders through Telegram.

The workflow automatically receives the user's message, extracts the task details, and sends a confirmation message through the Telegram bot.

The project aims to reduce manual effort and make task management easier through automation.

## 🎯 Objectives

- To automate task collection through Telegram.
- To reduce manual task management.
- To process user messages automatically.
- To send instant task confirmation messages.
- To understand how workflow automation works using n8n.

## ⚙️ Technologies Used

- **n8n:** Workflow automation platform.
- **Telegram:** Communication platform.
- **Telegram BotFather:** Used to create the Telegram bot.
- **Telegram Bot API:** Used to send and receive messages.

## 🔄 Workflow Architecture

Telegram Trigger → Edit Fields → Telegram Send Message

### 1. Telegram Trigger
Receives messages sent by users through the Telegram bot.

### 2. Edit Fields
Extracts and processes the task message and Telegram Chat ID.

### 3. Telegram Send Message
Automatically sends a confirmation message to the user.

## 💬 Example Input

"Remind me to complete my BCA project report tomorrow."

## 📤 Example Output

✅ Your task has been received successfully!

📝 Task: Complete my BCA project report.

Thank you for using the Task Reminder Bot!

## 🛠️ Applications

- Personal task tracking.
- College assignment reminders.
- Study planning.
- Project task management.
- Daily activity tracking.

## 🚀 How to Run the Project

1. Create an account on n8n Cloud.
2. Create a Telegram bot using BotFather.
3. Copy the Telegram bot token.
4. Create a new workflow in n8n.
5. Add a Telegram Trigger node.
6. Add an Edit Fields node.
7. Add a Telegram Send Message node.
8. Configure Telegram credentials.
9. Connect all three nodes.
10. Test the workflow by sending a message to your Telegram bot.

## 📋 Requirements

- n8n Cloud account.
- Telegram account.
- Telegram bot token.
- Internet connection.

## 🔐 Security

- Never share your Telegram bot token.
- Do not upload API credentials.
- Keep sensitive information private.

## 🔮 Future Enhancements

- AI Agent integration for intelligent task understanding.
- Automatic task categorisation.
- Google Sheets integration to store tasks.
- Scheduled reminders for upcoming tasks.
- Daily task summary messages.

## 👩‍💻 Project Information

**Project Name:** Telegram-Based AI Task Reminder Bot Using n8n

**Project Type:** Workflow Automation

**Platform:** n8n Cloud

**Communication Tool:** Telegram

**Developer:** Fathima Suha

## 📌 Conclusion

This project demonstrates how n8n workflow automation can simplify everyday task management. By integrating Telegram with n8n, users can submit tasks and receive automatic confirmation messages without manually processing each request.

The project can be further improved by integrating AI services and scheduled reminder functionality.
