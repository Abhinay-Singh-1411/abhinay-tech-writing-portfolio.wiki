> This documentation is for a technical writing portfolio display and is not related to company's official documentation.
## Table of Contents

*   [Brief Overview](#brief-overview)
*   [Core Capabilities](#core-capabilities)
*   [Prerequisites](#prerequisites)
*   [Getting Started](#getting-started)
*   [Technical Ecosystem / Integrations](#technical-ecosystem--integrations)
    *   [Sample Webhook Alert Payload](#sample-webhook-alert-payload)
*   [Troubleshooting](#troubleshooting)

## Brief Overview
Zunoy Uptime provides a **Monitoring** and **Incident** management platform that facilitates real-time availability of websites, APIs, and network infrastructure. It contains a centralized dashboard that enables teams to manage incident response, automate status updates, and detect service disruptions.
![Zunoy Uptime Dashboard](https://github.com/Abhinay-Singh-1411/abhinay-tech-writing-portfolio/blob/main/zunoy_dashboard_screenshot.png)

*Figure 1: Overview of Zunoy Uptime dashboard*

> **Pro-Tip**: The Uptime dashboard provides the current status and historical performance data of all configured monitors in a centralized view.

## Core Capabilities

| Capability | Description(Technical) |
| :--- | :--- |
| **Monitoring multi-protocol** | Ensure availability of service across the stack by supporting `HTTPS`, `TCP/UDP` ports, `ICMP` (Ping), and Heartbeat (Cron job). |
| **Keyword Verification** | It scans for HTTP responses for the presence or absence of a specific string to validate application logic and delivery of content. |
| **SSL/TLS Management** | **Monitors** expiration dates and certificate validation while providing automated alerts before expiration to prevent security lapses. |
| **Network Global Monitoring** | To minimize false positives and identify localized outages, it performs health checks from multiple geographic regions. |
| **Automated Status Pages** | Generates public or private status pages with custom branding to report real-time service health and **Incident** history to stakeholders. |
| **Incident Management** | Provides the structure workflow for **Incident** logging, responder assignment, and post-mortem documentation. |
| **Maintenance Scheduling** | Allows users to define maintenance windows that suppress alerts and update the status pages during downtime. |
| **Diagnostic Logging** | Captures full HTTP response headers and performance metrics for root cause analysis during service failures. |

## Prerequisites

Kindly ensure the following before starting with Zunoy Uptime:

*   Make sure you have a Zunoy account active with proper access permissions.
*   For monitoring, you should have identified target URLs, UP address, or port numbers.
*   Configure integration channels like Slack, email servers, and webhook endpoints with necessary administrative access.
*   Have an understanding of desired **Monitoring** intervals and alert thresholds.

> **Important:** Make sure necessary firewall rules are all configured to allow Zunoy's monitoring probes to access your services. Refer to the Zunoy network configuration guide for specific IP ranges.

## Getting Started

1. **Configure Monitors**: Based on your plan, set the check frequency (range it from 30 seconds to 5 minutes), then paste the target URL, IP address, or port, and then select the **monitoring** protocol.
2. **Establishing Alert Channels**: To ensure immediate delivery of downtime alerts to the relevant team members, integrate notification services like Email, SMS, Slack, or Webhooks.
3. **Deploy Status Pages**: To automate stakeholder communication, first create a status page to have aggregate **monitor** data, then map a custom domain to configure subscriber notification.
4. **Defining Maintenance Windows**: Schedule a planned downtime to prevent unnecessary alert fatigue by pausing **monitoring** checks and notifying users.

## Technical Ecosystem / Integrations

Zunoy Uptime is designed to seamlessly integrate with existing development and operations workflows. It connects with industry-standard communication and automation tools to streamline **Incident** response and notification:

*   **Communication**: Slack, Discord, Microsoft Teams, Telegram.
*   **Notifications**: SMS, Voice Calls, Email.
*   **Automation & Workflow**: Zapier, Webhooks.

### Sample Webhook Alert Payload

Zunoy Uptime sends detailed **Incident** data to configured webhook endpoints. A typical payload for a `monitor.down` event is structured as follows:

```json
{
  "event": "monitor.down",
  "monitorId": "mon_abcdef123456",
  "monitorName": "Example Website HTTPS",
  "monitorType": "https",
  "status": "down",
  "timestamp": "2026-04-20T12:30:00Z",
  "reason": "Connection timed out after 10s",
  "region": "us-east-1",
  "alertUrl": "https://app.zunoy.com/incidents/mon_abcdef123456/latest"
}
```

*   **Platform**: Mobile application (iOS/Android) for on-the-go **Monitor**ing and **Incident** Management.

![Zunoy Uptime System Architecture](https://github.com/Abhinay-Singh-1411/abhinay-tech-writing-portfolio/blob/main/zunoy_architecture.png)

*Figure 2: Zunoy Uptime System Architecture Overview*

## Troubleshooting

| Issue | Possible Cause | Resolution |
| :---- | :------------- | :--------- |
| **False Positive Alerts** | Network instability, temporary service blips, or misconfigured monitoring intervals. | Adjust monitoring frequency, increase retry attempts, or configure a global monitoring network to verify from multiple locations. |
| **Alerts Not Received** | Incorrect notification channel configuration, email spam filters, or webhook endpoint issues. | Verify channel settings, check spam folders, test webhook endpoints, and review Zunoy's diagnostic logs for delivery errors. |
| **Status Page Not Updating** | API key expiration, network connectivity issues between Zunoy and the status page platform, or incorrect configuration. | Confirm API key validity, check Zunoy's system status, and review status page integration settings. |
| **SSL Certificate Warnings** | Certificate nearing expiration, invalid certificate chain, or misconfigured SSL settings on the server. | Renew SSL certificate, ensure all intermediate certificates are correctly installed, and verify server SSL configuration. |

> **Note:** For persistent issues, consult the Zunoy Uptime official documentation or contact Zunoy Support with relevant monitor IDs and diagnostic logs.
