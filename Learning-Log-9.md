# Learning Log 9: 
[Homework](https://github.com/TianaiBi/Front-End-Web/tree/5500f85a6615f90daf53ec6fff59d80bc8719def/Midterm%20Web%20Design%20-%20Portfolio)

This week, I revisited my midterm project and ran accessibility audits using WAVE. This tool helped me see how certain design choices or structural issues affected accessibility.

Screenshots of problems:
<img alt="89cbce0a8378ec3f632f4803e86a9f9e" src="https://github.com/user-attachments/assets/867d4ad7-7af5-47c3-b5a6-9bb89a32b513" />
<img alt="1c576eba6d7720e984163540380b2233" src="https://github.com/user-attachments/assets/3b7218bc-e817-4fd2-ab86-7208520f08de" />

WAVE reported that my page was missing a proper <title>. so I added a clear title in my code: <title>Tianai Bi – Portfolio</title>. This fixed the issue immediately and made the page easier to identify in browser tabs and screen readers. The second error is that I used multiple form labels. My original hamburger menu used a checkbox hack and two label elements (“☰” and “Close”). WAVE flagged these labels as improper form labels. Since I learned JavaScript at this point, I rewrote the menu toggle using JavaScript and replaced both labels with proper buttons. WAVE also alerts that h1 element is missing in my code. My name at the top was originally wrapped in a div, so I changed it to h1 to fix the issue.

However, I failed to fix the low contrast text because I feel like it is more of an intentional design choice connected to the aesthetic of my project. The accessibility tool recommended adding captions or transcripts to the videos, but I chose not to add transcripts at this stage because they are muted and serve purely as background decorations.