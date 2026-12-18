# Ex09 Event Registration Web Application
## Date:18.12.2026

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
<div class="iphone-duo-closed" ><img class="running-silhouette" src="img/running-silhouette-advertising-background-wallpaper-image-for-free-download-pngtree-1.png" />
<div class="volley-ball-carrom" >volley ball <br/><br/>carrom<br/><br/>chess<br/><br/>kabaddi<br/><br/>tennis</div>
<div class="text-wrapper" >sports</div></div>
</body>
</html>


@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Kavoon-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Kavoon-Regular";
  src: local("Kavoon-Regular");
}


.iphone-duo-closed {
  background-color: #ffffff;
  width: 100%;
  min-width: 466px;
  min-height: 678px;
  position: relative;
}

.iphone-duo-closed .running-silhouette {
  position: absolute;
  top: 0;
  left: 0;
  width: 466px;
  height: 678px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.iphone-duo-closed .volley-ball-carrom {
  position: absolute;
  top: 176px;
  left: 64px;
  width: 214px;
  font-family: "Kavoon-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-duo-closed .text-wrapper {
  position: absolute;
  top: 49px;
  left: 119px;
  font-family: "Kavoon-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}


```
## OUTPUT:

![alt text](<Screenshot 2026-12-18 221543.png>)


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
