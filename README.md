# Ex.06 Book Front Cover Page Design
## Date:07.12.2026

## AIM:
To design a book front cover page using HTML and CSS.

## DESIGN STEPS:

### Step 1:
Create a Django Admin project.

### Step 2:
Create an app in the Django interface.

### Step 3:
Create a folder named 'static' in the app folder.

### Step 4:
Create a new HTML file in the static folder.

### Step 5:
Write the HTML code with relevant CSS properties.

### Step 6:
Choose the appropriate style and color scheme.

### Step 7:
Insert the images in their appropriate places.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM:
''' 
<!DOCTYPE html>
<html>
<head>
    <title>Book Cover Page</title>

    <style>
        body {
            background-color: #dce6f1;
            font-family: Georgia, serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .cover {
            width: 350px;
            height: 500px;
            background: linear-gradient(
                to bottom,
                #17365d,
                #4472c4
            );
            color: white;
            text-align: center;
            padding: 25px;
            box-sizing: border-box;
            border: 5px solid #c9a44c;
            box-shadow: 5px 5px 15px gray;
        }

        h1 {
            font-size: 32px;
            margin-top: 30px;
            color: #ffd966;
        }

        h2 {
            font-size: 20px;
            margin-top: 15px;
        }

        img {
            width: 180px;
            height: 180px;
            object-fit: cover;
            border-radius: 10px;
            margin-top: 20px;
        }

        p {
            font-size: 16px;
            margin-top: 20px;
        }

        .author {
            margin-top: 25px;
            font-weight: bold;
            letter-spacing: 2px;
        }
    </style>
</head>

<body>

    <div class="cover">

        <h1>THE WORLD OF KNOWLEDGE</h1>

        <h2>A Journey of Learning</h2>

        <img src="https://images.unsplash.com/photo-1512820790803-83ca734da794?w=500"
             alt="Books">

        <p>
            Discover new ideas, explore creativity
            and unlock your potential.
        </p>

        <div class="author">
            BY JOHN SMITH
        </div>

    </div>

</body>
</html>
'''

## OUTPUT:
![alt text](<Screenshot 2026-12-07 142801.png>)

## RESULT:
The program for designing book front cover page using HTML and CSS is completed successfully.
