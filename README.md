Ex-09- Event Registration using Figma

AIM:

To design, develop and deploy a web application for event registration using the Figma UI tool.

UI DESIGN TOOL:
Figma

DESIGN STEPS:

Step 1:
Use frames to represent screens or sections.

Step 2:
Add column grids for consistent spacing and alignment.

Step 3:
Insert shapes, text, buttons, and icons.

Step 4:
Use Auto Layout for flexible, responsive design.

Step 5:
Define color, text, and effect styles globally for consistency.

Step 6:
Name layers logically and group related elements.

Step 6:
Link frames to show navigation or interactions.

Step 7:
Select the specific frame while generating code using the Anima plugin.

CODE:
```
home.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> CELANZA '25 - Home Page</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>CELANZA '25</h1>
        <img src="logo.jpg" alt="College Logo" class="logo">
        <h2 class="highlight">DANCE EVENTS</h2>
        <div>
            <a href="event.html"><button>View Events</button></a>
            <a href="registration.html"><button>Register</button></a>
            <a href="contact.html"><button>Contact</button></a>
        </div>
        <p class="quote">"Where tripping over your feet is considered a signature move."</p>
    </div>
</body>
</html>



reg.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zazzle '24 - Registration Page</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>Registration Form</h1>
        <form>
            <label>Name:</label>
            <input type="text" name="name" required>

            <label>Register No:</label>
            <input type="text" name="register_no" required>

            <label>Department:</label>
            <input type="text" name="department" required>

            <label>Email:</label>
            <input type="email" name="email" required>

            <label>Events to Register:</label>
            <input type="text" name="events" required>

            <button type="submit">Submit</button>
        </form>
    </div>
</body>
</html>

event.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zazzle '24 - Events Page</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>DANCE EVENTS</h1>
        <ul class="event-list">
            <li>Folk Dance</li>
            <li>Western Dance</li>
            <li>Classical Dance</li>
            <li>Hip Hop</li>
            <li>Ballet</li>
        </ul>
    </div>
</body>
</html>

contact.html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zazzle '24 - Contact Page</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1>THANK YOU!</h1>
        <p>Ignite your passion for dance at this electrifying celebration!</p>
        <h2>Contact Us</h2>
        <p>Email: saveethaengineeringcollege@gmail.com</p>
        <p>Phone: +91 95674 36568 <br> +044 56789057</p>
    </div>
</body>
</html>

```
OUTPUT:

RESULT:

The program to design, develop, and deploy a web application for event registration using the Figma UI tool is completed successfully.
