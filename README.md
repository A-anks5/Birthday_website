# 🎉 Birthday Gift Website
 
A fun and interactive birthday celebration website created with HTML and CSS. Perfect for celebrating someone special with personalized messages and interactive gift boxes!
 
## 📋 Project Overview
 
This is a creative birthday gift website dedicated to celebrating **Nick's Birthday** on May 17th. The site features interactive hover effects on gift boxes that reveal fun GIFs and messages expressing how much you care about the birthday person.
 
## ✨ Features
 
- **Personalized Header** - Displays the birthday person's name, age, and date of birth
- **Profile Image** - Circular profile picture with custom border styling
- **Interactive Gift Boxes** - Hover over gift boxes to reveal surprise GIFs and messages
- **5 Unique Gift Messages**:
  1. "Here's how happy I am for you 🥳"
  2. "How people react when you enter the room 😍"
  3. "If I had to describe you with one word 👇"
  4. "The only person as badass as you 😎"
  5. "This one's for you, my friend! 🥂"
- **Beautiful Gradient Background** - Smooth blue-to-pink gradient
- **Responsive Typography** - Custom fonts using Google Fonts (Happy Monkey & Orbitron)
- **Call-to-Action Link** - Direct link to the HTML & CSS course for learning
## 🛠️ Technologies Used
 
- **HTML5** - Page structure and content
- **CSS3** - Styling, animations, and hover effects
- **Google Fonts** - Happy Monkey (body text) & Orbitron (decorative)
- **GIFs** - Dynamic content from Giphy
## 📁 File Structure
 
```
birthday-gift-website/
├── bdayweb.html           # Main HTML file
├── style_bdayweb.css      # Stylesheet
└── Images/                # Image folder (required)
    ├── Nick.jpg           # Birthday person's profile photo
    └── Gift box.jpg       # Gift box placeholder image
```
 
## 🚀 How to Use
 
1. **Replace the Profile Image**
   - Add your own image file to the `Images/` folder
   - Update the `src` attribute in the HTML: `<img src="./Images/Nick.jpg" alt="Nick's grinning picture" id="image">`
2. **Update Birthday Information**
   - Change the name in the header: `<h1>Today is Nick's Birthday!!🎉</h1>`
   - Update the age: `<h2 id="bage">24 years old</h2>`
   - Update the birth date: `<h4 id="bdate">17.05.2022</h4>`
3. **Customize Gift Messages**
   - Modify the text headings for each gift box to personalize the messages
4. **Update Gift Box Images**
   - Replace `./Images/Gift\ box.jpg` with your own gift box placeholder image
   - The GIFs will appear on hover - customize the Giphy URLs in the CSS
5. **Open in Browser**
   - Simply open `bdayweb.html` in any modern web browser
## 🎨 Customization Guide
 
### Colors
Edit the CSS variables in `style_bdayweb.css`:
- Background gradient: `#a2d2ff` (light blue) to `#efb0c9` (pink)
- Text color: `#ffffff` (white)
- Accent color: `#efb0c9` (pink)
### Fonts
The project uses Google Fonts:
- **Body Text**: Happy Monkey (playful, rounded)
- **Decorative**: Orbitron (futuristic, bold)
### Gift Box Hover Effects
Each gift box has a hover effect that changes the background image to a GIF:
```css
.gift-img:hover {
    background-image: url("YOUR_GIF_URL_HERE");
}
```
 
Replace the Giphy URLs with your own GIF links or customize the messages.
 
## 📸 Gift Box Images
 
Current GIFs used (from Giphy):
1. Celebration/happiness
2. People reacting positively
3. Descriptive moment
4. Badass/cool moment
5. Cheers/celebration toast
Feel free to replace these with your own custom GIFs!
 
## 🔧 Browser Compatibility
 
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (responsive design)
## 💡 Tips for Enhancement
 
1. **Add Animations** - Include CSS animations for fade-in effects or bounce animations
2. **Music** - Add background music with the `<audio>` tag
3. **Confetti** - Integrate a confetti library for celebration effects
4. **Responsive Design** - Add media queries for better mobile experience
5. **Multiple Pages** - Create additional pages with more personalized content
6. **Form** - Add a form to collect birthday wishes from friends
## 📚 Resources
 
- **Original Course**: [Scrimba HTML & CSS Course](https://scrimba.com/learn/htmlandcss)
- **Google Fonts**: [fonts.google.com](https://fonts.google.com)
- **Giphy API**: [giphy.com](https://giphy.com)
## 🎁 Next Steps
 
Want to take this further? Consider:
- Learning JavaScript to add more interactivity
- Creating a template system to make it easy to create birthday sites for others
- Adding a countdown timer to the birthday
- Building a message guestbook feature
## 📝 License
 
This project is free to use and modify for personal or educational purposes.
 
---
 
Made with love, for celebrating special people in your life! 🎉
