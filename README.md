API Security Risk Analysis Project 🚀

📌 Project Overview
This project focuses on analyzing the security of modern APIs used in web and SaaS applications. The objective is to identify common vulnerabilities, understand authentication mechanisms, and document risks in a professional manner.

The analysis was performed using safe, public APIs with a read only approach.



🎯 Objectives
• Analyze API endpoints for security risks
• Evaluate authentication and authorization mechanisms
• Identify data exposure issues
• Understand real world API security practices
• Provide remediation suggestions



🛠 Tools Used
• Postman for API testing
• Browser Developer Tools



🌐 APIs Tested
• JSONPlaceholder
• Fake Store API
• ReqRes
• Platzi Fake Store API



🔍 Methodology
• Reviewed API documentation
• Sent requests using Postman
• Tested endpoints with and without authentication
• Analyzed headers, tokens, and responses
• Identified vulnerabilities and classified risks


🚨 Key Findings

🔴 No Authentication
Some APIs allow access without login, exposing data publicly

🔴 Broken Authorization
APIs generate tokens but fail to enforce them on protected endpoints

🟠 Excessive Data Exposure
Responses include unnecessary user details like email and address

🟠 Missing Rate Limiting
No restriction on repeated requests, increasing risk of abuse

🟢 API Protection
Some APIs use security layers like Cloudflare to block automated access

🟢 Proper Security Implementation
Token based authentication is correctly enforced in secure APIs



🔐 Example Flow

Login Request
POST /api/v1/auth/login

Response
Returns access_token and refresh_token

Access Protected Endpoint
GET /api/v1/auth/profile
Authorization Bearer access_token

Result
• Without token → 401 Unauthorized ❌
• With token → Access granted ✅



📂 Project Structure

README.md
API Security Report.pdf


📈 Key Learnings
• APIs are critical attack surfaces
• Authentication alone is not enough
• Authorization must be enforced
• Tokens should be validated securely
• Security layers improve protection



📌 Conclusion
This project demonstrates how different APIs implement security differently. Some APIs lack basic protections, while others follow secure practices. Proper authentication, authorization, and data handling are essential to prevent security risks.

• Learn OWASP API Security Top 10
• Explore automation tools for API security
