# Challenges I Faced
### Handling Window Insets for New Android Versions
* When I was developing the app, I realized that newer Android versions require careful handling of system bars like the status bar and navigation bar. I had to use ViewCompat.setOnApplyWindowInsetsListener() to properly adjust the layouts. Figuring this out across different devices was quite tricky at first.

### Creating Responsive UIs with ConstraintLayout
* Building layouts that look good on all screen sizes was more challenging than I expected. Even though ConstraintLayout is powerful, it took me a lot of trial and error to prevent components from overlapping or misaligning, especially when moving between phones and tablets.

### Managing Smooth Database CRUD Operations
* I needed to carefully handle creating, reading, updating, and deleting (CRUD) data in the SQLite database. Making sure user inputs were validated (like checking for empty fields) and handling database errors properly was essential to prevent crashes or bad user experiences.

# Lessons I Learned
### Start UI wireframes early
* In future projects, I will first sketch out or design the app screens before jumping into coding. Early wireframing saves time and avoids a lot of layout rework later.

### Plan the database structure properly
* I learned the hard way that having a clear database design, such as tables, fields, and relationships. Before starting, consider making the app more scalable and much easier to maintain.

### Test Across Different Screen Sizes
* Now I know it's important to test the app on different screen sizes, like small, medium, and large devices, from the beginning. It helps to catch UI issues early and make the app look professional everywhere.