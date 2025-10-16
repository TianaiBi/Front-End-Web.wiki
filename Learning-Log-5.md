# Learning Log 5: Dynamic CSS
[Homework](https://github.com/TianaiBi/Front-End-Web/tree/main/Midterm%20Web%20Design%20-%20Portfolio)

### Learning resources: 
https://www.w3schools.com/css/css3_variables.asp

https://thoughtbot.com/blog/css-animation-for-beginners

https://dev.to/joxx/toggling-mobile-navigation-visibility-with-css-the-checkbox-hack-7ej

From the W3Schools article on CSS variables, I learned how defining reusable values under :root can make my stylesheet cleaner and easier to manage. I used to repeat color codes and shadow settings multiple times, but now I can declare them once as custom properties like --primary-text-color or --primary-bg-color. It also taught me that these variables are dynamic — I can change them within media queries to adapt styles for smaller screens or darker sections without rewriting selectors.

The Thoughtbot article on CSS animation gave me a clearer sense of timing and movement. It explained that transitions are best for one-time effects like hover states, while keyframes should be used for continuous or looping animations. I also realized I should be careful not to animate too many elements at once, as smooth, minimal motion tends to look more elegant and professional.

I also found the Dev.to article on the CSS checkbox hack on my own when making the portfolio website. It showed how to toggle a mobile navigation bar’s visibility with HTML and CSS. I learned that by pairing a hidden checkbox input with its label and using the :checked selector, I can make a full-screen nav appear or disappear smoothly. After applying this approach, my navigation bar feels much more controlled and responsive.