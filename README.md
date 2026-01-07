<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8">
  <title>E-Waste Segregation Project</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: #f4f6f8;
    }
    header {
      background: #2c7a7b;
      color: white;
      padding: 20px;
      text-align: center;
    }
    .container {
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }
    .card {
      background: white;
      padding: 20px;
      margin: 15px 0;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    .btn {
      display: inline-block;
      padding: 10px 15px;
      margin: 5px 0;
      background: #2c7a7b;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .btn:hover {
      background: #285e61;
    }
    .hidden {
      display: none;
    }
    footer {
      background: #1a202c;
      color: white;
      text-align: center;
      padding: 10px;
      margin-top: 20px;
    }
  </style>
</head>
<body><header>
  <h1>E-Waste Segregation System</h1>
  <p>College Mini Project</p>
</header><div class="container">  <!-- Starting Modes -->  <div class="card">
    <h2>Select Item Condition</h2>
    <button class="btn" onclick="showWorking()">Working</button>
    <button class="btn" onclick="showNonWorking()">Non-Working</button>
  </div>  <!-- Working Section -->  <div id="working" class="card hidden">
    <h2>Working E-Waste</h2>
    <p>Select the type of working electronic item:</
