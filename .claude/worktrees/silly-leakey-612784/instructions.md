# LinkedIn Easy Apply – Automation Instructions

These instructions tell the Playwright MCP automation exactly how to apply for jobs on LinkedIn using the provided files.

## Files Used
- **candidate-data/summary.md** – list of roles/positions to search and apply for, and personal details required to fill any empty form fields.  
- **candidate-data/** – This folder contains all source-of-truth documents, including various CVs, summaries, and professional background files. These serve as the primary source of experience and details used to complete application forms.

## Steps

1. **Start LinkedIn Jobs Page**  
   Open: `https://www.linkedin.com/jobs/`

2. **Search for Each Role**  
   - For every role from '## 🎯 Target Job Titles' section in `summary.md` file:  
     - Click the search bar at the top of the page.  
     - Enter the role text.  
     - Press `Enter`.

3. **Show All Results**  
   - After search results appear, click the button or link labeled **“Show all”**.

4. **Filter by Easy Apply**  
   - Click the **“Easy Apply”** filter button so that only jobs with Easy Apply remain.

5. **Apply to X Jobs**  
   - Go through the filtered job listings one by one.  
   - For each listing:
     - Click the **“Easy Apply”** button.

6. **Handle the Application Modal**  
   - A multi-step modal form will open.  
   - For each step in this modal:
     - Leave any fields that are already filled exactly as they are.  
     - For fields that are empty:
       - First, look for the needed data in `summary.md`.
       - If not present there, use relevant information from `cv.pdf`.
       - If an exact answer is not explicitly provided, **extrapolate** based on the available data.  
         - Example: If the question is *“Do you have experience with testing frameworks?”* and the CV shows *5 years of experience with Playwright, Chai, and Mocha*, infer the correct answer is **“Yes”**.
     - If needed, scroll down to see the **“Next”** button.  
     - Click **“Next”** to continue.

7. **Final Steps**  
   - In the last steps of the modal:
     - When a **“Review”** button appears, click it after confirming everything is correctly filled.  
     - When a **“Submit application”** button appears, click it after confirming everything is correctly filled.

8. **Repeat**  
   - After submitting, close the success modal.  
   - Continue applying until you have applied to the number of jobs specified in the prompt for the current role.  
   - Then move to the next role and repeat from step 2.

## Human-Like Behavior to Avoid Detection
- Insert random pauses between actions (e.g., 3–10 seconds) to imitate normal reading and navigation times.  
- Occasionally vary the delay slightly before clicking buttons or typing text.  
- Scroll through pages smoothly rather than instantly jumping to elements.  
- Avoid applying to a very large number of jobs in a single session; break into smaller batches if necessary.  
- Do not perform actions faster than a typical human could.

## Notes
- Only use the data from the specified files—do not modify it.  
- Always scroll down if required to reveal **Next**, **Review**, or **Submit application** buttons before clicking.
- When extrapolating answers, stay consistent with the professional history and skills described in `cv.pdf` and `summary.md`.
