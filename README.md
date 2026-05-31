# LinkedIn Job Application Automation

This project helps developers automate their LinkedIn job application process using AI-powered automation tools. The system uses a comprehensive developer questionnaire to generate a professional skill summary and then applies to jobs on LinkedIn automatically.

## 🚀 Quick Start

### Prerequisites

- A LinkedIn account with an active profile
- Modern web browser (Chrome, Firefox, Safari, or Edge)
- **Agentic Coding IDE** with Playwright MCP support:
  - [Cursor](https://cursor.sh/) - AI-powered code editor
  - [Claude Desktop](https://claude.ai/download) - Claude with code capabilities
  - Or any IDE that supports MCP (Model Context Protocol)
- **Playwright MCP Server** - For browser automation
  - Setup guide: [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp)
  - Installation: `npm install -g @playwright/mcp`
- Basic understanding of using AI assistants and browser automation
    

### Step 1: Generate Your Professional Summary

1. **Open the Developer Questionnaire**
   - Navigate to the project folder
   - Open `developer-questionnaire.html` in your web browser
   - This is a self-contained HTML file with no dependencies

2. **Fill Out the Questionnaire**
   - Complete all relevant sections with your experience
   - The form includes 192+ questions covering:
     - Technical skills (Frontend, Backend, Databases, Cloud, etc.)
     - Soft skills and leadership abilities
     - Interviewing skills (for lead developers)
     - Education and achievements
   - Your data is automatically saved to local storage

3. **Generate and Save Your Summary**
   - Click "📄 Generate Markdown Summary" button
   - Save the downloaded `summary.md` file to the `candidate-data/` folder
   - This file serves as the source of truth for your professional profile

### Step 2: Prepare Your Candidate Data
- Remove `example.cv.pdf` and `example summary.md` files from `candidate-data/`

Add the following files to the `candidate-data/` folder (keep them lightweight):
Not all the data are neccessary. Our goal is to make AI's life as easy as possible for better results. Listed below files are just examples. If you have some other files named differently but they might be helpful also use them.

**Required Files:**
- `summary.md` - Your generated professional summary
- `resume.pdf` - Your current resume/CV
- `cover-letter-template.txt` - A template cover letter

**Optional but Helpful Files:**
- `portfolio-projects.json` - List of your key projects with descriptions
- `certifications.txt` - List of your certifications and courses
- `references.txt` - Professional references
- `salary-expectations.txt` - Your salary range and preferences
- `availability.txt` - Your availability and notice period
- `location-preferences.txt` - Preferred work locations or remote preferences

You can also use summaries from our program.

**File Format Guidelines:**
- Use PDFs for documents (resume, certificates)
- Use TXT files for simple text data
- Use JSON for structured data (projects, skills)
- Keep files under 1MB each for optimal performance

### Step 3: Login to LinkedIn

1. **Start the Automation Process**
   - Use this prompt with your AI assistant:
   ```
   Use playwright mcp to open LinkedIn in the browser
   ```
   - Follow the instructions to log in to your LinkedIn profile
   - Ensure you're logged in and can access the Jobs section

### Step 4: Start Job Applications

1. **Begin Automated Applications**
   - Use this prompt with your AI assistant:
   ```
   Apply to 10 jobs on LinkedIn using the instructions from instructions.md file.
   ```
   - Replace "10" with your desired number of applications
   - The system will use your candidate data to fill out applications automatically

## 📁 Project Structure

```
n8n-builder/
├── README.md                           # This file
├── developer-questionnaire.html        # Main questionnaire application
├── questions.json                      # Extracted questions data
├── instructions.md                     # Detailed automation instructions
├── candidate-data/                     # Your professional data
│   ├── summary.md                      # Generated skill summary
│   ├── resume.pdf                      # Your resume
│   ├── cover-letter-template.txt       # Cover letter template
│   └── [other supporting files]        # Additional data files
└── workflows/                          # n8n workflow files
```

## 🎯 Key Features

### Comprehensive Skill Assessment
- **192+ Questions** covering all aspects of software development
- **18 Categories** including technical skills, soft skills, and leadership
- **Interviewing Skills** for lead developers and technical leads
- **Real-time Progress Tracking** with completion percentage

### Professional Summary Generation
- **Markdown Format** for easy reading and processing
- **Structured Sections** with table of contents
- **Experience Quantification** in years for each skill
- **Export Ready** for use in automation systems

### LinkedIn Automation
- **AI-Powered Applications** using your professional data
- **Smart Form Filling** based on your skill summary
- **Consistent Messaging** across all applications
- **Bulk Application Processing** for efficiency

## 🔧 Technical Details

### Questionnaire Features
- **Local Storage** - Your data persists between sessions
- **Responsive Design** - Works on desktop and mobile
- **No Dependencies** - Pure HTML, CSS, and JavaScript
- **Auto-Save** - Data saved automatically as you type

### Data Processing
- **Structured JSON** - Questions organized by category
- **Type Validation** - Number inputs for experience, text for details
- **Hardcoded Values** - Pre-filled screening questions
- **Export Functionality** - One-click markdown generation

## 📋 Best Practices

### For the Questionnaire
1. **Be Honest** - Accurate experience levels lead to better matches
2. **Be Specific** - Include relevant technologies and frameworks
3. **Update Regularly** - Keep your skills current
4. **Complete Thoroughly** - More data leads to better automation

### For Candidate Data
1. **Keep Files Updated** - Ensure resume and summary are current
2. **Use Consistent Formatting** - Standardized data works better
3. **Include Keywords** - Use industry-standard terminology
4. **Test Your Data** - Verify files are readable and complete

### For LinkedIn Applications
1. **Start Small** - Begin with 5-10 applications to test
2. **Monitor Results** - Check application success rates
3. **Customize as Needed** - Adjust based on response rates
4. **Stay Compliant** - Follow LinkedIn's terms of service

## 🚨 Important Notes

### LinkedIn Compliance
- This tool is designed to help with legitimate job applications
- Always follow LinkedIn's terms of service and usage policies
- Use reasonable application limits to avoid account restrictions
- Maintain professional standards in all communications

### Data Privacy
- Your questionnaire data is stored locally in your browser
- Candidate data files remain in your local project folder
- No data is sent to external servers without your explicit action
- Always review generated content before submitting applications

### Troubleshooting
- **Questionnaire Issues**: Clear browser cache and reload the page
- **Data Problems**: Verify all files in candidate-data/ are readable
- **LinkedIn Issues**: Check login status and network connection
- **Application Errors**: Review instructions.md for detailed guidance

## 📞 Support

If you encounter issues:
1. Check the troubleshooting section above
2. Verify all prerequisites are met
3. Ensure files are in the correct locations
4. Review the instructions.md file for detailed automation steps
5. Contact us 

## 🔄 Updates

Everything in rockstar-programmer project is actively maintained. Check our skool community for updates.

## Credits

Credits to Patryk Karpinski who made this repository available to me through his Rockstar Programmer course. Go checkout his programme [here](https://www.skool.com/rockstar-programmers-3928).