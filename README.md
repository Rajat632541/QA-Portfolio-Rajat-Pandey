# GitHub API Testing - Rajat Pandey

This repository contains my API testing work using **Postman** to test GitHub REST APIs.

## About
This project demonstrates my skills in testing RESTful APIs using Postman. I have tested GitHub API endpoints for operations such as fetching user data, repositories, and commits.

## Project Structure
GitHub-API-Testing/
├── collections/     # Postman collections exported from Postman
├── environments/    # Postman environment files
├── screenshots/     # Screenshots of API test results
├── README.md        # Project documentation

## Technologies Used
- Postman (API testing tool)
- GitHub REST API

## Setup

1. Clone the repository:
\`\`\`bash
git clone https://github.com/Rajat632541/GitHub-API-Testing.git
\`\`\`

2. Open Postman and import the collection from the \`collections/\` folder.  

3. Import the environment file from the \`environments/\` folder to manage variables like \`username\`, \`token\`, or \`repo_name\`.  

4. Update environment variables if needed:
   - \`username\`: Your GitHub username  
   - \`token\`: Your GitHub personal access token (for authenticated requests)  
   - \`repo_name\`: Repository name for specific tests  

## Sample API Endpoints Tested
- \`GET /users/{username}\` - Fetch GitHub user profile  
- \`GET /users/{username}/repos\` - Fetch all repositories of a user  
- \`GET /repos/{owner}/{repo}/commits\` - Fetch commits for a repository  

## How to Use
1. Open Postman.  
2. Select the imported environment.  
3. Import the collection from \`collections/\`.  
4. Run individual requests or use the collection runner to test multiple endpoints.  

## Example Screenshot
![GitHub API Test](screenshots/github_api_test.png)  
*Screenshot showing a successful GET request for a GitHub user profile.*

## Contact
**Rajat Pandey**  
Email: rajatpandeyrp59@gmail.com 
LinkedIn: https://www.linkedin.com/in/rajat-pandey-b59937234/
Contact no. 7355373401
