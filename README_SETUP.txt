SHAYAN QUIZ PACKAGE - WEB3FORMS VERSION

Use this if Formspree is blocked.

BEST FOR:
- GitHub Pages
- Vercel
- Cloudflare Pages
- Any free static hosting

FILES:
- index.html: quiz page
- questions.json: external question bank
- questions.html: question bank viewer
- app.js: grading and email logic
- config.js: parent email + Web3Forms key
- style.css: design

STEP 1 - HOST ON GITHUB PAGES
Upload all files to your GitHub repository and enable GitHub Pages.

STEP 2 - CREATE WEB3FORMS ACCESS KEY
1. Go to https://web3forms.com
2. Create an access key using this email: smimran@gmail.com
3. Check your inbox.
4. Copy the access key.

STEP 3 - ADD ACCESS KEY
1. Open config.js in GitHub.
2. Click edit.
3. Paste your key here:

   web3formsAccessKey: "PASTE_KEY_HERE",

4. Commit changes.

STEP 4 - TEST
1. Open your GitHub Pages quiz link.
2. Submit a test quiz.
3. Check smimran@gmail.com inbox and spam/junk folder.

HOW SUBMISSION WORKS
The package tries:
1. Netlify Forms, if hosted on Netlify
2. Web3Forms, if web3formsAccessKey is set
3. Formspree, if formspreeEndpoint is set
4. Manual email/download fallback

HOW TO EDIT QUESTIONS
Edit questions.json.

Typed-answer question:
{
  "type": "input",
  "question": "Solve: 3x + 7 = 28. What is x?",
  "answer": "7",
  "explanation": "3x = 21, so x = 7."
}

Multiple-choice question:
{
  "type": "mcq",
  "question": "What is the slope of y = 5x - 2?",
  "options": ["-2", "2", "5", "-5"],
  "answer": "5",
  "explanation": "In y = mx + b, m is the slope."
}
