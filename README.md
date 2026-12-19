# Ex08 Event Registration Web Application
## Date: 13/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="image" ><img class="img" src="img/image-1.png" /></div>
</body>
</html>

.image {
  width: 363px;
  height: 119px;
}

.image .img {
  position: fixed;
  top: 0;
  left: 0;
  width: 363px;
  height: 119px;
  aspect-ratio: 3.05;
  object-fit: cover;
}


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >Sports Event</div>
<div class="div" >Athlete</div>
<p class="fencing" ><span class="span" >Fencing</span>
<span class="text-wrapper-2" ></span></p>
<div class="text-wrapper-3" >Badminton</div>
<div class="text-wrapper-4" >FootBall</div>
<div class="text-wrapper-5" >ThrowBall</div>
<div class="text-wrapper-6" >VolleyBall</div></div>
</body>
</html>

.android-compact {
  background-color: #b377b6;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  display: flex;
  flex-direction: column;
}

.android-compact .text-wrapper {
  margin-left: 50px;
  width: 316px;
  height: 61px;
  margin-top: 52px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 50px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  margin-left: 105px;
  width: 144px;
  height: 48px;
  margin-top: 96px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .fencing {
  margin-left: 93px;
  width: 156px;
  height: 61px;
  margin-top: 40px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .span {
  font-family: "Inter-BoldItalic", Helvetica;
  font-style: italic;
}

.android-compact .text-wrapper-2 {
  font-family: "Inter-BoldItalic", Helvetica;
  font-style: italic;
  font-size: 50px;
}

.android-compact .text-wrapper-3 {
  margin-left: 84px;
  width: 213px;
  height: 48px;
  margin-top: 32px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-4 {
  margin-left: 84px;
  width: 159px;
  height: 48px;
  margin-top: 45px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-5 {
  margin-left: 78px;
  width: 197px;
  height: 48px;
  margin-top: 32px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper-6 {
  margin-left: 84px;
  width: 193px;
  height: 48px;
  margin-top: 44px;
  font-family: "Inter-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >Registration Form :</div>
<div class="div" >Name :</div>
<div class="text-wrapper-2" >Event :</div>
<div class="text-wrapper-3" >Department :</div>
<div class="text-wrapper-4" >Age :</div>
<div class="text-wrapper-5" >Mobile Number :</div>
<div class="text-wrapper-6" >Reg No :</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-7" >Click It</div></div>
</body>
</html>


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >Registration Form :</div>
<div class="div" >Name :</div>
<div class="text-wrapper-2" >Event :</div>
<div class="text-wrapper-3" >Department :</div>
<div class="text-wrapper-4" >Age :</div>
<div class="text-wrapper-5" >Mobile Number :</div>
<div class="text-wrapper-6" >Reg No :</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="text-wrapper-7" >Click It</div></div>
</body>
</html>

<!DOCTYPE html>
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta charset="utf-8" />
  <link rel="stylesheet" href="globals.css" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="android-compact">
    <div class="text-wrapper">THANK YOU</div>
    <img class="rectangle" src="img/rectangle-11.svg" />
    <div class="saveetha-engineering">Saveetha Engineering College</div>
    <div class="best-wishes">Best wishes</div>
    <div class="div">By</div>
  </div>
</body>
</html>
/* style.css */
.android-compact {
  width: 412px;
  height: 917px;
  background-color: #DA8B8B;
  position: relative;
  overflow: hidden;
}

.text-wrapper {
  font-weight: 700;
  color: #000000;
}

.rectangle {
  display: block;
}

.saveetha-engineering {
  color: #000000;
}

.best-wishes {
  color: #000000;
}

.div {
  color: #000000;
}
```
## OUTPUT:
<img width="1916" height="1077" alt="Screenshot 2026-12-19 194602" src="https://github.com/user-attachments/assets/3e9b110a-e56c-4fbb-963b-e16f2a5f8052" />
<img width="1916" height="1078" alt="Screenshot 2026-12-19 200710" src="https://github.com/user-attachments/assets/a05d384e-aeaa-4cf5-ae53-6408a590b038" />
<img width="1892" height="1056" alt="Screenshot 2026-12-19 201914" src="https://github.com/user-attachments/assets/843a17cc-63e4-48f9-8c2a-19f83c1a7136" />
<img width="1917" height="1078" alt="Screenshot 2026-12-19 202717" src="https://github.com/user-attachments/assets/4f914530-15e2-4113-9cc0-c0773fac8add" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
