# Learning Log 4: Flexbox, Grid, and Media Queries
[Homework](https://github.com/TianaiBi/Front-End-Web/tree/main/Craigslist)

### Learning resources: 
https://www.w3schools.com/css/css_rwd_mediaqueries.asp

https://blog.logrocket.com/css-flexbox-vs-css-grid/

From the W3Schools article, I learned how important media queries are in adapting a layout to different screen sizes such as mobile, tablet, and desktop. The explanation of common breakpoints, like max-width: 600px or 768px, made me realize why my earlier queries were not working consistently. I also learned that desktop styles should be written first, and then smaller screens can be handled through overrides within @media blocks. Another small but crucial detail was the reminder to include the viewport meta tag in my HTML so that devices display the design according to actual screen width.

The LogRocket article helped me clarify the distinction between Flexbox and Grid. Flexbox is most effective for one-dimensional layouts, such as arranging navigation links in a row or distributing space evenly. Grid is better for two-dimensional layouts where both rows and columns matter, such as arranging content cards into a structured block. The article also suggested combining the two approaches by using Grid for overall layout and Flexbox within smaller sections.

Applying these ideas, I reorganized my media queries this week. Instead of scattering them inconsistently, I structured them in order: desktop styles as the base, then overrides for tablets and smaller phones. 