# MailMate AI – Bilingual Email & Business Operations Assistant

An AI-powered business email processing workflow built with **n8n**, **Google Gemini**, and **Qdrant**.

MailMate AI helps businesses process incoming emails by classifying messages, extracting relevant information, retrieving business knowledge, and preparing responses or actions for human review.

The workflow supports both **Arabic and English**, making it suitable for businesses handling multilingual customer communication.

## Features

- **Email Classification:** Categorizes incoming emails into Questions, Payments, Complaints, Spam, or Other.
- **Information Extraction:** Extracts relevant payment details, including client name, amount, currency, payment date, transaction reference, and payment method.
- **RAG Integration:** Retrieves relevant business information, such as services, pricing, FAQs, and policies, using Qdrant.
- **AI Reply Drafting:** Generates concise, professional replies in the original language of the email.
- **Human Review:** Integrates Telegram as a human-in-the-loop review channel.
- **Security Instructions:** Treats incoming emails and retrieved content as untrusted data and includes protection against prompt injection.
- **Structured Output:** Organizes the results into categories, summaries, extracted data, missing information, and recommended actions.

## Workflow Architecture

1. **Gmail Trigger** – Detects incoming emails.
2. **AI Agent** – Analyzes the email, classifies it, extracts information, and determines the recommended action.
3. **Google Gemini** – Provides the language model for the AI agent.
4. **Qdrant Vector Store** – Stores business knowledge for retrieval.
5. **Gemini Embeddings** – Generates embeddings for semantic search.
6. **Vector Store Retriever** – Retrieves relevant business information.
7. **Telegram HITL** – Provides a channel for human review.
8. **Google Sheets** – Provides a tool for appending structured payment records.

## Technologies

- n8n
- Python (potential extension for custom processing)
- Google Gemini
- Qdrant
- Retrieval-Augmented Generation (RAG)
- Telegram
- Gmail
- Google Sheets

## Current Project Status

This repository contains an exported n8n workflow intended as a portfolio prototype.

The workflow architecture and node connections are included, but it is **not a fully configured production deployment**.

The following setup is still required before live execution:

- Configure Gmail, Telegram, Gemini, Qdrant, and Google Sheets credentials.
- Select the Qdrant collection and Google Sheets destination.
- Populate the business knowledge base.
- Configure and test the human approval process and its downstream actions.
- Test the workflow with representative emails and verify its outputs.

The exported workflow does not yet implement a complete approval-gated execution path, automated email sending, or verified duplicate prevention. These should not be considered completed features.

## Importing the Workflow

1. Download the exported `mail_handler.json` file.
2. Open your n8n instance.
3. Create a new workflow.
4. Select **Import from File**.
5. Choose the JSON file.
6. Configure the required credentials and integrations before testing.

## Purpose

This project explores how AI agents, RAG, and workflow automation can be combined to reduce repetitive business email processing while keeping important decisions under human supervision.
